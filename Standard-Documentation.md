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
- io_uring_get_sqe() returns a pointer to an empty submission queue entry (SQE) in the submission ring. Think of each SQE as a blank form you fill out to tell the kernel what I/O operation to perform (e.g., send a packet).
- This call is fundamental when building packet send/receive operations with io_uring because it gives you a slot to describe the operation without immediately invoking the kernel.

Analogy — "Empty forms rack":
``
┌────────────┬────────────┬────────────┬────────────┐
│ Form Slot 0│ Form Slot 1│ Form Slot 2│ Form Slot 3│
│ [  EMPTY  ]│ [  EMPTY  ]│ [  EMPTY  ]│ [  EMPTY  ]│
└────────────┴────────────┴────────────┴────────────┘
                ↑
io_uring_get_sqe() hands you this pointer — "Fill Form Slot 1"
```

After you fill the SQE(s):
```
┌─────────────────────────────────┬─────────────────────────────────┐
│ Slot 0:                         │ Slot 1:                         │
│ Operation: SEND                 │ Operation: SEND                 │
│ To: 192.168.1.1:80              │ To: 192.168.1.1:443             │
│ Packet: TCP SYN                 │ Packet: TCP SYN                 │
│ Buffer: 0x7f8a1b2c3d            │ Buffer: 0x7f8a1b2c4e            │
└─────────────────────────────────┴─────────────────────────────────┘
```

Key points:
- io_uring_get_sqe() itself does not execute the operation; it gives you an SQE to populate.
- A program (e.g., a port scanner) can obtain many SQEs, populate them, then submit them in bulk to the kernel.
- Commonly a scanner will reserve many slots (typical ring sizes can be tens to hundreds), allowing many operations to be prepared before a single submission.

Why this matters (contrast with traditional I/O):
- Traditional (sync) approach:
  1. Request: "Kernel, send to port 80" → wait for completion → next request
  2. Request: "Kernel, send to port 443" → wait → next
  ...repeat for each packet...
- io_uring approach:
  1. Fill many SQEs (e.g., slots 0–63) with packet send operations
  2. Submit the whole batch once — the kernel processes them with far fewer context switches and waits
- Result: greatly reduced syscall/latency overhead and much higher throughput for many small operations.

3. io_uring_prep_sendmsg()

What it does:
- io_uring_prep_sendmsg() fills an SQE with the parameters needed for a sendmsg()–style send operation.
- When used repeatedly it enables micro-batching: you prepare multiple sendmsg SQEs and then submit them together.

Batching terminology:
- Macro-batch: the overall task size you want to complete at once (example: scan 70 ports).
- Micro-batch: how many SQEs you prepare and submit in a single io_uring_submit() (example: 16 per submit using prep_sendmsg).

Example: scanning 70 ports with a micro-batch size of 16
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

Calculation:
- 70 ports ÷ 16 per micro-batch = 4.375 → round up to 5 submissions
- So scanning 70 ports with a micro-batch size of 16 requires 5 io_uring_submit() calls
- Each submit delivers up to 16 send operations to the kernel; the last submit contains the remainder

Practical notes and tuning:
- The micro-batch size (e.g., 16) is a tuning knob: larger micro-batches reduce syscall overhead but increase the number of in-flight operations and possibly latency for individual results.
- The macro-batch (e.g., 70 ports) sets the scope of the scan you want to attempt in one logical pass; you can break larger scans into multiple macro-batches if you need to limit memory or rate.
- Using io_uring effectively removes much of the per-operation overhead you’d have with traditional syscalls, making it especially useful for workloads that issue many small network operations (scanners, proxies, high-performance servers).

Included user info:
- This document was prepared for/by GitHub user: hardikghimire
- Date: 2025-12-30

If you'd like, I can:
- Convert this into a README-style Markdown file,
- Add code examples (C or Rust) showing how to call io_uring_get_sqe() and io_uring_prep_sendmsg(), or
- Suggest tuning parameters for different workloads.
