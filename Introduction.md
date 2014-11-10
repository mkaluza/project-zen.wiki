Up to today Android made a huge step towards improving performance and reducing resources required, but the kernel part of it seems largely unchanged for many years. The most interactive thing we have there is the interactive governor, which is something of a compromise between slugish conservative and power hungry ondemand governors. 

## Interactivity (re)defined

Interactive governor has little to do with checking for interactivity - it only tries to provide it by making a guess based on cpu load - if the cpu is doing something, it's probably doing it on behalf of the user, so it boosts freq and it does so quite qiuckly, but that's it. While this may be valid for a pc, where foreground to background load ratio is high and a lot of power is available, it seems not so for Android device. When I look into my battery stats, most offen two biggest items are Android System and Linux Kernel, both of which I don't recall interacting with directly :)


## _Not all load is created equal_

If **we define interactive load as one resulting directly (and immediately) from user input**, things will look different.
From this definition I derive some assumptions I base my entire project on. 

## Expectations

Results of this experiment, if any, will be rather subtle. At best, I expect a change it distribution of time spent by cpu at each frequency with heavy shift towards lower freqs (similar to one observed with conservative governor), yet with high responsivness retained. Battery life improvements will vary heavily on what applications users have installed on their phones and their usage pattern - for now I don't have any reasonable metric for that. Some possible outcome is better responsivness on phones with many misbehaving applications installed or in situations where many applications try to run at once in response to some event (wifi on, boot) and compete for cpu time, but it's not guaranteed.

However - main aim of this project is to learn something about linux kernel, so when completed, it'll be a success regardless of it's results ;)

## Some doubts

I can't stop thinking that with those things being quite simple and obvious, somebody at (almighty) google should have thought about them before and if they were worth doing, he would have done them, but still a small chance exists... :)

## A word on "ideology"

With this project I do a thing many will call a deadly sin - I mix what's happening in userspace into kernel. Some parts are avoidable, but simply more comfortable for me to implement this way (foreground app tracking, changing priorities), others are not (frequency decisions based on origin of the incoming load).

I'm not very happy with it either, but so far see no better alternative. It may not be accepted as a generic solution, but if we treat Android device as a specialized device, I think such hacks are acceptable. Just enough care must be taken not to introduce critical bugs into kernel and things will be all right.

Constructive critic is of course always welcome ;) pull requests are welcome even more ;)

## A word about the name

I'm not a buddist, but I was once reading about Zen and remembered that some part of it was about completely focusing on the task at hand for only as long as necessary, and letting everything else flow at it's own pace. And that more less sums up what I want to achieve. Besides I'm really bad with names, and nothing better came up. So the coupling is loose, but I like it anyway :)

Next: [[Assumptions]]

[[Home]]