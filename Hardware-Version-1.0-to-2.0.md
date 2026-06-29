Version numbers on this project get a bit out of hand, but this roughly covers the first version of the AutoChanger.  The geometry is pretty much nailed down and subsequent versions update the features on the controller board.

Version 1.0 used an Atmega 328P chip on board.  It was really not reliable and I had a ton of trouble getting them to flash code.
Version 1.3 uses an Arduino Nano controller and has a single WS2812 LED to indicate the status and location of the carriage.  This was an advantage because I could remove the module and program it if it started playing up.
Version 2.0 keeps the Arduino Nano controller, but included an OLED and a rotary encoder.

![Circuit Board Render](https://github.com/mage0r/AutoChanger/raw/master/Controller/AutoChanger.png?raw=true "Circuit")

[Schematic Design](https://github.com/mage0r/AutoChanger/blob/master/Controller/AutoChanger.pdf?raw=true "Schematic")

This version includes a roll over bent acrylic front plate that was a giant pain in the butt to make at home.

![Prototype Render](https://github.com/mage0r/AutoChanger/raw/master/Hardware/changer.v.1.6.jpg?raw=true "Render")

Confusingly, I named the last compatible software for this hardware "Version 2.0", mainly because it was a complete re-write.  It featured the ability to reprogram the sequence (A feature Sarah did not want, need or use) and that was kind of cool.

[![AutoChanger Version 2.0 Feature Run Down](https://img.youtube.com/vi/xEOuRG-m6oA/0.jpg)](https://www.youtube.com/watch?v=xEOuRG-m6oA)

*▶ [[Watch on YouTube](https://www.youtube.com/watch?v=xEOuRG-m6oA)](https://www.youtube.com/watch?v=xEOuRG-m6oA)*

![Version 2.0 Hardware](https://github.com/mage0r/AutoChanger/blob/master/images/IMG_20191212_003805.jpg?raw=true "Version 2.0 hardware, Arduino Nano with OLED")

__Version 2.0 hardware, Arduino Nano with OLED

[![Hardware Version 2.0](https://img.youtube.com/vi/Tv0mWhDU24A/0.jpg)](https://www.youtube.com/watch?v=Tv0mWhDU24A)

*▶ [[Watch on YouTube](https://www.youtube.com/watch?v=Tv0mWhDU24A)](https://www.youtube.com/watch?v=Tv0mWhDU24A)*

The 3+1 blog posts explain how the project got to that state:

[Building a better colour changer - Part 1 - Designing Hardware](https://github.com/mage0r/AutoChanger/wiki/Building-a-better-Colour-Changer-%E2%80%93-Part-1-%E2%80%93-Designing-hardware)

[Building a better colour changer - Part 2 - Firing the lasers](https://github.com/mage0r/AutoChanger/wiki/Building-a-better-Colour-Changer-%E2%80%93-Part-2-%E2%80%93-Firing-the-Lasers)

[Building a Better Colour Changer – Interlude – The KRC-1000E](https://github.com/mage0r/AutoChanger/wiki/Building-a-Better-Colour-Changer-%E2%80%93-Interlude-%E2%80%93-The-KRC%E2%80%901000E)

[Building a Better Colour Changer – Part 3 – Revising the design](https://github.com/mage0r/AutoChanger/wiki/Building-a-Better-Colour-Changer-%E2%80%93-Part-3-%E2%80%93-Revising-the-design)

FEATURES
--------

* Arduino Uno compatible.
* Automatically change between 4 different colours.
* Audio guides.
* Programable colour order.