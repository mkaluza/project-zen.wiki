Dynamic governor has been written specifically for Android system and is loosly based on conservative governor in that it changes frequencies one step at a time, but here similarities end. Most appropriate name for it would be "interactive", but it is already taken... It is aware of user input and if screen is on or off (early suspend).

By timer tick, or just tick I mean internal governor's timer, not system timer.

## Modes of operation and variable timer rate

At every timer tick cpu load is checked and if it qualifies for either frequency increase or decrease, appropriate counter is incremented (up or down). When the counter reaches the value of one of *factor parameters, the action is actually taken. However, if at any timer tick the load won't qualify for the same criterion any more, the counter is reset.

**Example**

Assume sampling_down_factor is 3, and calculated down threshold (more on that lated) is 80, cpu load must be lower than 80% 3 times in a row to lower the frequency. If at tick the load rises above 80% then counter is set to 0 and again load has to stay below 80% for 3 ticks to lower the freq.

Dynamic governor runs in one of three states depending on what user is currently doing

### active (interactive) state

Active state is triggered by user input (recieved from input kernel subsystem) via touchscreen or any button. In this mode it uses **sampling_rate** for timer delay and **sampling_down_factor**.

The mode has a preference for higher frequencies due to **sampling_down_factor** parameter being used when selecting lower frequency. Frequency increase can happen every timer tick, frequency decrease however
will only happend if load stays below down_threshold for **sampling_down_factor** ticks in a row.

### standby (non-interactive) state

If frequency reaches lowest possible value, then following things happen:

1. Timer rate is set to the value of standby_sampling_rate parameter and a standby counter starts to count ticks.
2. If it reaches the value of standby_delay_factor, standby mode is activated. In this mode sampling_down_factor is not used anymore. Instead **standby_sampling_up_factor** is used. This means that this mode has a preference for lower frequencies, as it can lower the frequency every timer tick, but it will increase it only if load stays above up_threshold for **standby_sampling_up_factor** ticks in a row.

### suspend (screen off) state

This state is entered when the screen turns off and is similar to standby state, but uses **suspend_* ** set of parameters.
It allows to limit maximum frequency to avoid entering inefficient power levels. The limit shouldn't be set too low - values of 50%-80% of maximum (non-overclocked) freqency are recommended. 
When leaving suspend state, frequency is boosted to maximum and active state is entered.

## Input boost

Governor is input sensitive and so is able to boost frequency to **input_boost_freq** for at least **input_boost_ms** milliseconds. After that normal operation (in active state) is resumed - any frequency changes will happen starting from **input_boost_freq**, not previous, unboosted freq. Frequency can be increased any time and lowered only when **input_boost_ms** has passed from last input event.