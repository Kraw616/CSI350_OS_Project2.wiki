## First-Fit (FF)

The First-Fit memory management strategy allocates memory to the first hole that can fit the incoming requirement. In a contagious block of memory, the strategy starts looking at the top of memory downwards until it finds the first hole that can fit it, and is placed there (regardless of if it is too big). If the hole is not big enough to fit it, the strategy looks down until it finds one that is. If none is found, then the process and memory scheduling is put on hold. This strategy does not require iterating/searching the whole chunk of memory necessarily, only until an empty hole accommodating enough is found, even if it is too big. 

## Best-Fit (BF)

The Best-Fit memory management strategy allocates memory to the smallest hole possibly while still being able to hold the process being allocated. First, the whole chunk of memory is scanned for holes to get the sizes of all holes present. The minimum, or the smallest hole is chosen to place our process in. This strategy requires iterating/searching through the entire chunk of memory, making it a global operation (and thus perhaps longer, as you'll see in my Results section).   

