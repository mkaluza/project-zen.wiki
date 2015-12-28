# Profiles

Here are example sets of parameters that correspond to power profiles. These are specific to [this Galaxy S Advance kernel](https://github.com/mkaluza/Samsung_STE_Kernel), but the important thing here is frequency range and spacing: 100-1000/100 normal and 1000-1250/50 overclocked, nevertheless they should give you a hint on how to set it for your phone.

### Profiles without overclocking
Parameter name/profile name| Powersave | Balanced | Performance
---|---|---|---
input_boost_freq | 400000 | 600000 | 800000
input_boost_ms | 100 | 200 | 300
power_optimal_freq | 700000 | 800000 | 0
high_freq_sampling_up_factor | 2 | 2 | 2
**All modes** | | |
up_threshold | 95 | 80 | 40
down_differential | 5 | 5 | 10
ignore_nice_load | 1 | 1 | 0
io_is_busy | 10 | 20 | 1
**Active mode** | | | 
sampling_rate | 40000 | 30000 | 20000
sampling_down_factor | 1 | 2 | 3
sampling_down_factor_relax_khz | 400000 | 400000 | 400000
standby_delay_factor | 1 | 1 | 3
standby_threshold_freq | 200000 | 200000 | 200000
max_non_oc_freq | 900 | 1000 | 0
oc_freq_boost_ms | 2000 | 0 | 0
**Standby mode** | | |
standby_sampling_rate | 50000 | 40000 | 30000
standby_sampling_up_factor | 5 | 4 | 3
**Suspend mode** | | | 
suspend_sampling_rate | 60000 | 50000 | 40000
suspend_sampling_up_factor | 6 | 5 | 4
suspend_max_freq | 600000 | 800000 | 800000

# Parameters explained

<dl>
	<dt>input_boost_freq, input_boost_ms</dt>
	<dd>Minimal frequency that will be forced after detecting some user input and time in milliseconds that this frequency will be forced</dd>

	<dt>power_optimal_freq</dt>
	<dd>Frequency above which power usage increase is significantly bigger than speed increase. A good hint might be the frequency OEM call powersaving mode (if they have such a thing).
Use when enforcing frequency limits.  
<br>See also: <a href="#frequency-limits-calculation-based-on-settings">frequency limits</a>
</dd>

	<dt>high_freq_sampling_up_factor<dt>
	<dd>Sampling up factor value that is used when going above power_optimal_freq</dd>

	<dt>up_threshold</dt>
	<dd>A percentage of CPU usage above which the governor starts to consider going to a higher frequency</dd>
	<dt>down_differential</dt>
	<dd>Value used when calculating **down_threshold** for reducing frequency. It says how much below up_threshold CPU load should be after a frequency decrease.
<pre>down_threshold = (up_threshold-down_differential)*freq_lo/freq_cur.</pre>
<p>
This value is different for each frequency and also depends on frequency one step lower. For 900/1000 MHz it'll be (90-10)*900/1000=72, but for 100/200 it'll be (90-10)*100/200=40! Calculating it this way avoids unnecessary down and up frequency switching (at lower frequencies - or staying too long at higher frequencies) that occurs when down_threshold is a constant value.
	</p></dd>
<a name=max_non_oc_freq></a>
	<dt>max_non_oc_freq<dt>
	<dd>Maximum frequency that you want to consider as normal, long time operating frequency. This is usually the maximum frequency from before overclock.
<br>See also: <a href="#frequency-limits-calculation-based-on-settings">frequency limits</a>
</dd>

	<dt>oc_freq_boost_ms</dt>
	<dd>A limit for how long CPU will be allowed to stay above <b>max_non_oc_freq</b>. 
Actually this is a workload limit, not time limit. 
Based on this parameter value workload limit is calculated as <pre>workload_limit = (max_freq - max_non_oc_freq) * number_of_cores * oc_freq_boost_ms</pre>
<p>
This means that if CPU is not 100% for all cores or at maximum freq, it can stay there longer than <b>oc_freq_boost_ms</b>. 
The <code>workload_limit</code> remaining is reset at every user input.
</p><p>
The other thing is that this value actually sets two limits. Once the workload_limit value is 'used', <b>max_non_oc_freq</b> becomes <a href="#soft-vs-hard-limit">soft limit</a>.
After another workload_limit amount of workload is used, <b>max_non_oc_freq</b> becomes a <a href="#soft-vs-hard-limit">hard limit</a> and CPU frequency is reduced regardless of CPU load.
</p><p>
The purpose of those two parameters is to enable the use of OC'ed frequencies while preventing excessive power usage. Setting <b>oc_freq_boost_ms</b> to something around 1000ms will make the phone behave as if it was overclocked for most operations (it'll make it 'snappier'), but will prevent some long running CPU intensive tasks from using too much battery. Of course it can be disabled by setting it to 0 and there will be no time limit on using oc freqs as long as the governor is in active mode.
</p>
</dd>
	<dt>standby_delay_factor</dt>
	<dd>number of timer ticks that governor will wait after reaching low enough frequency before entering standby mode.
	<dt>standby_threshold_freq</dt>
	<dd>frequency above current policy->min down from which a standby counter starts countdown. If 0, standby counter will count only when current frequency is at it's minimal value.
	Setting it to a non zero value (i.e. 100000 will mean that standby mode may be activated already at policy->min+100000 and below) may improve battery life (gov will switch to standby mode earlier) at little to no performance penalty.
	</dd>
</dl>

## Frequency limits calculation based on settings

Depending on if and how **power_optimal_freq**, **max_non_oc_freq**, **oc_freq_boost_ms** and **suspend_max_freq** parameters are set, certain limits are enforced on maximum frequency depending on mode of operation.

### Soft vs hard limit

Here by soft limit I mean a limit that when set, won't allow the frequency to increase above it but it won't immediately reduce it even if it's greater - it'll just stay there until it's reduced by normal governor algorithms. 

Hard limit means that when it's set and the frequency is higher than the limit, it'll be immediately reduced to obey the limit.

### Limits calculation

While the algorithm may seem a bit complicated, the principle behind it is simple - let 'normal' frequency from 'higher' mode be a soft limit of 'lower' mode, and a soft limit from 'higher' mode be a hard limit in 'lower' mode.
Hopefully parameter names and their descriptions are meaningful enough (they say what you get by setting it, not how it works).

### Limits table

Since the method of choosing limits is quite complicated, here's a table showing what happens when depending on which settings are set.
The complexity is a result of taking into account every possible (reasonable) combination of parameters. It's more of a technical doc than a user guide - you should not need to read this in order to use the gov

|   |                    |   |   |   |   |   |   |   | ? |   |   |   |   |
|---|--------------------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | suspend_max_freq   |   | + |   |   |   | + | + | + |   |   | + | + |
| 2 | power_optimal_freq |   |   | + |   |   | + |   |   | + | + | + | + |
| 3 | max_non_oc_freq    |   |   |   | + | + |   | + | + | + | + | + | + |
|   | oc_freq_boost_ms   |   |   |   |   | + |   |   | + |   | + |   | + |
|   | **standby limit**  | - | - | 2 | 3 | 3 | 2 | 3 | 3 | ? | 2 | 3 | 2 |
| |**suspend soft limit**| - | - | - | - | - | 1 | 1 | - | 2 | - | 1 | 1 |
| |**suspendhard limit** | - | 1 | 2 | 3 | 3 | 2 | 3 | 1 | 2 | 2 | 2 | 2 |


**Important** - before reading on I suggest reading at least [[Introduction]] and [[Assumptions]], because few concepts that this governor is based on are explained there.

Dynamic governor has been written specifically for Android system and is loosly based on conservative governor in that it changes frequencies one step at a time, but here similarities end. Most appropriate name for it would be "interactive", but it is already taken... It is aware of user input and if screen is on or off (early suspend).

### Terms used

* **timer tick**, or just **tick** - internal governor's timer, not system timer.
* **workload** - amount of work cpu has to do (think - number of cpu clock cycles needed to do the work). workload = freq*load*time
* **down_threshold** - internal, calculated variable used when making decision to lower the frequency that is calculated as follows: "below what load do we need to be, so that when we decrease freq one step lower, the load would be down_differential below up_threshold. down_threshold = (up_threshold-down_differential)*freq_lo/freq_cur. This value is different for each frequency and also depends on frequency one step lower. For 900/1000 MHz it'll be (90-10)*900/1000=72, but for 100/200 it'll be (90-10)*100/200=40! Calculating it this way avoids unnecessary down and up frequency switching (at lower frequencies - or staying too long at higher frequencies) that occurs when down_threshold is a constant value.

## Modes of operation and variable timer rate

At every timer tick CPU load is checked and if it qualifies for either frequency increase or decrease, either appropriate counter (up or down) is incremented or action is taken immediately (depending on mode's preference). If the counter is used, the action is actually taken only when it reaches the value of appropriate *factor parameter. However, if at any timer tick the load won't qualify for the same criterion any more, the counter is reset and everything starts over.

**Example**

Assume we are in active mode, sampling_down_factor is 3, and calculated down threshold is 70. This means cpu load must be lower than 70% 3 times in a row to lower the frequency. If at tick the load rises above 70% then counter is set to 0 and again load has to stay below 70% for 3 ticks to lower the freq. However if at any tick CPU load goes above up_threshold, frequency will be increased immediately. Standby and suspend modes work in an opposite way (use counter to increase, but decrease immediately).

Dynamic governor runs in one of three states depending on what user is currently doing:

### active (interactive) state

Active state is triggered by user input (received from input kernel subsystem) via touchscreen or any button. In this mode it uses **sampling_rate** for timer delay and **sampling_down_factor**.

The mode has a preference for higher frequencies due to **sampling_down_factor** parameter being used when selecting lower frequency. Frequency increase can happen every timer tick, frequency decrease however
will only happen if load stays below down_threshold for **sampling_down_factor** ticks in a row.

Also **io_is_busy** is valid only for active mode. It functions as follows:

* setting it to 0 or 1 makes it behave as a flag - either io wait time is considered busy or not
* setting it to value between 2 and 99 makes it behave as an upper limit to how much of io load is to be considered busy.
When used in this mode, it provides a kind of bonus CPU boost due to i/o.  
    For example, if CPU load is 75% user and 20% i/o and io_is_busy=15, then resulting load seen by the governor will be 75+min(20,15)=90.  
    This option should be treated as a performance mode option, not powersave option.

### standby (non-interactive) state

If in active state frequency reaches minimal value, then following things happen:

1. Timer rate is set to the value of **standby_sampling_rate** parameter and a standby counter starts to count ticks.
2. If it reaches the value of **standby_delay_factor**, standby mode is activated. In this mode **sampling_down_factor** is not used anymore. Instead **standby_sampling_up_factor** is used. This means that this mode has a preference for lower frequencies, as it can lower the frequency every timer tick, but it will increase it only if load stays above **up_threshold** for **standby_sampling_up_factor** ticks in a row.

If frequency rises above minimal before **standby_delay_factor** ticks have passed, the counter is reset, but timer rate is not restored (TODO it's probably too complicated).

Once standby mode is activated, governor won't go to active state unless user input is detected.

### suspend (screen off) state

This state is entered when the screen turns off and is similar to standby state, but uses __suspend_*__  set of parameters.
It allows to limit maximum frequency using **suspend_max_freq** to avoid entering inefficient power levels. The limit shouldn't be set too low - value of 50%-80% of maximum (non-overclocked) frequency is recommended. 
When leaving suspend state, frequency is set to maximum and active state is entered.

## Input boost

Governor is input-aware and so once input is detected it can set frequency to **input_boost_freq**, if it is currently lower, and keep it at least this high for **input_boost_ms** milliseconds. After that normal operation (in active state) is resumed - any frequency changes will happen starting from at least **input_boost_freq**, not previous, unboosted freq. Frequency can be increased any time and lowered below **input_boost_freq** only when **input_boost_ms** has passed from last input event. Recommended value for **input_boost_freq** is between 1/3 and 2/3 of maximum (non-overclocked) frequency.

## Aggressive and non-aggressive settings

Each states' frequency preference (high freq for active and low freq for standby/suspend) is enforced more or less aggressively depending on settings as follows:

* higher sampling_*_factor is more aggressive, as the load has to stay within the limit for more timer ticks to trigger frequency increase/decrease, otherwise the delay counter is reset
* lower timer rate is more aggressive, as there is less averaging and a shorter period of time below or above respective threshold (up or down) can reset the delay counter. Moreover, the frequency in direction not protected by sampling*factor will be changed faster.

Therefore more aggressive settings for active mode will result in more performance/less power saving, and more aggressive settings for standby/suspend mode will result in less performance/more power saving.

Other settings that influence power/performance balance regardless of current mode:

* higher **up_threshold** is more power saving - recommended values are 85-97,
* higher **down_differential** is less power saving as it results in lower down_threshold values - recommended 5-15,
* setting **ignore_nice_load** to 1 (ignore only in standby) is more power saving - if the process is marked as nice (not performance critical), there's no need to consume more power to run it faster. Setting **ignore_nice_load** to 2 (ignore always) is even more power saving, but can sometimes hurt interactivity. In suspend nice load is always ignored. See [this commit](https://github.com/mkaluza/project-zen/commit/9b682fcb38f0f154072b86f3a71e1be9dbe36c2a) for more details,
* **io_is_busy** - see _active mode_ section for the description how it works. any setting except 0 is less power saving and can sometimes provide more performance
* **sampling_down_factor_relax** TODO


Next: [[Foreground governor]]
