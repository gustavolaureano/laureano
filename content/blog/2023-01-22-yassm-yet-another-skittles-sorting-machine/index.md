---
title: "YASSM - Yet Another Skittles Sorting Machine"
subtitle: "A single-servo, 3D-printed Skittles sorting machine"
date: 2023-01-22T10:12:00+00:00
lastmod: 2023-08-18T23:32:00+01:00
slug: "yassm-yet-another-skittles-sorting-machine"
image: "yassm-cover.jpg"
tags: ["skittles", "3D Print", "freecad", "arduino", "servo"]
comments: false
---

My goal with this project was to design my own Skittles sorter that is completely 3D printed and uses just **one RC servo** as the actuator.

<!--more-->

![YASSM - Yet Another Skittles Sorting Machine](yassm-cover.jpg)

## Working Principle

The whole idea is based on a two-disc mechanism that carries a Skittle when rotating one way and drops it when rotating back. Here is a quick animation showing how it works:

![Two-disc single-servo sorting mechanism animation](mechanism-animation.gif)

The servo drives the lower disc, which starts pushing the upper disc after rotating 25.7° (1/7 of 180°).

Each cycle has 6 steps:

1. A Skittle drops into the upper disc.
2. The color sensor sitting underneath reads the color.
3. The lower disc rotates 1 position, holding the Skittle in the upper disc and closing off the sensor opening.
4. Both discs rotate together to line up with the right container slot.
5. The lower disc rotates back 1 position, letting the Skittle drop out.
6. Both discs head back to the starting position so the next Skittle can drop in and start the cycle over.

## Electronics and First Prototype

Because the mechanics are so simple, the electronics are dead simple too:

![Arduino, color sensor, and servo packed under the main body](electronics.jpg)

Just a servo, an Arduino, and a color sensor, all tucked neatly under the main body.

Here is a video of the first working prototype:

{{< youtube Tm08r_FYp0Y >}}

*[Watch on YouTube](https://www.youtube.com/watch?v=Tm08r_FYp0Y)*

## The Trickiest "Simple" Part: The Hopper

From day one, I spent all my energy worrying about the main mechanism: how it would move, clearances, jamming, all of that. Surprisingly, that part went super smoothly. It only took a couple of quick print iterations to dial in the dimensions and it ran great, as you can see in the first video.

Then came the last piece of the puzzle: the **hopper**. What I assumed would be quick and trivial turned out to be way harder than expected. To paraphrase [this nice Hackaday article](https://hackaday.com/2022/12/31/in-praise-of-just-because-hacks/):

![Hard vs. easy engineering problems quote from Hackaday](had-quote.png)

### Attempt 1: Simple Funnel

The obvious starting point was a plain funnel. Silly me thought Skittles would behave nicely and just slide right down the tube:

![First hopper design, a simple funnel](hopper-simple-funnel.jpg)

**I couldn't have been more wrong.** Turns out candy coated in sticky sugar doesn't exactly have a low friction coefficient.

### Attempt 2: Paper-Clip Stirrer

Time to iterate. My first guess was that even a tiny bit of movement inside the funnel would break up jams, so I added a makeshift stirrer out of paper clips riding on grooves in the disc:

![Paper-clip stirrer mounted in the funnel](hopper-paperclip-photo.jpg)
<br>
![CAD view of the paper-clip stirrer mechanism](hopper-paperclip-cad.jpg)

A few manual tests later, it was clear this was completely useless. You'd need way more vertical travel than the grooves on the disc can give you, and even moving it way more by hand still wasn't enough half the time.

### Attempt 3: Wide Bottom Opening

Realizing this was trickier than I thought, I went digging online and found a [Reddit thread from someone dealing with the exact same problem](https://www.reddit.com/r/AskEngineers/comments/o6cb3d/need_help_preventing_a_candy_funnel_from_clogging/). Taking the advice there, I designed a new funnel with the widest bottom opening I could fit, hoping the spinning disc would rub against the candies and stir them loose:

![CAD model of the wide-opening hopper](hopper-wide-opening-cad.jpg)
<br>
![3D-printed wide-opening hopper mounted on the sorter](hopper-wide-opening-photo.jpg)

Still no luck. It was better than before, sure, but nowhere close to jam-free.

![Lineup of failed hopper approaches](hopper-failed-approaches.jpg)
*Failed approaches...*

Everything pointed toward putting a real mechanical stirrer inside the hopper, kind of like what paintball hoppers use:

{{< youtube r0D_88_X1Kc >}}

*[Watch on YouTube](https://www.youtube.com/watch?v=r0D_88_X1Kc)*

## Shaking Things Up with a 270° Servo

Since keeping the whole machine down to a single motor was my main design goal, adding a second motor just to stir candy wasn't an option. And after thinking about how messy it would be to link the spinning disc to a stirrer up inside the hopper, I figured it would be much easier to swap in a **270° servo** and use the extra quarter-turn behind the color sensor as a stirring zone:

![270-degree servo installed](servo-270deg.jpg)

I paired it with a new hopper shape designed to give the Skittles as much contact with the disc as possible:

![Redesigned hopper for maximum contact with the rotating disc](hopper-270deg-design.png)

To make the most of that extra range, I also added a bit of shaking during the loading step, hoping it would keep the Skittles moving:

{{< youtube 4f7IqzV8Bzw >}}

*[Watch on YouTube](https://www.youtube.com/watch?v=4f7IqzV8Bzw)*

It definitely worked better, as you can see in the video, but it still jammed too often to get through a whole batch without help.

## Best hopper is no hopper

Even after more tries and tweaks, the shaking approach still couldn't get rid of the jams, and all that extra wiggling wasted a ton of time on every cycle.

In the end, the best and simplest fix was to ditch the funnel idea completely and just make the hopper a single-row vertical wall. With no room for the Skittles to wedge against each other, now every single one gets sorted and jams are completely gone:

{{< youtube CVAl-2KWsws >}}

*[Watch on YouTube](https://www.youtube.com/watch?v=CVAl-2KWsws)*


