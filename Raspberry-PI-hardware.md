### Raspberry PI hardware 

The TIPI/32K design is intended for use with a Raspberry Pi ZeroW, mounted in a board to board configuration.  

![Pi](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTA2XzE2MTYyMi5qcGcqZWVhMjhkZmJiODViY2Y1MWIzZmI4NjE3YTJmZTY5NWY)

The only required modification is to install the appropriate board to board connector on pins 31 through 40 on the back side of the board.  

![Samtec](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTMwXzE3MTUxNC5qcGcqZjIzMmUyZGMwNzEyM2Q3OGU2MmVmZWI4MmYwMDViNDM)

I recommend using the [Samtec ESQ-105-23-T-D](https://www.digikey.com/product-detail/en/samtec-inc/ESQ-105-23-T-D/SAM12520-ND/6692284)  as it is just the right height to make the Pi's SD card accessible from the speech synthesizer door.  This connector come with the TIPI/32K board.

![Door](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTMwXzE3MTUzNy5qcGcqZjczMzY3ZTU1NmIxNzUwOGY3YzI1YjM5ODMzYzA2Yjk)

An optional header can be added to pins 2 and/or 4 to allow the Raspberry Pi to be powered from the TIPI/32K power tap or from an external 5V source.  

![Jumper](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTEyXzE2MDQyOC5qcGcqZWFmZmQ1MWUxOWM4Y2E3MmNkOGUzNjk4ZDNhZDFiZmU)

Also, if you want to use the Pi to program the CPLD on the TIPI, you may want to add header pins to pin 7,9,11,13,15, which can then be jumpered over to the JTAG header on the TIPI.  Programming details can be found [here](https://github.com/jgparker/tipi/wiki/CPLD-Programming).

![CPLD](http://www.lilyandgrace.com/2018/index.php?cmd=preview&sfpg=MjAyMEMvKjIwMjAwNTI1XzEwMjYyMS5qcGcqMTRjNjE3ZjYyNDZkNDkzNThmNmJiNWM2NDc3NWRkYjQ)