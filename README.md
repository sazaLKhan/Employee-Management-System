# Employee Management System

A menu-driven console application written in C, built as a mini lab project for
**CSE124: Data Structure Lab**, Daffodil International University.

## Features
- Add, display, search, update and delete employees (Binary Search Tree)
- Show recently added employee IDs (Stack)
- Submit, view and process leave requests (Queue)
- Employee records are saved to `employees.txt` when you choose **Exit**

## Build and Run
```bash
gcc main.c -o ems
./ems          # Windows: ems.exe
```

## Known Limitations
- Names cannot contain spaces
- Invalid (non-numeric) input is not handled and can cause an endless loop
- A duplicate ID is rejected, but is still added to history and reports success
- Leave requests and history are not saved between runs
- The BST is not self-balancing

## Team
- Md. Ashraful Islam Sazal
- Maimuna Siddiki
- Jihadul Islam
- MD. Fajle Rabbi
- Raihan Ahmed

**Supervisor:** Md. Taufik Hasan, Lecturer, Department of CSE
