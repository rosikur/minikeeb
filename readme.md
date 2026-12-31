## Minikeeb

# Note to the Reviewer

I changed the bom to be in budget, there Firmware is alr there its in the minikeeb folder(becaause of some weird kmk thingy)the leds were changed to the sk6803 mini E which wasnt changed in the PCB and Schematic as its a Drop in replacement. As requested I added decoupling Capis and the Resistor on DIN was removed and a level shifter added H5 was also changed to the correct Footprint assembley will be by myself(No pcba no stencil) I didnt edit the vdd traces as i dont have time.

# Why

I love working outside my apartment but I hate using an Ipad keyboard so I decided I will be making my Own keyboard which the name implies will be mini off we go!

# Features

- SK6812 Mini E LEDs
- Chiron V2 Low Profile Switches
- Pi Pico
- LP Keycaps
- Change Colors with the button next to enter + alt + arrows
- 3d printed Keycaps
- tight Spacing
- Shine Through LEDs

# CAD Model:

It fits via 4 M3 screws and one M1 Screw
It all gets Printed in one piece or 2 pieces if you have a smaller Printer
I recommend printing it in transparent material
![keyboard with case](https://cdn.hackclub.com/01a285be-3cf5-76ad-82ee-9f283d1957c8/img_2441.png)
This is the link for the [keycap files](https://www.printables.com/model/940930-basic-choc-keycap-choc-spaced-for-choc-v1-and-v2/files), but im not sure if they work with the tight layout; I would do a test Print!

# Schematic & PCB

Making the Schematic was a bit tricky but I got trough it , especially the LEDs here is how it looks like:

![alt text](https://cdn.hackclub.com/01a2860f-3380-7ceb-a49d-1d66100627f7/Screenshot%202026-12-17%20230016.jpeg)
![alt text](https://cdn.hackclub.com/01a2860f-3475-791e-9924-19b16304c359/Screenshot%202026-12-17%20225856.jpeg)
![alt text](https://cdn.hackclub.com/01a2860f-3556-7efe-a3c7-045e0a985ac1/Screenshot%202026-12-17%20225804.jpeg)

Making the PCB was very disheartining and annoying especially because I had to do it TRICE at first I had wrong spacing 18x17 instead of 17x18 (Or the otherway) second I used the wrong Footprint and it finally worked the third time
[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/rosikur/minikeeb/tree/main/pcb)

# Firmware

Firmware is made on rmk so yeah nothing to say more

# Bill of Materials

| Item Name                        | Quantity            | Price (Total, USD) | Link                                                                                                                     | Notes                          |
| -------------------------------- | ------------------- | -----------------: | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| Kailh Low Profile Brown Switches | one pack of 90 pcs  |             $42.90 | [AliExpress](https://a.aliexpress.com/_EyMYdIi)                                                                          | cool                           |
| SK6812 Mini E                    | one pack of 100 pcs |              $5.43 | [AliExpress](https://a.aliexpress.com/_EytUH3M)                                                                          | pretty                         |
| Raspberry Pi Pico                | 2                   |              $8.46 | [AliExpress](https://a.aliexpress.com/_EuS2EFs)                                                                          | i love the one from vccgnd.vom |
| 1N4148WS                         | ~70                 |             ~$5.00 | [TME](https://www.tme.eu/de/en/details/1n4148ws-dio/smd-universal-diodes/diotec-semiconductor/1n4148ws/)                 | no more bending                |
| PCB                              | 5                   |             $60.00 | [KiCanvas](https://kicanvas.org/?repo=https://github.com/rosikur/minikeeb/tree/main/pcb)                                 | kinda overpriced               |
| 3D Filament                      | 1 kg (about 3 lbs)  |             $17.06 | [Amazon](https://www.amazon.de/eSUN-Transparent-verbesserter-Schlagz%C3%A4higkeit-Hitzebest%C3%A4ndigkeit/dp/B0H2YQ9KBB) | tres important                 |
| **Total**                        |                     |        **$138.85** |                                                                                                                          |                                |

## AI Usage

Claude was used as Second eyes(pcb review) it found multiple Critical Issues which I am Thankful for.
The Firmware was also coauthored by Claude (I aint doing 0.1 0.2 0.3) which is perfect for repetetive tasks
