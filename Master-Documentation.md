[IO_URING Functions Used]


                    ┌─────────────────────────────────────────────────────────┐
                    │                    SETUP PHASE                          │
                    │  io_uring_queue_init()  ← Create RINGS                  │
                    │  1. SEND Ring: For OUTGOING packets                     │
                    │  2. RECEIVE Ring: For INCOMING packets                  │
                    │  (Both rings work in PARALLEL)                          │
                    └─────────────────┬───────────────────────────────────────┘
                                      │
                        ╔═════════════╪════════════════════════════════════════╗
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
                        ║          │                           │               ║
                        ║          └─────┬─────────────────┬───┘               ║
                        ╚════════════════│═════════════════│═══════════════════╝
                                         │                 │
                                         ▼                 ▼
                        ┌─────────────────────────────────────────────────────┐
                        │         KERNEL PROCESSES BOTH REQUESTS             │
                        │  • SEND: Transmits packets to network              │
                        │  • RECEIVE: Waits for incoming packets             │
                        │  → Stores results in COMPLETION QUEUE (CQ)         │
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

[Initialization & Cleanup]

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

2. io_uring_get_sqe()

    -> It is an empty form to fill the SQ ring buffer to send packet.
    -> Gets a submission queue entry (SQE) from the ring.
    -> Used extensively in packet sending and receiving functions.

            SQ Ring Buffer (Empty Forms Rack):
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
                    scaner filled this!                  scanner filled this!

            
            What actually io_uring_get_sqe mean ?
                -> It is a empty form rack contain slots to fill operations like this.
                -> Scanner add 64 slots contain those operation at once.

            
            Without io_uring (old way):
                1. "Kernel, send to port 80" → Wait → Done
                2. "Kernel, send to port 443" → Wait → Done
                3. "Kernel, send to port 22" → Wait → Done
                ...64 times...

                With io_uring (scanner way):
                1. Fill slots 0-63 with 64 packets
                2. "Kernel, send ALL these 64 packets!" → ONE wait → ALL done!

        
3. io_uring_prep_sendmsg()

    -> Prepares an SQE for sendmsg operation.
    -> It is micro batching that at once how many packet to prepare and send.
    
        Macro batching: 70/100
        Mirco batching: prep_sendmsg = 16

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

            Scanning 70 ports at once at batch
                70 ports ÷ 16 per io_uring batch = 4.375 batches = 5 io_uring_submit() calls total
                So: 70 ports needs 5 io_uring operations
                Each io_uring operation sends up to 16 packets

            [NOTE]:

                -> We can say prep_sendmsg (micro batch) as nested batch
                -> We can say (70 port scan batch - {micro batch}) as limiter how much to ports scan at once.



4. io_uring_prep_sendto()

    -> Prepares an SQE for sendto operation
    -> Simple sending operation
    -> Used in send_arp_request() for ARP packet sending
    -> sendto(socket, buffer, size, flags, destination, dest_len)
           ↓         ↓       ↓        ↓            ↓
        Raw     ARP    None   Broadcast  MAC
        Socket  Packet        MAC        address
                                 (FF:FF:FF:FF:FF:FF)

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

            constexpr size_t BATCH_SIZE = 64; -> ARP batch size
            64 ARP requests:
                64 × io_uring_prep_sendto() (memory writes, ~10 cycles each)
                + 1 × io_uring_submit() syscall (~1000 cycles)
                Total: ~640 + 1000 = 1,640 cycles (39x faster!)

        Why arp used prep_sendto():

            -> Arp packets are simple.
            -> Always sent to broadcast mac.
            -> Fixed structure (Ethernet+ARP headers).
            -> sendto() API matches ARP requirements perfectly.
            -> Combinsed with io_uring batching.


5. io_uring_prep_recvmsg()

    -> Prepares an SQE for recvmsg operation
    -> Used in receive_arp_reply() and receive_response() for receiving packets

            sqe = {
                opcode: IORING_OP_RECVMSG,  // Operation: RECEIVE!
                fd: recv_sock,              // Socket to listen on
                addr: buffer_addr,          // Where to put received data
                len: buffer_size,           // Max bytes to receive
                msg_flags: 0,               // Receive flags
                // Tells kernel: "Listen on this socket, store data here"
            };

            For TCP response:
                sqe = io_uring_get_sqe(&ring);
                io_uring_prep_recvmsg(sqe, recv_sock, &msg, 0);
            
            For ARP response:
                sqe = io_uring_get_sqe(ring);
                io_uring_prep_recvmsg(sqe, sock, &msg, 0);

            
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


            Without io_uring_submit():
                200 packets × [select() + recv()] = 200 × 2 syscalls = 400 syscalls! 💥

            With io_uring_submit():
                200 packets × io_uring_submit() = 200 syscalls (receiving) + 0 checking syscalls (peek_cqe) ✅
                Total: 200 syscalls total

6. io_uring_sqe_set_data()

    -> It attach the return address to know which request belongs to which address.
    -> Sets user data pointer in SQE.
    -> Used to associate buffers with completion events.

        sqe = { opcode: SENDMSG, fd: sock, addr: buffer, ... }
            -> Here impossible to recognize which request used which buffer.

        sqe = { opcode: SENDMSG, fd: sock, addr: buffer, ... }
        sqe.user_data = (uint64_t)buffer;
            -> Here it get recognize this request used this buffer.


        For sending packet:
            io_uring_prep_sendmsg(sqe, sock, &msgs[i], 0); -> send packet
            io_uring_sqe_set_data(sqe, packets[i]);        -> packet buffer
            When send completes, you will get packets[i] back

        For receiving packet:
            io_uring_prep_recvmsg(sqe, recv_sock, &msg, 0);  -> "Listen"
            io_uring_sqe_set_data(sqe, buffer);              -> "Put data HERE"
            When packet arrives, you will know WHICH buffer has the data!

        Why we need sqe_set_data() ?
            -> Buffer management: know which buffer to free/use.
            -> Result correlation: match replies to sent requests.
            -> Memory safety: prevent leaks, enable cleanup.
            -> Performance: enable zero-copy buffer recycling.

        What user_data can be ?
            -> io_uring_sqe_set_data(sqe, (void*)buffer_ptr);    -> Pointer
            -> io_uring_sqe_set_data(sqe, (void*)port_number);   -> Integer
            -> io_uring_sqe_set_data(sqe, (void*)0xDEADBEEF);    -> Magic number
            -> io_uring_sqe_set_data(sqe, (void*)&some_struct);  -> Struct pointer

        How kernel handle it?
            Kernel just COPIES the 64-bit value but does not interpret it, instead passes it back unchanged in completion
            Scanner private "cookie" for tracking

        Why zero-copy buffer management ?

            when packet send from buffer:
                io_uring_sqe_set_data(sqe, buffer);

            when packet send complete:
                buffer = io_uring_cqe_get_data(cqe);  -> Get buffer back
                reuse_buffer(buffer);  -> Reuse for next packet!
                No allocation/deallocation per packet!

        Resource cleanup in emergency:

            char* pending_buffer = io_uring_cqe_get_data(cqe);
            delete[] pending_buffer;  -> Clean up even on crash!

        Memory leak:

            Send 1000 packets
            for (int i = 0; i < 1000; i++) {
                buffer = allocate_packet();
                io_uring_prep_sendmsg(sqe, sock, ...);
                // NO set_data! 
                io_uring_submit(ring);
            }
            -> Completions arrive...
            -> Which buffer to free? NO IDEA! 
            -> 1000 buffers LEAKED! 


7. io_uring_submit()

    -> Submits SQEs to the kernel for processing
    -> Called after preparing one or more SQEs

    Before submit:
        -> SQ Ring: [Form1][Form2][Form3]...[Form16]  (Just in memory)
        -> Kernel does not know about them!

    After submit:
        -> SQ Ring: [ ][ ][ ][ ]...[ ]  (Emptied!)
        -> Kernel now processes ALL 16 requests!

    For TCP scanning:
        Fill 16 send forms
        for (int i = 0; i < 16; i++) {
            io_uring_prep_sendmsg(...);  -> Fill form (memory write)
        }
        io_uring_submit(ring);  -> ONE syscall for 16 packets

    For ARP scanning:

        Fill 64 ARP send forms  
        for (int i = 0; i < 64; i++) {
            io_uring_prep_sendto(...);  -> Fill form (memory write)
        }
        io_uring_submit(ring);  -> ONE syscall for 64 ARP requests

    Inside submit():

        1. Scanner: Ring the doorbell! (syscall)
                       ↓
        2. Kernel: "Ah! User rang the bell, let me check SQ..."
                       ↓
        3. Kernel: Reads ALL filled forms from SQ (batch!)
                       ↓
        4. Kernel: Starts processing ALL requests
                       ↓
        5. Scanner: Returns immediately (async!)
                       ↓
        6. Kernel: Processes in background...
                       ↓
        7. Kernel: Writes results to CQ when done

    Performance:

        1. Traditional method:
            1000 * sendto() = 1000 system calls.
            1000 context switches.

        2. Scanner submit() method:
            1000 packets / 16 batch = 63 submits = 63 system calls and context switches.

        
        Scanning 1000 ports:
        for (int batch = 0; batch < 1000; batch += 70) {
            Within each 70-port batch:
            for (int micro_batch = 0; micro_batch < 70; micro_batch += 16) {
                Fill 16 send forms
                for (int i = 0; i < 16; i++) {
                    io_uring_prep_sendmsg(...);  ->  Memory write
                }
                io_uring_submit(send_ring);  ->  SYSYCALL
                
                Also submit receive
                io_uring_prep_recvmsg(...);  -> Memory write
                io_uring_submit(recv_ring);  -> ANOTHER SYSYCALL
            }
        }

    Before submit() (all in userspace):

        RAM:
        ┌─────────────────────────────────────┐
        │ SQ Slot 0: "Send to port 80"        │ ← scanner filled
        │ SQ Slot 1: "Send to port 443"       │ ← scanner filled
        │ ...                                 │
        │ SQ Slot 15: "Send to port 22"       │ ← scanner filled
        └─────────────────────────────────────┘
        Kernel: Does not see anything yet!

    
    After submit() (crosses to kernel):

        RAM:
        ┌─────────────────────────────────────┐
        │ SQ Slot 0: [EMPTY]                  │ ← Kernel read it!
        │ SQ Slot 1: [EMPTY]                  │ ← Kernel read it!
        │ ...                                 │
        │ SQ Slot 15: [EMPTY]                 │ ← Kernel read it!
        └─────────────────────────────────────┘
        Kernel: Now processing 16 packets!

    Pattern: Fill -> Submit -> Fill -> Submit -> check ....


    Scanner submit() error handling:

        1. Check submit return value immediately:

            int submitted = io_uring_submit(ring);
            if (submitted < 0) {  -> CHECK HERE
                std::cerr << "io_uring_submit failed: " << strerror(errno) << "\n";
                break;  -> Stop batch processing!
            }

            int submitted = io_uring_submit(send_ring);
            if (submitted < 0) {
                std::cerr << "io_uring_submit failed for send batch: " 
                        << strerror(errno) << "\n";
                Clean up and break!
            }

        2. Handle "SQ FULL" by submiting first:

            -> calculate batch sizes to NEVER overflow SQ!
            const size_t IO_URING_BATCH = 16;  ->  For SQ
            constexpr size_t BATCH_SIZE = 64;  ->  For ARP

            -> SQ depth is initialized based on needs:
            queue_depth = std::min<size_t>(128, std::max<size_t>(32, ports.size() / 4));
            -> Ensures SQ is big enough!

            Case if SQ somehow gets full:

                int batch_completed = 0;
                while (batch_completed < submitted && !terminate_flag) {
                    -> "Process completions to free SQ space"
                    if (io_uring_peek_cqe(send_ring, &cqe) == 0) {
                        io_uring_cqe_seen(send_ring, cqe); -> Free CQ slot
                        batch_completed++;
                        -> "This indirectly frees SQ space for next submits"
                    }
                }

        3. Timeout handling for stuck submits:

            (ARP Timeout)
            auto start = std::chrono::steady_clock::now();
            int processed = 0;
            int sleep_us = 100;
            const int MAX_WAIT_MS = 2000;  -> 2 SECOND TIMEOUT!

            while (processed < submitted && !terminate_flag) {
                auto now = std::chrono::steady_clock::now();
                auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(now - start);
                
                if (elapsed.count() > MAX_WAIT_MS) {  // ⭐⭐⭐ TIMEOUT! ⭐⭐⭐
                    std::cerr << "send_arp_request: Timeout waiting for send completions\n";
                    break;
                }
                
                -> Check for completions...
            }

            (TCP Timeout):
            auto batch_start_time = std::chrono::steady_clock::now();
            while (batch_completed < submitted && !terminate_flag) {
                auto current_time = std::chrono::steady_clock::now();
                auto elapsed_ms = std::chrono::duration_cast<std::chrono::milliseconds>(
                    current_time - batch_start_time).count();
                
                if (elapsed_ms > 5000) {  -> 5 SECOND TIMEOUT!
                    std::cerr << "Timeout waiting for send completions\n";
                    -> Clean up unfinished packets
                    for (int i = batch_completed; i < submitted; ++i) {
                        pool.release(packets[...]);  -> PREVENT MEMORY LEAK!
                    }
                    break;
                }
            }

        4. Resource cleanup on submit failure:

            (TCP send failure)
                    if (!build_success) {
                    pool.release(packet);  -> RELEASE BUFFER!
                    packets[i] = nullptr;
                    for (size_t j = 0; j < i; ++j) {  -> CLEAN PREVIOUS!
                        if (packets[j]) {
                            pool.release(packets[j]);
                            packets[j] = nullptr;
                        }
                    }
                    return -1;  -> Fail early
                }

            (Submit failure cleanup)
                    if (submitted < 0) {
                    std::cerr << "io_uring_submit failed...\n";
                    for (size_t j = start; j < end; ++j) {
                        if (packets[j]) {
                            pool.release(packets[j]);  -> CLEAN ALL BUFFERS!
                            packets[j] = nullptr;
                        }
                    }
                    break;
                }

        5. Gracefull termination handling:

                for (size_t start = 0; start < num_packets; start += IO_URING_BATCH) {
                if (terminate_flag) break;  -> CHECK TERMINATION!
                // ... submit logic
            }

            while (batch_completed < submitted && !terminate_flag) {
                if (terminate_flag) break;  -> CHECK TERMINATION!
                // ... wait logic
            }

        6. Partial submit handling:

                int submitted = io_uring_submit(ring);
                int batch_completed = 0;

                while (batch_completed < submitted) {
                    -> Process what DID complete
                    if (io_uring_peek_cqe(ring, &cqe) == 0) {
                        -> Process this completion
                        batch_completed++;
                    }
                }

                if (batch_completed < submitted) {
                    std::cerr << "Only processed " << batch_completed 
                            << " of " << submitted << " completions\n";
                    -> But buffers already cleaned in timeout handler!
                }

        7. Emergency cleanup:

                void emergency_cleanup() {
                -> Clean up ANY pending io_uring operations
                for (io_uring* ring : rings_to_exit) {
                    if (ring) {
                        try {
                            -> Clean pending completions
                            struct io_uring_cqe *cqe;
                            while (io_uring_peek_cqe(ring, &cqe) == 0) {
                                io_uring_cqe_seen(ring, cqe);
                            }
                            -> THEN exit
                            io_uring_queue_exit(ring);
                        } catch (...) {
                            -> Try our best even in crash!
                        }
                    }
                }
            }


    Scanner submit() strategy:

        1. Prevent issues (proactive):
            -> Right batch sizes (16 TCP, 64 ARP)
            -> Enough queue depth (32-128 based on ports)
            -> Check termination flag before submit

        2. Detect Issues (reactive):
            -> Check submit() return value immediately
            -> Timeout monitoring (2-5 seconds)
            -> Track submitted vs completed

        3. Recover from issues (robust):
            -> Release buffers on failure (no leaks!)
            -> Clean up partial operations
            -> Emergency cleanup on crash
            -> Continue scanning if possible

        4. Report Issues (informative):
            -> Clear error messages with strerror(errno)
            -> Log timeout warnings


8. io_uring_peek_cqe()

    -> Checks for completion queue entries (CQE) without waiting
    -> Used in polling loops to check for completions

        Main receiving loop:

                if (io_uring_peek_cqe(&ring, &cqe) == 0) {  -> PEEK
                -> Packet received! Process it
                int bytes = cqe->res;
                -> process packet
                io_uring_cqe_seen(&ring, cqe);
                }
                -> If peek returns != 0: No packet yet, continue loop

        ARP sending completion:
                while (processed < submitted && !terminate_flag) {
                if (io_uring_peek_cqe(ring, &cqe) == 0) {  -> PEEK
                    -> Send completed!
                    if (cqe->res < 0) {
                        std::cerr << "ARP send failed: " << strerror(-cqe->res) << "\n";
                    }
                    io_uring_cqe_seen(ring, cqe);
                    processed++;
                } else {
                    -> No completion yet, sleep a bit
                    std::this_thread::sleep_for(std::chrono::microseconds(sleep_us));
                }
            }

        What actually peek_cqe() does:
                RAM:
                ┌─────────────────────────────────────┐
                │ CQ Ring: [Result1][Result2][Empty]  │
                │         ↑                           │
                │         Check this memory address   │
                └─────────────────────────────────────┘

                peek_cqe() = "Read memory at CQ tail pointer"
                → If non-zero: Completion exists!
                → If zero: No completion yet

        Prevent syscall:
                -> peek_cqe() implementation pseudo-code:
                int io_uring_peek_cqe(struct io_uring *ring, struct io_uring_cqe **cqe_ptr) {
                    -> Just check local memory!
                    if (ring->cq.khead != ring->cq.ktail) {
                        *cqe_ptr = &ring->cq.cqes[ring->cq.khead & ring->cq.kring_mask];
                        return 0;  -> Success - found completion
                    }
                    return -EAGAIN;  -> No completion yet
                }
                -> NO "syscall" instruction! Just memory reads!


        [NOTE]:

            wait mode: sleep utill packet arrive -> 10ms latency
            peek mode: check every 1ms -> 1ms latency (here scanner use 1ms we can change for more)

        Multiple rings to monitor:

            send ring (completions: packets sent)
            received ring(completions: packets received)
            need to check both without blocking on either (here peek_cqe comes in, instea wait busy in other)

        Pooling loop pattern:

                    while (!port_states.empty() && !terminate_flag) {
                    -> 1. PEEK for packets (NO BLOCK!)
                    struct io_uring_cqe *cqe;
                    if (io_uring_peek_cqe(&ring, &cqe) == 0) {
                        -> Got packet! Process
                        process_packet(cqe);
                        io_uring_cqe_seen(&ring, cqe);
                        
                        -> Immediately resubmit receive
                        io_uring_prep_recvmsg(...);
                        io_uring_submit(&ring);
                    }
                    
                    -> 2. Check timeouts (other work)
                    check_port_timeouts();
                    
                    -> 3. Tiny sleep to prevent CPU burning
                    std::this_thread::sleep_for(std::chrono::microseconds(1000));
                }

        The peek_cqe() return code:
            
            1. return 0 = sucess (completion found):

                    if (io_uring_peek_cqe(&ring, &cqe) == 0) {
                    -> cqe now points to completion data
                       int bytes_sent_or_received = cqe->res;
                       void* user_data = io_uring_cqe_get_data(cqe);
                    }
            
            2. returns -EAGAIN = (no completion yet):

                        if (io_uring_peek_cqe(&ring, &cqe) == -EAGAIN) {
                        -> Normal - just no work completed yet
                        -> Scanner sleeps a bit and checks again
                        }

            3. returns other negative = (error):

                    int ret = io_uring_peek_cqe(&ring, &cqe);
                    if (ret < 0 && ret != -EAGAIN) {
                        -> Real error! Ring corrupted?
                        std::cerr << "peek_cqe error: " << strerror(-ret) << "\n";
                    }

        Performance impact of peeking:

                1. Traditional approach (select/poll):

                        -> Each check = SYSTEM CALL!
                        select(&readfds, ...);  -> Syscall
                        -> Even if NO data ready!

                2. Scanner approach(peek_cqe):
                        -> Each check = MEMORY READ!
                        io_uring_peek_cqe(&ring, &cqe); -> Memory read! ✅
                        -> If no data: just read 0, no syscall!

        Some Advantages of io_uring_peek_cqe():
                
                1. Zero syscall for checking(just mmeory reads).
                2. Non-blocking(can send while receiving).
                3. Low latency(check every ms, not wait seconds).
                4. CPU effecient(sleep between peeks when idle).
                5. Scalable(can monitor multiple rings).


9. io_uring_wait_cqe_timeout()

    -> Waits for a CQE with a timeout
    -> Used in receive_arp_reply() and receive_response() with timeout


    1. ARP response reception:

                -> Wait for ARP replies with timeout
                    int ret = io_uring_wait_cqe_timeout(ring, &cqe, &timeout_ts);

                    if (ret == 0) {
                        -> Got an ARP reply! Process it...
                        if (bytes_received > 0) {
                            -> Extract MAC address from ARP packet
                        }
                    } else if (ret == -ETIME) {
                        -> No ARP reply within timeout - host might be down
                        -> Mark as "no response" and move on
                    }

    2. TCP response reception:
                -> Wait for TCP packets (SYN-ACK, RST, etc.)
                    while (!port_states.empty() && !terminate_flag) {
                        struct __kernel_timespec timeout_ts = {
                            .tv_sec = 0,
                            .tv_nsec = 10 * 1000 * 1000  -> 10ms timeout
                        };
                        
                        int ret = io_uring_wait_cqe_timeout(&ring, &cqe, &timeout_ts);
                        
                        if (ret == 0) {
                            -> TCP packet received! Process flags, ports, etc.
                            process_response(state, dest_port, tcph, ...);
                        } else if (ret == -ETIME) {
                            -> No packet in 10ms, check timeouts for other ports
                            check_port_timeouts();
                        }
                    }

            Pipeline:

                Send Packets → Wait for Replies → Process Results → Repeat
                        ↑              ↑
                        |              |
                    (io_uring_send) (io_uring_wait_cqe_timeout)

    Difference between:

        peek_cqe() (busy executive):

                -> "Any work done? *glance* No? I'll check email then..."
                    if (io_uring_peek_cqe(&ring, &cqe) == 0) {
                        -> Got it!
                    } else {
                        -> Do OTHER work
                    }

        wait_cqe_timeout() (focused worker):
                
                    -> "I'll wait here for 2 seconds MAX for this work..."
                    io_uring_wait_cqe_timeout(&ring, &cqe, &timeout);
                    -> Either: Got it within timeout
                    -> Or: Timed out, nothing received

        Scanner use rtt and dynamic timeout for port scan than how this 10ms timeout actually mean?

            -> The time 10ms used by wait_cqe_timeout() is loop tick timeout not port scan timeout.

            To understand see this scenario:

                        Time    What Happens
                        ----    ------------
                        0ms     ┌───────────────────────────────────────┐
                                │ Send SYN to Port 80                   │
                                │ Start 10ms wait timer                 │
                                │ Port 80 personal timeout = 50ms       │
                        5ms     │ (sleeping...)                         │
                        10ms    ├───────────────────────────────────────┤
                                │  TIMER GOES OFF!                      │
                                │ Check: Port 80 waited 10ms (10 < 50)  │
                                │ "Still OK, keep waiting"              │
                                │ Start NEW 10ms timer (10ms to 20ms)   │
                        12ms    │ (sleeping...)                         │
                        15ms    ├───────────────────────────────────────┤
                                │ PACKET ARRIVES! (SYN-ACK)             │
                                │ KERNEL WAKES PROGRAM IMMEDIATELY!     │
                                │ Process Port 80 NOW!                  │
                                │ Mark OPEN, remove from waiting list   │
                                │ Scan continues...                     │
                                └───────────────────────────────────────┘

            About slow ports:

                    Time 0:   Send SYN to Port 443 (personal timeout = 200ms)
                              Start 10ms timer

                    Time 10:   Tick 1 - Check: 10ms < 500ms ✓ Keep waiting
                    Time 20:   Tick 2 - Check: 20ms < 500ms ✓ Keep waiting  
                    Time 30:   Tick 3 - Check: 30ms < 500ms ✓ Keep waiting
                    ...
                    Time 200: PACKET ARRIVES! (SYN-ACK)
                              Process immediately!
                              Do not wait for next tick at 210ms!

            About filtered port:

                    Time 0:   Send SYN to Port 9999 (personal timeout = 100ms)
                              Start 10ms timer

                    Time 10:   Tick 1 - Check: 10ms < 100ms ✓ Keep waiting
                    Time 20:   Tick 2 - Check: 20ms < 100ms ✓ Keep waiting
                    ...
                    Time 100:  Tick 10 - Check: 100ms >= 100ms  TIMEOUT!
                            Mark port as FILTERED
                            Remove from waiting list


        Benefits of using cqe_timeout():

            -> No ineffecient delay (prevent full time wait).
            -> Smart procesing (process as soon as arrive).
            -> Compatible to work with RTT.
            -> Handle mix environments and timeout.
            -> Resource effeciency (only track active ports, free RAM immediately).
            -> User experience (result are shown immediately).
        

10. io_uring_cqe_get_data()

   -> Retrieves user data pointer from CQE
   -> Used to get the buffer associated with a completion

   As scanner context:

        Without cqe_get_data():
            -> Send 1000 packets
                for (int i = 0; i < 1000; i++) {
                    char* buffer = pool.acquire();
                    send_packet(buffer);
                    -> OOPS! Which buffer was this? How to track?
                }

                -> Later, when sends complete:
                -> Which buffer to release? Memory leak!

        With cqe_get_data():
            ->  Send 1000 packets
                std::vector<char*> buffers(1000);
                for (int i = 0; i < 1000; i++) {
                    buffers[i] = pool.acquire();
                    build_packet(..., buffers[i]);
                    
                    -> Attach buffer as "user data"
                    io_uring_sqe_set_data(sqe, buffers[i]);
                    ->  "This send operation owns buffer[i]"
                }

                -> When sends complete:
                struct io_uring_cqe *cqe;
                io_uring_wait_cqe(ring, &cqe);

                -> Get back EXACT buffer that was sent!
                char* completed_buffer = io_uring_cqe_get_data(cqe);
                -> "Ah, this send used buffer 573!"
                pool.release(completed_buffer);  -> Reuse it!

            
    Simple analogy:

        -> Simplified kernel view:
            struct io_uring_sqe {
                void* user_data;  -> ← scanner set this!
                -> ... other fields
            };

            struct io_uring_cqe {
                void* user_data;  -> Kernel copies it back!
                int res;         -> Result (bytes sent, error code)
                -> ... other fields
            };

    The complete flow:

             // STEP 1: You prepare send
                char* my_buffer = get_buffer();
                io_uring_sqe_set_data(sqe, my_buffer);  // "Tag this send with my_buffer"

                // STEP 2: Kernel sends packet
                // (kernel does: cqe.user_data = sqe.user_data)

                // STEP 3: Completion arrives
                char* returned_buffer = io_uring_cqe_get_data(cqe);
                // returned_buffer == my_buffer! (same pointer!)

                // STEP 4: Clean up
                release_buffer(returned_buffer);  // Reuse memory


    What scanner give:

        char* my_buffer = pool.acquire();  // Get buffer #42
        io_uring_sqe_set_data(sqe, my_buffer);  // "Here's pointer 0x7ffc1234"
        // sqe.user_data = 0x7ffc1234 (the actual memory address)

    What it get back:

        char* returned_pointer = io_uring_cqe_get_data(cqe);
        // returned_pointer == 0x7ffc1234 (SAME pointer!)
        // NOW you can reuse it:
        pool.release(returned_pointer);  // "Buffer #42 is free again!"

    Visual representation:

          [BUFFER POOL]
          ┌─────────────┐
          │ Buffer A    │ ← io_uring_sqe_set_data(sqe1, Buffer A)
          │ Buffer B    │ ← io_uring_sqe_set_data(sqe2, Buffer B)  
          │ Buffer C    │ ← io_uring_sqe_set_data(sqe3, Buffer C)
          └─────────────┘

          [KERNEL SENDS]
          ┌──────────────┐
          │ Send Port 80 │ (using Buffer A)
          │ Send Port 22 │ (using Buffer B)
          │ Send Port 443│ (using Buffer C)
          └──────────────┘

          [COMPLETIONS]
          ┌──────────────┐
          │ Port 80 done │ → io_uring_cqe_get_data() = Buffer A
          │ Port 22 done │ → io_uring_cqe_get_data() = Buffer B
          │ Port 443 done│ → io_uring_cqe_get_data() = Buffer C
          └──────────────┘

          [RETURN TO POOL]
          pool.release(Buffer A)
          pool.release(Buffer B)  
          pool.release(Buffer C)


    Performance:

        1. Memory Effeciency:

            without: 100,000 packets = 100,000 buffers (150MB)
            with: 100,000 packets = 1000 buffers reused (1.5MB)

        2. CPU Effeciency:

            without: malloc/free for every packet (slow)
            with: pool acquire/release (fast)

    [NOTE]:
        -> It is an utility tha return memory address after task complete for reuse which increase effeciency


11. io_uring_cqe_seen()

    -> Marks a CQE as seen/consumed
    -> Called after processing a completion

    [NOTE]:
        -> io_uring_cqe_seen(): i have seen it , move to next.

    IO_URING two queues:

        1. SQ (submit queue) -> to do list.
        2. CQ (completion queue) -> done list.

            //  Kernel adds to CQ when task completes
                [Kernel] → CQ: "Here's a completion!"

                // You read from CQ
                io_uring_wait_cqe(ring, &cqe);  // Get next completion

                // You MUST mark it as seen!
                io_uring_cqe_seen(ring, cqe);  // "I've processed this!"

                // Otherwise: Next time you check, SAME completion!

            [NOTE]:
                -> io_uring_cqe_seen() is critical to prevent infinite processing same completion again.

            Without cqe_seen():

                    while (true) {
                        io_uring_wait_cqe(ring, &cqe);  // Get completion
                        process(cqe);                    // Process it
                        
                        // FORGOT: io_uring_cqe_seen(ring, cqe);
                        
                        // Next loop: Gets SAME completion!
                        // Processes SAME thing again!
                        // Infinite loop
                    }

            With cqe_seen():

                    while (!done) {
                        io_uring_wait_cqe(ring, &cqe);  // Get completion
                        process(cqe);                    // Process it
                        io_uring_cqe_seen(ring, cqe);   // "I'm done with this!"
                        
                        // Next loop: Gets NEXT completion! 
                    }

    Visual Representation:

                BEFORE PROCESSING:
                Completion Queue: [CQE1][CQE2][CQE3][  ][  ][  ]
                                    ↑
                                Next to read

                AFTER io_uring_wait_cqe():
                You get: CQE1
                Queue still: [CQE1][CQE2][CQE3][  ][  ][  ]
                                    ↑
                                Still points to CQE1!

                AFTER io_uring_cqe_seen():
                Queue now: [  ][CQE2][CQE3][  ][  ][  ]
                                  ↑
                                Now points to CQE2!
                        
                Without cqe_seen(): pointer stays at CQE1 forever.
                with cqe_seen(): pointer moves to CQE2


12. io_uring_queue_exit()

    -> Used to clean up and exit io_uring rings
    -> Called in multiple locations for cleanup
      
                    Before exit:                  After exit:
                    ┌─────────────────┐            ┌─────────────────┐
                    │  Your Program   │            │  Your Program   │
                    │                 │            │                 │
                    │  [SQ] ← Shared  │            │  Normal Memory  │
                    │  [CQ] → Memory  │            │  (No more SQ/CQ)│
                    │                 │            │                 │
                    │  ring_fd: 42    │───exit()─▶│   ring_fd: -1    │
                    │                 │            │                 │
                    └─────────────────┘            └─────────────────┘
                            │                           │
                            Shared with Kernel          No longer shared


                            what is ring_fd (ring File Discriptor) ?
                                -> it is an notificaion path between user program and kernel

                                    1. YOU: "Hey Kernel, do these 100 packets" → Submit to SQ
                                    2. YOU: "Now I'll sleep until you're done" → sleep() or poll(ring_fd)
                                    3. KERNEL: [Processes 100 packets...] → Finished!
                                    4. KERNEL: Rings the ring_fd BELL! 🔔 (Sends notification)
                                    5. YOU: [Wakes up!] "Ah! ring_fd rang! Let me check results in CQ"

                            
                            what  is pooling ?
                                -> it is task frequent checker used by user program side.

                                    1. YOU: "Hey Kernel, do these 100 packets" → Submit to SQ
                                    2. YOU: [Check CQ] "Done? No..." 
                                    3. YOU: [Check CQ in 1ms] "Done? No..."
                                    4. YOU: [Check CQ in 1ms] "Done? YES!"
                                    5. YOU: Process results
                                    → YOU never sleep! YOU constantly check!

                                -> due to checking frequently it is faster than (ring_fd) but waste cpu.

                            
                            [NOTE]
                                -> scanner use pooling
                        
    -> step 1 (clean up process)
        -> kernel marks ring as closed.
        -> no new operations accepted.
        -> completes pending operations.
    
    -> step 2 (free shared memory)
        -> unmaps the SQ/CQ ring buffers.
        -> return memory to system.

    -> step 3 (close special file)
        -> closes the ring_fd file descriptor.

    Without cleanup (memory leak)
        Thread 1: Creates ring (10MB) → Exits (10MB leaked!)
        Thread 2: Creates ring (10MB) → Exits (10MB leaked!)
        Thread 3: Creates ring (10MB) → Exits (10MB leaked!)
        Scan 100 times → 1000MB LEAKED! 💥

    With cleanup (no memory leak)
        Thread 1: Creates ring (10MB) → Exits → Frees (0MB)
        Thread 2: Creates ring (10MB) → Exits → Frees (0MB)
        Thread 3: Creates ring (10MB) → Exits → Frees (0MB)
        Scan 100 times → Clean every time! ✅

    Memory areas freed

            ┌─────────────────────────────────────┐
            │ Before io_uring_queue_exit():       │
            │                                     │
            │ Your Virtual Memory Space:          │
            │ ┌─────────────────────────────────┐ │
            │ │ Your Code & Data                │ │
            │ ├─────────────────────────────────┤ │
            │ │ SQ Ring Buffer                  │ │ ← 64KB-4MB
            │ │ (Submission Queue)              │ │
            │ ├─────────────────────────────────┤ │
            │ │ CQ Ring Buffer                  │ │ ← 64KB-4MB  
            │ │ (Completion Queue)              │ │
            │ └─────────────────────────────────┘ │
            │                                     │
            │ Kernel Resources:                   │
            │ • ring_fd file descriptor           │
            │ • Internal kernel structures        │
            │ • Polling thread (if SQPOLL used)   │
            │                                     │
            │ After io_uring_queue_exit():        │
            │ ┌─────────────────────────────────┐ │
            │ │ Your Code & Data                │ │
            │ │ (SQ/CQ GONE!)                   │ │
            │ └─────────────────────────────────┘ │
            └─────────────────────────────────────┘