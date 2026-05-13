# COP 3502C – Computer Science 1
**University of Central Florida | Summer 2025 | 3 Credits**

> Comprehensive data structures course in C: linked lists, stacks, queues, binary search trees, AVL trees, tries, heaps, hash tables, and sorting algorithms. Four programming assignments — PA3 scored 110/100 (extra credit).

---

## 📋 Course Overview

COP 3502C is one of the most technically demanding courses in the UCF IT program. Students implement foundational data structures entirely from scratch in C, gaining deep understanding of algorithm complexity, memory management, and the tradeoffs between data structure choices. This course directly prepares for technical interviews at top tech companies.

---

## 🗂 Topics & Lecture Slides

| # | Topic |
|---|-------|
| 1 | Introduction, Course Overview |
| 2 | Recursion — base cases, recursive leap of faith |
| 3 | Algorithm Analysis — Big-O, Omega, Theta |
| 4 | Linked Lists — singly linked |
| 5 | Doubly Linked Lists |
| 6 | Stacks — array and linked implementations |
| 7 | Queues — circular array and linked |
| 8 | Binary Search Trees (BST) |
| 9 | BST — delete operation |
| 10 | AVL Trees — rotations (LL, RR, LR, RL) |
| 11 | Tries (Prefix Trees) |
| 12 | Heaps — max-heap, min-heap |
| 13 | Heapsort |
| 14 | Hashing — separate chaining |
| 15 | Hashing — open addressing (linear, quadratic, double hashing) |
| 16 | Sorting — bubble, selection, insertion |
| 17 | Merge Sort |
| 18 | Quick Sort |

---

## 💻 Programming Assignments

### PA1 – Linked List Operations | Score: 100/100
**Description:** Implemented a singly linked list with full functionality for managing a sorted list of student records.

**Functions implemented:**
```c
typedef struct Student {
    char name[50];
    int id;
    double gpa;
    struct Student *next;
} Student;

Student* create_student(char *name, int id, double gpa);
void insert_sorted(Student **head, Student *s);  // sorted by GPA descending
void delete_student(Student **head, int id);
Student* search(Student *head, int id);
void print_list(Student *head);
void free_list(Student **head);
int list_length(Student *head);
void reverse_list(Student **head);
```

**Key challenge:** Correct pointer manipulation for delete (traversing to previous node without losing the list).

---

### PA2 – Binary Search Tree | Score: 100/100
**Description:** Implemented a complete BST supporting insert, search, delete (all 3 cases), and traversals. Applied to build an inventory management system from a data file.

**Functions implemented:**
```c
typedef struct BST_Node {
    int key;
    char value[100];
    struct BST_Node *left, *right;
} BST_Node;

BST_Node* insert(BST_Node *root, int key, char *value);
BST_Node* search(BST_Node *root, int key);
BST_Node* delete(BST_Node *root, int key);  // handles leaf, one child, two children
BST_Node* find_min(BST_Node *root);         // used for two-child delete

void inorder(BST_Node *root);    // sorted output
void preorder(BST_Node *root);
void postorder(BST_Node *root);
int height(BST_Node *root);
int count_nodes(BST_Node *root);
void free_tree(BST_Node *root);
```

**Delete (two children case):**
```c
BST_Node* delete(BST_Node *root, int key) {
    if (!root) return NULL;
    if (key < root->key) root->left = delete(root->left, key);
    else if (key > root->key) root->right = delete(root->right, key);
    else {
        if (!root->left) { BST_Node *tmp = root->right; free(root); return tmp; }
        if (!root->right) { BST_Node *tmp = root->left; free(root); return tmp; }
        BST_Node *successor = find_min(root->right);
        root->key = successor->key;
        strcpy(root->value, successor->value);
        root->right = delete(root->right, successor->key);
    }
    return root;
}
```

---

### PA3 – AVL Tree | Score: 110/100 ⭐ (extra credit)
**Description:** Implemented a self-balancing AVL tree. After every insert/delete, the tree automatically rebalances using rotations to maintain O(log n) height.

**Rotations implemented:**
```c
// Right rotation (fixes left-heavy imbalance)
AVL_Node* rotate_right(AVL_Node *y) {
    AVL_Node *x = y->left;
    AVL_Node *T2 = x->right;
    x->right = y;
    y->left = T2;
    y->height = max(height(y->left), height(y->right)) + 1;
    x->height = max(height(x->left), height(x->right)) + 1;
    return x;
}

// Left rotation (fixes right-heavy imbalance)
AVL_Node* rotate_left(AVL_Node *x) {
    AVL_Node *y = x->right;
    AVL_Node *T2 = y->left;
    y->left = x;
    x->right = T2;
    x->height = max(height(x->left), height(x->right)) + 1;
    y->height = max(height(y->left), height(y->right)) + 1;
    return y;
}

// Rebalance after insert/delete
AVL_Node* rebalance(AVL_Node *node) {
    int balance = get_balance(node);
    if (balance > 1 && get_balance(node->left) >= 0)  return rotate_right(node);  // LL
    if (balance > 1 && get_balance(node->left) < 0) { node->left = rotate_left(node->left); return rotate_right(node); }  // LR
    if (balance < -1 && get_balance(node->right) <= 0) return rotate_left(node);  // RR
    if (balance < -1 && get_balance(node->right) > 0) { node->right = rotate_right(node->right); return rotate_left(node); }  // RL
    return node;
}
```

**Extra credit components:** Implemented AVL tree-based spell checker using a dictionary trie for prefix queries, plus a benchmarking harness comparing AVL vs unbalanced BST insert times on worst-case (sorted) input.

---

### PA4 – Hash Table with Chaining | Score: 100/100
**Description:** Implemented a hash table using separate chaining (linked lists at each bucket). Applied to build a word frequency counter on a large text corpus.

**Implementation:**
```c
#define TABLE_SIZE 1024

typedef struct Entry {
    char *key;
    int count;
    struct Entry *next;
} Entry;

typedef struct HashTable {
    Entry *buckets[TABLE_SIZE];
    int num_entries;
    int num_collisions;
} HashTable;

// DJB2 hash function
unsigned long hash(const char *key) {
    unsigned long hash = 5381;
    int c;
    while ((c = *key++))
        hash = ((hash << 5) + hash) + c;  // hash * 33 + c
    return hash % TABLE_SIZE;
}

void insert(HashTable *ht, const char *key) {
    unsigned long idx = hash(key);
    Entry *curr = ht->buckets[idx];
    while (curr) {
        if (strcmp(curr->key, key) == 0) { curr->count++; return; }
        curr = curr->next;
    }
    // New entry
    Entry *new = malloc(sizeof(Entry));
    new->key = strdup(key);
    new->count = 1;
    new->next = ht->buckets[idx];
    ht->buckets[idx] = new;
    if (ht->buckets[idx]->next) ht->num_collisions++;
    ht->num_entries++;
}
```

---

## 📊 Algorithm Complexity Summary

| Data Structure | Insert | Search | Delete | Space |
|----------------|--------|--------|--------|-------|
| Linked List | O(n) | O(n) | O(n) | O(n) |
| BST (average) | O(log n) | O(log n) | O(log n) | O(n) |
| BST (worst) | O(n) | O(n) | O(n) | O(n) |
| AVL Tree | O(log n) | O(log n) | O(log n) | O(n) |
| Hash Table | O(1) avg | O(1) avg | O(1) avg | O(n) |
| Heap | O(log n) | O(n) | O(log n) | O(n) |

---

## 🎯 Career Relevance
This course is direct interview preparation for FAANG and top-tier companies. Data structures and algorithms are tested in virtually every software engineering technical interview. The C implementation experience (vs. using Java/Python built-ins) demonstrates deep understanding that interviewers value highly.

---

*UCF Information Technology Program | Summer 2025*
