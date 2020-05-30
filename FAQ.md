## TIPI-32K FAQ

See [Jedimatt42's FAQ](https://github.com/jedimatt42/tipi/wiki/FAQ) for questions generic to all TIPI versions.  

### Q: What PI models should I use?
A: Raspberry PI Zero W is the only supported model for TIPI32K.  Other may work but not what it was intended or designed for.  You may still be able to get these for $10 from a few vendors (Sparkfun, CanaKit, Adafruit, Pishop.us)

### Q: How do I connect power to the TIPI?
The TIPI/32K gets power from the console.  If you really want to power the TIPI-32K externally, you can remove jumper R7 from the bottom of the board and run power into the Micro USB on the back of the TIPI-32K

### Q: How do I connect power to the Raspberry Pi?
The Raspberry Pi ZeroW can get power either from the TIPI/console or externally.  
* To power the Pi off the Console/TIPI, run a jumper from the power tap on the TIPI to Pin 2 or 4 on the PI.
* To power the Pi external, connect power to the rear Micro USB connector on the PI.  I recommend [this adapter]( https://www.amazon.com/gp/product/B01C6031MA).

### Q: How do I connect a wireless mouse to the TIPI-32Ki?
* Connect the mouse dongle to the front Micro USB connector on the PI.This requires a right angle adapter and an Micro USB to OTG USB adapters.  I recommend this [right angle adapter]( https://www.amazon.com/gp/product/B01C6031MA), and this [OTG adapter](https://www.amazon.com/gp/product/B015GZOHKW).  

### Q: Does the TIPI-32K work with the 1MB SAMS card
Yes, but you will have to disable the TIPI-32K's internal ram by setting the CRUBASE to >1800 or higher.  This is done by placing the rear most CRUBASE header.  


