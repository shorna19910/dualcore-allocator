# Project Proposal: Custom Memory Allocator

**Team:** Dual core (Shorna Nandi, Mashura Khatun Mashu)
**Language:** C (GCC, Makefile), Linux

## Problem
Programs call `malloc()` and `free()` without knowing how memory is handed out. Fragmentation and allocation strategies are hard to understand from theory alone.

## Solution
We build our own `my_malloc` and `my_free` on top of `sbrk()`. Every block has a header and blocks are kept in a linked list. The allocator splits big free blocks, merges neighbouring free blocks and supports three strategies: First-Fit, Best-Fit and Worst-Fit.

## Features
- `my_malloc`, `my_free`, 8-byte alignment
- First-Fit, Best-Fit, Worst-Fit
- Splitting and coalescing
- Memory map and fragmentation statistics using `write()`
- 10 automatic tests with hand-calculated expected values

## OS concepts
Heap and `sbrk()`, contiguous allocation, internal and external fragmentation, fit strategies.

## Team roles
- Shorna Nandi: allocator code, tests, Makefile
- Mashura Khatun Mashu: code explanations, running and checking on a second machine

## Plan
Week 1: header, `my_malloc`, `my_free`. Week 2: First-Fit, split, coalesce, tests. Week 3: Best-Fit, Worst-Fit, stats. Week 4: documents and demo.

## Possible extra work
Double-free and leak detection.
