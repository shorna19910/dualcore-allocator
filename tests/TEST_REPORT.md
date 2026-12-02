# Test Report

**Test file:** `tests/test.c`
**Run:**
```
gcc -Wall -Wextra tests/test.c -o test.out
./test.out
```
**Result:** 10 passed, 0 failed (Ubuntu, gcc)

All expected values were calculated by hand before the tests were written. A block header is 24 bytes.

## Tests
1. **malloc(50) returns a pointer.** Expected: not NULL. PASS
2. **malloc(0) returns NULL.** Expected: NULL. PASS
3. **Alignment.** malloc(13) is rounded to 16. Expected: address divisible by 8. PASS
4. **Write and read back.** Write 'H' and 'i', read them again. Expected: same values. PASS
5. **No overlap.** Two 40-byte blocks. The second starts at first + 40 + 24 = first + 64. Expected: second >= first + 40. PASS
6. **Reuse.** malloc(64), free, malloc(64). Expected: same address. PASS
7. **Split.** Free a 200-byte block, then ask 50 (rounded to 56) twice. Expected: second block at first + 56 + 24 = first + 80. PASS
8. **Coalesce.** Free two neighbouring 56-byte blocks. They merge into 56 + 24 + 56 = 136. malloc(100) must start at the first address. PASS
9. **Best-Fit.** Free blocks 504, 304 and 600. Request 216. Expected: the 304 block. PASS
10. **Worst-Fit.** Same blocks, request 216. Expected: the 600 block. PASS

## Demo check
`make run` (tests/test_frag.c) prints a block of 136 bytes FREE. After a 100-byte request it shows 104 bytes USED and 8 bytes FREE. This matches the hand calculation (136 - 104 - 24 = 8).

## Not tested yet
- Double free, memory leaks
- A very large request
- Thread safety
