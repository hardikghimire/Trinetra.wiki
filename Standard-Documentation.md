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

    -> It is an empty form to fill the SQ ring buffer to send packet.
    -> Gets a submission queue entry (SQE) from the ring.
    -> Used extensively in packet sending and receiving functions.

    SQ Ring Buffer (Empty Forms Rack):
```
    ┌────────────┬────────────┬────────────┬────────────┐
    │ Form Slot 0│ Form Slot 1│ Form Slot 2│ Form Slot 3│
    │ [  EMPTY  ]│ [  EMPTY  ]│ [  EMPTY  ]│ [  EMPTY  ]│
    └────────────┴────────────┴────────────┴────────────┘
                ↑
                io_uring_get_sqe() gives you this pointer
                "Here, fill out Form Slot 1"

    SQ Ring Buffer (After filling):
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

    What does io_uring_get_sqe mean?
        -> It is an empty "form rack" containing slots to fill operations.
        -> The scanner can add many slots (e.g., 64) containing operations at once.

    Without io_uring (traditional / old way):
        1. "Kernel, send to port 80" → Wait → Done
        2. "Kernel, send to port 443" → Wait → Done
        3. "Kernel, send to port 22" → Wait → Done
        ... repeat for each packet ...

    With io_uring (batching / scanner way):
        1. Fill slots 0-63 with 64 packets (via repeated io_uring_get_sqe + prep)
        2. "Kernel, send ALL these 64 packets!" → ONE wait → ALL done!

3. io_uring_prep_sendmsg()

    -> Prepares an SQE for a sendmsg operation.
    -> It is micro-batching: how many packets to prepare and send per io_uring submit.

    Terminology
    - Macro-batch: the overall scan batch (example: scan 70/100 ports).
    - Micro-batch: number of packets prepared per io_uring submit (example: prep_sendmsg = 16).

    Example: PORT SCAN BATCH (MACRO) = 70 ports

```
    ┌────────────────────────────────────────────────────┐
    │           PORT SCAN BATCH (MACRO) = 70 ports       │
    ├────────────────────────────────────────────────────┤
    │    Contains MULTIPLE io_uring batches:             │
    │                                                    │
    │    IO_URING BATCH 1 (MICRO): 16 packets            │
    │    ┌─────────────────────────────────────────────┐ │
    │    │ prep_sendmsg() × 16 → submit()              │ │
    │    │ Send ports: 1-16                            │ │
    │    └─────────────────────────────────────────────┘ │
    │                                                    │
    │    IO_URING BATCH 2 (MICRO): 16 packets            │
    │    ┌─────────────────────────────────────────────┐ │
    │    │ prep_sendmsg() × 16 → submit()              │ │
    │    │ Send ports: 17-32                           │ │
    │    └─────────────────────────────────────────────┘ │
    │                                                    │
    │    IO_URING BATCH 3 (MICRO): 16 packets            │
    │    ┌─────────────────────────────────────────────┐ │
    │    │ prep_sendmsg() × 16 → submit()              │ │
    │    │ Send ports: 33-48                           │ │
    │    └─────────────────────────────────────────────┘ │
    │                                                    │
    │    IO_URING BATCH 4 (MICRO): 16 packets            │
    │    ┌─────────────────────────────────────────────┐ │
    │    │ prep_sendmsg() × 16 → submit()              │ │
    │    │ Send ports: 49-64                           │ │
    │    └─────────────────────────────────────────────┘ │
    │                                                    │
    │    IO_URING BATCH 5 (MICRO): 6 packets             │
    │    ┌─────────────────────────────────────────────┐ │
    │    │ prep_sendmsg() × 6 → submit()               │ │
    │    │ Send ports: 65-70 (last 6)                  │ │
    │    └─────────────────────────────────────────────┘ │
    └────────────────────────────────────────────────────┘
```
    Calculation:
        - 70 ports ÷ 16 per io_uring batch = 4.375 batches → round up = 5 io_uring_submit() calls
        - So: scanning 70 ports requires 5 io_uring submit operations
        - Each io_uring submit sends up to 16 packets (except the last batch)

    Notes:
        -> You can think of prep_sendmsg (micro-batch) as a nested batch inside a macro batch.
        -> The macro batch size (e.g., 70 ports) is a limiter for how many ports to scan at once.
        -> Adjust micro-batch size (prep_sendmsg count per submit) to tune throughput vs. latency.

