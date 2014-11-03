Up to today Android made a huge step towards improving performance and reducing resources required, but the kernel part of it seems largely unchanged for many years. The most interactive thing we have there is the interactive governor, which is something of a compromise between slugish conservative and power hungry ondemand governors. 

## Interactivity redefined

Interactive governor has little to do with checking for interactivity - it only tries to provide it by making a guess based on cpu load - if the cpu is doing something, it's probably on behalf of the user, so it boosts freq. While this may be valid for a pc, where foreground to background load ratio is high  and a lot of power is available, it seems not so for Android device. When I look into my battery stats, most offen two biggest items are Android System and Linux Kernel, both of which I don't recall interacting with :)


_Not all load is created equal_

If **we define interactive load as one resulting directly (and immediately) from user input**, things will change.
From this definition I derive some assumptions I base my entire project on. 

## A word on ideology

With this project I do a thing many will call a deadly sin - I mix what's happening in userspace into kernel. Some parts are avoidable, but simply more comfortable for me to implement this way (foreground app tracking, changing priorities), others are not (frequency decisions based on origin of the load to handle).

I'm not very happy with it either, but so far see no better alternative. It may not be accepted as a generic solution, but if we treat Android device as a specialized device, I think such hacks are acceptable. Just enough care must be taken not to introduce critical bugs into kernel.

Constructive critic is of course always welcome ;)

Next: [[Assumptions]]

[[Home]]