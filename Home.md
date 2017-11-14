Welcome to the MicroPython for **STBee_F4mini** wiki !

# Firmware Install / Update

## Download
You can download the latest firmware from https://github.com/forester3/STBee_F4mini/releases

## Preparation
First, disconnect everything from your STBee F4mini board, and disconnect DFU jumper plug, too.
Then connect the DFU jumper plug side _**"1"**_ to put the board into DFU (Device Firmware Update) mode.
Now connect the STBee F4mini to your computer via USB.

## Flashing
First, install dfu-util via your package manager.
Then push "**RST**" switch on the board.
You can list all DFU-capable devices using the -l argument:
~~~
$ sudo dfu-util -l
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to dfu-util@lists.gnumonks.org

Found DFU: [0483:df11] ver=2200, devnum=14, cfg=1, intf=0, alt=3, name="@Device Feature/0xFFFF0000/01*004 e", serial="336536643233"
Found DFU: [0483:df11] ver=2200, devnum=14, cfg=1, intf=0, alt=2, name="@OTP Memory /0x1FFF7800/01*512 e,01*016 e", serial="336536643233"
Found DFU: [0483:df11] ver=2200, devnum=14, cfg=1, intf=0, alt=1, name="@Option Bytes  /0x1FFFC000/01*016 e", serial="336536643233"
Found DFU: [0483:df11] ver=2200, devnum=14, cfg=1, intf=0, alt=0, name="@Internal Flash  /0x08000000/04*016Kg,01*064Kg,07*128Kg", serial="33
~~~
Then write the downloaded firmware to the STBee F4mini:
~~~
$ sudo dfu-util --alt 0 -D STBee_F4mini-20171101-v1.9.3.dfu -d 0483
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to dfu-util@lists.gnumonks.org

Match vendor ID from file: 0483
Match product ID from file: df11
Opening DFU capable USB device...
ID 0483:df11
Run-time device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Setting #0 ...
Determining device status: state = dfuERROR, status = 10
dfuERROR, clearing status
Determining device status: state = dfuIDLE, status = 0
dfuIDLE, continuing
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
file contains 1 DFU images
parsing DFU image 1
image for alternate setting 0, (2 elements, total size = 312632)
parsing element 1, address = 0x08000000, size = 14916
Download	[=========================] 100%        14916 bytes
Download done.
parsing element 2, address = 0x08020000, size = 297700
Download	[=========================] 100%       297700 bytes
Download done.
done parsing DfuSe file
~~~
After the the program finished, disconnect the STBee F4mini from USB and remove the jumper plug.  
Finaly connect the DFU jumper plug side "**0**".
(If you don't connect jumper plug, the board boot from internal flash memory.)

## Firmware version

Once you have flashed the new firmware you may want to check it correspond to the version expected. At the REPL prompt, type
~~~
>>> import os
>>> os.uname()
(sysname='pyboard', nodename='pyboard', release='1.9.3', version='v1.9.3 on 2017-11-02', machine='STBee F4mini with STM32F405RG')
~~~

