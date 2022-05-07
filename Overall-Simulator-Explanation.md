## Pieces of Functionality

The main functionality presented is as follows:

- Randomly seeds and generates 50 different processes depending on user input
  - Each process is given a random service time, and random memory requirements in a normal distribution with a mean of 200 and standard deviation of 75
  - Max memory allocated to these processes is 10,000kb or 10mb
- Generates 4 processors
- Simulates FIFO scheduling for processes onto processors
- Simulates OS handled memory management
  - Using malloc and free calls (Scenario 1)
- Simulates self-managed memory using a vector of Slot objects and self-implemented my_alloc and my_free methods with different memory management strategies
  - First-Fit (FF)
    - With a memory chunk of 10mb (Scenario 2)
    - With a memory chunk of 5mb (Scenario 3)
    - With a memory chunk of 1mb (Scenario 4)
  - Best-Fit (BF)
    - With a memory chunk of 10mb (Scenario 2)
    - With a memory chunk of 5mb (Scenario 3)
    - With a memory chunk of 1mb (Scenario 4)
- Generates the nanoseconds taken for each implementation for each scenario
- Outputs process information for each implementation, such as:
  - Memory requirement for each process 
  - Service time for each process
  - The ID of each process
- Outputs the total amount of simulated cycles the system took to complete the scenario/implementation

## Code Organization

The program is split into 2 .h files and 7 .cpp files:

- processes.h

Defines classes (Processor, Process, Slot) used in simulation.

- functions.h

Declares functions shared by all files, and includes header comments for all of them.

- main.cpp

Main driver code that runs each scenario and each implementation, records the time taken for each, as well as calls the methods necessary to create and seed processes/processors. Calls appropriate method to create memory of certain sizes, and creates a copy of the process queue for each implementation.

- setup.cpp 

Performs operations necessary before simulation (setting up processes, seeding, processors, memory, etc.)

- scenario_1.cpp

Defines the scenario_1 method, which performs FIFO scheduling for the 50 processes with the operating system handling memory allocation with malloc() and free() calls. 

- scenario_2.cpp

Defines the scenario_2 method, including separate methods for FF and BF implementations of scenario 2 (10mb chunk)

- scenario_3.cpp

Defines the scenario_3 method, including separate methods for FF and BF implementations of scenario 3 (5mb chunk)

- scenario_4.cpp

Defines the scenario_4 method, including separate methods for FF and BF implementations of scenario 3 (5mb chunk)

- functions.cpp

Defines functions used across files, with header comments in functions.h. Notably, includes my_alloc_FF(), my_alloc_BF(), and my_free() method definitions, which replicate their respective memory management strategies, as well as malloc() and free() calls. 

## Data Storage Components

To represent processes and processors, I decided to use objects of the class Process and class Processors respectively. Processes had attributes such as id, service time, memory requirement, and cycles_worked (how many cycles before it is done). Processors stored their id, current process on it, if it had a process, and speed. This was imperative to store information per unique process, and to put them onto an object that will do work on them.

In scenario 2-4, we needed to implement our own representation of memory instead of having our operating system do it. To represent this, I decided to use a vector of slot objects. These slot objects of class Slot only had two attributes: the id of the process currently using it, and if it has a process on it or not (bool). In this way, I could implement my_alloc() by checking if a certain range of slots did not have a process to determine holes, and my_free by just "resetting" slots that have the id of the process we want to deallocate. 

I mainly used the vector data structure in this project:

- process_queue

Held 50 randomly generated processes. This queue was copied for each scenario/implementation so that the processes allocated were the same across all for comparison purposes.

- processor_list

Holds the 4 processors so that we can iterate through all of them at once.

- finished

Stores finished processes. When a process's cycles_worked exceeds its random service time, it is pushed into this queue for later iteration and output of each process and the order they were finished. 


- wait_queue

When a process entered the system but all processors were currently being occupied, processes entered the wait queue until a processor freed up. Processes were only placed into this queue if there was enough memory to allocate to them first; if not, they were placed in the mem_wait_queue.

- mem_wait_queue

If a process entered the system, but memory could not be allocated to them (not enough memory, full memory chunk), they were placed into this queue instead of the typical wait_queue.

- memory

As mentioned previously, self-managed memory/chunks of memory was represented by a vector of Slot objects. This vector was either of size 10,000 (Scenario 2), 5,000 (Scenario 3), or 1,000 (Scenario 4) kB. Each slot would then represent 1 kB, so that a process with a memory requirement of 5 would require 5 slots off the memory vector.


## Diagrams

![Flow diagram (2)](https://user-images.githubusercontent.com/90266389/167236656-e7e73ea9-7d24-4132-9ac1-c712e6611948.png)

Fig 1. Visual representation of code separation/organization as well as general flow of the program. 

The main method starts the program, and the first step that occurs is prompting the user for a seed value, and creating/seeding the random processes and creating the processors. Also called from the main method is the creation of the memory vectors, with sizes depending on the scenario (10mB 2, 5mB 3, 1mB 4). Finally in the main method, a copy of the process queue and memory is created to be passed into each scenario/implementation's method. Each scenario is run, with first the FF implementation followed by the BF implementation one after another. For each scenario/implementation, process information is output, along with how many processes failed due to not being able to be allocated (requirement > size of memory) and the amount of total simulated cycles elapsed. 


 