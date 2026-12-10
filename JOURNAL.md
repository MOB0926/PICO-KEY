---
title: PICO-KEY
github: [Repo](https://github.com/MOB0926/PICO-KEY)
description: This is my custom physical 2FA authentication key. It is powered by an RP2354 running [PICO FIDO](https://www.picokeys.com/pico-fido/)
created_at: "2026-11-11"
total_time: "18h"
---


# Entry 1, 11/11/26


## Why?
I do not remember where I first heard of the Idea of using a microcontroller as a 2FA key. I commonly have to make accounts for many different sites because of how normalized it is in modern day, so tired of having to remeber passwords, or on which of the 5 different password managers they are stored, I looked for where I could get a sollution for seamless authentication over all my devices. Not to fond of the thought of paying for a USB drive to solve this for me I found [PICO FIDO](https://www.picokeys.com/pico-fido/), and testsed it on a Waveshare ESP32-S3-Zero I had lying around. The software worked perfectly bu the hardware left a lot to be desired. The board is intended for other applications so it is a bit large, has un-needed features, and its female-USB-C required me to carry a cable around with me. With that I decided to give a custom board a try to solve these problems.


## What?
The plan is to bassically make an as bare bones as possible Raspberry Pi Pico 2. I have previously built a devboard with the RP2040 making me familiar with the Raspberry Pi hardware design docs. For this project though I chose the RP2350 family because of its improved security over the RP2040 mainly due to Secure Boot, and specifically the RP2354A because it feature oboard 2Mb of flash memory removing the need for and externall memory chip lowering cost and size of the board in addition to its smaller size than the B variuants.


<img src="./images/image-1.png" alt="Alt Text" width="500">


## Plan 
- Research more on the PICO FIDO capabilities to better define what I want to add to this board (LED, Tactile Switch).
- Use [Hardware design with RP2350](https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf) to begin a draft of my KiCad schematic.


<img src="./images/image-0.png" alt="Alt Text" width="500">


** Time spent: 3h** 


# Entry 2, 11/12/26


## Progress


- I created my KiCad files for this project. I plan on using [JLCPCB](https://jlcpcb.com/) for the PCB production and [LCSC](https://LCSC.com) for sourcing my parts. I do not plan to use JLC PCBA (PCB assembly) and instead use a hotplate to solder my board. 
- I added the RP2354A [C41378174](https://www.lcsc.com/product-detail/C41378174.html) to my schematic along with a Clamping Plate Male USB-C connector [C3148224](https://www.lcsc.com/product-detail/C3148224.html).
    - SIDE NOTE: JLC / LCSC is very nice for DIY PCB design but they are very annoying about footprints and symbols, requiring you to use their EDA to use them but there are tools like [UnEasy-LCSC](https://github.com/CapYangWenli/UnEasy-LCSC) and [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py) that make it very easy to pull those files and add them to your project.
- ALSO I need to change my pcb to 0.8mm because that is what the connector requires. It should be fine for my design as I have no complex signals (USB should be fine) and I am only using 2 layers.


<img src="./images/image-2.png" alt="Alt Text" width="500">


## What's Next


- Continue adding to schematic 


** Time spent: 2h** 


# Entry 3, 11/13/26


## Progress


- Wired USB-C in schematic. This one took some research because I am not used to this type of USB symbol.
    - Slow progress today because I am not feeling well


<img src="./images/image-3.png" alt="Alt Text" width="500">


## What's Next


- Add LDO for 3.3V power
- Add decoupling caps for RP2354
- Add status LEDs


** Time spent: 2h** 


# Entry 4, 11/14/26


## Progress


- Added Power status LED (on when USB power and off when USB power off)
- Added Decoupling caps as recomended by the RP2350 hardware design sheet
- Added AP2112K-3.3 LDO for 3.3V power from USB 5V VBUS
- I also mostly figured out the circuit for the internal 1.1V power in the RP2350 chip. I will need to check this again because I am not sure I did it right but from looking at the example circuits it looks right to me right now


<img src="./images/image-4.png" alt="Alt Text" width="500">


## What's Next


- 12Mhz crystall for MCU (Supposedly not needed but internal oscilator could be unreliable so it is recommended to add external)
- Boot and RST. I do not want to add switches for safety and space but I will need these functions so I am thinking of adding pads I can short instead
- PICO FIDO has support for a status LED using the onboard LED on the Raspberry Pi PICO which is wired to GPIO25
- Skipping GPIO headers and External Flash because they are not nescesary for this design


** Time spent: 3h** 


# Entry 5, 11/15/26


## Progress


- Added 12 Mhz Crystal
- Added status LED
- Added test points for pulling BOOT and RUN to GND


<img src="./images/image-5.png" alt="Alt Text" width="500">


## What's Next


- Review Schematic
- Begin PCB layout / Design


** Time spent: 1.5h** 


# Entry 6, 11/16/26


## Progress


- Not much time today so I just updated the PCB from schematic and seperated everything into their groups so it is faster to plase and rout everything later


<img src="./images/image-6.png" alt="Alt Text" width="500">


## What's Next


- Continue PCB plcement/design
- Review Schematic


** Time spent: 0.5h** 


# Entry 7, 11/21/26


## Progress


- Uhhhh basically locked in and finished PCB
- Placed Components (Plan: Make it as small as possible within reason) (Still prob a nightmare to solder)
- Routed PCB (Diff pairs just ruin my day)
- Fixed Schematic errors (SWD pinns were not crossed out)


<img src="./images/image-7.png" alt="Alt Text" width="500">


<img src="./images/image-8.png" alt="Alt Text" width="500">


## What's Next


- IDK I guess Im pretty much done
- Fix all the DRC ERRORS / WARNINGS that I know are coming but I am scared to look at
- Get ready to submit for review


** Time spent: 4h** 


# Entry 8, 11/28/26


## Progress


- Fixed all DRC Errors and Warnings (except the ones for the USB-C footprint because I can't do anything about that)


<img src="./images/image-9.png" alt="Alt Text" width="500">


<img src="./images/image-10.png" alt="Alt Text" width="500">


## What's Next


- Design Case
- Comit and Push project to Github


** Time spent: 2h** 


# Entry 9, 11/28/26


## Progress


- Fixed all DRC Errors and Warnings (except the ones for the USB-C footprint because I can't do anything about that)


<img src="./images/image-13.png" alt="Alt Text" width="500">


<img src="./images/image-14.png" alt="Alt Text" width="500">


## What's Next


- Submit for design review and get my design manufactured


** Time spent: 3h** 


# Entry 10, 12/5/26


## Progress


- Recieved design changes request after submiting so there are a few things I needed to adjust.
- 1. Reviewer sugested closer or smaller decoupling caps. 
    - I placed the caps as close as possible originally and I hesitate to go smaller as this would be my first smd hand-soldering experience so I doubt my ability to even see a smaller than 0603 cap much less grab.
- 2. Reviewer sugested placing the crystal oscilator closer to the MCU and matching trace lengths
    - I matched the trace length to about 6.3mm each side (not exact). I have previously designed a 2040 board and placed the crystal at about the same distance with 100% not same length traces and it worked fine so I think it will be fine for this case as well. I also moved any traces going under the crystal and traces, leaving only the GND plane to limit any interfierance. Plus the recomended minimal design from RPI is way spaced out, so Im not woried about that.
- 3. USB Data pair routing not the best + Vias not recomended + Impedance check
    - I checked the JLCPCB impedance calculator and got a width of about half a milimeter so I updated my traces to that where I could with teardropping to where it had to shrink down. The lengths are close enough within 0.05mm so that will be fine. As for the vias, there is nothing I can do about that. The type of UBS connector I am using place the Data lines on both sides as UBS-C is reverseable and I need to have a pair of vias to connect them.
- 4. Cost saving: Stencil too large + over min quantity for some components
    - I did not even know it was possible to make a smaller stencill (first time) but I changed it to custom and made it 50 x 50 to fit my design + some extra and it cut 4 dollars so that is GREAT. (also found a coupon making it free so 3.10 dollars less)
    - I orriginally planed to build all 5 but as that appers to not be allowed so I will only set the min quantity in the LCSC cart and then I can order parts for the rest of the PCB's later with my own funds (actually works out bc ive been meaning to order some other components) cut out another 5 dollars
    - Shipping: The size of the stencil was legitamitely the only reason the shipping was so much. Went down about 13 dollars
    - Savings: about 26 dollars (thnx @Vox for the tips)
- 5. README additional info
    - I added some more info about the board and its design to the README. I plan to add more befor the build review since I will actually be able to test it and have more info to add. But for now I think this is good.


<img src="./images/image-15.png" alt="Alt Text" width="500">


** Time spent: 3h** 


# Entry 11, 12/10/26


## Progress


- Recieved design changes request again after submiting so there are a few things I needed to adjust.
- 1. Reviewer suggested stitching vias to keep GND planes connected
    - This is my first time Via stitching so I went light on it so I dont run into any manufacturing problems. I placed them where there was just empty space around the board or any copper pour islands that could use a better connection between the front and back plane.
- 2. Reviewer asked for Firmware
    - I don't know if I clarified this at any point, but this board does not require any custom Firmware. It should natively be supported by the [Pico Fido](https://github.com/polhenarejos/pico-fido) project. I will of course test its functionality once I build it, and add any firmware if needed. But for now this project does not need any.
- 3. SilkScreen (Not change request - Just for fun)
    - I made all the passives designators silkscreen layer, to make it easier to build this later on.
    - I made a logo to add to my board. It's a key but the handle part is the Raspberry Pi logo.
        - No its not AI Generated. I took two PNGs off of google, overlayed them in google slides, screenshoted it, then inputed that screenshot into the KiCad image converter tool, like a normal person.
- 4. README Update
    - I updated the pictures in the README, and moved them around because I just had them all at the top and that made no sense.

### Board
<img src="./images/image-16.png" alt="Alt Text" width="500">


### Key
<img src="./images/image-19.png" alt="Alt Text" width="500">
<img src="./images/image-18.png" alt="Alt Text" width="500">
<img src="./images/image-20.png" alt="Alt Text" width="500">
<img src="./images/image-17.png" alt="Alt Text" width="500">


** Time spent: 1h** 