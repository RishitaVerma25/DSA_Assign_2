# DSA Assignment 2 - Data Structures Implementation

## Student Details
* **Name:** Rishita
* **Roll Number:** 2501010228
* **Program:** B.Tech CSE (Section A)
* **Subject:** Data Structures (ETCCDS202)

---

## Project Overview
This repository contains my second assignment for the Data Structures course. The goal was to implement the core logic behind basic data structures using Python, focusing on how memory and pointers (references) work in linked structures and arrays.

I have focused on making the code modular and ensuring that edge cases—like deleting from an empty list or popping from an empty stack—are handled properly.

## Files and Modules

| File Name | Implementation Details |
| :--- | :--- |
| **SLL.py** | Implementation of a Singly Linked List. Includes functions for insertion, deletion, and searching for elements. |
| **DLL.py** | A Doubly Linked List that allows for moving both forward and backward through the nodes. |
| **StackSLL.py** | A Stack (LIFO) built using a Linked List structure instead of a standard Python list. |
| **QueueSLL.py** | A Queue (FIFO) built using a Linked List, maintaining both head and tail pointers for efficiency. |
| **Dynamicarray.py** | A custom implementation of a resizable array that automatically grows when the capacity is reached. |
| **Parenthesis.py** | A practical script that uses the Stack class to check if brackets in an expression are balanced. |

---

## How to Test the Code
Each script is self-contained. You can run them directly in the terminal to see the test cases I've included at the bottom of each file:

```bash
python SLL.py
python DLL.py
python QueueSLL.py
python StackSLL.py
python Dynamicarray.py
python Parenthesis.py