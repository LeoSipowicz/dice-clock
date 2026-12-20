# Making a "Dice Clock"

![finished dice clock](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/dice-flip.gif)
I couldn't really tell you what gave me this idea or what the inspiration was for it. I probably saw a red dice in a movie or something and mashed it into some other ideas floating around in my head. But once I had the idea, it stuck with me, and I was excited about all the elements it would take to pull off. I had just started messing around with electronics and soldering for the first time, so the aspects of combining hardware, software, and a physical structure needed for the project all had me hooked from the start. The whole thing took longer than expected, but no one step felt particularly impossible; it was just a matter of taking it one step at a time until, and chunking it up into smaller projects until this object from my mind took shape.

**Blender Animation** 
![swapping dice in blender](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/dice-render.gif)

I started this project by doing the animation for it of the dice. I found a starting point on [sketchfab](https://skfb.ly/oRqQo) with geometry I liked and then had to figure out how to represent 10 sides on a 6-sided shape because the design I was going for with 4 slots would need dice from 0-9. I thought about a couple of options here like using one of those nerdy D&D dice or doing some other kind of display where the numbers add instead of represent places. But in the end, I created two dice, one normal one and one with extra numbers 7, 8, 9, and 0 on it. Then when I went to render all the animations 1 -> 2, 5 -> 6, 9 -> 0, I just swapped one dice for the other in the middle of the 6 -> 7 animation. All that to say, after the rendering was complete, I had an animation for a dice lifting, spinning, and landing for all numbers from 0 to 9, and if you don't think too hard about there only being 6 sides on a real dice, I think it's convincing enough. The only downside to this approach is the numbers above 6 are a little less intuitive because you've never seen them before, but I tried to put the extra pips in logical spots, and in my experience, you get used to it after looking at the finished clock for a while.

**Hardware**

The whole animation runs on an ESP32. I first ordered the ESP32-S3-WROOM-2 because it had a 16MB of PSRAM option and a separate 3.5" TFT screen (also from Adafruit). But after initial testing, I found the 3.5-inch display was just too small to read the time quickly, and I ended up ordering a 5-inch Display Development Board from Waveshare that has an integrated ESP32 with 8MB of PSRAM, which should be good enough. It required a little image compression on the software side to be able to fit all the frames in the flash, but I don't think it compromised the final animation much at all. The only other hardware surprise was that I didn’t have enough I/O pins for my buttons, so I had to order a PCF8574 input/output expander as well.


**Electronics**

This ended up being a great project for learning some basic electronics for me, while I studied software engineering in college and took up to physics 3, which included some basic circuits I hadn’t ever really soldered or planned out electronic components before. While they all ended up pretty simple, this was still definitely the most complicated thing I have ever designed. The final diagram just connects the extender to the I/O we had available off the development board and wires 3 pins there to a resistor and my button, which I mounted into the case. At first, I was trying to solder with a low-powered Harbor Freight iron, which was miserable and never got hot enough for clean joints. I upgraded to a beautiful Weller WES51, and after making that change, the actual soldering was all really fun and easy. 
![breadboard](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/breadboard.jpeg)
![solder up](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/solder-up.jpeg)



**Software**

You can check out this repository for specifics, but my general approach here was to first get the renderings working how I wanted to in a JS so I could play around and iterate quickly with how the animation would work in the language I'm most comfortable in. Then, with a little help from Deepseek API credits, I ported and iterated into C++ and worked on booting everything on the ESP32 itself. I tried a couple of approaches where I would load in the frames from an sd card a little before we needed them in order to avoid filling the PSRAM, but everything I tried kept causing choppy animations or screen tearing. In the end, I found the best approach was just translating the PNGs to raw RGB565 pixels, compressing them, and loading them straight into PSRAM when I flashed the ESP32. That made it easy for the animation to run quickly enough without lag even when multiple dice roll over at the same time, like when 03:59 turns to 04:00.

**Enclosure**

I made the enclosure out of an old cigar box. I measured and chiselled out the cut-out for the screen and dice buttons on the front as well as drilled holes for the USB-C power coming out of the back. Then I wrapped all the edges in a two-part epoxy putty I molded. 	
Milliput, I did this to add a visual transition between the grouted tiles and the button and screen. Then I grouted in these little green tiles all the way around the box and added feet out of the same Milliput. I like the dice buttons a lot and think the cutouts for them came out well, as well as the green themes that feel coherent with the green background I added to the dice animation.

Fitting all the electronics in was a little tricky. I had to get creative with some scrap wood to create little standoffs for the button board as well as the Waveshare board. After fine-tuning, I got everything close enough where the box can open and close, which sandwiches the screen to the perfect height under the bezel of the lid.

![mosaic layout](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/mosaic-layout.jpeg)
![mid grout](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/mid-grout.jpeg)
![finished enclosure](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/finished-enclosure.jpeg)



**Future Improvements**

* The display being a little inlayed can make the screen hard to view from angles where you aren’t below or at eye level, which I have learned is not common for a clock.
* I've found myself worried about the enclosure being wood and grout and have been apprehensive to turn it on for long periods of time due to heat build-up. I'm not sure if that's unfounded as the whole thing should be pretty lightweight in terms of draw, but it needs more testing to determine if it's safe to leave on for extended periods of time. I did add a battery and code to keep the internal clock up to date so it's not too annoying to unplug frequently.

![finished clock](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/finished-clock.jpeg)
![change time functionality](https://storage.googleapis.com/giant-angry-glyptodon/blog/post-photos/change-time.gif)