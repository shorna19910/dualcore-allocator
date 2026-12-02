# Design

## Overview
`my_malloc` and `my_free` are our own versions of `malloc` and `free`. The allocator asks the OS for memory with `sbrk()`, cuts it into blocks and keeps the blocks in a linked list.

## Block layout
Every block starts with a 24-byte header, followed by the user data.
```
[ header: size | free | next ][ data ... ]
 24 bytes                      size bytes
```
- `size`: size of the data part in bytes (header not included)
- `free`: 1 if the block is free, 0 if it is in use
- `next`: next block in the list (`head` is the first block, `tail` the last)

The pointer returned to the user points to the data, just after the header. `my_free` goes one header back to find it.

## Rules
- Sizes are rounded up to a multiple of 8 (`align8`), so every address stays 8-byte aligned.
- `my_malloc(0)` returns `NULL`.
- If `sbrk()` fails, `my_malloc` returns `NULL`.

## my_malloc
1. Round the size up with `align8`.
2. Look for a free block with `find_free_block`. If one is found, split it if the leftover can hold a header plus at least 8 bytes, mark it used and return it.
3. Otherwise call `sbrk()` for header + data, fill the header, append the block to the list and return it.

## my_free
Mark the block free, then call `coalesce`.

## Splitting and coalescing
- **Split:** a big free block is cut in two. The first part serves the request and the leftover becomes a new free block.
- **Coalesce:** two neighbouring free blocks, next to each other in memory, are merged into one block of size `a + 24 + b`. This reduces external fragmentation.

## Allocation strategies
Chosen with `set_strategy()`:
- **First-Fit:** first free block that is big enough
- **Best-Fit:** smallest free block that is big enough
- **Worst-Fit:** largest free block

## Output without printf
`printf` uses `malloc` internally, so the allocator does not call it. `dump_map` and `dump_stats` build the text with `snprintf` into a stack buffer and print it with `write()`.

## OS concepts
Heap and `sbrk()` (program break), contiguous allocation, internal and external fragmentation, fit strategies (first, best, worst).

## Testing
`tests/test.c` has 10 automatic tests with expected values calculated by hand. `tests/test_frag.c` is a demo of splitting and coalescing. See `tests/TEST_REPORT.md`.

## Limitations
Not thread-safe. No double-free or leak detection yet. Memory is reused by the allocator but not returned to the OS.
