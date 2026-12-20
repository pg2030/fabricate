This will be a simple but accurate e ink smartwatch.

The goal for this project is to get a fairly accurate e ink smartwatch that looks cool!
And also teach myself electronics along the way!

--------------------------------------------------------------------------
**FEATURES**

e ink display

extremely accurate timekeeping w/ TCXO

wifi

bluetooth

temperature sensor w/ TCXO

---------------------------------------------------

credit where credit is due: thanks to the lightink smartwatch! https://hackaday.io/project/205564-lightink I got a LOT of inspiration from this, and it
helped me so much through the entire design process.

Speaking of the LightInk, how is this different?

It's much simpler. It has wifi and bluetooth, since I would like the esp32 to sync time over NTP, but it doesn't have the other capabilities of the lightink 
like lora or gps, this is to save power, as well as to focus on just being a watch. I wanted a timepiece that did one thing very well,
not something with lora or gps, which i can just use purpose built devices for. 

However, it has one interesting feature that the lightink does not.

it will display temperature, since my rtc, the ds3231sn, is a TCXO, which means it compensates for temperature inflicted fluctuations on the crystal oscillator.
We can use this as a temperature sensor and display the time to the e ink display.
