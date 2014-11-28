**Note:** this is a very preliminary version to showcase things this can do so far - I intend to add more detailed charts, more detailed analysis and any improvements I made using those results.

Below are sets of three charts

1. time_in_freq* charts show proportions of time cpu spent at each frequency and how it was distributed between foreground app, other apps and how much was idle. This chart type shows how much time governor chose to spend at each freqency.
2. load_in_freq* show the same proportions as time_in_freq, but using actual work cpu did (time*freq) - this chart type better than previous shows how much power was used at each frequency. It's not perfect yet as it doesn't take cpu voltage into account, which can have signifficant influence on power consumption at higher freqs (on my phone each cpu clock tick uses almost twice as much power at 1000MHz as at 100MHz).
3. time_in_freq*_norm charts show distribution between app, background and idle time at each freq regardles of how much time cpu spent there. Those charts are better for measuring governor efficiency at making decisions to lower the frequency.

More things coming...

# Some high level statistics

## Screen on vs screen off

``` sql
select suspend, sum(count) as count, sum(time) as time,
    sum(load) as load, sum(energy) as energy 
    from states_distribution group by suspend;
```

suspend|count|time|load|energy
---|---|---|---|---
0|24.0|7.0|30.1|36.5
1|76.1|93.0|69.8|63.5

I must admit I'm a bit surprised by those results. As it turns out, almost 70% of all work done by the cpu is with the screen off. This opens an entirely new field for optimizations - find out what and why is running when user is not using the phone (My usage pattern is that I use the phone rarely). Apart from that we can't do much more, as it's already happening at lowest frequency most of the time (and so with least power penalty).

Power used is a little less than that due to the fact, that most of this work is done at lowest frequency thanks to dynamic governor. However with some other governor (like interactive) this would not be the case and so power consumption would be much higher.

Here's screen off load distribution:

![][screen off cpu]

## Screen on cpu usage

![][screen on cpu]

Let's take a closer look at what's happening when the screen is on:

``` sql
select * from states_distribution_nosuspend;
```

active_mode|foreground_mode|count|time|load|energy
---|---|---|---|---|---
0|0|23.3|48.2|27.0|24.8
0|1|10.9|19.6|16.1|15.4
1|0|38.1|20.6|27.5|27.9
1|1|27.6|11.6|29.5|32.0

From those numbers we can already say a few things about what's happening. 60% of power is used when governor is in active mode - that is immediately after user input. However active mode detection isn't very efficient, as foreground app is actively using cpu only 1/3 of the time governor considers as active.
The good news is that during this 1/3 of active time  more than 50% of active-time power is consumed, which means that only when the fg app is active the frequencies are on average higher.

During standby time the foreground app is active for 27% of time, but at that time 38% of power is consumed. As % of power used is lesser than % of load processed we can assume, that more of this work is happening at lower frequencies, while in active state the frequencies are generally higher.

Here are the charts (all of them done independently for active/standby and fg/bg), which confirm this:

*Active mode*

![][active cpu usage]

*Standby mode*

![][standby cpu usage]

*Foreground app active*

![][foreground cpu usage]

*Foreground app inactive*

![][background cpu usage]

Here are correlated charts:

*Active mode, foreground app active*

![][foreground active cpu usage]

*Active mode, foreground app inactive*

![][background active cpu usage]

From active mode charts it is visible that active mode is too permissive - it should be disabled more aggresively. Another thing visible on the second of charts is input boost at 400MHz - it's clear that it's delay is too long, as cpu spends there more time than we would expect looking at other values.

Another thing visible on normalised chart is that when foreground app is inactive (2nd chart), time spent at each frequency below 1000 is not very efectively used - only 60% average load. On the other hand, when foreground app is active (1st chart), cpu is used quite efficiently - around 80% - yet there is some headroom left which helps avoid lags.

Conclusion here is that active/standby decision algorithm should be improved.

*Standby mode, foreground app active*

![][foreground standby cpu usage]

*Standby mode, foreground app inactive*

![][background Standby cpu usage]

## Conclusons

### Parameter changes

* reduce standby_delay_factor parameter to enter standby mode faster
* reduce input_boost_ms

### Algorithm improvements

One change in algorithm can be introduced - now dynamic governor can't change frequency more than one step at a time. This means that even if load is very low, it'll have to go through every step when reducing frequency instead of setting lowest possible immediately. That causes cpu to stay at higher frequencies longer than necessary and reduces efficiency. Instead, if the load drops below down_threshold, frequency reduction code can calculate lowest possible frequency that can handle this load and go there immediately. It will be implemented after parameters for current algorithm are well tuned (for sake of experiment, not that it matters ;)

A variation of this can also be used in active mode along with sampling_down_threshold parameter - when load is low, but sampling_down_threshold doesn't allow to lower the frequency, the folowing calculation can occur:
let's assume that current load can be handled by frequency that is M steps lower than current, and sampling_down_factor is set to N. Lowering the frequency will happend only if M > N either one step at a time or at most by M-N steps. This modification should reduce power waste caused by sampling_down_factor (to be measured) while retaining most of performance benefits it provides.

As a side efect, it'll make values of sampling_down_factor greater than 2 actually useful.

*Example:* we are at 1000MHz, but current load load can easily be handled at 600MHz - 4 steps lower and sampling_down_factor is set to 2. Therefore we will choose frequency 4-2=2 steps lower, which is 800MHz.

It can of course be generalised to allow non uniform frequency steps distribution by using freq_step parameter.

I don't know if it'll be effective, but I intend to test it :)

### New features

Other things that can be done to improve governor's efficiency:

* detect when foreground app is not using cpu and enter standby mode regardless of cpu load
* increase foreground app's scheduler so it can recieve more cpu time when competing with background apps

but to implement those ideas, another governor will have to be created - [[Foreground governor]]

Next: [[Dynamic governor analysis, take 2]]

[screen on cpu]: http://s25.postimg.org/rpitdmihb/nosuspend_multi.jpg "Screen on cpu usage"
[screen off cpu]: http://s25.postimg.org/qbr6ibj7z/suspend_multi.jpg "Screen off cpu usage"
[foreground cpu usage]: http://s25.postimg.org/3s5qsf95b/foreground_multi.jpg "Cpu usage distribution with foreground app active"
[active cpu usage]: http://s25.postimg.org/dlmy58b9r/active_multi.jpg "Cpu usage in governor active mode"
[standby cpu usage]: http://s25.postimg.org/687k69r7z/standby_multi.jpg "Cpu usage in governor standby mode"
[background cpu usage]: http://s25.postimg.org/v076di8en/background_multi.jpg "Cpu usage when foreground is inactive or undetermined"

[background active cpu usage]: http://s25.postimg.org/xrv1huwb3/background_active_multi.jpg
[background standby cpu usage]: http://s25.postimg.org/e61z7x4i7/background_standby_multi.jpg
[foreground active cpu usage]: http://s25.postimg.org/8kk5hlt73/foreground_active_multi.jpg
[foreground standby cpu usage]: http://s25.postimg.org/bq4r7tbtb/foreground_standby_multi.jpg 