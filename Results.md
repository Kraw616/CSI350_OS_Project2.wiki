## Overall Description

Overall, I believe that my results seem fairly consistent with how I imagined the project would go, with a couple of exceptions. As expected, Scenario 1 has a much quicker turnaround time than our own implementation; the system knows how to handle these things, and definitely not through a vector of objects. 

For things that make sense, I think that the fact that Scenario 1 is so much lower than the rest is a good sign. I also think that Scenario 2 having relatively high timing makes sense, especially for BF search, because it is a global search and the whole memory array has to be iterated through to schedule each time. As that array gets smaller, it takes less time to iterate. I also found it consistent in my mind that the amount of "cycles" taken did not vary much between Scenario 1 and Scenario 2, because they had the same amount of memory; but as memory got constrained later on, the amount of cycles increases because it takes longer to get everything done (more waiting due to not enough memory).

As for things that make less sense, I do find it strange sometimes FF took less "cycles" than BF and vice versa (such as the difference in scenario 3 in seed 5 vs seed 7). I would have also expected Scenario 2 to be faster than Scenario 4, because less memory-constrained caused waiting would be incurred. 

I find it interesting that when you look at magnitude difference (as seen in the Graphs section), FF seemed to have a lower magnitude (took less time) than BF. Also, as you go from scenario 2 to scenario 3 to scenario 4, the magnitude of best fit steadily decreases for seed 5. This does seem erroneous (because it should take more time as memory gets more constrainde), but interesting nonetheless. 

## Results

Table (didn't have time to write it):

Visual representation of times taken for each scenario to finish their simulations, grouped by algorithm (FF vs. BF).

| Scenario | Seed | Scheduling Method | Time Elapsed | Total "Cycles" |
| :------: | :--: | :---------------: | :----------: | :------------: |
|    1     |   5  |        malloc     |   605250     |  16950 |
|    2     |   5  |        FF         |   2.65e+7    | 16950 |
|    2     |   5  |        BF         |   1.68e+10   | 16950 |
|    3     |   5  |        FF         |   7.42e+6    | 21350 |
|    3     |   5  |        BF         |   2.10e+9    | 21000 |
|    4     |   5  |        FF         |   5.61e+7    | 30050 |
|    4     |   5  |        BF         |   1.15e+8    | 30600 | 

| Scenario | Seed | Scheduling Method | Time Elapsed | Total "Cycles" |
| :------: | :--: | :---------------: | :----------: | :------------: |
|    1     |   7  |        malloc     |   571750     | 16950 |
|    2     |   7  |        FF         |   2.63e+7    | 16950 | 
|    2     |   7  |        BF         |   1.80e+10   | 16950 | 
|    3     |   7  |        FF         |   8.83e+6    | 20300 |
|    3     |   7  |        BF         |   2.21e+9    | 20600 | 
|    4     |   7  |        FF         |   1.12e+8    | 31650 | 
|    4     |   7  |        BF         |   1.18e+8    | 31150 |

Table 1. Tabular form of the results of elapsed time and total simulated cycles completed for each scenario and implementation. Results are shown for two separate seeds (5 and 7), and are organized by scenario. Note that for each scenario 2 onwards, both First-Fit and Best-Fit were run. 


## Graphs/Visuals & Discussion

Graphs comparing Scenario 1 vs. 2 vs. 3 vs. 4.

Graphs comparing all FF vs. BF scenarios

Graphs comparing FF times based on scenario

Graphs comparing BF times based on scenario


