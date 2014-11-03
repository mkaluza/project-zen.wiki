### 1. Create an ability to trace current foreground app

It would be best to allow Android itself to point which process is currently foreground and boost it's nice and ionice values, I have too weak machine to compile Android framework and too little java experience to try to mess with it, therefore I chose to write a kernel module with a little hack.
Andoid changes oom killer priorities based on the role the process has. Foreground application has oom_adj=0. Tracking those applications is possible by hooking up a notification chain to oom_adj entry handle, and keeping them in stack results in foreground app being usually at the bottom of it. For short periods some other apps are given oom_adj=0 as well, but those periods are short, and since it doesn't change foreground app's setting, stack method filters this jitter away.

### 2. Increase scheduler priority (and optionally io priority) of foreground app.

It's a simple solution that might give good results in situations where more than one application competes for cpu time. This way foreground app will be more able to use whatever cpu power is currently available. Although Android provides similar facility via a cgroup (with 95% cpu time share), there are a lot of threads in the foreground group - much more than just those of foreground app:

    root@janice:/dev/cpuctl # wc -l tasks apps/tasks apps/bg_non_interactive/tasks
          188 tasks
          365 apps/tasks
          363 apps/bg_non_interactive/tasks
          916 total

### 3. Create a foreground app aware governor.

It will base it's decisions not only on total cpu usage but also how much of it comes from foreground app.

### 4. Add support for input sensing to the governor

Commonly known as touch boost, but it would include more input events including physical buttons (and hopefully headphones). It'll be based on code by @zwliew from [u8500_hotplug driver](https://github.com/TeamCanjica/Samsung_STE_Kernel/blob/3.0.101/arch/arm/mach-ux500/u8500_hotplug.c)

This will allow many cool things.

1. Relaxed and yet more controlled timer rate. We won't need high timer rate all the time since the governor will be notified the moment frequency boost is needed. Then it can increase timer rate as well to react more quickly to load changes (since we'll be in the interactive part after user input). It'll keep the timer rate higher for few seconds after the load drops just in case something more happend, and then it can go into 'idle' rate.

