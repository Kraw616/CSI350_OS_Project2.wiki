# Welcome to the CSI350 Operating Systems Project #2 wiki!
Author: Jacob Krawitz

## Summary:

This is a simulation of memory management for processes; I.E. scheduling processes only when there is enough memory to accommodate them. 50 processes will come in, and will be first committed to memory before being scheduled onto a processor to get work done. Once a process is done, it is deallocated from memory. In this simulation, dynamic allocation via the OS is used (scenario 1), along with First-Fit using my own implementation, and finally best-fit using my own implementation (scenario 2). Then, we experiment by reducing the size of contiguous memory available from 10MB to 5MB (scenario 3) and then 1MB (scenario 4).



Scenarios:

1. We let the operating system handle memory allocation of the 10mb, using malloc() and free() calls when we need to load or deallocate a process into the system.
 
2. We create our own representation of a contiguous chunk of 10mb of memory. To allocate/deallocate, we define our own versions of malloc() and free() in the methods my_alloc() and my_free(). A first-fit and best-fit strategy is implemented.
 
3. We create our own representation of a contiguous chunk of 5mb of memory. To allocate/deallocate, we define our own versions of malloc() and free() in the methods my_alloc() and my_free(). A first-fit and best-fit strategy is implemented.
 
4. We create our own representation of a contiguous chunk of 1mb of memory. To allocate/deallocate, we define our own versions of malloc() and free() in the methods my_alloc() and my_free(). A first-fit and best-fit strategy is implemented.

Algorithms/Memory Management Strategies:

1. First-Fit (FF)
2. Best-FIT (BF)


## Links:
- [Memory Management Strategies](https://github.com/Kraw616/CSI350_OS_Project2/wiki/Memory-Management-Strategies)
- [Overall Simulator Explanation](https://github.com/Kraw616/CSI350_OS_Project2/wiki/Overall-Simulator-Explanation)
- [Results](https://github.com/Kraw616/CSI350_OS_Project2/wiki/Results)
