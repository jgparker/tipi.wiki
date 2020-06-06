## Building your own TIPI/32K board

To build a TIPI-32K assembly, you'll need:
 
* A method to program the Xilinx CPLD (either [using your Raspberry Pi](https://github.com/jgparker/tipi/wiki/CPLD-Programming) and 5 jumper wires or Xilinx CPLD programming cable)
* An EPROM programmer (TL866 is a good low cost choice)
* A place to fab PCB boards and possibly do the SMT assembly (I use jlcpcb.com)
* All the parts in parts in the [BOM](https://github.com/jedimatt42/tipi/raw/master/hardware/tipi-speech/gerbers/SMT%20files/TIPI-32K-SS-BOM-V1.xls)
* A decent soldering iron (how good depends if if you want solder the surface mount parts yourself or not)

![Built](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200506_161558.jpg)  

### Design files and PCB Fab

All PCB and CPLD design files are in the [Tipi github repository](https://github.com/jedimatt42/tipi/tree/master/hardware/tipi-speech).  The PCB design is in KiCad format. You can install KiCad (free) if you want to modify or just review the schematic and PCB layout.   

All files required to do the PCB build and SMT assembly at the PCB Proto house (JLCPCB) are located at the [SMT](https://github.com/jedimatt42/tipi/tree/master/hardware/tipi-speech/gerbers/SMT%20files) directory on Github.  This includes the BOM, Placement file and Gerber files in proper format for direct uploading to the board house.  These can be used to do a very fast and economical PCB fab and SMT build at JLCPCB, or could be modified for builds at other proto PCB houses.   

I strongly recommend ordering the boards with SMT parts already placed.  This cuts the assembly time down from a few hours to 20 minutes or so.  Soldering the remaining through hole parts is considerably easier than the fine pitch surface mount parts as well. 

![SMT](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200506_115801.jpg)

More details on how to do the SMT set-ups to follow 

I source the remaining non-SMT parts from DigiKey, and ebay.   You can find a complete [BOM](https://github.com/jedimatt42/tipi/raw/master/hardware/tipi-speech/gerbers/SMT%20files/TIPI-32K-SS-BOM-V1.xls) with links to the vendors in the TIPI/32k hardware repository.

The assembly should be somewhat self explanatory since reference designators are given in the BOM and labeled on the PCB, but I will add a more detail explanation with lots of picture as time permits.

### Recommended Soldering Order:

* Surface mount parts (Done by the proto board house hopefully)
* Micro USB connector (optional, only for external TIPI power, harder to solder)
* 44pin edge connector 
* Bottom side RAM socket (2 machined single row sockets)
* Top Side EPROM socket (2 machined single row sockets)
* 2 pin power tap
* RPi, JTAG and CRUBASE headers (all at once)
* LED, decide if this will stick though a Speech housing or not, as needs to be trimmed longer)
* Bottom side R7 5V power SMT jumper (to power TIPI/32K off console)

### Edge Connector Lead Bending and Soldering
There is a trick to bending the leads on the card edge connector for soldering quickly and precisely. You'll need to place the TIPI/32K PCB on a flat plate 0.150" high so the the 44-pin edge connector is exactly centered on the side of the TIPI/32K PCB.

![Plate](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_121635.jpg)

Then bend the leads at a point about two thirds down the pin length, pushing it down onto the PCB with a screw driver as shown below.  The should produce a double bend, one at the connector body and one at the 2/3 point at the PCB.

![Bend](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_121905.jpg)

Bend leads on both side of the connector (Flip the connector, not the PCB), then solder the pins.  

![Connector](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_210053.jpg)

Make sure the first pin is perfectly centered on the pad and that the connector is up against the PCB.  I recommend soldering the four corner pins first on both sides, with the PCB still sitting on the spacer plate.  Then go back and solder the rest after you're happy with the pin centering and location of the connector.  

![Solder](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_122227.jpg)

### Through Hole Solder Assembly Detail

Solder the the Micro USB power connector (Optional), followed by the 44 pin Edge connector.

![RAM Socket](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_210614.jpg)

The two bottom RAM SIP sockets

![RAM Soldered](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_210755.jpg)

The top side EEPRM SIP Sockets

![EPROM](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_211123.jpg)

Solder the 2 pin power tap first. 

![Header Soldered](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_211623.jpg)

Then add the remaining 3 headers at the same time (so the board sits flat on headers.

![Headers](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_211257.jpg)

Install and solder the LED with long enough lead to reach the speech housing outside edge.

![LED](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_211718.jpg)

Add the +5V surface mount zero ohm power jumper to connect console power to the TIPI/32K.

![Jumper](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_211950.jpg)

This is what the completed bottom side should look like.

![Bottom](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_211953.jpg)

And the top side.

![Top](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200601_212006_001.jpg)

Clean with Alcohol or flux cleaner to eliminate residue.

Program the CPLD using the [CPLD Programming instructions](https://github.com/jgparker/tipi/wiki/CPLD-Programming).

Install RAM and EPROM chips, making sure pin 1 notch alight with board markings.  

Install CRUBASE jumper as needed for intended installation (I use none for CRUBASE of >1000).