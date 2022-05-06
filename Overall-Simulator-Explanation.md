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


## Code Organization

The program is split into 2 .h files and 7 .cpp files:

- processes.h

Defines classes (Processor, Process, Slot) used in simulation.

- functions.h

Declares functions shared by all files.

- main.cpp

Main driver code.

- setup.cpp 

Performs operations necessary before simulation (setting up processes, seeding, processors, memory, etc.)

- scenario_1.cpp

Defines the scenario_1 method.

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


- finished


- wait_queue


- mem_wait_queue



- **Vectors** to store processes, processors, and vector of class Slots to mimic contiguous memory block

## Diagrams

Fig 1. Visual representation of code separation/organization of files.

Fig 2. Visual example of FF memory scheduling. 

Fig 3. Visual example of BF memory scheduling. 

 