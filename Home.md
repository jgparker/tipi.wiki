# Welcome to the TIPI/32K wiki!

This Wiki cover items specific to the TIPI/32K version of the TIPI.
For all things common to the normal TIPI, please see [Jedimatt42's TIPI wiki](https://github.com/jedimatt42/tipi/wiki).  This Wiki is still very much a work in progress, but I will update and refine as quickly as I can.  

[https://github.com/jedimatt42/tipi/wiki](https://github.com/jedimatt42/tipi/wiki)

What is TIPI/32K?

![TIPI-32K](https://atariage.com/forums/uploads/monthly_2020_04/image.thumb.png.b5e0722455259a682a73cf1ef65c9011.png)

TIPI/32k is a derivative of the original TIPI HW designed by Jedimatt42 and ElectricLab, but modified to fit in the TI-99/4 speech synthesizer housing.  It combines both the sideport TIPI and the sideport 32K memory expansion into a single PCB.  The primary goals of this version are to:

* Make a smaller, neater package for the TIPI, fitting nicely into the original TI-99/4 look and feel.  
* Reduce cost by integrating the TIPI and 32K cards, using the Pi ZeroW and designing for low cost production.
* Have some fun with the TIPI, and getting TIPIs in the hands of more of us casual TI-99/4A users.

Getting Started (Start Here!!!)

[TIPI/32K Installation](https://github.com/jgparker/tipi/wiki/tipi-32k-installation)
[Design Files - Jump in! Or just browse to understand.](https://github.com/jedimatt42/tipi/tree/master/hardware/tipi-speech)

[Atariage Development/ Support Thread](https://atariage.com/forums/topic/304361-tipi-in-a-speech-synthesizer-housing/)

## Where to buy

[Buy assembled Boards at ArcadeShopper](https://www.arcadeshopper.com/wp/?page_id=11#!/Combo-32k-TIPI-pcb-PREORDER/p/202179717/category=51383217)

You can provide your own Raspberry PI Zero W, micro-sd card, housing (optional),
and power supply for the Raspberry PI (optional) or source them from [ArcadeShopper](https://www.arcadeshopper.com)

## To build it yourself

To build a TIPI-32K board, you'll need:
 
* A method to program the Xilinx CPLD 
(either a Raspberry pie and 5 jumper wires or Xilinx CPLD programming cable)
* An EPROM programmer (TL866 is a good choice)
* A place to fab pc boards (I use jlcpcb.com)
* All parts in the BOM
* A good Soldering Iron (How good depends if if you want solder the SMT parts yourself or not)

The design files are in github under the hardware folder for this specific project. They are in KiCad format. You can install KiCad, if you want ot modify gerbers (for a new vendor), and review the schematic and pc board layout as well as the parts mapping for the BOM. 

If you do want to build your own, I strongly recommend you order the boards with SMT parts already placed.  All properly formatted BOM, Placement and Gerber files are located in the [SMT](https://github.com/jedimatt42/tipi/tree/master/hardware/tipi-speech/gerbers/SMT%20files) directory on Github.   

I source most parts from JCLPCB, DigiKey, and ebay.  
A complete [BOM ](https://github.com/jedimatt42/tipi/blob/master/hardware/tipi-speech/gerbers/SMT%20files/TIPI-32K-SS-BOM-V1.xls)with links to the vendors is in the TIPI/32k HW repository.