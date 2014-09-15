The goal here is to run a simple "Hello World" program on a BlueBasic enabled device. To do this you must first get the BlueBasic code onto an appropriate CC254X device, and then load the Basic program onto the device.

## Getting BlueBasic onto the CC254X
If you don't have a device already preloaded with BlueBasic (probably not), you first need to flash BlueBasic to the device using the [TI CC Debugger](http://www.ti.com/tool/cc-debugger). The easiest way to do this is using Texas Instruments SmartRF Flash Programmer tool (Windows only). It is free and you can find it [here](http://www.ti.com/tool/flash-programmer). Install version 1 on your favorite Windows box. **Don't install version 2.** You will also need to install the CC Debugger device driver which you can find [here](http://www.ti.com/lit/zip/swrc212).

Once everything is installed and the device plugged in, launch the SmartRF Flash Programmer. You should see a screen something like this:

![SmartRF Programmer](images/smartrf01.png)

Connect your device to the CC Debugger. If you are using a TI development kit, it will include information on how to do this. If you're using a third party board or device, you are on your own (sorry!). Once the device is connected, the CC Debugger status should be green (i.e. the LED on the device should be green). If it is red, try pressing the "reset" button on the debugger. Once a device is recognized, you will see a screen like the following.

![SmartRF Programmer & device](images/smartrf02.png)

This is very similar to the previous screen, but now you will see the CC debugger device listed and highlighted in blue.

Now we need to select a file to flash to the device. One might already be selected in the "Flash image:" box, but we're going to navigate to a new one anyway. Current images for the CC2540 and CC2541 can be found [here](../tree/master/hex). There are two images types here - .HEX files and .BIN files. For the moment we are concerned with the .HEX files. The image matching your select chip should be downloaded onto your local machine. For this example we will assume the CC2541 chip is in use. So, we download the [BlueBasic-CC2541.hex](../blob/master/hex/BlueBasic-CC2541.hex) file.

Once downloaded, hit the "..." to the right of the "Flash image:" box to open the standard Windows file selector dialog, navigate to the HEX file and select it. 

![SmartRF Programmer & file selector](images/smartrf03.png)

Now, on the lower left, select the option "Erase, program and verify" and hit the big "Perform actions" button. This started the process of flashing the chip.

![SmartRF Programmer & programming](images/smartrf04.png)

This process can take a minute or so, especially the verification step which reads back what was flashed onto the chip to check for errors. Once the process is completed, you should see something like this:

![SmartRF Programmer & verified](images/smartrf05.png)

Congratulations. BlueBasic is now installed on your device. We can put away the CC Debugger; we won't need it again.

## Writing "Hello World"

...