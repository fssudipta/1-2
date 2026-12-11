# Offlines & Onlines — Level 1, Term 2 (BUET CSE)

My lab work from the second term of first year at BUET (January 2024 session): data
structures, object-oriented programming in C++ and Java, and part 1 of the Java term
project.

At BUET, an **offline** is a take-home assignment and an **online** is a timed task
solved in the lab. Most folders hold the assignment PDF next to my solution.

> **Status:** complete (uploaded Dec 2024 – Feb 2025). Coursework, kept for the record.

---

## Courses

| Folder | Course | Languages |
|---|---|---|
| `CSE 106/` | Data Structures and Algorithms I Sessional | C, C++ |
| `CSE 107/` | Object-Oriented Programming Language (theory) | C++, Java |
| `CSE 108/` | Object-Oriented Programming Language Sessional | C++, Java |
| `Java_Term_Project_Part_1/` | CSE 108 term project, part 1 | Java |

## CSE 106 — Data Structures

Each numbered folder is one assignment, usually with its offline solution and the
online tasks from the lab.

| Folder | Topic | What I implemented |
|---|---|---|
| `basic/` | Warm-up | first lab onlines in C |
| `1/` | Lists | array list and linked list (`arraylist.h`, `linkedlist.h`), plus three onlines |
| `2/` | Stack | array-based and linked-list stacks, onlines, and previous years' onlines for practice |
| `3/` | Queue | array and linked-list queues, and a stack built from queues |
| `4/` | Binary search tree | `bst.h` with a test driver |
| `5/` | Graphs | BFS and DFS (`bfs.h`, `dfs.h`) |
| `6/` | Heap | max-heap (`MaxHeap.h`) |
| `7/` | Divide and conquer | D&C algorithms and sorting (`DnC.h`, `sortingAlgos.cpp`) |
| `8/` | Dynamic programming | regular-expression matching with `.`, `*` and `+`, plus two onlines |
| `9 greedy/` | Greedy | one practice problem |
| `assignment/` | Minimum spanning tree | Kruskal's algorithm with union-find |

## CSE 107 — OOP theory

Code from lectures, grouped by teacher (folders are named by initials):

- `KMS/` — C++ STL: vectors and iterators, lists, strings, pairs and maps, stacks and
  queues, `<algorithm>` functions, generic functions and templates, I/O.
- `TH/` — C++ classes: inline and friend functions, arrays of objects, copy constructors,
  operator overloading.
- `RH/` — Java, one project per lecture topic: basics and strings, inheritance,
  packages, interfaces and exceptions, enums, wrappers and autoboxing, generics and
  collections, I/O, threads, lambdas and networking.

## CSE 108 — OOP sessional

| Folder | Assignment |
|---|---|
| `1/` | Offline 1: `Rectangle`, `Triangle`, `Circle` and `ShapeCollection` classes written to fit a given `main()`, using `char*` with `malloc` |
| `2/` | Offline 2: the same classes extended with dynamic memory, copy constructors and function overloading |
| `3/` | Operator overloading |
| `java week 1/` | First Java practice: `Employee` and `Department` classes |

`hh.cpp` at the root is a small copy-constructor demo.

## Java term project, part 1

`Java_Term_Project_Part_1/` holds the specification for the **Cricket Player Database
System** (an IPL player database with search and add operations), the supplied starter
code (`FileOperations.java`, `StudentList.java`) and the `players.txt` data file. The
finished project is in [IPL-Database-System](https://github.com/fssudipta/IPL-Database-System).

## Running the code

C and C++ programs are standalone; folder names contain spaces, so quote paths. Run each
from its own folder so it can find `input.txt`:

```bash
cd "CSE 106/6/2205063" && g++ main.cpp -o heap && ./heap
```

Java lecture projects open as folders in VS Code or IntelliJ (each has its own `src/`).

## Notes

- About 370 compiled files (`.exe`, `.class`, `.o`) and submission `.zip`s are committed
  alongside the sources. They aren't needed to build anything.
- Assignment PDFs belong to the course teachers and are included for context only.
  Please don't reuse these solutions for graded work.
