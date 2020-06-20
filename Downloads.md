## Downloads

For setting up your TIPI/32K board:

* [tipi-sdimage-buster-1.43.zip](https://www.jedimatt42.com/downloads/tipi-sdimage-buster-1.43.zip) - (4GB image) - TIPI Raspberry PI PI Zero W SD - Card Image (2019-11-03). 
This is unchanged from standard TIPI.  Modifications available at github/jedimatt42

For building or upgrading a TIPI:

* [tipi-dsr.zip](https://www.jedimatt42.com/downloads/tipi-dsr.zip) - TIPI DSR ROM - 32k binary EPROM image (2018-06-23). This is unchanged from standard TIPI.

* [tipi-32k_top.jed](http://www.lilyandgrace.com/ti/TIPI-32K/CPLD/tipi-32k_top.jed) - TIPI/32k CPLD .jed file - This is unique to this TIPI-32K version and will cause issues if used with the Sideport or PEB TIPI versions.  See separate [wiki page](https://github.com/jgparker/tipi/wiki/CPLD-Programming) on how to program this with your Raspberry Pi!

This is currently Version V3 of the CPLD, which makes the fourth CRUBASE pin a disable DRAM pin instead, allowing for RAM external to the TIPI/32K.  This limits the CRU address to a range of >1000 to >1700 as the fourth address bit is no longer used.  

* [Atariage TIPI enabled software listing](https://atariage.com/forums/topic/278913-tipi-enabled-software-listing/)
