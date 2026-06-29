*Originally Posted October 21, 2017 by John Spencer*

Well, it's been a while, but it's well past time we had another look at the continuing saga of Circuit design and Colour Changers.

The good news is I haven't been idle and now we're up to like prototype 5. The bad news is there's still a bit to go before it's reliable and repeatable enough that we can sell them.

Close though, I think we're on the last but final!

So, as to delays……

One of the big problems with trying to capture a design process from start to finish is you end up with a hell of a lot of footage.

Turns out, editing hours of footage in to a watchable 5 to 10 minute video is something I suck at. Inevitably when I promised myself I'd do it I sat down and promptly continued the design process again.

Which of course meant I now had even more footage. Anyone who does the maths can see the problem with this. So many hours of terrible, boring footage.

So here's a peak at version……3….. I think. Click on through for some of the videos I did actually did manage to finish!

![Version 3 render](https://raw.githubusercontent.com/mage0r/AutoChanger/33738be0e0c68960a7f43b2b4b1d92008e5845f5/images/version3-768x602.jpg)

*I'm much better at Renders than Photos.*

---

# Tweaking the design.

[![Design revision walkthrough](https://img.youtube.com/vi/S3xeli0mcp8/0.jpg)](https://www.youtube.com/watch?v=S3xeli0mcp8)

*▶ [[Watch on YouTube](https://www.youtube.com/watch?v=S3xeli0mcp8)](https://www.youtube.com/watch?v=S3xeli0mcp8)*

In this video I managed to do a pretty good run through on what I changed between my first prototype and the latest. Turns out it's a lot easier to narrate things on the fly.

---

# Circuit boards

And here's where I currently have stupid amounts of unwatchable video footage. I did all my design in [[KiCAD](http://kicad-pcb.org/)](http://kicad-pcb.org/), fortunately the internet has plenty of watchable videos on how to use it. I recommend [[Sparkfun's Beginners Guide to KiCAD](https://learn.sparkfun.com/tutorials/beginners-guide-to-kicad/all)](https://learn.sparkfun.com/tutorials/beginners-guide-to-kicad/all).

There has been three iterations of design. Version 1 and 2 looked pretty much the same:

![AutoChanger PCB Version 1.0](https://raw.githubusercontent.com/mage0r/AutoChanger/33738be0e0c68960a7f43b2b4b1d92008e5845f5/images/AutoChanger-768x270.png)

*Version 1.0*

![AutoChanger PCB Version 1.1](https://raw.githubusercontent.com/mage0r/AutoChanger/33738be0e0c68960a7f43b2b4b1d92008e5845f5/images/v.13.render-768x244.png)

*Version 1.1*

These boards are pretty sweet. Complete custom build, Arduino compatible, makes chirpy noises, doesn't really work. Well, two of the five I built worked, I suspect I've got a dud batch of chips. What a headache.

Enter version 1.2 (or 2.0, stupid version numbers.)

![AutoChanger PCB Version 1.2](https://raw.githubusercontent.com/mage0r/AutoChanger/33738be0e0c68960a7f43b2b4b1d92008e5845f5/images/v.15.render-768x238.png)

This model lets me use a fully functioning Arduino Nano instead, saving me a bunch of fiddly soldering. And, if they are screwed, plug and replace!

All this stuff is available on [[Github](https://github.com/mage0r/AutoChanger)](https://github.com/mage0r/AutoChanger), so have a look!

---

# Software

Introducing 450+ lines of my typically terrible Arduino Code. It's not much too look at and you can check that out in the [[Github](https://github.com/mage0r/AutoChanger)](https://github.com/mage0r/AutoChanger) repo too.

Much more fun to look at the results.

[![Software demo](https://img.youtube.com/vi/b3WfWW47RbQ/0.jpg)](https://www.youtube.com/watch?v=b3WfWW47RbQ)

*▶ [[Watch on YouTube](https://www.youtube.com/watch?v=b3WfWW47RbQ)](https://www.youtube.com/watch?v=b3WfWW47RbQ)*

It's not quite fully user re-programmable yet, but at least Sarah doesn't need to reflash the prototype each time she wants to switch between 2 and 3 colour knitting.

---

# Get on with it! How much already?!

Uhhhh, I spend much gold? I've totally lost track. I've cut a lot of prototypes, I've built 5 circuit boards to varying levels and I've run tests on so many servos (metal gears, only way to fly.)

All for science of course. SCIENCE!

I do have a fairly good idea as to what the final cost will be and hopefully soon we'll be selling these units for between $80 and $100 AUD (once I'm happy with the finish) so watch this space!