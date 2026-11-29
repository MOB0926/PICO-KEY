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