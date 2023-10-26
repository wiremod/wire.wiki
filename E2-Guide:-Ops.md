## What are ops?
*Ops* are E2's main method of limiting its performance cost. Every single action in E2 is assigned an op cost, ranging from fractions to hundreds. Ops provide a simple way to track performance in a way that is the same for every user: as long as you stay under the quota, your E2 chip will run on every server you visit. When you reach the *op quota*, the maximum limit of ops you can have at any moment, your chip will halt and error. *Generally speaking*, a chip with a lower op cost is more efficient than a chip with a higher op cost.

> [!NOTE]
> Op costs are subject to change. Some op costs do not reflect the performance of functions accurately.

<!-- This paragraph needs work.  If this information is inaccurate, please fix it and let me know! -->
There are three op quotas used by E2; soft quota, hard quota, and tick quota. Soft quota is measured as a smoothed amount of ops over an indefinite period of time. Hard quota is similar to soft quota, but over a greater period of time. Tick quota is the maximum number of ops you can use over a single tick. For the most part, the differences of these quotas aren't very significant to know as you'll mostly only be working around the soft quota and tick quota. By default, quotas are `10,000`, `100,000`, and `25,000` for soft, hard, and tick quota respectively.

### Why ops?
Ops have been decided as the simplest and most efficient solution to ensure players don't crash servers with expensive E2 chips. The main benefits of ops are that they are consistent, so two servers with similar quotas can run the same chips, and that they are lightweight, being only a number that's incremented as opposed to CPU time benchmarking which varies greatly depending on outside factors. Additionally, ops provide a built-in method to openly discourage using certain functions, such as deprecated or inefficient functions.

## Avoiding op quotas
The easiest way to avoid reaching op quotas is to write efficient code. Usually this is in more obvious forms such as using `foreach` instead of `for` and avoiding redundant expressions, but sometimes it may take some ingenuity and scouring of the E2Helper or Wiki to find more efficient methods of accomplishing a task. Alternatively, you can use the functions `perf()` or `perf(n)` in your code to query if your chip has reached a percentage of the op quota.

```ruby
I = 0
while(perf(80)) { # Runs the loop until the chip reaches 80% quota usage
   I++
}
print(I)
```

By combining `perf()` with timers, you can use it to split a loop among multiple executions.

```ruby
if(clk("iter")) {
    for(I = Index, Max) { # Note with some ingenuity you can also use foreach with perf.
        Index++ # Some persistent variable Index to track position.
        if(perf()) {
            # ... code
        } else { break }
    }
    if(Index != Max) {
        timer("iter", tickInterval()*1000)
    } else { 
        # Trigger some signal/timer to indicate the loop is finished
    }
}
```