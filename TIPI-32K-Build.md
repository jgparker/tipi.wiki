## To build the TIPI/32K yourself

To build a TIPI-32K board, you'll need:
 
* A method to program the Xilinx CPLD 
(either a Raspberry pie and 5 jumper wires or Xilinx CPLD programming cable)
* An EPROM programmer (TL866 is a good choice)
* A place to fab pc boards (I use jlcpcb.com)
* All parts in the [BOM](https://github.com/jedimatt42/tipi/raw/master/hardware/tipi-speech/gerbers/SMT%20files/TIPI-32K-SS-BOM-V1.xls)
* A good Soldering Iron (How good depends if if you want solder the surface mount parts yourself or not)

![SMT](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTA2XzExNTgwMS5qcGcqNmZkMTRmYTE0NGUzNGFmZjJjZWMzYTAwYjhiMTU0OGI)

The design files are in the [Tipi github repository](https://github.com/jedimatt42/tipi/tree/master/hardware/tipi-speech).  They are in KiCad format. You can install KiCad if you want to modify gerbers (for a new vendor or to customized the design), or review the schematic and PCB layout as well as the parts mapping for the BOM. 

If you want to build your own, I strongly recommend ordering the boards with SMT parts already placed.  All properly formatted BOM, Placement and Gerber files are located in the [SMT](https://github.com/jedimatt42/tipi/tree/master/hardware/tipi-speech/gerbers/SMT%20files) directory on Github.  These can be used to do a very fast and economical PCB fab and SMT build at JLCPCB, or be modifed for builds at other proto PCB houses.  

![Built](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTA2XzE2MTU1OC5qcGcqN2VkNmE4MjgzNzA2YzdlMTg4ZDU3OTM2OWI5OWVlYTA)  

I source most parts from JLCPCB, DigiKey, and ebay.   You can find a complete [BOM](https://github.com/jedimatt42/tipi/raw/master/hardware/tipi-speech/gerbers/SMT%20files/TIPI-32K-SS-BOM-V1.xls) with links to the vendors in the TIPI/32k hardware repository.