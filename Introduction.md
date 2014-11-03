Up to today Android made a huge step towards improving performance and reducing resources required, but the kernel part of it seems largely unchanged for many years. The most interactive thing we have there is the interactive governor, which is something of a compromise between slugish conservative and power hungry ondemand governors. 

## Interactivity (re)defined

Interactive governor has little to do with checking for interactivity - it only tries to provide it by making a guess based on cpu load - if the cpu is doing something, it's probably doing it on behalf of the user, so it boosts freq and it does so quite qiuckly, but that's it. While this may be valid for a pc, where foreground to background load ratio is high and a lot of power is available, it seems not so for Android device. When I look into my battery stats, most offen two biggest items are Android System and Linux Kernel, both of which I don't recall interacting with directly :)


## _Not all load is created equal_

If **we define interactive load as one resulting directly (and immediately) from user input**, things will look different.
From this definition I derive some assumptions I base my entire project on. 

## A word on ideology

With this project I do a thing many will call a deadly sin - I mix what's happening in userspace into kernel. Some parts are avoidable, but simply more comfortable for me to implement this way (foreground app tracking, changing priorities), others are not (frequency decisions based on origin of the incoming load).

I'm not very happy with it either, but so far see no better alternative. It may not be accepted as a generic solution, but if we treat Android device as a specialized device, I think such hacks are acceptable. Just enough care must be taken not to introduce critical bugs into kernel and things will be all right.

Constructive critic is of course always welcome ;) pull requests are welcome even more ;)

## A word about the name

I'm not a buddist, but I was once reading about Zen and remembered that some part of it was about completely focusing on the task at hand for only as long as necessary, and letting everything else flow at it's own pace. And that more less sums up what I want to achieve. Besides I'm really bad with names, and nothing better came up. So the coupling is loose, but I like it anyway.

Next: [[Assumptions]]

[[Home]]