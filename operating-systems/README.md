# CGS 3763 – Operating System Concepts
**University of Central Florida | Summer 2024 | 3 Credits**

> Theoretical and practical study of operating system design: process scheduling, memory management, concurrency, synchronization, file systems, and I/O. Programming assignments using the JBACI concurrency simulator.

---

## 📋 Course Overview

CGS 3763 covers the core concepts underlying all modern operating systems. The course takes both a theoretical approach (algorithms, formal models) and a practical approach (programming assignments using C and the JBACI concurrent programming simulator).

---

## 🗂 Topics Covered

### Process Management
- Process states (new → ready → running → waiting → terminated)
- Process Control Block (PCB) — PID, program counter, registers, memory maps
- Context switching — overhead and mechanics
- Process creation: `fork()` / `exec()` in Unix
- Inter-Process Communication (IPC): pipes, shared memory, message queues, signals

### CPU Scheduling
- Scheduling criteria: CPU utilization, throughput, turnaround time, waiting time, response time
- **FCFS (First Come First Served):** Simple but convoy effect
- **SJF (Shortest Job First):** Optimal average waiting time, requires prediction
- **Round Robin:** Fair time-sharing, quantum selection tradeoffs
- **Priority Scheduling:** Starvation problem → aging solution
- **Multilevel Queue / Feedback Queue:** Real-world OS schedulers

### Concurrency & Synchronization
- Critical section problem — mutual exclusion, progress, bounded waiting
- **Peterson's Solution** (software-only mutual exclusion)
- **Semaphores:** Binary (mutex) and counting; P()/V() operations
- **Monitors:** High-level synchronization construct
- **Classic problems:** Producer-Consumer, Readers-Writers, Dining Philosophers
- **Deadlock:** Conditions (mutual exclusion, hold-and-wait, no preemption, circular wait)
- Deadlock detection, prevention, avoidance (Banker's Algorithm)

### Memory Management
- **Logical vs Physical address space** — address binding
- **Contiguous allocation:** First fit, best fit, worst fit; external fragmentation
- **Paging:** Page table structure, TLB, effective access time calculation
- **Segmentation:** Segment table, hardware support
- **Virtual Memory:** Demand paging, page fault handling
- **Page replacement algorithms:** FIFO, Optimal, LRU, Clock algorithm
- **Thrashing:** Working set model, page fault frequency

### File Systems
- **File concepts:** FCB, directory structures (single-level, two-level, tree, acyclic graph)
- **Allocation methods:** Contiguous, linked, indexed (i-nodes)
- **Free space management:** Bit vector, linked list, grouping
- **UNIX file system:** inode structure, hard links vs symbolic links
- **NTFS vs ext4:** Journal-based file systems, metadata

### I/O Management
- I/O hardware: polling, interrupts, DMA
- **Disk scheduling:** FCFS, SSTF, SCAN, C-SCAN, LOOK algorithms
- Calculated total head movement for each algorithm
- RAID levels (0, 1, 5, 6, 10) — performance vs redundancy tradeoffs

---

## 💻 Programming Assignments

### Assignment 1 – CPU Scheduling Simulator (C)
**Description:** Implemented FCFS, SJF (preemptive and non-preemptive), and Round Robin scheduling algorithms. Given a list of processes with arrival times and burst times, the program output a Gantt chart, average waiting time, and average turnaround time.

**Sample output:**
```
Process  Arrival  Burst  Start  Finish  Waiting  Turnaround
P1       0        6      0      6       0        6
P2       1        4      6      10      5        9
P3       2        2      10     12      8        10
--
Average Waiting Time: 4.33 ms
Average Turnaround Time: 8.33 ms
```

---

### Assignment 2 – JBACI Concurrency Simulation
**Description:** Used the JBACI (Java-Based Concurrent Assembler) simulator to implement and test synchronization solutions. Implemented the Producer-Consumer problem using semaphores and the Dining Philosophers problem.

**Producer-Consumer with semaphores (JBACI pseudo-C):**
```c
semaphore mutex = 1, empty = BUFFER_SIZE, full = 0;

process producer {
    while (true) {
        item = produce();
        P(empty);
        P(mutex);
        buffer[in] = item;
        in = (in + 1) % BUFFER_SIZE;
        V(mutex);
        V(full);
    }
}

process consumer {
    while (true) {
        P(full);
        P(mutex);
        item = buffer[out];
        out = (out + 1) % BUFFER_SIZE;
        V(mutex);
        V(empty);
        consume(item);
    }
}
```

---

### Assignment 3 – Banker's Algorithm (C)
**Description:** Implemented Dijkstra's Banker's Algorithm for deadlock avoidance. Given a system state (allocation matrix, maximum matrix, available vector), determined whether the system was in a safe state and computed the safe sequence if one existed.

```
Allocation:     Maximum:        Need:
P0: 0 1 0       7 5 3           7 4 3
P1: 2 0 0       3 2 2           1 2 2
P2: 3 0 2       9 0 2           6 0 0
P3: 2 1 1       2 2 2           0 1 1
P4: 0 0 2       4 3 3           4 3 1

Available: 3 3 2
Safe sequence: P1 → P3 → P4 → P0 → P2 ✓
```

---

## 🛠 Tools Used
- **JBACI** — Java-Based Concurrent Assembler / Interpreter
- **C language** — assignments 1 and 3
- Linux environment (GCC compiler)

---

## 🎯 Career Relevance
OS internals knowledge is essential for: malware analysis (process injection, rootkits operate at OS level), privilege escalation in penetration testing (exploiting scheduling/memory vulnerabilities), and kernel development. Understanding process synchronization is also directly tested in software engineering interviews.

---

*UCF Information Technology Program | Summer 2024*
