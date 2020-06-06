### Raspberry Pi powered Internally 

You have two choice on power the Raspberry Pi.  One is to power the Pi off the TIPI/32K, which is powered off the console.  This is a very slick option as the TIPI/32K will have no wires, and it will operate great this way.  The main issue is the PI must be properly shut down before power is removed or you risk corrupting the SD flash card.  As long as you can remember to shutdown the PI before turning off your console, this is a great option

Options for shutting down the PI include before console shut down:
* Run "CALL TIPI" from basic and then pres 'H' to halt the PI.
* From the TIPI's web interface "http://tipi:9900/", go to the the 'My TIPI' and 'Shutdown RPi' option in the menu.
* From the Pi's Linux console (SSH or monitor/keyboard) login as 'tipi' (password ‘tipi’) and execute 'sudo shutdown now'

To connect Pi power to the internal TIPI/console power, plug a jumper wire from pin 2 on the Pi's IO connector (must be added) to the +5V tap on the left rear corner of the TIPI/32K board 

![Jumper](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200512_160428.jpg)

### Pi powered Externally

The Second option is to power the Pi externally using either a standard Raspberry Pi power supply, or a cell phone wall wort.  This is a great option if you plan to leave you Pi powered all the time.  This not only eliminates the possibility of corruption issues with console power loss, but allows access the the Pi's file system, even when the console is off.  This will allow you to add and delete files remotely, and even to share the TIPI disk files with your Classic 99 emulator in real time.  

Its best to use a good raspberry Pi supply with an integrated power switch since the Pi has no power switch, and the Micro USB can wear out if cycled too many times.  To connect Pi power to the external power, plug a Micro USB power supply into the Pi's rear USB connector.  

![Adapter](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200527_135226.jpg)

You can use a right angle adapter so the power cord is rear facing and can be accessed from the rear of the speech housing.  One that will work is this [this adapter]( https://www.amazon.com/gp/product/B01C6031MA).

![External](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200527_135932.jpg)

You will still need to shut down the Pi when removing power.








If you want to run power to the Pi external in the speech synthesizer housing, try using this [right angle adapter]( https://www.amazon.com/gp/product/B01C6031MA), and cut a hole in the back of the case.  You’ll need to trim the corner a little due to interference with an internal rib, but its very workable. 

![Power](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTI3XzEzNTIyNi5qcGcqZmY2MWRkZjcyYTMzMmNhMmY4NDk2N2NhN2M0YTc5ZTI)

![Rear](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTI3XzEzNTcyMC5qcGcqYWIxYTRkZGU3YzJjMTMyMzg3OWU3YzZkOTQwZTgxZjg)

