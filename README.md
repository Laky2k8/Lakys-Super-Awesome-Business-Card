# Laky's Super Awesome Business Card

This is my new, NFC-based business card. I made it based on the [Advent YSWS](https://advent.hackclub.com) Day 3 tutorial, but I thought I would spruce it up with some extras:
those extras being an ultra-low power STM chip for... some uses that I will surely figure out :P Now, an almost total beginner starting a project and then immediately mixing in some pretty high-level microcontroller design; what could go wrong? Spoiler: pretty much everything lmao 😭

In the end I managed to build something that looks... decent (although, to cite a user from the Hack Club Slack after seeing my design, "well i feel a lot better about mine now" 🥀), and actually has some pretty nifty hardware! Other than the base tutorial NFC antenna, chip and LED, I added an STM32L072KBT6 microcontroller and a Micro USB connector (and the accompanying circuitry) to program it, since this MCU is directly programmable via USB :D Setting up the power situation was a bit of a challenge, because theoretically the board can be both plugged in and get an NFC signal at the same time, but with a MOSFET and a Schottky diode (I hope) I managed to whip up a solution that should be able to guarantee a safe power situation. As for actual uses for this thing, I do have some ideas:
- Maybe keep track of how many times the card has been scanned, and send it to my site as some sort of token, maybe even including the timestamp so that I could set up a live feed of the card(s)
- From some research the chip has some builtin sensors like a temperature sensor! Not sure what to do with that but it could be turned into the world's weirdest thermometer
Theoretically this chip should be able to do a LOT more, the constraining part here is the really small amount and short period of being powered from the NFC chip. Maybe a next revision could include a coin cell battery holder or something?

## Bill of Materials

Here is every part with every data KiCAD exported about them:
| Designator              | Footprint                            | Quantity | Value          | LCSC Part # |
|-------------------------|--------------------------------------|----------|----------------|-------------|
| C1, C4, C5              | 0603                                 | 3        | 100n           |             |
| C2                      | 0603                                 | 1        | 1u             |             |
| C3                      | 0603                                 | 1        | 4.7u           |             |
| D1                      | 0805                                 | 1        | LED            |             |
| D2                      | D_SOD-323                            | 1        | BAT54WS        |             |
| Q1                      | SOT-23                               | 1        | DMG2305UX      |             |
| R1                      | 0603                                 | 1        | 1k             |             |
| R2, R3, R4              | 0603                                 | 3        | 10k            |             |
| R5                      | 0603                                 | 1        | 100k           |             |
| SW1                     | SW_SPST_TL3342                       | 1        | SW_Push        |             |
| TP1, TP2, TP3, TP4, TP5 | TestPoint_Pad_D1.5mm                 | 5        | TestPoint      |             |
| U1                      | NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm | 1        | NT3H2111W0FHKH | C710403     |
| U2                      | LQFP-32_7x7mm_P0.8mm                 | 1        | STM32L072KBTx  |             |
| U3                      | SOT-23-3                             | 1        | XC6206P352MR   |             |
| USB1                    | MICROXNJ                             | 1        | MICROXNJ       | C404969     |

In total, 5 boards cost 111€ with assembly. That looks way too much, but divided it's only around 22€ per card, which is not that bad for a fully assembled, sick ass card like this 😎

## Pictures

![Schematic](pictures/schematic.png)
*Schematic*

![PCB design](pictures/pcb_design.png)
*PCB design*

![3D render - front](pictures/pcb_front.png)
*3D render - front*

![3D render - back](pictures/pcb_back.png)
*3D render - back*