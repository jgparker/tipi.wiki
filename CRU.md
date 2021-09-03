## CRUBASE and 32K Disable Jumper settings

TIPI/32K supports CRU address base >1000 thru >1700. The most significant three bits of the cru address base can be set by setting the first 3 pins of the CRUBASE jumper (the three towards the front of the board).  Unlike the regular TIPI, the TIPI/32K has reallocated he last jumper to allow the internal 32K memory to be disable.  This is needed to allow the use of a SAMS card, or any other external memory device.


The pins on the left are all a pull down to ground:


| CRU Header | purpose | 
| --- | --- |
| 4 | 32K Disable |
| 3 | CRU 0100# |
| 2 | CRU 0200# |
| 1 | CRU 0400# |


For a relatively complete list of CRUBASE values see [https://github.com/jedimatt42/tipi/wiki/crubase](Matt's CRUBASE Wiki)

For maximum TIPI functionality, TIPI works best at >1000 if along side an existing floppy controller or >1100 if alone. This allows the DSK1-3, and DSK. <volumename> feature to work.

At higher CRUBASES >1200 - >1F00, "TIPI." and "PI." devices are available, as well as all other low level functionality such as networking features.







