# CPU

## CPUfreq

### Frequency range

As minimum frequency I use 200 MHz because undervolting showed, that frequencies 100-300 MHz reach the same voltage, so there's no point in using 100 MHz. What's more, minimum frequency of 200MHz improves responsivness and wakeup time.

Between 200 MHz and 300 MHz there is a change in ARM OPP (EXTCLK -> 50_OPP), which probably influences power draw a little bit, so I decided to leave minimum frequency at 200MHz.

Maximum frequency I use is 1100MHz, but I'm experimenting with 1200 MHz now. Not that 1100MHz is not enough - I do it for the sake of experiment ;)
Thanks to [turbo boost feature](Dynamic-governor#max_non_oc_freq) of dynamic governor overclock frequencies don't use too much power - cpu runs at those high speeds for only about oc_freq_boost_ms, which is 1500-3000ms with my current settings. But since most 'interactive' operations finish within this limit, it gives the impression of being overclocked all the time ;)

### Dynamic governor:

Read [Dynamic governor manual](Dynamic-governor) if you don't understand some parameters. I know it's not complete yet - I'm working on it...

```yaml
input_boost_freq: 400000
input_boost_ms: 100

power_optimal_freq: 800000
high_freq_sampling_up_factor: 2

sampling_rate: 20000
up_threshold: 95
sampling_down_factor: 2
sampling_down_factor_relax_khz: 300000
down_differential: 5

ignore_nice_load: 1
io_is_busy: 20

max_non_oc_freq: 1000000
oc_freq_boost_ms: 1500

standby_delay_factor: 1
standby_threshold_freq: 100000

standby_sampling_rate: 30000
standby_sampling_up_factor: 5

suspend_max_freq: 600000
suspend_sampling_rate: 50000
suspend_sampling_up_factor: 5
```

## LiveOPP
The best way to save power on higher frequencies is to avoid them when possible :) Dynamic gov does this quite efficiently (~3%), but sometimes you just have to... :) 

### Varm & Vbbx, OC & UV
Undervolting is a complicated subject and beyond scope of this document. My advice is to start with default voltages calculated by liveopp and go down from there. Because of how LiveOPP algorithm currently works there's no point to change Vbbx values for frequencies <= 1000 - you won't get more UV, and you'll only waste power. Fell free to experiment above 1000MHz however ;)

I don't give my voltages here on purpose - they are different for every phone and if you don't know how to oc/uv then go and learn - there's lots of stuff on oc out there. Simple copy/paste will most probably result in an unstable phone... Start with Cocafe's thread, and then use google.

If you experience random reboots during your OC/UV, there's something that might help you. After the phone reboots, dump contents of /proc/last_kmsg somewhere and look for last ```[LiveOPP] (X ->Y) kHz: xxxxxxx``` entry. This will tell you at what frequency cpu probably was when it crashed.
But keep in mind that this might not be because of the cpu (see notes on mali uv below).

## OPP

Since screen driver forces APE and DDR OPP to 50, we don't have to worry that setting either one to 25 will damage performance - it won't. And when screen is off, I don't care anyway.

### APE OPP

I don't use APE100 in liveopp at all - I's responsible mostly for mali performance, and it has control logic of it's own and a touchbooster, and this way I save 10-15mA

OPP | freq [MHz]
----|----
25  | ...-300
50  | 400-...

### DDR OPP

OPP | freq [MHz]
----|----
25  | ...-400
50  | 500-700
100 | 800-...

## GPU

###  Mali boost

I take mali boost feature for what it its - a boost in power at the cost of battery time, so my settings assume that it should only turn on if it's really needed (220) - usually when I start a game or a benchmark. Then it should stay there until we're fairly sure it's not needed anymore (30).
Random jumps to boost_high during normal UI usage shouldn't happen - if they do, increase boost_low idx.

```yaml
mali_boost_delay: 2000

mali_boost_low:
DOWNthreshold: 30
DVFS idx: 0
frequency: 192000 kHz
Vape: 1062500 uV

mali_boost_high:
UPthreshold: 220
DVFS idx: 9
frequency: 480000 kHz
Vape: 1225000 uV
```

Remember that thresholds must satisfy (with some margin if possible) the following condition in order to avoid oscilations

    up_thr > down_thr * freq_high / freq_low

which for my case is

    220 > 30*480/192 = 75

### Mali module params

Because with my settings mali operates at half it's original frequency, I changed thresholds to more aggressive

```yaml
mali_utilization_high_to_low: 32
mali_utilization_low_to_high: 128
```

This can be done quite often as utilization measurement code is very lightweight. Some more elaborate algorithm for this shold maybe be implemented, but it works fine for me now.

```yaml
mali_utilization_sampling_rate: 300
```

Other settings are default

```yaml
mali_debug_level: 0
mali_l2_max_reads: 28
mali_mem: mali_oskmem_allocorder: 8
mali_pm_sampling_rate: 1000
pre_allocated_memory_size_max: 16777216
```

### Mali voltage

The last part is mali undervolting. Currently I use the following voltages, although this is not final. Beware of setting either of them too low as there seem to be other things powered by it than just GPU core. My current advice is not to touch Vape_50_opp at all and don't go below it in dvfs either (and better stay a bit above).
Although undervolting while gpu was stressed reached as low as 0x14, a sometimes had random reboot for no particular reason and quite often when turning on mobile data, especially with gps.
So when undervolting gpu, turn on mobile data as well (and disable wifi - obviousy). And don't touch gpu until you are 101% sure your cpu oc/uv is rock stable (that is, wait a week or two) - otherwise when the phone crashes, you won't be able tell why

mali_dvfs_config:

 idx |  freq  |rawfreq |   clkpll   | Vape    | Vraw
-----|--------|--------|------------|---------|-----
   0 | 192000 | 192000 | 0x0101010a | 1062500 | 0x1d
   5 | 399360 | 399360 | 0x01050168 | 1175000 | 0x20
   9 | 480000 | 480000 | 0x01020132 | 1225000 | 0x23
  15 | 600000 | 600000 | 0x0104017d | 1325000 | 0x31


```yaml
mali_gpu_vape_50_opp: 1000000 uV - 0x18
```

### Touchboost

The principle here is the same as with cpu boost - most screen 'action' usually happens after user touches it, so we boost only APE using touchscreen driver.

There is a reason why there are two places where input boost is implemented - I wanted Dynamic gov to be platform independet, so I couldn't add APE requirements there. On the other hand, I didn't want to leave cpu boost to touchscreen driver as it isn't aware of any other input, and I wanted buttons to be monitored as well to speed up wakeup from suspend.

Touchboost delay should be set slightly longer than mali_utilization_sampling_rate, so that one sampling rate period can pass before boost expires - this way mali OPP logic can decide if it needs higher OPP to satisfy the load or not and if it does, it will increase it's own APE requirement before touchboost goes off.

```yaml
touchboost_on: on
touchboost_ddr: 0
touchboost_ape: 1
touchboost_delay: 400
touchboost_freq: 100000
```
