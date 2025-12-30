## io_uring Functions Used

High-level overview of the setup and flows:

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

1. io_uring_queue_init()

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

2. io_uring_get_sqe()

Author: hardikghimire
Date: 2025-12-30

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

3. io_uring_prep_sendmsg()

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

If you want, I can convert this into a dedicated README.md with links to the code locations that call each helper, or add small C snippets showing exact `io_uring` API usage patterns.
```