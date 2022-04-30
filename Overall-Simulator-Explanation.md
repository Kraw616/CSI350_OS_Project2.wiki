## Pieces of Functionality



## Code Organization

The program is split into 2 .h files and 5 .cpp files:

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

Defines the scenario_2 method.

- functions.cpp

Defines functions used across files. Notably, includes my_alloc and my_free method definitions.

## Data Storage Components

- **Vectors** to store processes, processors, and vector of class Slots to mimic contiguous memory block

## Diagrams

Fig 1. Visual representation of code separation/organization of files.

Fig 2. Visual example of FF memory scheduling. 

Fig 3. Visual example of BF memory scheduling. 

 