*Extracted from the old Wordpress blog.*

This article is all about USB HID functions. It will tell you how to use your Arduino as <strong>Mouse (with absolute position as well), Keyboard(with led out report), Consumer(Media) Keys, Power functions(with usb wakeup), Gamepad.</strong> It will work on Arduino Leonardo/Micro/Uno/Mega. Yep you heard right. <strong>It will work on Uno and Mega too with no disadvantage thanks to HoodLoader2 (one time bootloader flash only)!</strong>

I've updated a lot since the release of this post of the HID Project and HoodLoader1 also got an upgrade with HoodLoader2. The HID Project is still up to date, to get the newest update I recommend you to check out the Github pages, since I wont update this post everytime.
<h3><span style="color:#00ccff;"><a style="color:#00ccff;" href="http://nicohood.wordpress.com/2014/11/30/hoodloader2-ready-to-use-usb-hid-for-arduino-unomega/" target="_blank">See the newer HoodLoader2 for Arduino Uno/Mega.</a></span></h3>
<!--more-->
<h1>Installation</h1>
All you need to do is to install the library from the <a href="https://github.com/NicoHood/HID" target="_blank">HID Project</a> properly. See the readme for installation instructions. For the Arduino Uno/Mega you also need to flash the new <a href="https://github.com/NicoHood/HoodLoader2" target="_blank">Hoodloader2</a>.
<h1>How to use the library</h1>
The library is compatible with all listed Arduinos, even if they all work a bit different. Make sure to install it properly and then you can change from a Micro to an Uno very easy. Keep in mind that you always use the begin() functions. In fact they are not essentially needed for a Micro but if you want to switch to an Uno/Mega you do need them and then you wonder why your code is not working/causes errors.

What next? Well i recommend you to connect a button to pin 2 and gnd and just checkout the examples. They are pretty much self explaining. Also see the official documentation on how to use the Keyboard/Mouse library. Keep in mind that you always have to de/activate USB functions due to a memory limit (see readme). Everything else should be described in the readme, so its always up to date.
<h1>A quick example</h1>
A simple example would be the use of some Consumer (former Media) Keys. You can use them to control your Media player for example. You can find this example (in a more detailed version) in the HID Project. You first need to activate Consumer Control (as described in the readme) in order to use this function.

[code language="cpp"]
/*
 Copyright (c) 2014 NicoHood
 See the readme for credit to other people.
*/

const int pinLed = LED_BUILTIN;
const int pinButton = 2;

void setup() {
  pinMode(pinLed, OUTPUT);
  pinMode(pinButton, INPUT_PULLUP);

  // Sends a clean report to the host. This is important on any Arduino type.
  Consumer.begin();
}

void loop() {
  if (!digitalRead(pinButton)) {
    digitalWrite(pinLed, HIGH);

    // See list above for more definitions or the official usb documentation
    Consumer.write(MEDIA_PLAY_PAUSE);

    // simple debounce
    delay(300);
    digitalWrite(pinLed, LOW);
  }
}
[/code]

<h1>Some stuff i want to mention:</h1>
Please read the readme carefully. It should be very easy if you follow the steps carefully. If something is unclear, ask me in the comments. If you like this and come up with a great project or idea, message me. I will post a list of all cool projects in this blog and the readme. Things i want to do (or already did):
<ul>
	<li>Gamecube/Wii to PC adapter</li>
	<li>Old Gameport Wheel to PC adapter</li>
	<li>Music Player control with IR remote</li>
	<li>PC standby/shutdown function controlled by Arduino</li>
	<li>Keyboard troll program</li>
	<li>Keyboard logger</li>
</ul>
<h1>Downloads/Links:</h1>
<ul>
	<li><a href="https://github.com/NicoHood/HID" target="_blank">HID Project</a></li>
	<li><a href="https://github.com/NicoHood/HoodLoader2" target="_blank">HoodLoader2</a></li>
	<li><a href="http://nicohood.wordpress.com/2014/11/30/hoodloader2-ready-to-use-usb-hid-for-arduino-unomega/" target="_blank">HoodLoader2 Blog Entry</a></li>
	<li><a href="https://github.com/NicoHood/HoodLoader" target="_blank">HoodLoader1 [Legacy]</a></li>
</ul>