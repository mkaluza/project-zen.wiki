**Note:** this is a very preliminary version to showcase things this can do so far - I intend to add more detailed charts, more detailed analysis and any improvements I made using those results.

Below are sets of three charts

1. time_in_freq* charts show proportions of time cpu spent at each frequency and how it was distributed between foreground app, other apps and how much was idle. This chart type shows how much time governor chose to spend at each freqency.
2. load_in_freq* show the same proportions as time_in_freq, but using actual work cpu did (time*freq) - this chart type better than previous shows how much power was used at each frequency. It's not perfect yet as it doesn't take cpu voltage into account, which can have signifficant influence on power consumption at higher freqs (on my phone each cpu clock tick uses almost twice as much power at 1000MHz as at 100MHz).
3. time_in_freq*_norm charts show distribution between app, background and idle time at each freq regardles of how much time cpu spent there. Those charts are better for measuring governor efficiency at making decisions to lower the frequency.

More things coming...

# Some high level statistics

## Screen on vs screen off

``` sql
select suspend, sum(count) as count, sum(time) as time, sum(load) as load, sum(energy) as energy 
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

Here are the charts (all of them done independently for active/standby and fg/bg):


Screen on

[screen on cpu]: http://s25.postimg.org/rpitdmihb/nosuspend_multi.jpg "Screen on cpu usage"

With foreground app using cpu

![](http://s25.postimg.org/3s5qsf95b/foreground_multi.jpg)

Governor active state

![](http://s25.postimg.org/dlmy58b9r/active_multi.jpg)

Governor standby state

![](http://s25.postimg.org/687k69r7z/standby_multi.jpg)

With foreground app idle or not found

![](http://s25.postimg.org/v076di8en/background_multi.jpg)

Screen off

[screen off cpu]: http://s25.postimg.org/qbr6ibj7z/suspend_multi.jpg "Screen off cpu usage"

### Large charts

Screen on

![](http://s25.postimg.org/6d6o8pklr/time_in_freq_and_efficiency_nosuspend.jpg)
![](http://s25.postimg.org/kxnr3jfkf/load_in_freq_and_efficiency_nosuspend.jpg)
![](http://s25.postimg.org/4ms8kysgf/time_in_freq_and_efficiency_nosuspend_norm.jpg)

Screen off

![](http://s25.postimg.org/qoiiv0cy7/time_in_freq_and_efficiency_suspend.jpg)
![](http://s25.postimg.org/c56sfuufj/load_in_freq_and_efficiency_suspend.jpg)
![](http://s25.postimg.org/hja6159jj/time_in_freq_and_efficiency_suspend_norm.jpg)

With foreground app using cpu

![](http://s25.postimg.org/x8gpnm1lb/time_in_freq_and_efficiency_foreground.jpg)
![](http://s25.postimg.org/7fc9die1b/load_in_freq_and_efficiency_foreground.jpg)
![](http://s25.postimg.org/ufni3l18v/time_in_freq_and_efficiency_foreground_norm.jpg)

With foreground app idle or not found

![](http://s25.postimg.org/hkfigtlzj/time_in_freq_and_efficiency_background.jpg)
![](http://s25.postimg.org/ho4qjc233/load_in_freq_and_efficiency_background.jpg)
![](http://s25.postimg.org/gjf9rp4zz/time_in_freq_and_efficiency_background_norm.jpg)

Governor active state

![](http://s25.postimg.org/a36b1lwgf/time_in_freq_and_efficiency_active.jpg)
![](http://s25.postimg.org/s9olvc8en/load_in_freq_and_efficiency_active.jpg)
![](http://s25.postimg.org/fdb9swgpb/time_in_freq_and_efficiency_active_norm.jpg)

Governor standby state

![](http://s25.postimg.org/6fv59adn3/time_in_freq_and_efficiency_standby.jpg)
![](http://s25.postimg.org/62z5pd5zj/load_in_freq_and_efficiency_standby.jpg)
![](http://s25.postimg.org/8a7zr10nj/time_in_freq_and_efficiency_standby_norm.jpg)