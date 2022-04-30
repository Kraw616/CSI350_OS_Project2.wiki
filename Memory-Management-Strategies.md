## First-Fit (FF)

First-Fit scheduling allocates memory to the first hole that can fit the incoming requirement. In a contagious block of memory, the strategy starts looking at the top of memory downwards until it finds the first hole that can fit it, and is placed there (regardless of if it is too big). If the hole is not big enough to fit it, the strategy looks down until it finds out that is. If none is found, then the process and memory scheduling is put on hold.

## Best-Fit (BF)

The Best-Fit memory management strategy involves the incoming memory requirement fitting into the smallest hole possible while still fitting it.

