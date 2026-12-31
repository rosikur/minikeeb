## Minikeeb

# Note to the Reviewer

I changed the bom to be in budget, there Firmware is alr there its in the minikeeb folder(becaause of some weird kmk thingy)the leds were changed to the sk6803 mini E which wasnt changed in the PCB and Schematic as its a Drop in replacement. As requested I added decoupling Capis and the Resistor on DIN was removed and a level shifter added H5 was also changed to the correct Footprint assembley will be by myself(No pcba no stencil) I didnt edit the vdd traces as i dont have time. Im aware the bom is still over budget but i will figure something out

# Why

I love working outside my apartment but I hate using an Ipad keyboard so I decided I will be making my Own keyboard which the name implies will be mini off we go!

# Features

- SK6803 Mini E LEDs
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

| Item Name | Quantity | Price (Total, USD) | Link | Notes |
| --- | ---: | ---: | --- | --- |
| Kailh Low Profile Brown Switches | 1 pack | $38.71 | [AliExpress](https://a.aliexpress.com/_bMzXGOHW) | Choc V2 PG1353; verify it holds 66+ switches |
| SK6803 MINI-E 3mA LEDs | 100 | $12.21 | [AliExpress](https://a.aliexpress.com/_bNFQ1j2c) | 66 needed; verify the pinout before assembly |
| Raspberry Pi Pico | 1 | $4.23 | [AliExpress](https://a.aliexpress.com/_EuS2EFs) | Estimated as half of a two-board pack |
| 1N4148WSTR-SMC SOD-323 Diodes | 100 | $3.35 | [TME](https://www.tme.eu/de/details/1n4148wstr-smc/universaldioden-smd/smc-diode-solutions/1n4148wstr/) | 66 needed; bought in TME order 36295657 |
| 100 nF 0603 Capacitors | 100 | $2.21 | [TME](https://www.tme.eu/de/details/0603b104k500ct/) | Walsin 0603B104K500CT; 67 needed |
| 10 uF 0603 X5R 6.3 V Capacitors | 20 | $0.80 | [TME](https://www.tme.eu/de/details/grm188r60j106ke47j/kondensatoren-mlcc-smd/murata/) | Murata GRM188R60J106KE47J; 1 needed |
| 74AHCT1G125GV,125 Level Shifter | 5 | $0.62 | [TME](https://www.tme.eu/de/details/74ahct1g125gv_125/) | Nexperia SC74A; 1 needed; verify the pinout |
| PCB | 5 | $17.60 | [KiCanvas](https://kicanvas.org/?repo=https://github.com/rosikur/minikeeb/tree/main/pcb) | JLCPCB, black, HASL, no PCBA; hand soldered |
| 3D Filament | 1 kg | $17.06 | C3PB | Case and keycaps; check the per-gram price when reordering |
| TME shipping | 1 shipment | $10.06 | | TME order 36295657 |
| JLCPCB shipping | 1 shipment | $15.84 | | PCB order shipping |
| Estimated import charges | 1 estimate | $12.32 | | Switches and LEDs |
| **Total** | | **$135.01** | | |

## AI Usage

Claude was used as Second eyes(pcb review) it found multiple Critical Issues which I am Thankful for.
The Firmware was also coauthored by Claude (I aint doing 0.1 0.2 0.3) which is perfect for repetetive tasks
