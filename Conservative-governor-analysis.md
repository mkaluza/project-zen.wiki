Modified conservative governor (uses micro accountig if possible instead of jiffies).
Settings:

* up_threshold: 90
* down_threshold: 40
* sampling_rate: 30000

... TODO

Cpu usage (Y) distribution for each frequency (X) in milliseconds(Z) ([link](http://postimg.org/image/cie9g4tjf/full/)):
![](http://s25.postimg.org/fp8szrdzj/cpu_usage_conservative_nosuspend_distribution.png)

and cumulative cpu usage distribution ([explanation here](http://en.wikipedia.org/wiki/Cumulative_distribution_function)) in microseconds ([link](http://postimg.org/image/pwrcc607f/full/))
![](http://s25.postimg.org/aba0s7o9b/cpu_usage_conservative_nosuspend_cumulative.png)