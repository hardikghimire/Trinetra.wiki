[Diagram Analogy of Scanner]


                        ┌──────────────────────────────────────────────────────┐
                        │                    SETUP PHASE                       │
                        │  io_uring_queue_init()  ← Create RINGS               │
                        │  1. SEND Ring: For OUTGOING packets                  │
                        │  2. RECEIVE Ring: For INCOMING packets               │
                        │  (Both rings work in PARALLEL)                       │
                        └─────────────────┬────────────────────────────────────┘
                                      │
                        ╔══════════════════════════════════════════════════════╗
                        ║  TWO PARALLEL FLOWS (Both Active Simultaneously)     ║
                        ╠══════════════════════════════════════════════════════╣
                        ║  ╭─────────────────╮       ╭─────────────────╮       ║
                        ║  │   SEND FLOW     │       │  RECEIVE FLOW   │       ║
                        ║  │  (OUTGOING)     │       │  (INCOMING)     │       ║
                        ║  ╞═════════════════╡       ╞═════════════════╡       ║
                        ║  │ 1. get_sqe()    │       │ 1. get_sqe()    │       ║
                        ║  │    ↓            │       │    ↓            │       ║
                        ║  │ 2. prep_sendmsg │       │ 2. prep_recvmsg │       ║
                        ║  │    or sendto()  │       │                 │       ║
                        ║  │    ↓            │       │    ↓            │       ║
                        ║  │ 3. sqe_set_data │       │ 3. sqe_set_data │       ║
                        ║  │    Attach packet│       │ Attach buffer   │       ║
                        ║  │    buffer       │       │ for replies     │       ║
                        ║  │    ↓            │       │    ↓            │       ║
                        ║  │ 4. submit()     │       │ 4. submit()     │       ║
                        ║  │ "Send packets!" │       │"Listen!"        │       ║
                        ║  ╰───────┬─────────╯       ╰────────┬────────╯       ║
                        ║          │                          │                ║
                        ║          └─────┬─────────────────┬──┘                ║
                        ╚════════════════│═════════════════│═══════════════════╝
                                         │                 │
                                         ▼                 ▼
                        ┌─────────────────────────────────────────────────────┐
                        │         KERNEL PROCESSES BOTH REQUESTS              │
                        │  • SEND: Transmits packets to network               │
                        │  • RECEIVE: Waits for incoming packets              │
                        │  → Stores results in COMPLETION QUEUE (CQ)          │
                        └─────────────────────────────────────────────────────┘
                                         │                 │
                        ┌────────────────▼─────────────────▼─────────────────┐
                        │         COMPLETION PROCESSING (for BOTH)           │
                        │  ╭───────────────────────────────────────────────╮ │
                        │  │ Check EITHER ring for completions:            │ │
                        │  │                                               │ │
                        │  │  OPTION A: POLLING (FASTER - Your choice)     │ │
                        │  │     io_uring_peek_cqe(&ring, &cqe)            │ │
                        │  │     "Check if work done"                      │ │
                        │  │                                               │ │
                        │  │  OPTION B: WAITING (EFFICIENT - Fallback)     │ │
                        │  │     io_uring_wait_cqe_timeout(&ring, &cqe,    │ │
                        │  │                         timeout)              │ │
                        │  │     "Sleep until work done or timeout"        │ │
                        │  ╰────────────────────────┬──────────────────────╯ │
                        │                           ↓                        │
                        │  ╭───────────────────────────────────────────────╮ │
                        │  │  For EACH completion found:                   │ │
                        │  │                                               │ │
                        │  │  1. io_uring_cqe_get_data(cqe)                │ │
                        │  │     → Get buffer/data you attached earlier    │ │
                        │  │                                               │ │
                        │  │  2. Process based on ring type:               │ │
                        │  │     • SEND completion: Packet sent status     │ │
                        │  │     • RECEIVE completion: Received packet     │ │
                        │  │                                               │ │
                        │  │  3. io_uring_cqe_seen(&ring, cqe)             │ │
                        │  │     → Mark completion as processed            │ │
                        │  │     → Free CQ slot for new completions        │ │
                        │  ╰───────────────────────────────────────────────╯ │
                        └────────────────────────────────────────────────────┘
                                         │                 │
                        ┌────────────────▼─────────────────▼─────────────────┐
                        │         CONTINUE or CLEANUP?                       │
                        │                                                    │
                        │  ┌────────────────┐    ┌───────────────────────┐   │
                        │  │ CONTINUE       │    │ CLEANUP (when done)   │   │
                        │  │ Scanning       │    │                       │   │
                        │  │ ↓              │    │ io_uring_queue_exit() │   │
                        │  │ Go back to     │    │ • Free ring memory    │   │
                        │  │ SEND/RECEIVE   │    │ • Close ring_fd       │   │
                        │  │ flows ↑        │    │ • Release resources   │   │
                        │  └────────────────┘    └───────────────────────┘   │
                        └────────────────────────────────────────────────────┘

---


## 1. What `io_uring_queue_init()` does

`io_uring_queue_init()` sets up two ring buffers in user-space memory that are shared with the kernel:

- SQ (Submission Queue): written by the user (requests / “to-do”).
- CQ (Completion Queue): written by the kernel (responses / “done”).

Before:
- Every I/O requires a slow system call to communicate with the kernel.

After `io_uring_queue_init()`:
- The user and kernel share memory pages for SQ and CQ.
- Most interactions become fast (no system call per I/O), implemented as ring-buffer reads/writes similar to a shared notebook.

ASCII diagram (conceptual):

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
