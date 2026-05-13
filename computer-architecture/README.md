# CGS 3269 – Computer Architecture
**University of Central Florida | Spring 2025 | 3 Credits**

> Study of computer architecture from ISA design through CPU implementation: instruction sets, pipelining, memory hierarchy, I/O, and parallel architectures. Foundational for hardware security and low-level systems work.

---

## 📋 Course Overview

CGS 3269 examines how modern computers are designed and how hardware executes software. The course bridges the gap between digital logic (covered in CDA3103C) and operating systems (CGS3763), providing the architectural context that makes both meaningful.

---

## 🗂 Topics Covered

### Instruction Set Architecture (ISA)
- **ISA design goals:** Completeness, efficiency, orthogonality
- **RISC vs CISC:** ARM (RISC) vs x86 (CISC) — tradeoffs, why RISC won in mobile/embedded
- **Instruction formats:** Fixed vs variable length; opcode, operand fields
- **Addressing modes:** Immediate, register, direct, indirect, indexed, base+offset
- **x86 architecture:** General registers (EAX, EBX, ECX, EDX, ESI, EDI, ESP, EBP), flags register, segment registers
- **ARM architecture:** 16 general registers, barrel shifter, conditional execution
- **Assembly language:** x86 AT&T syntax and Intel syntax; common instructions

### CPU Datapath & Control
- **Single-cycle CPU:** Fetch → Decode → Execute → Memory → Writeback
- **Multi-cycle CPU:** Variable cycles per instruction; state machine control unit
- **Control signals:** ALUOp, MemRead, MemWrite, RegWrite, Branch
- **Hazards in pipelines:** Structural, data (RAW, WAW, WAR), control hazards
- **Hazard mitigation:** Forwarding/bypassing, stalling (bubbles), branch prediction

### Pipelining
- **5-stage MIPS pipeline:** IF → ID → EX → MEM → WB
- **Pipeline performance:** CPI (Cycles Per Instruction), throughput, latency
- **Forwarding paths:** EX→EX, MEM→EX, MEM→MEM forwarding
- **Load-use hazard:** Requires pipeline stall (1 bubble)
- **Branch prediction:** Always-taken, always-not-taken, 1-bit/2-bit predictors, BHT
- **Out-of-order execution:** Tomasulo's algorithm, reservation stations, ROB

### Memory Hierarchy
- **Cache design:** Direct-mapped, set-associative, fully associative
- **Cache parameters:** Block size, number of sets, associativity, replacement policy (LRU, random)
- **Hit time vs miss penalty:** AMAT = Hit time + Miss rate × Miss penalty
- **Write policies:** Write-through vs write-back; write-allocate vs no-write-allocate
- **Cache coherence:** MESI protocol for multi-core systems
- **Virtual memory:** TLB, page table walks, multi-level page tables

### I/O and Storage
- **I/O interfaces:** Polling, interrupt-driven, DMA
- **Bus architectures:** PCI, PCIe, USB — bandwidth and latency characteristics
- **Storage hierarchy:** Registers → L1/L2/L3 cache → DRAM → SSD → HDD → tape
- **RAID:** Levels 0, 1, 5, 6, 10 — capacity, performance, fault tolerance

### Parallel Architectures
- **Flynn's taxonomy:** SISD, SIMD, MISD, MIMD
- **Symmetric multiprocessing (SMP):** Shared memory, cache coherence protocols
- **GPU architecture:** SIMT execution, streaming multiprocessors, CUDA programming model overview
- **Amdahl's Law:** Speedup = 1 / (S + P/N)  — limits of parallelism

---

## 🔐 Security Relevance
Computer architecture knowledge is directly relevant to modern security vulnerabilities:

| Vulnerability | Architectural Root Cause |
|--------------|------------------------|
| Spectre | Branch prediction + out-of-order execution leaks cache state |
| Meltdown | Out-of-order execution reads privileged memory before privilege check |
| Rowhammer | DRAM cell interference from rapid access patterns |
| Return-Oriented Programming (ROP) | Exploits call stack and instruction encoding |
| Cache-timing attacks | Cache hit/miss timing leaks cryptographic keys |

---

## 📝 Key Calculations

### CPI and Execution Time
```
CPU Time = Instruction Count × CPI × Clock Period
         = Instruction Count × CPI / Clock Rate

With stalls:
CPI_actual = CPI_ideal + stall_cycles_per_instruction

Pipeline speedup over single-cycle:
Speedup = Single-cycle CPI / Pipelined CPI (with hazards)
```

### Cache AMAT
```
AMAT = L1_hit_time + L1_miss_rate × (L2_hit_time + L2_miss_rate × Memory_time)
```

---

## 🎯 Career Relevance
Computer architecture knowledge is required for: firmware/embedded security, hardware vulnerability research (Spectre/Meltdown-class bugs), exploit development (ROP chains require understanding instruction encoding), and reverse engineering. Understanding the memory hierarchy is essential for cache-timing side-channel attacks used in real-world cryptographic attacks.

---

*UCF Information Technology Program | Spring 2025*
