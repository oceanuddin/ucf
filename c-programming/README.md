# COP 3223C – Introduction to Programming in C
**University of Central Florida | Summer 2023 | 3 Credits**

> Foundational C programming course covering procedural programming, pointers, dynamic memory allocation, file I/O, and introduction to data structures. Essential for understanding system-level programming and security vulnerabilities.

---

## 📋 Course Overview

COP 3223C teaches C — the language that the operating system, most compilers, and virtually all security-critical software is written in. Unlike higher-level languages, C exposes the programmer directly to memory management, pointer arithmetic, and system calls. This low-level control makes C both powerful and a common source of security vulnerabilities.

---

## 🗂 Topics Covered

### C Language Fundamentals
- **Data types and sizes:** `char` (1B), `short` (2B), `int` (4B), `long` (4-8B), `float` (4B), `double` (8B)
- **Signed vs unsigned:** Two's complement representation, overflow behavior
- **Operators:** Arithmetic, bitwise (`&`, `|`, `^`, `~`, `<<`, `>>`), logical, comparison
- **Control flow:** `if/else`, `switch`, `for`, `while`, `do-while`, `break`, `continue`
- **Functions:** Parameters, return values, function prototypes, recursion
- **Scope and lifetime:** Local, global, static, extern variables

### Arrays and Strings
```c
// String manipulation without standard library
void my_strcpy(char *dest, const char *src) {
    while (*src != '\0') {
        *dest++ = *src++;
    }
    *dest = '\0';
}

int my_strlen(const char *s) {
    int len = 0;
    while (*s++) len++;
    return len;
}
```

### Pointers
```c
int x = 42;
int *p = &x;          // p holds address of x
printf("%d\n", *p);   // dereference: prints 42
*p = 100;             // modify x through pointer
printf("%d\n", x);    // prints 100

// Pointer arithmetic
int arr[] = {10, 20, 30, 40, 50};
int *ptr = arr;
for (int i = 0; i < 5; i++) {
    printf("%d ", *(ptr + i));  // equivalent to arr[i]
}
```

### Dynamic Memory Allocation
```c
#include <stdlib.h>

// Allocate array of n integers
int *create_array(int n) {
    int *arr = (int *)malloc(n * sizeof(int));
    if (arr == NULL) {
        fprintf(stderr, "malloc failed\n");
        exit(1);
    }
    return arr;
}

// Always free when done
free(arr);
arr = NULL;  // prevent dangling pointer

// calloc: allocate and zero-initialize
int *zeros = (int *)calloc(n, sizeof(int));

// realloc: resize allocation
arr = (int *)realloc(arr, new_size * sizeof(int));
```

### Structures and Linked Lists
```c
typedef struct Node {
    int data;
    struct Node *next;
} Node;

Node *create_node(int value) {
    Node *node = (Node *)malloc(sizeof(Node));
    node->data = value;
    node->next = NULL;
    return node;
}

void push_front(Node **head, int value) {
    Node *new_node = create_node(value);
    new_node->next = *head;
    *head = new_node;
}
```

### File I/O
```c
FILE *fp = fopen("data.txt", "r");
if (fp == NULL) { perror("fopen"); exit(1); }

char line[256];
while (fgets(line, sizeof(line), fp)) {
    printf("%s", line);
}
fclose(fp);

// Binary file I/O
fwrite(&structure, sizeof(structure), 1, fp);
fread(&structure, sizeof(structure), 1, fp);
```

---

## 💻 Assignments

### Assignment 1 – Basic C Programs
Collection of programs demonstrating control flow, functions, and arrays: prime number checker, Fibonacci sequence generator, matrix multiplication, string reversal without library functions.

### Assignment 2 – Pointer Exercises
Programs demonstrating pointer concepts: pointer arithmetic on arrays, function pointers (implementing qsort comparators), multi-dimensional array access via pointers, void pointer manipulation.

### Assignment 3 – Dynamic Memory
Programs using dynamic allocation: growing array (doubling strategy), dynamic string concatenation, reading file into heap-allocated buffer, building array from unknown-size input.

### Assignment 4 – Linked List Library
Implemented a complete doubly-linked list library:
- `create_node()`, `insert_front()`, `insert_back()`, `insert_sorted()`
- `delete_node()`, `search()`, `print_list()`, `free_list()`
- Used to build a simple contact book application

### Final Project – Mini Shell (simplified)
Implemented a simplified Unix shell in C:
- Read commands from stdin with `fgets()`
- Parsed command + arguments using `strtok()`
- Used `fork()` + `exec()` to execute commands
- Supported basic I/O redirection (`>`, `<`)
- Signal handling for Ctrl+C (`SIGINT`)

```c
while (1) {
    printf("mysh> ");
    fgets(input, BUFFER_SIZE, stdin);
    strip_newline(input);

    char *args[MAX_ARGS];
    parse_command(input, args);

    pid_t pid = fork();
    if (pid == 0) {
        execvp(args[0], args);
        perror("exec failed");
        exit(1);
    }
    wait(NULL);  // parent waits for child
}
```

---

## 🔐 Security Relevance

C is the language of vulnerabilities. Mastering C means understanding:

| Vulnerability | C Root Cause |
|--------------|-------------|
| Buffer overflow | `gets()`, `strcpy()`, no bounds checking |
| Format string attack | `printf(user_input)` without format specifier |
| Use-after-free | Accessing memory after `free()` |
| Double-free | Calling `free()` twice on same pointer |
| Integer overflow | Wrapping unsigned arithmetic used as buffer size |
| Null pointer dereference | Dereferencing unchecked malloc return |

```c
// Classic buffer overflow vulnerability:
void vulnerable(char *input) {
    char buffer[64];
    strcpy(buffer, input);  // NO bounds check — overflow!
}

// Safe version:
void safe(char *input) {
    char buffer[64];
    strncpy(buffer, input, sizeof(buffer) - 1);
    buffer[sizeof(buffer) - 1] = '\0';
}
```

---

## 🎯 Career Relevance
C programming is required for: operating systems development, embedded systems, firmware engineering, exploit development, reverse engineering, and CTF competitions. All buffer overflow techniques in CIS3360 rely on C internals covered in this course.

---

*UCF Information Technology Program | Summer 2023*
