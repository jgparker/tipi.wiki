### Raspberry PI Power Options.

### Pi powered Internally 

You have two choice on power the Raspberry Pi.  One is to power the Pi off the TIPI/32K, which is powered off the console.  This is a very slick option as the TIPI/32K will have no wires, and it will operate great this way.  The main issue is the PI must be properly shut down before power is removed or you risk corrupting the SD flash card, which is needed for the Pi's OS and boot.  As long as you can remember to shutdown the PI before turning off your console, this is a great option

Options for shutting down the PI include:
* Running 'CALL TIPI' in BASIC and then pressing 'H' for halt and waiting for the Pi to shut down.
* Shutting down the PI from the Pi's web interface ('http://tipi:9900/')
* Shutting down the Pi from its Linux console.  (SSH or keyboard and monitor)

To connect Pi power to the internal TIPI/console power, plug a jumper wire from pin 2 on the Pi's IO connector (must be added) to the +5V tap on the left rear corner of the TIPI/32K board 

![Jumper](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200512_160428.jpg)

### Pi powered Externally

The Second option is to power the Pi externally using either a Standard Raspberry Pi power supply, or a cell phone wall wort.  This is a great option if you plan to leave you Pi powered all the time.  This not only eliminates the possibility of corruption issue with console power loss, but allows access the the Pi's file system, even when the console is off.  This will allow you to add and delete files remotely, and even to share the TIPI disk directories with your Classic 99 emulator, to seamlessly share files between the two.  

I recommend a good raspberry Pi supply with an integrated power switch since the Pi has no power switch, and the Micro USB can wear out if cycled too many times.  

To connect Pi power to the external power, plug a Micro USB power supply into the Pi's rear USB connector.  I recommend using a right angle adapter so the power cord is rear facing and can be accessed from the rear of the speech housing.  

![Adapter](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200512_160428.jpg)

![External](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200527_135932.jpg)


