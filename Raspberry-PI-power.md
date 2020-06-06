You have two options to power the TIPI/32K's Raspberry Pi ZeroW.  Power the Pi off the console or power the Pi externally.  Both options have merits and drawbacks.  

### Raspberry Pi powered Internally 

The first option is to power the Pi off the TIPI/32K, which is powered off the console.  This is a very slick configuration as the TIPI/32K will have no wires, and it will operate great this way.  The main issue is the PI **MUST** be properly shut down before power is removed or you risk corrupting the SD flash card.  As long as you can remember to shutdown the PI before turning off your console, this is a great option.

Options for shutting down the PI before console shut down include:
* Run "CALL TIPI" from basic and then pres 'H' to halt the PI.
* From the TIPI's web interface "http://tipi:9900/", go to the the 'My TIPI' and 'Shutdown RPi' option in the menu.
* From the Pi's Linux console (SSH or monitor/keyboard) login as 'tipi' (password ‘tipi’) and execute 'sudo shutdown now'

To connect Pi power to the internal TIPI/console power, plug a jumper wire from pin 2 on the Pi's IO connector to the +5V tap on the left rear corner of the TIPI/32K board.  A header will need to be added to the Pi's IO pins to accommodate this.

![Jumper](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200512_160428.jpg)

### Pi powered externally

The second option is to power the Pi externally using either a standard Raspberry Pi power supply, or a cell phone wall wort.  This is a great option if you plan to leave you Pi powered all the time.  This not only elimates the need to shutdown the Pi before console power down, thus reduces the possibility of corruption issues with console power loss, but also allows access the the Pi's file system, even when the console is off.  This will allow you to add and delete files remotely, and even to share the TIPI disk files with your Classic 99 emulator in real time with the console powered off.  

Its best to use a good raspberry Pi supply with an integrated power switch since the Pi has no power switch, and the Micro USB can wear out if cycled too many times.  To connect Pi power to the external power, plug a Micro USB power supply into the Pi's rear USB connector.  

![External](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200527_135932.jpg)

You can use a right angle adapter so the power cord is facing rearward and can be accessed from the rear of the speech housing (Access hole will need to be added to the housing).  One that will work is this [this adapter]( https://www.amazon.com/gp/product/B01C6031MA).  

![Adapter](http://www.lilyandgrace.com/2018/_sfpg_data/preview/2020C/20200527_135226.jpg)

You’ll need to trim the corner a little due to interference with an internal rib, but its very workable.   You will still need to shut down the Pi before removing external power.

For details on how to install your TIPI/32K in the speech synthesizer housing, see the [Speech-housing-install](https://github.com/jgparker/tipi/wiki/Speech-housing-install) page.

