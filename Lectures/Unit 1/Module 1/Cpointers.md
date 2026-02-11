# Just pointer vs. Malloc Pointer

In C, the primary difference lies in how their memory is managed and allocated. A "just pointer" typically refers to a pointer that points to existing data (either on the stack or globally), while a "malloc pointer" is one that has its memory explicitly requested and managed by the programmer on the heap using malloc().
Just Pointer
A "just pointer" is a variable that holds the memory address of another existing variable or data structure.

- Memory Location: The data it points to is usually allocated on the stack (for local variables) or in the static/global data segments.
- Memory Management: The memory is automatically managed by the compiler and the operating system. It is automatically freed when the scope in which it was declared is exited (e.g., when a function returns).
- Example:

```c
int num = 10; // 'num' is on the stack
int\* just_ptr = &num; // 'just_ptr' points to 'num'
// When the function ends, 'num' is automatically freed.
```

## Malloc Pointer

A "malloc pointer" is a pointer that receives the address of a block of memory dynamically allocated from the heap using the malloc() function (or related functions like calloc() or realloc()).

- Memory Location: The data it points to resides in the heap, which is a large pool of memory available for dynamic allocation.
- Memory Management: The memory is not automatically freed. The programmer is responsible for explicitly freeing the allocated memory using the free() function once it is no longer needed.
- Example:

```c
#include <stdlib.h> // Required for malloc and free

int* malloc_ptr;
malloc_ptr = (int*)malloc(sizeof(int)); // Request memory from the heap

if (malloc_ptr != NULL) {
\*malloc_ptr = 20;
// ... use the memory ...
free(malloc_ptr); // Must be manually freed!
malloc_ptr = NULL; // Good practice to avoid dangling pointers
}
```

## Summary of Differences

| Feature      | Just Pointer                            | Malloc Pointer                       |
| ------------ | --------------------------------------- | ------------------------------------ |
| Memory Area  | Stack or global/static                  | Heap                                 |
| Allocation   | Automatic (at compile time/scope entry) | Explicit (using malloc() at runtime) |
| Deallocation | Automatic (when scope ends)             | Explicit (using free())              |
| Lifetime     | Limited to the variable's scope         | Persists until explicitly freed      |
| Flexibility  | Size must be known at compile time      | Size can be determined at runtime    |

> In essence, malloc provides control and flexibility for managing memory beyond a function's scope, which is essential for data structures like linked lists or large buffers whose sizes aren't known beforehand

## Key Takeaways

| Expression   | Meaning                |
| ------------ | ---------------------- |
| `arr + i`    | address of element `i` |
| `&arr[i]`    | address of element `i` |
| `arr[i]`     | value of element `i`   |
| `*(arr + i)` | value of element `i`   |

- arr + i == &arr[i]
- arr[i] ≡ \*(arr + i)
- &arr[i] ≡ arr + i

```c
int arr[5];

printf("%p\n", (void*)(arr + 2));
printf("%p\n", (void*)&arr[2]);
// This two has the same results
// %p expects a void*
// Always cast pointers to (void *) when printing with %p.
```

- int **arr; // arr is a pointer to a pointer to an int
