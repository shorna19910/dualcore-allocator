Project Overview

Our project is a Custom Memory Allocator written in C. The main purpose of this project is to understand how memory allocation works in an operating system.

Normally, C programs use malloc() to allocate memory and free() to release it. In our project, we created our own functions named my_malloc() and my_free() to perform these tasks.

When a program requests memory, our allocator first checks its linked list to find a suitable free block. If a suitable block is found, it uses that block. If the block is larger than needed, it can split the block into smaller parts. If no suitable free block is available, it requests more memory from the operating system using sbrk().

When memory is released, my_free() marks the block as free. Our coalesce() function can then combine neighboring free blocks into a larger block.

We also use three allocation strategies: First Fit, Best Fit and Worst Fit. These strategies help us choose a suitable free memory block.

Through this project, we are learning how memory blocks are created, allocated, released, split and merged.


1. Header Files

We included three header files in our code.

stdio.h is used for displaying output using printf().

unistd.h is included because we use sbrk() to get memory from the operating system.

stddef.h provides size_t, which we use to store the size of memory blocks.

2. Block Structure

We created a structure named block to store information about each memory block.

struct block {
size_t size;
int free;
struct block *next;
};

The structure has three members. The size variable stores the size of the block in bytes. The free variable tells us whether the block is free or being used. We use 1 for a free block and 0 for a used block.

The next pointer stores the address of the next block. It helps us connect all the blocks using a linked list.

3. Allocation Strategies

We use three allocation strategies in our code: First Fit, Best Fit and Worst Fit.

First Fit selects the first free block that is large enough for the requested memory.

Best Fit selects the smallest free block that is large enough for the requested memory. It helps reduce unused space inside a block.

Worst Fit selects the largest available free block. It leaves a larger remaining space after allocation.

These strategies help us choose which free memory block will be used for a new allocation.

4. Head and Tail Pointers

We use two pointers named head and tail to keep track of our memory blocks.

The head pointer stores the address of the first block in the linked list. The tail pointer stores the address of the last block.

These pointers help us access and manage the memory blocks easily.

5. Strategy Variable

We created a variable named strategy to store the current allocation strategy.

Initially, we set it to FIRST_FIT. This means our allocator uses First Fit by default.

Later, we can change the strategy to Best Fit or Worst Fit when needed.

6. set_strategy()

The set_strategy() function is used to change the allocation strategy.

It takes an integer value as an argument and stores it in the strategy variable.

This allows us to select different allocation strategies without changing the main allocation code.

7. allocator_reset()

The allocator_reset() function resets the allocator's linked list.

It sets both head and tail to NULL. This means the allocator no longer keeps track of the previous blocks.

We use this function when we want to start a new test with an empty allocator.

8. align8()

The align8() function rounds a size up to a multiple of 8. Computers handle memory faster when sizes and addresses are multiples of 8. For example, 50 becomes 56.

9. find_free_block()

The find_free_block() function searches the list for a free block that is big enough. First Fit returns the first one it finds. Best Fit returns the smallest one that fits and Worst Fit returns the largest one. If nothing fits, it returns NULL.

10. split_block()

The split_block() function divides a big free block into two parts. The first part is used for the request and the rest becomes a new free block. We split only if the leftover can hold a header (24 bytes) and at least 8 bytes of data. For example, a free block of 200 bytes and a request of 56 bytes leaves a free block of 120 bytes.

11. coalesce()

The coalesce() function joins two neighbouring free blocks into one bigger block. This helps serve bigger requests later. For example, two free blocks of 56 bytes become one block of 56 + 24 + 56 = 136 bytes.

12. my_malloc()

The my_malloc() function is our version of malloc(). It rounds the size with align8() and looks for a free block with find_free_block(). If it finds one, it splits it if needed and marks it as used. If not, it gets new memory from the operating system using sbrk(). It returns the address of the data, which is just after the header. If the size is 0, it returns NULL.

13. my_free()

The my_free() function is used to release allocated memory. It takes a pointer as an argument. If the pointer is NULL, the function returns without doing anything.

Otherwise, it finds the block header and marks the block as free by setting its free value to 1.

After that, it calls coalesce() to check whether neighboring free blocks can be joined together.

14. out()

The out() function is a helper function used to display output.

It uses the write() system call to send text to the standard output. The number 1 represents standard output.

We use this function to display the memory map and statistics without directly using printf().

15. dump_map()

The dump_map() function displays the current memory map of our allocator.

It goes through the linked list and shows each block's number, address, size in bytes and status.

The status tells us whether a block is FREE or USED. We use snprintf() to prepare the output and out() to display it.

This function helps us understand how memory blocks change during allocation and deallocation.

16. dump_stats()

The dump_stats() function displays information about the free memory blocks.

It calculates the total number of free blocks, the total free memory and the size of the largest free block.

It checks every block in the linked list and updates these values when it finds a free block.

This function helps us understand how much unused memory is available in our allocator.
