# Welcome to the rpi3-flask-website wiki!
 For this project I am using the following hardware:<br>
1) <b>Raspberry Pi 3</b><br>
2) An <b>ALPHA</b> Wifi adapter: RTL8812au (Realtek) 802.11a/b/g/n/ac WLAN Adapter which needs to be configured on the Pi3 if using it. Although the RPi3 has builtin WIFI, I  like using the ALPHA for better signal. You can use
Ethernet too. My desk is to far from our router that's in another part of the house. <br>
3) I have an <b>Atolla</b> USB3.0 charging HUB which I plug directly into the Pi3. I connect both a wired mouse and 
keyboard into a 4 USB port <b>Anker</b> hub which I then plug into the Atolla. It reduces the need to use additional USB ports on the RPi3. <br>


### Hardware Used. (I do not make endorsements. Please make your own choices. This is just for ideas)<br>

[Raspberry Pi B](https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92/ref=sr_1_11?s=electronics&ie=UTF8&qid=1543855906&sr=1-11&keywords=raspberry+pi+3+b%2B)<br>
[RPi Power Supply (and switch)](https://www.amazon.com/Enokay-Supply-Raspberry-Charger-Adapter/dp/B01MZX466R/ref=sr_1_5?s=electronics&ie=UTF8&qid=1543856951&sr=1-5&keywords=raspberry+pi+power+cable)<br>
[Atolla Powered USB HUB](https://www.amazon.com/gp/product/B01FO2QS0O/ref=oh_aui_detailpage_o08_s00?ie=UTF8&psc=1)<br>
[Switch Cable for RPI3](https://www.amazon.com/gp/product/B077JYXZLL/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1)<br>
[Anker 4 port USB HUB](https://www.amazon.com/Anker-4-Port-Macbook-Surface-Notebook/dp/B00XMD7KPU/ref=sr_1_4?s=electronics&ie=UTF8&qid=1543856113&sr=1-4&keywords=anker+usb)<b>
<br>Dell (wired) Keyboard with apple-like key touch: [Dell Keyboard](https://www.amazon.com/Dell-Wired-Keyboard-KB216-580-ADMT/dp/B00ZYLMQH0/ref=sr_1_9?s=electronics&ie=UTF8&qid=1543856244&sr=1-9&keywords=dell+wired+mouse)<br>
You have an open USB port for mouse || a wired mouse of your choice. [Check for RPi compatibility: Link [here](https://elinux.org/RPi_VerifiedPeripherals)]<br>
Monitor of your choice with HDMI cable. I use this [monitor](https://www.amazon.com/BenQ-Zowie-inch-Gaming-Monitor/dp/B01H5KKRLO/ref=sr_1_2_sspa?s=electronics&ie=UTF8&qid=1543857313&sr=1-2-spons&keywords=benq+gaming+monitor&psc=1): lots of working space is nice to have. Just saying? <br>

## Getting Things Set Up!
Let the FUN begin!<br>
Grab a coffee, tea, or IPA of choice.

## How-to load the Raspbian Stretch file image on a newly formatted microSD Card:<br> 

In short this is what we will be doing to get the operating system on a microSD card.<br>
Yes... you can multi-task!<br>
1. Download the Raspbian Stretch Zip file.
2. Extract the Zip file
3. Format a microSD Card
4. Transfer (write) the newly (so-called,"fresh") Raspbian Stretch file image to the formatted microSD card.
5. Plug the microSD card with the OS-ie (for my Australian friends) into the Raspberry Pi.
6. Connect all the external hardware and Flip the ON switch. Boot it UP! <br>

### The microSD Card setup:<br>
You will need a [micro-SD card](https://www.amazon.com/SanDisk-Extreme-microSDHC-UHS-3-SDSQXAF-032G-GN6MA/dp/B06XWMQ81P/ref=sr_1_11?s=electronics&ie=UTF8&qid=1543857708&sr=1-11&keywords=micro+card+sd+card). (I recommend 32GB to 64GB.)<br>
You will need a [card reader](https://www.amazon.com/gp/product/B01ARAH6O0/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1).<br>
You will also need an image-writing _tool_ on your PC or laptop. This tool(software) is used to transfer(write) the new Raspbian file image onto the formatted microSD card that is inserted in the card reader awaiting it's brain... thingy... stuff.<br> 
* For Windows you can download the <b>Win32 Disk Imager</b> from Sourceforge [here](https://sourceforge.net/projects/win32diskimager/) or you can use <b>Etcher</b>.<br>
* On a MAC, you have the almighty <b>Terminal</b> which is easy enough. No need to fret, I'll help you out!<br><br>
### Formatting the microSD card: <br>
Prepare the card by formatting it the SD card formatter of your choosing.<br>
   *  [SD Association](https://www.sdcard.org/downloads/formatter_4/index.html ) Memory Card Formatter for both Mac and Window users.
   * [Etcher ](https://www.balena.io/etcher/) is cross-platform. Open Source. Clean/Sharp UI.<br>

3) You can download [Raspbian Stretch](https://www.raspberrypi.org/downloads/raspbian/) here. I always select the ZIP file.<br>
* For <b>Windows and MAC</b> users: Download Raspbian Stretch. By default it will be saved in your Documents folder.<br><br>
### MAC users:<br>
1. When the download of the Stretch OS has finished from the Web, you'll have a pop-up window appear where you have a choice to either save it, or open it with a chosen form of software. Choose the 'Save' radio-button. This will save the download ZIP file to your Downloads directory. It should like this: <b>2018-11-13-raspbian-stretch-full.img</b> 




### Windows users:<br>
1. ZIP file download:<br>
After the Raspbian Stretch 'ZIP' file has fully downloaded a 'file manager' window pops up showing the downloaded ZIP file as: <b>2018-11-13-raspbian-stretch-full.img</b>.<br>  
The Windows operating system (I use here Windows 10) selects an <b>absolute path</b> defaulting to:  [UserName] > AppData > Local > Temp > 2018-11-13-raspbian-stretch-full.zip. <br><b>DON'T DO ANYTHING YET</b>.
* Click the <b>'Extract'</b> menu button under the <b>'Compressed Folder Tools'</b>. _A popup window will open._
* In the 'Extract to' window on the left scroll down and select(click-on) your "Desktop" directory folder to make things simple. Windows will automatically start extracting the file image to your Desktop. You should then see a folder on your desktop with text under it: <b>'2018-11-13...'</b><br>