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
  ╔═══════════════╪════════════════════════════════════════╗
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

    Used to initialize io_uring ring buffers (SQ and CQ) for further execution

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

    
    two ring buffer use shared memory between user and kernel where both can access it in same time

        SQ Ring: │__0__│__1__│__2__│__3__│... (Your + kernel To-Do List)

        CQ Ring: │__0__│__1__│__2__│__3__│... (Kernel's Done List)

    Found in receive_response() and thread_worker() functions

        struct io_uring ring;
        size_t queue_depth;

        if (rcv_uring_depth > 0) {
            queue_depth = rcv_uring_depth;
        } else {
            queue_depth = std::min<size_t>(128, std::max<size_t>(32, ports.size() / 4));
        }

        if (io_uring_queue_init(queue_depth, &ring, 0) < 0) {
        }

        here if scanning 1000 port:
            ports.size() = 1000
            ports.size() / 4 = 250
            queue_depth = std::min(128, std::max(32, 250)) = 128
            -> creates ring buffers that can hold 128 requests at once
        
        here if scanning 50 ports:
            ports.size() = 50
            ports.size() / 4 = 12.5
            queue_depth = std::min(128, std::max(32, 12)) = 32
            -> creates ring buffer that can hold 32 requests
    
    Physical Memory Layout After init:

            Your Program's Virtual Memory:
            ┌─────────────────────────────────────────┐
            │ Your Code & Data                        │
            ├─────────────────────────────────────────┤
            │ SQ Ring Buffer (128 entries)            │ ← You write here
            │ Each entry: "Send packet to port X"     │
            ├─────────────────────────────────────────┤
            │ CQ Ring Buffer (128 entries)            │ ← Kernel writes here
            │ Each entry: "Port X: Got RST response"  │
            └─────────────────────────────────────────┘
                ↑
                │ Mapped to same physical memory!
                ↓
            Kernel's Memory:
            ┌─────────────────────────────────────────┐
            │ Kernel sees SAME SQ/CQ buffers!         │
            │ (But with kernel virtual addresses)     │
            └─────────────────────────────────────────┘

            ring.sq.head (user)
            ring.cq.tail (kernel)

            for (int i = 0; i < config.num_threads; ++i) {
                thread_worker(...) {
                    struct io_uring send_ring;
                    io_uring_queue_init(actual_send_depth, &send_ring, 0);
                    // This thread now has its own "fast lane"!
                }
            }
            why each thread need its own in case of multi threading ?
            Thread 1: Scanning IPs 192.168.1.1-50 → Has its own SQ/CQ
            Thread 2: Scanning IPs 192.168.1.51-100 → Has its own SQ/CQ
            Thread 3: Scanning IPs 192.168.1.101-150 → Has its own SQ/CQ

            No locking needed! Each thread operates independently!

