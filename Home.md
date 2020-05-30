# Welcome to the TIPI/32K wiki!

This Wiki cover items specific to the TIPI/32K designed to fit in the Speech Synthesizer housing.
For all things related to the normal TIPI, see Jedimatt42's wiki

[https://github.com/jedimatt42/tipi/wiki](https://github.com/jedimatt42/tipi/wiki)

* By defalut, the TIPI/32K comes with the jumper (r7) to power the Tipi off the console power.

What is TIPI/32?

TIPI/32k is a Version of the original TIPI designed by Jedimatt42 and Electriclab, but modified to fit in the TI-99/4 speech synthesizer housing.  It combines both the sideport TIPI and the sideport 32K memory expansion.  The primary Goals of this version are to

* Make a smaller, neater package for the TIPI, fitting into the original TI-99/4 look and feel.  
* Reduce cost of the TIPI by integrating the TIPI and 32K cards, and by designing for low cost production
* 

Configurations:
J-Data's combined TIPI/32K - specific info: https://github.com/jgparker/tipi/wiki
sideport model is available requiring a Jedimatt42 style 32k adapter, or something with equivalent header connector such as the sideport SAMS memory adapter.
Peripheral Expansion Box board is available, called TipiPEB.

Getting Started (Start Here!!!)

TIPI/32K Installation

Info Links

Source code - Jump in! Or just browse to understand.

Atariage Support Thread

Atariage Development Thread

Where to buy

Buy assembled at ArcadeShopper

You must still provide your own Raspberry PI Zero W, micro-sd card, 
and 2.5amp or greater power supply to the Raspberry PI.

To build it yourself

Requires a method to program the Xilinx CPLD (Xilinx CPLD programming cable or your Raspberry pie  and 5 jumper wires) , eprom programmer, a place to fab pc boards, and sourcing parts. The design files are in github under the hardware folder for this specific project. They are in KiCad format. You can install KiCad, if you want ot modify gerbers (for a new vendor), and review the schematic and pc board layout as well as the parts mapping for the BOM. I source most parts from JCLPCB, DigiKey, and ebay.  A complete BOM with links to the vendors is on the 