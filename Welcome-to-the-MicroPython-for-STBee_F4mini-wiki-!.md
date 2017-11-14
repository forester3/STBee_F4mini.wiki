# Firmware Update

## Download
You can download the latest firmware from https://github.com/forester3/STBee_F4mini/releases

## Preparation
First, disconnect everything from your STBee F4mini board, and disconnect DFU jumper plug, too.
Then connect the DFU jumper plug side "1" to put the board into DFU (Device Firmware Update) mode.
Now connect the STBee F4mini to your computer via USB.

## Flashing
First, install dfu-util via your package manager.
You can list all DFU-capable devices using the -l argument:
> 
$ sudo dfu-util -l