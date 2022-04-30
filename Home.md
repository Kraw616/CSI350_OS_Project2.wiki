# Welcome to the CSI350 Operating Systems Project #2 wiki!
Author: Jacob Krawitz

## Summary:

This is a simulation of memory management for processes; I.E. scheduling processes only when there is enough memory to accommodate them. 50 processes will come in, and will be first committed to memory before being scheduled onto a processor to get work done. Once a process is done, it is deallocated from memory. In this simulation, dynamic allocation via the OS is used (scenario 1), along with First-Fit using my own implementation, and finally best-fit using my own implementation (scenario 2). Then, we experiment by reducing the size of contiguous memory available from 10MB to 5MB (scenario 3) and then 1MB (scenario 4).



Scenarios:

1. Memory allocation of the 10MB will be handled by your operating system. You will need to use the C++ 
malloc() and free() calls to dynamically allocate and deallocate memory for your processes. Keep in mind 
that malloc() allocates memory in terms of bytes, so you will need to make sure you take that into 
consideration when specifying the number of kilobytes a process requires. Measure the total real time, in 
nanoseconds, that it takes for your simulation to complete (i.e. from the first process entering the system until 
the last process completes). 
 
2. Implement either First-fit or Next-fit AND either Best-fit or Worst-fit. Your implementations will need to provide 
my_alloc() and my_free() functions that allocate and deallocate memory from the contiguous 10MB. Your 
implementation will thus need to keep track of allocated memory and holes to allocate memory appropriately 
and efficiently to the processes. Measure the total real time, in nanoseconds, that it takes for your simulation to 
complete (i.e. from the first process entering the system until the last process completes). 
 
3. Using the same memory management implementations from scenario 2, and the same processes from scenarios 
1 and 2, assume that your system only has 5MB of total memory. If a process arrives but cannot be loaded into 
memory it should be placed in a separate queue to wait until memory becomes available. Further, if a process 
requires more memory than the total system memory then it is rejected and you should make a note of this. 
Measure the total real time, in nanoseconds, that it takes for your simulation to complete (i.e. from the first 
process entering the system until the last process completes). 
 
4.  Repeated scenario 3, but now assume that your system only has 1MB of total memory. Measure the total real 
time, in nanoseconds, that it takes for your simulation to complete (i.e. from the first process entering the 
system until the last process completes). 

Algorithms:

1. First-Fit (FF)
2. Best-FIT (BF)


## Links:
- [Memory Management Strategies](https://github.com/Kraw616/CSI350_OS_Project2/wiki/Memory-Management-Strategies)
- [Overall Simulator Explanation](https://github.com/Kraw616/CSI350_OS_Project2/wiki/Overall-Simulator-Explanation)
- [Results](https://github.com/Kraw616/CSI350_OS_Project2/wiki/Results)
