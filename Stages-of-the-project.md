### Create an ability to trace current foreground app

It would be best to allow Android itself to point which process is currently foreground and boost it's nice and ionice values, but since my PC is too weak to compile Android framework and I have too little java experience to try to mess with it, therefore I chose to write a kernel module and a little hack.

Android changes oom killer priorities based on the role the process has. Foreground application has oom_adj=0. Tracking those applications is possible by hooking up a notification chain to oom_adj entry handle, and keeping them in stack results in foreground app being usually at the bottom of it. For short periods some other apps are given oom_adj=0 as well, but those periods are short, and since it doesn't change foreground app's setting, stack method filters this jitter away.

### Increase scheduler priority (and optionally IO priority) of foreground app.

It's a simple solution that might give good results in situations where more than one application competes for CPU time. This way foreground app will be more able to use whatever CPU power is currently available. Although Android provides similar facility via a cgroup (with 95% CPU time share), there are a lot of threads in the foreground group - much more than just those of foreground app:

    root@janice:/dev/cpuctl # wc -l tasks apps/tasks apps/bg_non_interactive/tasks
          188 tasks
          365 apps/tasks
          363 apps/bg_non_interactive/tasks
          916 total

### Implement a monitor pipe in app tracking module

When open, the pipe would produce various performance related data that would allow assessment of governor (in)effectiveness in boosting CPU frequency.

### Create variable timer rate and screen off aware governor.

It'll be able to use different set of parameters when in suspend and also limit maximum frequency.

DONE: [[Dynamic governor]]

### Add support for input sensing to the governor

Commonly known as touch boost, but it would include more input events including physical buttons (and hopefully headphones). It'll be based on code from [u8500_hotplug driver](https://github.com/TeamCanjica/Samsung_STE_Kernel/blob/3.0.101/arch/arm/mach-ux500/u8500_hotplug.c) by [@zwliew](https://github.com/zwliew).

It'll allow for relaxed and yet more controlled timer rate. We won't need high timer rate all the time since the governor will be notified the moment frequency boost is needed. Then it can increase timer rate as well to react more quickly to load changes (since we'll be in the interactive part after user input). It'll keep the timer rate higher for a short time after the load drops just in case something more happened, and then it can go into 'idle' rate.

DONE: [[Dynamic governor]]

### Create a foreground app aware governor.

It will base it's decisions not only on total CPU usage but also how much of it comes from foreground app.
Foreground app load will be served more aggressively, while background load in a more conservative way.

This will also allow to refine 'interactive load' even further - now we can react to foreground app generated load in a different way depending on when it happened in relation to last user input. And although this may turn out as useless, it'll still be an interesting experiment to conduct.

### Introduce governor auto tuning and application performance profiles

Having taken some measurements on how each app performs, optimal settings can be calculated by external application (The Master) and fed back into governor as application profile. The governor would then switch profiles based on current foreground application id (i.e. class name - com.goole.maps or uid/gid).

Every application is different. Some are light, and some are CPU intensive, some are bursty and other give  constant load - either low or high (games). Therefore there are no "one size fits all" settings, at least if they are to fit optimally in terms of power consumption.

For even better user experience, those profiles could be shared via some web service - when new app is installed, the Master would download a profile and use is as a base for fine tuning instead of starting with some generic set of values.

Another benefit of auto tuning is that it'll probably do it better than most of us can and it'll save our time. As agent Smith said - _"Never send a human to do machine's job"_ ;)

Of course some "policy" knob would be available for the user to turn, switching the settings between more and less aggressive options (time vs power tradeoff).

### Improve governor algorithm

Current algorithms are very simple (in terms of working principle). Some are simply proportional, other also rely on current CPU state, but mostly that's it. 

However - with the ability to measure time-based load characteristics of every app it is possible to build dynamic models for each of them and calculate appropriate regulator settings. This would use many concepts and methods from [control theory](http://en.wikipedia.org/wiki/Control_theory) - if we treat the CPU as a processing machine that crunches "things" delivered by a tape loader (or many of them), it suddenly can be seen as a dynamic system, and there's a lot of knowledge on how to make those work optimally.

The regulator would be something like discrete PID algorithm, but that is to be decided later.

### Implement a stochastic model (extreme:-)

It'll probably be more of an exercise than a practical implementation, but still it's interesting. Yet now I lack a lot of knowledge to do this...


Next: [[Dynamic governor]]

[[Home]]