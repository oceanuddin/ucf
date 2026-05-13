# CDA 3103C – Computer Logic and Organization
**University of Central Florida | Spring 2024 | 3 Credits**

> Bridges software and hardware: digital logic design, Boolean algebra, combinational/sequential circuits, computer arithmetic, and MIPS assembly language programming. MIPS project scored 100/100.

---

## 📋 Course Overview

CDA 3103C is the deepest dive into computer hardware in the UCF IT program. Students learn how CPUs are built from logic gates up, how binary arithmetic is performed in hardware, and how a CPU executes assembly instructions. This knowledge is essential for reverse engineering, exploit development, and hardware security research.

---

## 🗂 Modules

### Module 1 – Binary Conversions & Number Systems
**Covered:** Binary, octal, hexadecimal, BCD conversion; signed integers (two's complement); sign extension; overflow detection

**Key conversions:**
```
Decimal → Binary (repeated division by 2)
  237 ÷ 2 = 118 R 1
  118 ÷ 2 =  59 R 0   →  237₁₀ = 11101101₂ = 0xED
   59 ÷ 2 =  29 R 1
   ...

Two's complement (negative numbers):
  -37 in 8-bit: flip bits of 37 (00100101) → 11011010, add 1 → 11011011
  Verify: -128+64+16+8+2+1 = -37 ✓
```

**Homework 1:** 40 conversion problems (binary↔decimal↔hex↔octal), signed/unsigned interpretations, sign extension from 8-bit to 16-bit, overflow detection for addition.

---

### Module 2 – Combinational Logic Design
**Covered:** Logic gates (AND/OR/NOT/NAND/NOR/XOR/XNOR), Boolean algebra laws, De Morgan's theorems, canonical forms (SOP/POS), Karnaugh maps, basic circuits

**Boolean simplification example:**
```
F = A'BC + AB'C + ABC' + ABC

K-map simplification:
      BC
  AB  00  01  11  10
   0   0   1   1   0
   1   0   1   1   1
           ↑       ↑
    Groups: BC (two 1s in col 11) → BC
            AB (two 1s in rows 1) → AB
    F = AB + BC (simplified from 4 minterms to 2 terms)
```

**Circuits implemented:** Half adder, full adder, 4-bit ripple-carry adder, 4-to-1 multiplexer, 2-to-4 decoder

**Homework 2 (Logic basics) & HW3 (Combinational logic):** Truth table construction, K-map minimization, circuit design from specification, timing diagram analysis.

---

### Module 3 – Sequential Logic Design
**Covered:** Latches (SR latch), flip-flops (D, JK, T), registers, counters, finite state machines (Moore and Mealy)

**D flip-flop behavior:**
```
D | Q(next)
0 |    0     (on rising clock edge, output follows input)
1 |    1
```

**FSM Design:** Designed a 3-bit sequence detector (detects "101") as a Moore machine. Drew state diagram, created state/output tables, implemented with D flip-flops and combinational logic.

---

### Module 4 – Computer Arithmetic
**Covered:** Binary addition/subtraction hardware, ALU design, Booth's algorithm, IEEE 754 floating point

**Booth's Algorithm (binary multiplication):**
```
Multiply: 7 × (-3) = ?  [4-bit two's complement]
7 = 0111,  -3 = 1101

Booth's encoding of multiplier (1101):
  0  1  1  0  1  (add leading 0)
  1→0: +M,  0→1: -M,  same: 0

Result correctly gives -21 in 8-bit: 11101011
```

**IEEE 754 Single Precision (32-bit float):**
```
Format: [Sign(1)] [Exponent(8)] [Mantissa(23)]
Bias = 127

Example: -13.25
  13.25 = 1101.01₂ = 1.10101 × 2³
  Sign: 1 (negative)
  Exponent: 3 + 127 = 130 = 10000010
  Mantissa: 10101000000000000000000

IEEE 754: 1 10000010 10101000000000000000000
        = 0xC1540000
```

---

### Module 5 – MIPS Assembly Language
**Covered:** MIPS register set, instruction formats (R/I/J type), data/control instructions, procedures, stack management

**Register conventions:**
```
$zero ($0)  — always 0
$at ($1)    — assembler temporary
$v0-$v1     — function return values
$a0-$a3     — function arguments
$t0-$t9     — temporaries (caller-saved)
$s0-$s7     — saved registers (callee-saved)
$sp ($29)   — stack pointer
$ra ($31)   — return address
```

**MIPS programs written:**
```mips
# Sum of array elements
.data
array: .word 5, 10, 15, 20, 25
size:  .word 5

.text
.globl main
main:
    la $t0, array       # t0 = address of array
    lw $t1, size        # t1 = 5 (size)
    li $t2, 0           # t2 = sum = 0
    li $t3, 0           # t3 = i = 0
loop:
    beq $t3, $t1, done  # if i == size, exit
    lw  $t4, 0($t0)     # t4 = array[i]
    add $t2, $t2, $t4   # sum += array[i]
    addi $t0, $t0, 4    # next element (4 bytes)
    addi $t3, $t3, 1    # i++
    j loop
done:
    move $a0, $t2
    li $v0, 1
    syscall             # print sum
```

---

## 💻 MIPS Assembly Project | Score: 100/100
**Description:** Comprehensive MIPS programming project involving multiple programs of increasing complexity. Demonstrated mastery of MIPS assembly for a grade of 100/100.

**Programs written:**
1. **Fibonacci sequence** — recursive implementation using `jal`/`jr`, proper `$ra` saving
2. **Bubble sort** — sorting an array of integers in-place using nested loops
3. **String operations** — custom `strlen`, `strcpy`, `strcmp` in MIPS
4. **GCD calculator** — Euclidean algorithm (both iterative and recursive)
5. **Stack-based calculator** — evaluating postfix (RPN) expressions

**Recursive Fibonacci (MIPS):**
```mips
fib:
    addi $sp, $sp, -8
    sw $ra, 4($sp)
    sw $a0, 0($sp)

    slti $t0, $a0, 2
    beq $t0, $zero, recurse
    move $v0, $a0          # base case: fib(0)=0, fib(1)=1
    addi $sp, $sp, 8
    jr $ra

recurse:
    addi $a0, $a0, -1
    jal fib
    lw $a0, 0($sp)
    sw $v0, 0($sp)         # save fib(n-1)
    addi $a0, $a0, -2
    jal fib
    lw $t0, 0($sp)
    add $v0, $v0, $t0      # fib(n) = fib(n-1) + fib(n-2)
    lw $ra, 4($sp)
    addi $sp, $sp, 8
    jr $ra
```

---

## 📊 Grades
| Assignment | Score |
|-----------|-------|
| HW1 (Binary Conversions) | 99/100 |
| HW2 (Logic Basics) | 95/100 |
| HW3 (Combinational Logic) | 100/100 |
| HW4 (Sequential/ALU/Booth's) | 70/100 |
| HW5 (Floating Point) | 75/100 |
| HW6 (MIPS Basic) | 100/100 |
| HW7 (MIPS Advanced) | 100/100 |
| MIPS Project | 100/100 |
| Midterm Exam | — |
| Final Exam | — |
| **Overall** | See transcript |

---

## 🔐 Security Relevance
MIPS assembly knowledge transfers directly to x86/ARM assembly used in:
- **Reverse engineering** (reading disassembly output from IDA Pro / Ghidra)
- **Exploit development** (ROP chains, shellcode writing)
- **IoT security** (MIPS is used in Cisco routers, Linksys, many embedded devices)
- **CTF competitions** (pwn/rev challenges commonly involve MIPS binaries)

---

*UCF Information Technology Program | Spring 2024*
