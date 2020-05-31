## TIPI-32K FAQ

See [Jedimatt42's FAQ](https://github.com/jedimatt42/tipi/wiki/FAQ) for questions generic to all TIPI versions.  

### Q: What PI models should I use?
A: Raspberry PI Zero W is the only supported model for TIPI-32K.  Other Pi models may work but not what it was designed for.  You should still be able to buy the Raspberry Pi ZeroW for the cost controlled price of $10.00 from a few vendors (Sparkfun, CanaKit, Adafruit, Pishop.us)

### Q: How do I connect power to the TIPI?
A: The TIPI/32K gets power from the console.  If you really want to power the TIPI-32K externally, you can remove jumper R7 from the bottom of the board and run power into the Micro USB on the back of the TIPI-32K.  I don't know of a reason to do this.  

### Q: How do I connect power to the Raspberry Pi?
A: The Raspberry Pi ZeroW can get power either from the TIPI/console or externally.  
* To power the Pi off the Console/TIPI, run a jumper from the power tap on the TIPI to Pin 2 or 4 on the PI.*
* To power the Pi external, connect power to the rear Micro USB connector on the PI.  I recommend [this adapter]( https://www.amazon.com/gp/product/B01C6031MA).

*The disadvantage of running the Pi off console power is you MUST shut down the PI before you power off the console or you risk corupting the SD card image.  Also, you'll need to wait a minute for the Pi to boot after console power up to use use any TIPI functionality.  

Options for shutting down the PI include before console shut down:
* Run "CALL TIPI" from basic and then pres 'H' to halt the PI.
* From the TIPI's web interface "http://tipi:9900/", got the the 'My TIPI' and 'Shutdown RPi' option in the menu.
* From the Pi's console (SSH or monitor and keyboard) login as 'tipi' and execute 'sudo shutdown now'

If you want to run power to the Pi external in the speech synthesizer housing, try using this [right angle adapter]( https://www.amazon.com/gp/product/B01C6031MA), and this [OTG adapter](https://www.amazon.com/gp/product/B015GZOHKW) adapter and cutting a hole in the back of the case.  You will need to trip the corner a little due to interference from an internal rib, but it is workable. 

![Power](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTI3XzEzNTIyNi5qcGcqZmY2MWRkZjcyYTMzMmNhMmY4NDk2N2NhN2M0YTc5ZTI)

![Rear](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTI3XzEzNTcyMC5qcGcqYWIxYTRkZGU3YzJjMTMyMzg3OWU3YzZkOTQwZTgxZjg)

### Q: How do I connect a wireless mouse to the TIPI-32Ki?
A: Connect the mouse dongle to the front Micro USB connector on the PI.This requires a right angle adapter and an Micro USB to OTG USB adapters.  I recommend this [right angle adapter]( https://www.amazon.com/gp/product/B01C6031MA), and this [OTG adapter](https://www.amazon.com/gp/product/B015GZOHKW).  

![Mouse](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTEyXzE2MDQyOC5qcGcqZWFmZmQ1MWUxOWM4Y2E3MmNkOGUzNjk4ZDNhZDFiZmU)

### Q: Does the TIPI-32K work with the 1MB SAMS card
A: Yes, but you will have to disable the TIPI-32K's internal ram by setting the CRUBASE to >1800 or higher.  This is done by placing the rear most CRUBASE header.  


