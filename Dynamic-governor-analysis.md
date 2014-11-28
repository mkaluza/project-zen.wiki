**Note:** this is a very preliminary version to showcase things this can do so far - I intend to add more detailed charts, more detailed analysis and any improvements I made using those results.

Below are sets of three charts

1. time_in_freq* charts show proportions of time cpu spent at each frequency and how it was distributed between foreground app, other apps and how much was idle. This chart type shows how much time governor chose to spend at each freqency.
2. load_in_freq* show the same proportions as time_in_freq, but using actual work cpu did (time*freq) - this chart type better than previous shows how much power was used at each frequency. It's not perfect yet as it doesn't take cpu voltage into account, which can have signifficant influence on power consumption at higher freqs (on my phone each cpu clock tick uses almost twice as much power at 1000MHz as at 100MHz).
3. time_in_freq*_norm charts show distribution between app, background and idle time at each freq regardles of how much time cpu spent there. Those charts are better for measuring governor efficiency at making decisions to lower the frequency.

More things coming...

Screen on

![](http://s25.postimg.org/hx6yghssv/active_multi.jpg)

Screen off

![](http://s25.postimg.org/rvrx2z28f/background_multi.jpg)

With foreground app using cpu

![](http://s25.postimg.org/d2d9i7uhb/foreground_multi.jpg)

With foreground app idle or not found

![](http://s25.postimg.org/kh2lalgcv/nosuspend_multi.jpg)

Governor active state

![](http://s25.postimg.org/ce4ez9vrj/standby_multi.jpg)

Governor standby state

![](http://s25.postimg.org/it819orv3/suspend_multi.jpg)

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