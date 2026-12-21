---
title: "Clock"
github: "https://github.com/pg2030/fabricate"
description: "My parents wont let me buy a watch so i wanted to build one."
created_at: "2026-10-01"
total_time: "17h 18m"
---

# December 3, 2026: worked on designing the pcb
<!-- fabricate:entry 4556 -->

i decided on a charging module for my pcb and then i added it the protected version of the tp4056 , and i also decided to use a 400 mah lipo battery. this will allow me to get some pretty good battery life for the size
![](https://fabricate.hackclub-assets.com/d18c57518f38c881e44a2ef6a1930d118db77d82dd78d46bff92791a62657696/image-jpeg/Photo%20on%2012-3-26%20at%201.37%E2%80%AFPM.jpg)

also my microcontroller will be the xiao studio esp32 c3

**Total time spent: 2h 30m**

# December 4, 2026: I learned about i2c and calculated pull up resistor values
<!-- fabricate:entry 4707 -->

I tried to calculate resistor values for implementing i2c in my project and it was really hard i2c is very complicated. I learned a lot about capacitance and rise time so that was good. I learned about this formula to calculate minimum and maximum resistor values for pull ups. The concept of pull-ups and just high and low signals in general was very hard to understand but I think I got it now

![](https://fabricate.hackclub-assets.com/7f4e6635b4a626172b25dc0de07a67916a1d05477f4acd7050225b562720167d/image-jpeg/image.jpg)

**Total time spent: 5h**

# December 5, 2026: I’m not going to lie I didn’t do much today
<!-- fabricate:entry 4852 -->

I added the resistors to the electrical schematic. I’m going to go with 10 kohm resistors since that’s a pretty good midpoint between the high and low resistor values I calculated. I also simplified the pcb design a little. I learned that the esp32 c3 module from seeed studio has a built in charging circuit, so I don’t need to include a charging module in my design, so yay! That makes things a whole lot simpler. Tomorrow I’m picking out a gps receiver and wiring it, but I might not have time tmrw, so that’s a pretty ambitious goal. We’ll see

![](https://fabricate.hackclub-assets.com/af3079841835a4b40b64ea3a176313469f399715b00d0421f62aaecaf8a7f5a4/image-jpeg/image.jpg)

**Total time spent: 1h**

# December 6, 2026: did nothing today:(
<!-- fabricate:entry 5012 -->

im sorry
i didnt have time i went to a friends birthday party. i did a little research tho in the time i had. i researched smd gps modules that are small and have a pps timepulse output as well as a built in antenna, bc i aint trying to squeeze that in to my pcb

i didnt rly make progress on the pcb itself today bc like i said i had a birthday party to go to. but ill explain more of the design for this instead. so the gps module will discipline the ds3231sn by calibrating it every so often (maybe once a month or year?) anyways the pps signal and the gps signal will be fed into the microcontroller, where the firmware will use this data to discipline the rtc.

anyways, i dont have an image for today. so enjoy this image of me searching up smd gps modules that are small and have a built in antenna

![](https://fabricate.hackclub-assets.com/b9aa6463174c64be3736b71b04276efc5087a11f04432c13b9956467258e4695/image-png/image.png)

**Total time spent: 30m**

# December 7, 2026: picked out a gps module
<!-- fabricate:entry 5156 -->

i picked out a gps module! ill use the Flywoo GOKU GM10 Nano V3 GPS. i took inspo from the light ink smartwatch to pick this one out. it's pretty small and would be perfect for a watch because of it's small form factor. because its a gps module it will definetely draw a lot of power, so it will only be turned on occasionally. ill solder the headers to my esp 32's uart gpio pins, because this uses uart. 

big plans for tomorrow, we're integrating this in our pcb
also unrelated but i2c is so damn annoying

![](https://fabricate.hackclub-assets.com/c070f85a7954059661f57516f2172ea88239b16ac632699888951a4df064fd67/image-png/image.png)

**Total time spent: 6m**

# December 8, 2026: so . . . . i lied lol but its not my fault
<!-- fabricate:entry 5531 -->

i lied
we are NOT using the flywoo goku nano 
i couldnt find the kicad symbol, and i dont know how to make my own. i could learn but why would i when there's a better alternative . . .

MEET THE U BLOX MAX M10S 00B
its smaller and actually has a schematic.

works for me!

so i learned about decoupling capacitors. i placed one on the power in pin for my ds3231sn (i forgot about it there hehe) and the power in pin for my new gps module.

the gps module didn't have any values listed for decoupling resistors for the power pin listed, so i just placed a 100 nf decoupling resistor on the power pin there. i also wired up the uart connection between the mcu and the gps, and i'll have to set the baud rate in firmware when i actually get to coding, but that's a problem for future me. anyways, this gps does NOT come with a built in antenna, so i'll have to connect those up tomorrow, or the next time when i get a chance really
anyways here is the kicad schematic ive been working on so far. i switched to an actual pcb editor instead of a piece of paper.

to be done (schematic):
gps connector antenna wiring
picking out a screen and wiring it up

to be done (other)
finish schematic + pass erc
design pcb + pass drc
create bom
design case
write firmware

also HUGE SHOUTOUT TO kj101dis, Jyotp, and tty7 in the hack club slack for helping me figure out the gps connections as well as decoupling capacitors, without them i wouldnt even have known i needed them. 

so ty guys, and ya, cya in the next one
 also ignore the erc
![](https://fabricate.hackclub-assets.com/cd3981e864aa79f77f3ab6f9a9fda3ee67006acd7014746543bf4555441a226d/image-png/image.png)

**Total time spent: 1h 42m**

# December 9, 2026: no work on the pcb today. only research
<!-- fabricate:entry 5700 -->

so for the schematic, all i have left is the e ink display and the antenna wiring for the gps microcontroller. speaking of the screen, i'm a big fan of what the lightink smartwatch is doing. that's cool. so apparently it uses a 1.54 inch e ink display. the exact one is this one https://www.good-display.com/product/556.html but the guide says any similar display will work, so i might use another display like this, the only problem is it uses some sort of ribbon cable, and then i need a breakout board for that which will take up space and then it becomes a whole deal. this is a watch, it NEEDS to be optimized for space. so hopefully there's a good 1.54" e ink sceen out there with spi headers instead of this ribbon cable.

anyways, i emailed the manufacturers, asking them if they sold an spi breakout for this model. the image is proof.

![](https://fabricate.hackclub-assets.com/553cc8bf14f3bc1db46a89d2f619887e68e63af2768b4002c804527a00581067/image-png/image.png)

**Total time spent: 30m**

# December 19, 2026: i think im done with the schematic hope i dont jinx myself
<!-- fabricate:entry 7026 -->

soo. . .  i think im done with the schematic!?

so i stripped gps from it. i realized that antenna wiring was really hard, because for the life of me i could not read the datasheet of the antenna i wanted to use. so i have stripped out all gps functionalities. tbh, it didn't add much to the project, it was just extra complexity. i only wanted to use the pps output for calibrating the oscillator of the ds 3231 sn but it doesnt matter that much anyway. my esp32 c3 firmware will update it once every minute, and i really dont need nanosecond level accuracy, so i think the ds3231sn is fine for the few day period when i dont use wifi to save battery.

anyways so i have yet to write the firmware. i will get a sanity check on this schematic done, and i will report back to this entry when i get the sanity check done in slack

anyways you also might be wondering why there is no driver circuit or fpc connector. . .well this is because there is not really an e ink display that comes with a driver board but also uses a standard ribbon conector. . . if it has a driver baord, it uses prebuilt headers that you can solder to the chip. so i think i will just use one of these, a display with headers. 

screen research still ongoing

**edit** sanity check is done! 
thanks to kj101dis and evil jp
they verified my schematic and said it was good
shoutout to them

![](https://fabricate.hackclub-assets.com/c377b4d4128a8b4b077a1152018fa03d5832f46dc926c1bdd6f4ccb615e404de/image-png/image.png)

**Total time spent: 2h 30m**

# December 20, 2026: erc done and finalized some pcb stuff and created gh repo :)
<!-- fabricate:entry 7141 -->

We got no errors on the ERC!! BUT also, turns out there were issues with the schematic, not ERC stuff though. nothing too major. for starters. i had forgotten to ground vbat. im not going to use a backup battery for the ds3231sn, because that would take up way too much space. but the datasheet says ground that pin if you are not using it, and that is what i forgot to do. i also connected the sqw/int to the esp32 because that is how i will wake it up to update the sceen in deep sleep mode.

next is headers for the screen



![](https://fabricate.hackclub-assets.com/4259856616433f31e71e4f89e4e0e03f2f3a35e80d7b297868938a2584dd8643/image-png/image.png)

![](https://fabricate.hackclub-assets.com/db10cf1af77a4b3b36ea22d43cc68d384f666a9ea463ff328dc229120dbd6f86/image-png/image.png)

![](https://fabricate.hackclub-assets.com/ea40d8193f70896b925deacecd9fd2ec5d0ed2cc5284b8f7b609f0a66a175420/image-png/image.png)

![](https://fabricate.hackclub-assets.com/4189423f7196b4e6553df3f7ab756df248c1306a609a5c8dbf370a7683eeadc0/image-png/image.png)

**edit** added pads to the schematic for the spi lines
before vs after for schematic

**Total time spent: 3h 30m**
