## To build the TIPI/32K yourself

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