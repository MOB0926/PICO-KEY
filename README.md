# PICO-KEY
This is my custom physical 2FA authentication key. It is powered by an RP2354 running [PICO FIDO](https://www.picokeys.com/pico-fido/)


<img src="./images/image-13.png" alt="Alt Text" width="500">


<img src="./images/image-14.png" alt="Alt Text" width="500">


## Idea
I made this as a fun project and solution to the constant requirement of websites to create accounts and sign in. Instead of simply using the same password for every site or having to track down a complex password created by my browser. Now I can add a 2FA key that I can carry with me everywhere and connect to any of my devices.


## Component Selection
For the MCU I chose the RP2350 for its community support as an RPI product and its improved security over the RP2040, which I have built with before. I chose the RP2354 version though as it includes 2mb of Flash memory, removing the need for an additional module. This was a cost, size, and complexity decision. The middle mount USB-C male connector was one of the main things I needed for this design as It just looks so much better and makes it easier to just plug the key in without needing a cable to connect to a device. Most importantly I went for what works and is recomended by Raspberry Pi for the RP2350 to make sure this works.


<img src="./images/image-12.png" alt="Alt Text" width="500">


## PCB Design Info
This is my first attempt to solder a PCB with a Hot-Plate. With that in mind all the capacitor, resistor, packages are 0603 to make it easier to place them. It was challenging to keep in mind both the need for thid to be manufacturable by myself on-top of being compact as is the nature for a 2FA key, making this the most compact PCB I have ever designed. The middle mount USB-C male connector is the reason for the 0.8mm thickness of the PCB as it is what is required to be able to implement, but it was definitely the bigges pain as it just made verything dificult, specially the UBD data lines.


<img src="./images/image-16.png" alt="Alt Text" width="500">


<img src="./images/image-20.png" alt="Alt Text" width="500">


<img src="./images/image-17.png" alt="Alt Text" width="500">


## WARNING
This key is intended as a fast method of signing into non-sensitive accounts. This key is NOT to be used for sensative info like Bank Accounts because the physical security of the key is limited, so if missplaced accounts may be compromised.


## 3-Model
Onshape: [PICO-KEY](https://cad.onshape.com/documents/fc3b99cb5d8eafd2afb3aaa5/w/67da2af017c64b1f109c5a27/e/dcdeeea7c73fd4b80fae9ce2?renderMode=0&uiState=6b0bb50ac88902c41be91680)