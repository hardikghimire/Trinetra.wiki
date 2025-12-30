## io_uring Functions Used
---

## High-level overview of the setup and flows:

```
┌─────────────────────────────────────────────────────────┐
│                    SETUP PHASE                          │
│  io_uring_queue_init()  ← Create RINGS                  │
│  1. SEND Ring: For OUTGOING packets                     │
│  2. RECEIVE Ring: For INCOMING packets                  │
│  (Both rings work in PARALLEL)                          │
└─────────────────┬───────────────────────────────────────┘
                  │
  ╔═══════════════╪══════════════════════════════════════╗
  ║  TWO PARALLEL FLOWS (Both Active Simultaneously)     ║
  ╠══════════════════════════════════════════════════════╣
  ║  ╭─────────────────╮       ╭─────────────────╮       ║
  ║  │   SEND FLOW     │       │  RECEIVE FLOW   │       ║
  ║  │  (OUTGOING)     │       │  (INCOMING)     │       ║
  ║  │ 1. get_sqe()    │       │ 1. get_sqe()    │       ║
  ║  │ 2. prep_sendmsg │       │ 2. prep_recvmsg │       ║
  ║  │ 3. sqe_set_data │       │ 3. sqe_set_data │       ║
  ║  │ 4. submit()     │       │ 4. submit()     │       ║
  ║  ╰───────┬─────────╯       ╰────────┬────────╯       ║
  ║          │                           │               ║
  ║          └─────┬─────────────────┬───┘               ║
  ╚════════════════│═════════════════│═══════════════════╝
                   │                 │
                   ▼                 ▼
  ┌─────────────────────────────────────────────────────┐
  │         KERNEL PROCESSES BOTH REQUESTS              │
  │  • SEND: Transmits packets to network               │
  │  • RECEIVE: Waits for incoming packets              │
  │  → Stores results in COMPLETION QUEUE (CQ)          │
  └─────────────────────────────────────────────────────┘
```

## 1. io_uring_queue_init()

A concise guide to what io_uring queue initialization does and how it looks in memory.

Summary
-------
io_uring_queue_init() sets up two shared ring buffers (Submission Queue = SQ, Completion Queue = CQ) that live in user-space virtual memory but are also accessible by the kernel. This avoids repeated slow syscall overhead by letting user and kernel communicate via shared memory (fast path).

Visual before/after
-------------------
    BEFORE:           AFTER io_uring_queue_init():
    ┌─────────┐       ┌─────────┐    ╔══════════╗
    │  You    │       │  You    │    ║  Kernel  ║
    │ (User)  │ <───> │ (User)  │    ║          ║
    │         │       │         │    ║          ║
    │ Memory  │       │ [SQ]    │────║[SQ Head] ║
    │         │       │ [CQ]    │<───║[CQ Tail] ║
    └─────────┘       └─────────┘    ╚══════════╝
        │                  │              │
        Slow:              │              │
        System Calls       │              │
        Every Time!        Fast:          │
                        Shared Memory!    │
                        (Like a           │
                        Notebook)         │

What the rings are
------------------
- SQ (Submission Queue): your program writes requests here (e.g., "send packet to port X"). Kernel reads them.
- CQ (Completion Queue): kernel writes completions here (e.g., "port X: got RST"). Your program reads them.
- Both live in user-space virtual memory but map to kernel-space structures so kernel can update indices directly.

Example code locations
----------------------
Found in functions:
- receive_response()
- thread_worker()

Typical setup snippet
---------------------
    struct io_uring ring;
    size_t queue_depth;

    if (rcv_uring_depth > 0) {
        queue_depth = rcv_uring_depth;
    } else {
        queue_depth = std::min<size_t>(128, std::max<size_t>(32, ports.size() / 4));
    }

    if (io_uring_queue_init(queue_depth, &ring, 0) < 0) {
        // handle error
    }

How queue_depth is chosen (examples)
-----------------------------------
- If scanning 1000 ports:
    ports.size() = 1000
    ports.size() / 4 = 250
    queue_depth = std::min(128, std::max(32, 250)) = 128
    -> the SQ/CQ can hold 128 entries

- If scanning 50 ports:
    ports.size() = 50
    ports.size() / 4 = 12 (integer division)
    queue_depth = std::min(128, std::max(32, 12)) = 32
    -> the SQ/CQ can hold 32 entries

Memory layout after init
------------------------
Your program's virtual memory (user-space):
```
┌─────────────────────────────────────────┐
│ Your Code & Data                        │
├─────────────────────────────────────────┤
│ SQ Ring Buffer (N entries)              │ ← you write SQ entries here
│ Each entry: "Send packet to port X"     │
├─────────────────────────────────────────┤
│ CQ Ring Buffer (N entries)              │ ← kernel writes completions here
│ Each entry: "Port X: Got RST response"  │
└─────────────────────────────────────────┘
    ↑
    │ Mapped to same physical memory
    ↓
Kernel view (kernel virtual addresses):
┌─────────────────────────────────────────┐
│ Kernel sees the SAME SQ/CQ buffers      │
│ (accessed using kernel virtual addresses)│
└─────────────────────────────────────────┘
```
Important indices
-----------------
- ring.sq.head — primarily maintained by user (which slots have been submitted)
- ring.cq.tail — updated by kernel (which completions are available)

Per-thread rings (why threads create their own)
-----------------------------------------------
In the code each worker thread often initializes its own io_uring instance:

    for (int i = 0; i < config.num_threads; ++i) {
        thread_worker(...) {
            struct io_uring send_ring;
            io_uring_queue_init(actual_send_depth, &send_ring, 0);
            // This thread now has its own "fast lane"!
        }
    }

Reasoning:
- If multiple threads each have their own SQ/CQ, they can submit and reap completions without synchronizing on a single shared ring.
- Example split:
    Thread 1: scans 192.168.1.1-50 → its SQ/CQ
    Thread 2: scans 192.168.1.51-100 → its SQ/CQ
    Thread 3: scans 192.168.1.101-150 → its SQ/CQ
- Because each thread touches its own ring, you avoid locking contention — each thread operates independently.

Final notes
-----------
- io_uring moves many operations from syscall-heavy paths into shared-memory coordination, making high-throughput I/O (or packet submission) much faster.
- Choose queue_depth according to workload: larger for higher concurrency, but bounded to reasonable defaults (here: min 32, max 128).

## 2. io_uring_get_sqe()

Summary:
- `io_uring_get_sqe()` returns a pointer to an empty submission queue entry (SQE) in the submission ring. Treat each SQE like a blank form you fill to describe a kernel I/O operation (e.g., send a packet).
- The call itself does not execute the operation; it only gives you a slot to populate. After filling multiple SQEs you submit them together for batch execution.

Analogy — "Empty forms rack":

```
┌────────────┬────────────┬────────────┬────────────┐
│ Form Slot 0│ Form Slot 1│ Form Slot 2│ Form Slot 3│
│ [  EMPTY  ]│ [  EMPTY  ]│ [  EMPTY  ]│ [  EMPTY  ]│
└────────────┴────────────┴────────────┴────────────┘
            ↑
io_uring_get_sqe() hands you this pointer — "Fill Form Slot 1"
```

After filling some SQEs:

```
┌─────────────────────────────────┬─────────────────────────────────┐
│ Slot 0:                         │ Slot 1:                         │
│ Operation: SEND                 │ Operation: SEND                 │
│ To: 192.168.1.1:80              │ To: 192.168.1.1:443             │
│ Packet: TCP SYN                 │ Packet: TCP SYN                 │
│ Buffer: 0x7f8a1b2c3d            │ Buffer: 0x7f8a1b2c4e            │
└─────────────────────────────────┴─────────────────────────────────┘
            ↑                                    ↑
            scanner filled this!                  scanner filled this!
```

Why it matters (contrast with traditional I/O):
- Traditional synchronous approach:
  1. "Kernel, send to port 80" → wait for completion → next request
  2. "Kernel, send to port 443" → wait → next
  ...and so on for each packet.
- `io_uring` approach:
  1. Obtain and fill many SQEs (e.g., slots 0–63)
  2. Submit the whole batch once — kernel processes multiple operations with fewer syscalls/context switches
- Result: much higher throughput and lower syscall overhead for many small operations (e.g., network scanners).

---

## 3. io_uring_prep_sendmsg()

What it does:
- `io_uring_prep_sendmsg()` populates an SQE with sendmsg-like parameters. When called repeatedly it enables micro-batching: prepare multiple sends, then submit them together.

Batching terms:
- Macro-batch: the overall logical set of work (example: scan 70 ports).
- Micro-batch: how many SQEs you prepare per `io_uring_submit()` (example: 16).

Example — scanning 70 ports with micro-batch size 16:

```
┌────────────────────────────────────────────────────┐
│           PORT SCAN BATCH (MACRO) = 70 ports       │
├────────────────────────────────────────────────────┤
│    IO_URING BATCH 1 (MICRO): 16 packets            │
│    prep_sendmsg() × 16 → submit() → ports 1–16     │
│                                                    │
│    IO_URING BATCH 2 (MICRO): 16 packets            │
│    prep_sendmsg() × 16 → submit() → ports 17–32    │
│                                                    │
│    IO_URING BATCH 3 (MICRO): 16 packets            │
│    prep_sendmsg() × 16 → submit() → ports 33–48    │
│                                                    │
│    IO_URING BATCH 4 (MICRO): 16 packets            │
│    prep_sendmsg() × 16 → submit() → ports 49–64    │
│                                                    │
│    IO_URING BATCH 5 (MICRO): 6 packets             │
│    prep_sendmsg() × 6  → submit() → ports 65–70    │
└────────────────────────────────────────────────────┘
```

Calculation and notes:
- 70 ports ÷ 16 per micro-batch = 4.375 → round up to 5 `io_uring_submit()` calls.
- Each submit delivers up to 16 send operations; the final submit contains the remainder.
- Tuning:
  - Increase micro-batch size to lower syscall overhead and increase throughput (at the cost of more in-flight ops and possibly higher per-operation latency).
  - Use macro-batches to bound memory and rate; split very large scans into multiple macro-batches if needed.
- `io_uring` is especially useful for workloads that issue many small network operations (scanners, proxies, high-performance servers) because it minimizes per-operation overhead.

# system-level-info

This document explains key io_uring helpers used for high-performance packet I/O in the project. It covers:
- `io_uring_prep_sendto()` for sending ARP packets
- `io_uring_prep_recvmsg()` for receiving packets (ARP/TCP)
- `io_uring_sqe_set_data()` for associating user data with SQEs

---

## 4. io_uring_prep_sendto()

Purpose
- Prepare an SQE for a `sendto` operation.
- Used for simple, fixed-format packet sends (example: ARP requests).
- Matches ARP use-case: raw AF_PACKET socket, broadcast MAC destination, fixed headers.

When used (high level)
- Called from `send_arp_request()` to send ARP requests over a raw socket.
- Sends a packet using:
  `sendto(socket, buffer, size, flags, destination, dest_len)`
  - Raw socket: AF_PACKET
  - Payload: ARP packet (Ethernet + ARP header)
  - Destination: broadcast MAC `FF:FF:FF:FF:FF:FF`

ASCII diagram (send flow)
```
┌─────────────────────────────────────────────────────┐
│ STEP 1: Setup                                       │
│   • Create AF_PACKET raw socket                     │
│   • Get source MAC/IP                               │
│   • Build ARP packet template                       │
└──────────────────────────┬──────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────┐
│ STEP 2: Send ARP Requests (sendto)                  │
│   For each target IP (in batches of 64):            │
│     1. Copy template                                │
│     2. Set target IP in ARP header                  │
│     3. io_uring_prep_sendto():                      │
│        "Send this packet to broadcast MAC"          │
│     4. Submit batch                                 │
└──────────────────────────┬──────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────┐
│ NETWORK: ARP Request Flows                          │
│   Ethernet: FF:FF:FF:FF:FF:FF → Your MAC            │
│   Payload: "Who has 192.168.1.1?"                   │
└──────────────────────────┬──────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────┐
│ STEP 3: Receive ARP Replies (recvmsg)               │
│   • Setup receive on same socket                    │
│   • Wait for replies (timeout: 1500ms)              │
│   • Parse ARP reply: "192.168.1.1 is at MAC:XX:XX"  │
└─────────────────────────────────────────────────────┘
```

Batching example
- `constexpr size_t BATCH_SIZE = 64;` — ARP batch size used in sender.
- Cost estimate for 64 ARP requests:
  - 64 × `io_uring_prep_sendto()` — (memory writes, ~10 cycles each) ≈ 640 cycles
  - 1 × `io_uring_submit()` syscall — ~1000 cycles
  - Total ≈ 1640 cycles (much faster than issuing a syscall per packet)

Why ARP uses `prep_sendto()`:
- ARP packets are simple and fixed-structure (Ethernet + ARP headers).
- Always sent to broadcast MAC; no complex addressing logic.
- `sendto()` API maps directly to "send raw buffer to destination".
- Combined with io_uring batching, this yields large performance wins.

---

## 5. io_uring_prep_recvmsg()

Purpose
- Prepare an SQE for a `recvmsg` operation to receive data into a buffer.
- Used by `receive_arp_reply()` and `receive_response()` (TCP/UDP/packet replies).

Typical SQE for receiving:
```
sqe = {
    opcode: IORING_OP_RECVMSG,  // Operation: RECEIVE
    fd: recv_sock,              // Socket to listen on
    addr: buffer_addr,          // Pointer to where data will be stored
    len: buffer_size,           // Max bytes to receive
    msg_flags: 0,               // Receive flags
}
```

Examples
- For TCP response:
  ```
  sqe = io_uring_get_sqe(&ring);
  io_uring_prep_recvmsg(sqe, recv_sock, &msg, 0);
  ```
- For ARP reply:
  ```
  sqe = io_uring_get_sqe(ring);
  io_uring_prep_recvmsg(sqe, sock, &msg, 0);
  ```

Concurrency model (senders vs single receiver)
```
┌─────────────────────────────────────────────────┐
│            SEND THREADS (Multiple)              │
│  Thread 1: Send to ports 1-100                  │
│  Thread 2: Send to ports 101-200                │
│  Thread 3: Send to ports 201-300                │
│  ALL sending SYN packets...                     │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│          SINGLE RECEIVE THREAD                  │
│  One io_uring_prep_recvmsg() listening          │
│  Catches ALL replies from ALL ports             │
│  Processes and routes to correct result         │
└─────────────────────────────────────────────────┘
```

Syscall comparison
- Without io_uring batching:
  - 200 packets × [select() + recv()] = 200 × 2 syscalls = 400 syscalls
- With io_uring batching:
  - 200 packets × `io_uring_submit()` = ~200 syscalls + CQE peeks (no extra syscalls) = ~200 syscalls total

---

## 6. io_uring_sqe_set_data()

Purpose
- Attach a 64-bit user-data value to an SQE so that when the completion event (CQE) arrives, the caller can identify which request the CQE corresponds to.
- Critical for correlating buffers/requests in high-concurrency, zero-copy I/O.

Example: sending and associating the buffer
```
io_uring_prep_sendmsg(sqe, sock, &msgs[i], 0);  // send packet
io_uring_sqe_set_data(sqe, packets[i]);        // associate packet buffer
// On completion:
buffer = io_uring_cqe_get_data(cqe);           // get the buffer back
reuse_buffer(buffer);
```

Example: receive and indicate where to put data
```
io_uring_prep_recvmsg(sqe, recv_sock, &msg, 0);  // listen
io_uring_sqe_set_data(sqe, buffer);              // "put data HERE"
// On receive completion:
buffer = io_uring_cqe_get_data(cqe);             // know which buffer has data
```

What can be stored in `user_data`?
- A pointer to buffer: `(void*)buffer_ptr`
- An integer (encoded as a pointer): `(void*)port_number`
- A magic constant: `(void*)0xDEADBEEF`
- Pointer to a struct: `(void*)&some_struct`

Kernel behavior
- The kernel copies the 64-bit user_data verbatim into the CQE; it does not interpret its contents.
- It acts as a private "cookie" that the application can use to track state.

Why it's needed
- Buffer management: know which buffer to free/reuse.
- Result correlation: match replies to sent requests or to their metadata.
- Memory safety: avoid leaks by tracking outstanding allocations.
- Performance: enable zero-copy buffer recycling instead of allocating per I/O.

Zero-copy buffer lifecycle (illustrative)
```
for each send:
    buffer = allocate_packet();
    io_uring_prep_sendmsg(sqe, sock, ...);
    io_uring_sqe_set_data(sqe, buffer);
    io_uring_submit(ring);

on completion:
    buffer = io_uring_cqe_get_data(cqe);
    reuse_buffer(buffer);   // no allocation/deallocation per packet
```

Resource cleanup (emergency)
```
char* pending_buffer = io_uring_cqe_get_data(cqe);
delete[] pending_buffer;  // cleanup even on crash/abort
```

Memory leak example (what happens without set_data)
```
Send 1000 packets:
for (int i = 0; i < 1000; i++) {
    buffer = allocate_packet();
    io_uring_prep_sendmsg(sqe, sock, ...);
    // NO io_uring_sqe_set_data -> no way to match completions to buffers
    io_uring_submit(ring);
}
// When completions arrive, there's no reliable way to know which buffer belongs to which CQE.
// Result: 1000 buffers may be leaked.
```

---

Notes / best practices
- Always attach user_data when managing per-request buffers or metadata.
- Batch send operations when possible (e.g., ARP in groups) to amortize syscall cost (`io_uring_submit()` once per batch).
- Use a single receive SQE (or a small set of receive SQEs) to collect replies from many send threads; route/dispatch completions in user-space.
- Keep timeouts and receive-window sizes tuned (example ARP receive timeout: 1500 ms).

# io_uring submit — Scanner guide

Version: 1.0  
Last updated: 2025-12-30

This document describes how `io_uring_submit()` is used in high-performance network scanners to batch system calls, how it behaves before/after submit, typical scanning patterns (TCP and ARP), performance benefits, and robust error handling and cleanup strategies.

Table of contents
- TL;DR
- What io_uring_submit() does (high level)
- Before vs After submit (memory vs kernel)
- Typical scanner batching patterns
  - TCP scanning example (batch = 16)
  - ARP scanning example (batch = 64)
- Submit flow (step-by-step)
- Performance comparison (syscall reduction)
- Typical scanning loop (pattern)
- Error handling and recovery
  - Check submit return value immediately
  - Handle SQ full
  - Timeout handling (send stuck or slow)
  - Resource cleanup on submit failure
  - Graceful termination
  - Partial submits
  - Emergency cleanup
- Scanner submit strategy (proactive, reactive, recovery, reporting)
- Recommended constants and configuration
- Troubleshooting checklist
- Example snippets (pseudo/C++ style)

TL;DR
- Fill many SQEs in userspace, then call `io_uring_submit()` once to hand them to the kernel.
- Batching reduces system calls and context switches: e.g., 1000 sendto() calls → 1000 syscalls vs ~63 syscalls when batching 16 per submit.
- Use conservative batch sizes (e.g. 16 for TCP, 64 for ARP), ensure the SQ depth is large enough, and always check submit return values and timeouts to avoid resource leaks.

What io_uring_submit() does (high level)
- Submits the filled Submission Queue Entries (SQEs) from userspace to the kernel in a single syscall.
- After `io_uring_submit()` the kernel reads the filled SQEs, empties the SQ slots, and begins processing them asynchronously.
- Completions are delivered to the Completion Queue (CQ) as requests finish.

Before vs After submit (memory vs kernel)
Before submit:
- All SQEs are prepared in userspace memory.
- Kernel is not aware of those pending requests yet.

Example ASCII before submit (userspace):
┌──────────────────────────────┐
│ SQ Slot 0: "Send to port 80" │ ← filled by scanner
│ SQ Slot 1: "Send to port 443"│ ← filled
│ ...                          │
│ SQ Slot 15: "Send to port 22"│ ← filled
└──────────────────────────────┘
Kernel: no visibility yet.

After submit:
- Kernel reads and consumes the SQE slots (slots may appear empty in userspace).
- Kernel processes requests in background and writes results to CQ.

Example ASCII after submit:
┌──────────────────────────────┐
│ SQ Slot 0: [EMPTY]           │ ← kernel read it
│ SQ Slot 1: [EMPTY]           │
│ ...                          │
│ SQ Slot 15: [EMPTY]          │
└──────────────────────────────┘
Kernel: now processing 16 packets.

Typical scanner batching patterns

TCP scanning (example)
- Use small, predictable batch sizes (16 is a common micro-batch).
- Fill 16 `sendmsg` SQEs in userspace and call `io_uring_submit()` once for those 16.

Example pattern (conceptual):
```
for (int i = 0; i < 16; i++) {
    io_uring_prep_sendmsg(...);  // fill SQE (userspace memory write)
}
io_uring_submit(ring);  // one syscall for 16 packets
```

ARP scanning (example)
- ARP can be batched larger (64 in this reference).
```
for (int i = 0; i < 64; i++) {
    io_uring_prep_sendto(...);  // fill SQE
}
io_uring_submit(ring);  // one syscall for 64 ARP requests
```

Submit flow (step-by-step)
1. Userspace: prepare N SQEs (fill forms).
2. Userspace: call `io_uring_submit(ring)` — this is the "ring the doorbell" syscall.
3. Kernel: sees the doorbell, reads all filled SQEs from the submission queue (batch).
4. Kernel: starts processing requests asynchronously.
5. Userspace: `io_uring_submit()` returns quickly — scanner continues (async).
6. Kernel: processes requests in background and writes results to CQ when complete.
7. Userspace: polls/peeks or waits for completions in CQ.

Performance comparison
- Traditional method:
  - 1000 calls to `sendto()` → 1000 syscalls & 1000 context switches.
- Batching with submit:
  - 1000 packets / 16-per-batch = 63 submits → 63 syscalls & context switches.
- Substantial reductions in syscalls and context switches leads to higher throughput and lower CPU overhead.

Typical scanning loop example (high-level)
```
for (int batch_start = 0; batch_start < total_ports; batch_start += BATCH_SIZE) {
    for (int micro = 0; micro < BATCH_SIZE; micro += IO_URING_BATCH) {
        // prepare IO_URING_BATCH SQEs
        for (int i = 0; i < IO_URING_BATCH; ++i)
            io_uring_prep_sendmsg(...);

        int submitted = io_uring_submit(send_ring);  // syscall
        // optionally also submit receive ring:
        // io_uring_prep_recvmsg(...);
        // io_uring_submit(recv_ring);
        // wait/peek for completions as needed
    }
}
```

Error handling and recovery
1) Always check submit return value immediately
- `int submitted = io_uring_submit(ring);`
- If `submitted < 0`, log and handle:
```
if (submitted < 0) {
    std::cerr << "io_uring_submit failed: " << strerror(errno) << "\n";
    // cleanup and break/return as appropriate
}
```

2) Prevent SQ full (design to never overflow SQ)
- Use conservative batch sizes:
  - IO_URING_BATCH = 16 for TCP
  - BATCH_SIZE = 64 for ARP
- Initialize queue depth based on needs:
```
queue_depth = std::min<size_t>(128, std::max<size_t>(32, ports.size() / 4));
```
- If SQ becomes full, process completions to free space:
```
int batch_completed = 0;
struct io_uring_cqe *cqe;
while (batch_completed < submitted && !terminate_flag) {
    if (io_uring_peek_cqe(send_ring, &cqe) == 0) {
        io_uring_cqe_seen(send_ring, cqe);
        batch_completed++;
        // this indirectly frees SQ space
    }
}
```

3) Timeout handling for stuck submissions
- ARP example: 2 second timeout
```
auto start = std::chrono::steady_clock::now();
int processed = 0;
const int MAX_WAIT_MS = 2000;
while (processed < submitted && !terminate_flag) {
    if (elapsed_ms > MAX_WAIT_MS) {
        std::cerr << "send_arp_request: Timeout waiting for send completions\n";
        break;
    }
    // check for completions...
}
```
- TCP example: 5 second timeout to wait for send completions
```
auto batch_start_time = std::chrono::steady_clock::now();
while (batch_completed < submitted && !terminate_flag) {
    if (elapsed_ms > 5000) {
        std::cerr << "Timeout waiting for send completions\n";
        // clean up unfinished packets and release buffers
        for (int i = batch_completed; i < submitted; ++i) {
            pool.release(packets[i]);  // prevent memory leak
        }
        break;
    }
    // process completions...
}
```

4) Resource cleanup on submit/build failure
- Release any allocated buffers if building or submitting fails:
```
if (!build_success) {
    pool.release(packet);
    packets[i] = nullptr;
    for (size_t j = 0; j < i; ++j) {
        if (packets[j]) {
            pool.release(packets[j]);
            packets[j] = nullptr;
        }
    }
    return -1;
}
```
- If submit fails after some buffers allocated:
```
if (submitted < 0) {
    std::cerr << "io_uring_submit failed...\n";
    for (size_t j = start; j < end; ++j) {
        if (packets[j]) {
            pool.release(packets[j]);
            packets[j] = nullptr;
        }
    }
    break;
}
```

5) Graceful termination handling
- Check `terminate_flag` before starting a batch and while waiting for completions:
```
for (size_t start = 0; start < num_packets; start += IO_URING_BATCH) {
    if (terminate_flag) break;
    // submit logic
}

while (batch_completed < submitted && !terminate_flag) {
    if (terminate_flag) break;
    // wait logic
}
```

6) Partial submit handling
- Even if fewer completions arrive than submitted, process what did complete:
```
int submitted = io_uring_submit(ring);
int batch_completed = 0;

while (batch_completed < submitted) {
    if (io_uring_peek_cqe(ring, &cqe) == 0) {
        // process this completion
        batch_completed++;
    }
}

if (batch_completed < submitted) {
    std::cerr << "Only processed " << batch_completed << " of " << submitted << " completions\n";
    // buffers should already be cleaned by the timeout handler
}
```

7) Emergency cleanup
- On crash or urgent shutdown, try to clean any pending completions and exit rings gracefully:
```
void emergency_cleanup() {
    for (io_uring* ring : rings_to_exit) {
        if (ring) {
            try {
                struct io_uring_cqe *cqe;
                while (io_uring_peek_cqe(ring, &cqe) == 0) {
                    io_uring_cqe_seen(ring, cqe);
                }
                io_uring_queue_exit(ring);
            } catch (...) {
                // best-effort cleanup; don't let cleanup crash the process
            }
        }
    }
}
```

Scanner submit strategy (recommendation)
- Prevent issues (proactive):
  - Use right batch sizes (e.g. 16 for TCP, 64 for ARP).
  - Set queue depth large enough for peak concurrency (32–128, scaled to number of targets).
  - Check termination flag before submit to avoid wasted work.
- Detect issues (reactive):
  - Immediately check `io_uring_submit()` return value.
  - Monitor timeouts (2s for ARP, 5s for TCP in this reference).
  - Track submitted vs completed counts.
- Recover from issues (robust):
  - Release buffers on failure to avoid leaks.
  - Clean up partial operations and move on where possible.
  - Provide emergency cleanup to leave kernel rings in a safe state.
- Report issues (informative):
  - Log clear error messages with `strerror(errno)`.
  - Log timeout warnings with context (which batch, how many submitted).

Recommended constants and configuration
- IO_URING_BATCH (TCP micro-batch): 16
- ARP_BATCH: 64
- Queue depth: min(128, max(32, ports.size() / 4))
- ARP timeout: 2000 ms (2 s)
- TCP send timeout: 5000 ms (5 s)

Troubleshooting checklist
- Do you see "io_uring_submit failed"? Check errno and context.
- Are you getting partial completions? Check timeouts and if you free buffers correctly.
- Is the SQ ever full? Reduce batch sizes or increase queue_depth.
- Do you have memory leaks after timeouts? Ensure all allocated buffers are released in timeout and error paths.
- Does emergency cleanup run on crash? Ensure signal handlers or panic paths call emergency cleanup.

Example snippets (pseudo/C++ style)
- Submit + immediate error check:
```
int submitted = io_uring_submit(ring);
if (submitted < 0) {
    std::cerr << "io_uring_submit failed: " << strerror(errno) << "\n";
    // cleanup and stop processing this batch
}
```

- Loop with timeouts and cleanup:
```
auto batch_start_time = std::chrono::steady_clock::now();
int batch_completed = 0;
struct io_uring_cqe *cqe;

while (batch_completed < submitted && !terminate_flag) {
    if (io_uring_peek_cqe(ring, &cqe) == 0) {
        // process completion
        io_uring_cqe_seen(ring, cqe);
        batch_completed++;
    } else {
        auto now = std::chrono::steady_clock::now();
        auto elapsed_ms = std::chrono::duration_cast<std::chrono::milliseconds>(now - batch_start_time).count();
        if (elapsed_ms > 5000) {
            std::cerr << "Timeout waiting for send completions\n";
            for (int i = batch_completed; i < submitted; ++i) {
                pool.release(packets[i]);
            }
            break;
        }
        // small sleep or yield to avoid hot loop
        std::this_thread::sleep_for(std::chrono::microseconds(100));
    }
}
```

Closing notes
- Batching with io_uring dramatically reduces syscall overhead and is effective for high-speed scanning.
- The keys to a robust scanner are conservative batching, correct queue sizing, immediate checks of submit results, timeout protection, and thorough cleanup on all error paths.
- Tune batch sizes and timeouts to your environment and workload. Monitor system call rates, completion latencies, and memory use while testing.

If you want, I can:
- produce a full code example of a TCP scanner that uses these patterns (C++ with liburing),
- or create a concise README.md summarizing these tuning parameters for your repo.

