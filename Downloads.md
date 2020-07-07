## Downloads

For setting up your TIPI/32K board:

* [tipi-sdimage-buster-2.3.zip](http://www.lilyandgrace.com/ti/TIPI-32K/ISO/tipi-sdimage-buster-2.3.zip) - (4GB image) - TIPI Raspberry PI PI Zero W SD - Card Image (2020-07-07). 
This is unchanged from standard TIPI.  Modifications available at github/jedimatt42

For building or upgrading a TIPI:

* [tipi-dsr-2020-05-25.zip](https://www.jedimatt42.com/downloads/tipi-dsr-2020-05-25.zip) - TIPI DSR ROM - 32k binary EPROM image (2020-05-25). This is unchanged from standard TIPI.

* [tipi-32k_top.jed](http://www.lilyandgrace.com/ti/TIPI-32K/CPLD/tipi-32k_top.jed) - TIPI/32k CPLD .jed file V3 - This is unique to this TIPI-32K and may cause issues if used with the Sideport or PEB TIPI versions.  See separate [wiki page](https://github.com/jgparker/tipi/wiki/CPLD-Programming) on how to program this file into the CPLD with your Raspberry Pi!  This is currently Version V3, which makes the fourth CRUBASE pin a "disable internal DRAM" pin, allowing for RAM external to the TIPI/32K to be used.  This version does limits the CRU address to a range of >1000 to >1700 as the fourth address bit is no longer used for the address. 

*  [TIPI-32K PCB and SMT files](http://www.lilyandgrace.com/ti/TIPI-32K/PCB/)  - TIPI/32k PCB FAB files (Gerbers) and SMT build files (BOM, Placement) files.

* [Atariage TIPI enabled software listing](https://atariage.com/forums/topic/278913-tipi-enabled-software-listing/)
