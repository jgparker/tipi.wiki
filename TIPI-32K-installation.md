## TIPI-32K Installation prerequisites:

* TIPI-32K board
* Raspberry PI Zero W with TIPI/32K specific header 
(pins 31-40 backside) and optional power header Pins 2 or 4 topside)
* SD-card with Jedimatt42's SD-Card image flashed (instructions below and on the TIPI Wiki)
* Suitable power supply for Raspberry Pi (Optional, any Mico USB 5v supply should work).    
* A good used Speech Synthesizer or 3D printed housing (Optional)

A suitable board to board connector is included with the TIPI/32K baord for the Pi to  TIPI connection.
A 2x2 header is also include, which can be used to input power from the TIPI to the Pi for the wireless option.

### Determine CRUBASE

The TIPI-32K ships (if built by J-Data) with the CRUBASE set to >1000 (no cru jumper set).  This should work fine for most applications.  For a common card CRU chart go here: [CRUBASE](https://github.com/jedimatt42/tipi/wiki/crubase)

The TIPI/32K has the ability to disable the internal 32K RAM.  This is done to allow the use of external memory, such as a PEB 32K card, or a 1 MB SAMS sidecar.  Its disabled by selecting an CRUBASE of >1800 or higher.  This means the right most jumper is placed.  When in this mode, the external RAM will used in place of the internal RAM.

### Setup the micro-sd

Download the SD Card Image for your Raspberry PI. The image works on both a Raspberry PI 3, and a PI Zero W. 

The SD Card Image is on my download page or in Jedimatt42's [Downloads](https://github.com/jedimatt42/tipi/wiki/Downloads) page and is common to all TIPIs.

Flash the SD Card Image to a 2GB or greater micro-sd card. I'd recommend using Etcher to flash the image. It is supported for Linux, Windows and OS X.

### Connect to the PI

See the [Raspberry-PI-Hardware](https://github.com/jgparker/tipi/wiki/Raspberry-PI-hardware) page for details on the board to board connector installation and how to connect the TIPI/32K and Raspberry PI.

Plug the Pi ZeroW into the TIPI/32K board with the SD card facing the front of the box.  If you’re powering the PI off the TIPI, connect the jumper from the TIPI/32K power tap to Pin 2 or 4 of the Pi.  If the pi will be powered externally, Jumper should not be placed and a suitable Micro USB power supply should be used.  I recommenced a Raspberry Pi power supplies with an in-line power switch to ease power cycling when needed.  

### Power up the PI

If used, attach the power cable to the PI. It will boot. PI's don't have power switches. Connect the TIPI-32K to the console and power it on. Let the PI finish booting, only takes a minute.

**Note: Do NOT remove power from the PI without shutting down the PI first.  This is especially important if the pi is powered by the console. (covered later)

You do not need a monitor or keyboard attached to the PI, but it can be helpful.  SSH'ing into the Pi can serve the same purpose, but will not be possible until after the Wifi is setup on the Pi.

### First Use

Turn on your 4A. You should see a traditional title screen.

### Setup WiFi with TIPICFG

The image contains a configuration tool, in the form of an EA5 program image:

Load TIPI.TIPICFG by going to TI BASIC and entering:

`CALL TIPI`

Upon load, it will read the PI.STATUS file, and PI.CONFIG file, and present some interesting bits. Initially you won't have an IP address unless you used ethernet. The drive mappings will be blank, as well as the wifi settings.

If you are to use WiFi, set the SSID, and PSK by pressing 'S' and entering the SSID value, and then press enter. Then press 'P', enter the pre-shared-key for your wifi ( this is usually your 'wifi-password' ) and press enter. Editing is limited, supports F3 to erase to end of line, along with F1, F2 and arrow keys. If you press enter, want to undo what you typed, you can press 'R' to reload, or just press 'P' or 'S' again and re-enter the value.

Once you have what you want on the screen, you can press 'W' and the configuration will be written. The Raspberry PI will reboot. Reading will block until the TIPI services are all back up and running. When it is done, you should see an IP address.

'Q' exits without saving any changes.

Note: At this point an upgrade may be presented. For best results grow the sd-card partition first!
Manual WiFi Setup

If you have special configuration requirements, the Raspberry PI sd-card image supports a headless bootstrap model. You create a wpa_supplicant.conf file in the boot with the necessary WiFi configuration details. Follow the guidance provided at raspberrypi.org headless.md.
Grow your sd-card partition

** Old sd-card images (before Novvember 2019) were 2GB images and must be installed to 4GB or larger sd-cards. The root filesystem must be expanded to fill the remaining space. Below is the procedure to do this. New images are 4GB already, and do not have to be expanded, although you are limited to 4GB if you do not.**

You can ssh into the Raspberry PI, and use raspi-config to extend the partion to enable all of your space.

Login to the raspberry PI from your TI by going into TI BASIC and entering:

`CALL TIPI("TIPI.NET.TELNET")`

At the HOST and PORT prompt, enter localhost and 23

`HOST: localhost`
`PORT: 23`

You will be brought to a login prompt. The user name is 'tipi' and password is 'tipi'

Now to grow the file system. The sudo command will prompt you for your password again before executing the command with 'root' user privilege. This is the password for the 'tipi' user.

`sudo raspi-config --expand-rootfs`

It will finish, and show some mount errors, and ask you to reboot. Enter:

`sudo reboot now`

The TI will lock up with the TIPI light on. Power off the TI. Now just wait about a minute, and you should be ready.

If you want to check that the root filesystem grew correctly, you can log back in using the TELNET client, and use the following command:

`df -k .`

### Transfering files

There is an early web administration interface at:

`http://<ip-address>:9900`

To get your TIPI's IP address, go back to TI BASIC and run TIPICFG by entering:

`CALL TIPI`

The IP address should be shown near the upper right. Now you can compose the url in your browser's address bar.

Open it up, and you can browse the files hosted on your TIPI, as well as upload files. The TIPI.TIPICFG tool should already be visible.

TIPI expects all files to be in TIFILES format. If you use the 'upload' feature from TIPI's web ui, it will auto-convert v9t9 FIAD files (such as HDX files) to TIFILES format.

Disk images are not directly supportted, however you can upload most .DSK image files via the web-ui or file share, and they will be automatically extracted into a directory matching the volume name.

You can also use programs like Ti99Dir, or TiImageTool or xdm99 to convert whatever format you have into TIFILES.

the web ui is incomplete There are functions in the top menu bar that appear to do nothing, such as 'settings'.