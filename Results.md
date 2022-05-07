## Overall Description

Overall, I believe that my results seem fairly consistent with how I imagined the project would go, with a couple of exceptions. As expected, Scenario 1 has a much quicker turnaround time than our own implementation; the system knows how to handle these things, and definitely not through a vector of objects. 

For things that make sense, I think that the fact that Scenario 1 is so much lower than the rest is a good sign. I also think that Scenario 2 having relatively high timing makes sense, especially for BF search, because it is a global search and the whole memory array has to be iterated through to schedule each time. As that array gets smaller, it takes less time to iterate. I also found it consistent in my mind that the amount of "cycles" taken did not vary much between Scenario 1 and Scenario 2, because they had the same amount of memory; but as memory got constrained later on, the amount of cycles increases because it takes longer to get everything done (more waiting due to not enough memory).

As for things that make less sense, I do find it strange sometimes FF took less "cycles" than BF and vice versa (such as the difference in scenario 3 in seed 5 vs seed 7). I would have also expected Scenario 2 to be faster than Scenario 4, because less memory-constrained caused waiting would be incurred. 

I find it interesting that when you look at magnitude difference (as seen in the Graphs section), FF seemed to have a lower magnitude (took less time) than BF. Also, as you go from scenario 2 to scenario 3 to scenario 4, the magnitude of best fit steadily decreases for seed 5. This does seem erroneous (because it should take more time as memory gets more constrainde), but interesting nonetheless. 

**Note** - It seems like there is a bug in the program that causes the same processes to show up multiple times in the finished queue, but unfortunately I did not have time to fix it. Note that process order comparisons are emitted due to this error. This obviously may conflate the numbers I got a little bit!

## Results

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

1. 
<img width="360" alt="image" src="https://user-images.githubusercontent.com/90266389/167236265-c4d2fc9e-846d-41cc-9e8d-7abdf21bff2d.png">

Fig 1. Graphical Comparison of the tabular results shown previously; time elapsed versus scenario/implementation. Note that FF = First-Fit, and BF = Best-Fit.

I think it's interesting to graph it with the raw numbers, since you can see just how much of a difference in time it really is. Obviously, the scenarios/implementations that did not reach the e+9 magnitude are not visible on the graph, with Scenario 2 BF search taking the longest. Again, this makes sense to me because Best-First search is global; the whole 10mB memory array had to be iterated through every time a process had to be scheduled. Obviously, this particular graph is not immensely helpful. 

2. 
<img width="360" alt="image" src="https://user-images.githubusercontent.com/90266389/167236283-4a351dcc-d644-4d38-89c0-c8bf07f79dd6.png">

Fig 2. Magnitude (e+?) of each scenario/implementation graphically shown. Using magnitudes instead of raw numbers, you can start to see patterns emerging.

Since the previous graph was almost unreadable, I decided to graph the numbers based on their magnitude (times 10 to the power of what number), in an attempt to "normalize" and better visualize the data. Here, you can start to see visual patterns emerge, such as Scenario 1 having a much lower magnitude than the other scenarios. You can also note the clear difference between BF strategies and FF strategies, and within these strategies you can see the numbers vary by scenario, i.e. BF time decreases as you increase scenario and decrease memory.  

3. 
<img width="361" alt="image" src="https://user-images.githubusercontent.com/90266389/167236291-29df8aa7-3541-4d1d-a66f-808873cc1c0e.png">

Fig 3. Side-by-side comparison of FF and BF strategy elapsed time magnitudes based on scenario. Same as Fig. 2, just putting BF bars together and FF bars together. 

Here, the differences between BF and FF strategies are more heavily illuminated (BF taking longer than FF). You can also more clearly see the time taken varying as you decrease memory. For some reason, time decreased as memory decreased with BF, which makes sense because there is less memory to iterate through, but shouldn't there be more waiting due to memory constraints? You can also note no clear pattern with FF strategies. 



