*Extracted from the old Wordpress blog.*

**This Article can also be found here with pictures:
https://github.com/NicoHood/Hoodloader#flashing-new-firmware-with-dfu-and-flip**

This article is mainly made as an explanation on how to install the Hoodloader which is included in the <a href="https://github.com/NicoHood/HID" target="_blank">HID Project</a>. But you can also flash other firmwares to your Arduino. This tutorial is for <strong>Windows and R3 versions only</strong>. This method is called "Device Firmware Upgrade" and also works on Linux/Mac and older versions but its not explained in this article.

<strong>What you need: Arduino Uno/Mega, USB Cable, a normal jumper wire, <a href="http://www.atmel.com/tools/flip.aspx" target="_blank">Flip</a></strong>

<!--more-->
<h1>Flashing the new firmware</h1>
<strong>Install Flip</strong> first. This will also install the needed DFU drivers to flash the new firmware. Start Flip.

<strong><span style="text-decoration:underline;">Briefly</span> short these two pins </strong>of the 16u2 with a Wire<strong> (the jumper is only to show the connection)</strong>. If you have an older Version than the R3 please google how to get in DFU mode. Today everybody should have an r3 so no resistor and complicated stuff is needed.

<a href="http://nicohood.files.wordpress.com/2014/06/dfu_bridge.jpg"><img id="i-136" class="size-full wp-image" src="http://nicohood.files.wordpress.com/2014/06/dfu_bridge.jpg?w=650" alt="Image" /></a>

The device should now show up as Atmega16u2 in the device manager. If not or if you get Error: <strong>"AtLibUsbDfu.dll not found"</strong> install the drivers manually from the device manager. Right click the unknown device and select the Flip installation path to search the drivers.

Click the IC Button an select <strong>Atmega16u2. (same for Uno/Mega).</strong>

<a href="http://nicohood.files.wordpress.com/2014/06/flip_1.png"><img id="i-140" class="size-full wp-image" src="http://nicohood.files.wordpress.com/2014/06/flip_1.png?w=623" alt="Image" /></a>

<strong>Click File-&gt;Load Hex File</strong> and select the Firmware. (The Lite version is only if you have any bugs. Please report bugs.)

<a href="http://nicohood.files.wordpress.com/2014/06/flip_2.png"><img id="i-142" class="size-full wp-image" src="http://nicohood.files.wordpress.com/2014/06/flip_2.png?w=623" alt="Image" /></a>

Click the USB Cable and<strong> click open</strong>.

<a href="http://nicohood.files.wordpress.com/2014/06/flip_3.png"><img id="i-144" class="size-full wp-image" src="http://nicohood.files.wordpress.com/2014/06/flip_3.png?w=624" alt="Image" /></a>

<strong>Click run</strong> to upload the firmware. Uncheck Reset and click Start Application to restart your Arduino. Or just <strong>replug the cable</strong>.

You probably need to <strong>install new drivers for the new firmware.</strong> Right click the device in the device manager and select the .inf file provided with the firmware. Or just right click the .inf file and hit install.

You are done! Have fun with your new Arduino Firmware.
<h1>Deactivate HID function</h1>
Its possible to deactivate HID if you messed up something in the code and cannot return easily.
Just short these two pins permanently until you have uploaded your new, working sketch:

<a href="https://nicohood.files.wordpress.com/2014/06/no_hid_bridge.jpg"><img class="alignnone size-large wp-image-200" src="http://nicohood.files.wordpress.com/2014/06/no_hid_bridge.jpg?w=625" alt="No_HID_Bridge" width="625" height="468" /></a>
<h1>Downloads:</h1>
<a href="http://www.atmel.com/tools/flip.aspx" target="_blank">Hoodloader
Flip</a>