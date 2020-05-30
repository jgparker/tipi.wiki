# Welcome to the TIPI/32K wiki!

This Wiki cover items specific to the TIPI/32K designed to fit in the Speech Synthesizer housing.
For all things related to the normal TIPI, see Jedimatt42's wiki

[https://github.com/jedimatt42/tipi/wiki](https://github.com/jedimatt42/tipi/wiki)

What is TIPI/32?

TIPI/32k is a Version of the original TIPI designed by Jedimatt42 and Electriclab, but modified to fit in the TI-99/4 speech synthesizer housing.  It combines both the sideport TIPI and the sideport 32K memory expansion.  The primary Goals of this version are to

* Make a smaller, neater package for the TIPI, fitting into the original TI-99/4 look and feel.  
* Reduce cost of the TIPI by integrating the TIPI and 32K cards, and by designing for low cost production
* 

Known TIPI Configurations:
* Sideport model is available requiring a Jedimatt42 style 32k adapter.
* Peripheral Expansion Box board is available, called TipiPEB.
* J-Data's combined TIPI/32K - specific info: https://github.com/jgparker/tipi/wiki

Getting Started (Start Here!!!)

TIPI/32K Installation

Info Links

Source code - Jump in! Or just browse to understand.

Atariage Support Thread

Atariage Development Thread

## Where to buy

Buy assembled at ArcadeShopper

You must still provide your own Raspberry PI Zero W, micro-sd card, 
and 2.5amp or greater power supply to the Raspberry PI.

## To build it yourself

To build a TIPI32K board yourself you'll need:
 
* A method to program the Xilinx CPLD (your Raspberry pie and 5 jumper wires or Xilinx CPLD programming cable)
* EPROM programmer
* A place to fab pc boards
* A source parts. 
* A good Soldering Iron (How good depends if if you solder the SMT parts yourself or not)

The design files are in github under the hardware folder for this specific project. They are in KiCad format. You can install KiCad, if you want ot modify gerbers (for a new vendor), and review the schematic and pc board layout as well as the parts mapping for the BOM. 

I strongly recommend you order the boards with SMT parts placed.  All properly formatted BOM, Placement and gerber files are located in the SMT directory on Github.  

I source most parts from JCLPCB, DigiKey, and ebay.  
A complete BOM with links to the vendors is in the TIPI/32k HW repository 