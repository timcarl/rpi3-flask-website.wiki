# Welcome to the rpi3-flask-website wiki!
 For this project I am using the following hardware:<br>
1) <b>Raspberry Pi 3</b><br>
2) The <b>ALPHA</b> WiFi adapter: RTL8812au (Realtek) 802.11a/b/g/n/ac WLAN Adapter which needs to be configured on the RPi3. The RPi3 has built-in WiFi. I  like using the ALPHA for stronger signal. You can also use
Ethernet. My work environment is set up far from our home router that's in another part of the house.<br>
3) I use an <b>Atolla</b> USB3.0 charging HUB which I plug directly into the Pi3. I connect both a wired mouse and 
keyboard into a 4 USB port <b>Anker</b> hub which I then plug into the Atolla. It reduces the need for additional USB port access on the RPi3. <br>


### Hardware Used. (I make no endorsements. Make your own choices. This is just for ideas)<br>

[Raspberry Pi B](https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92/ref=sr_1_11?s=electronics&ie=UTF8&qid=1543855906&sr=1-11&keywords=raspberry+pi+3+b%2B)<br>
[RPi Power Supply (and switch)](https://www.amazon.com/Enokay-Supply-Raspberry-Charger-Adapter/dp/B01MZX466R/ref=sr_1_5?s=electronics&ie=UTF8&qid=1543856951&sr=1-5&keywords=raspberry+pi+power+cable)<br>
[Atolla Powered USB HUB](https://www.amazon.com/gp/product/B01FO2QS0O/ref=oh_aui_detailpage_o08_s00?ie=UTF8&psc=1)<br>
[Switch Cable for RPI3](https://www.amazon.com/gp/product/B077JYXZLL/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1)<br>
[Anker 4 port USB HUB](https://www.amazon.com/Anker-4-Port-Macbook-Surface-Notebook/dp/B00XMD7KPU/ref=sr_1_4?s=electronics&ie=UTF8&qid=1543856113&sr=1-4&keywords=anker+usb)<b>
<br>Dell (wired) Keyboard with apple-like key touch: [Dell Keyboard](https://www.amazon.com/Dell-Wired-Keyboard-KB216-580-ADMT/dp/B00ZYLMQH0/ref=sr_1_9?s=electronics&ie=UTF8&qid=1543856244&sr=1-9&keywords=dell+wired+mouse)<br>
You have an open USB port for mouse || a wired mouse of your choice. [Check for RPi compatibility: Link [here](https://elinux.org/RPi_VerifiedPeripherals)]<br>
Monitor of your choice with HDMI cable. I use this [monitor](https://www.amazon.com/BenQ-Zowie-inch-Gaming-Monitor/dp/B01H5KKRLO/ref=sr_1_2_sspa?s=electronics&ie=UTF8&qid=1543857313&sr=1-2-spons&keywords=benq+gaming+monitor&psc=1): lots of working space is nice to have. Just saying? <br>

SECTION ONE:<br>
## Getting Things Set Up!
Let the FUN begin!<br>
Grab a coffee, tea, or IPA of choice.

## How-to load the Raspbian Stretch file image on a newly formatted microSD Card:<br> 

In brief, in the following section I will explain how to download a 'fresh' Raspbian Stretch file image and write it onto a newly formatted microSD card. (It is always a good idea to start a Project with a fresh install. It will help to minimize hiccups. Okay, the troubleshooting.).<br>
Yes... you can multi-task!<br>
So, we want to... and, not necessarily in this order, perform the following tasks;<br>
1. Download the Raspbian Stretch Zip file. <br>
You can download [Raspbian Stretch](https://www.raspberrypi.org/downloads/raspbian/) here. (I always select the ZIP file).<br>
2. Extract(unzip) the Raspbian image '.zip' file onto a computer.<br>
I'll show how-to on both Windows and Mac OS below.
3. Format a microSD Card.<br>
4. Transfer (write) the newly (so-called,"fresh") Raspbian Stretch OS file from a computer to a newly formatted microSD card.<br>
The BEST CHOICE and easiest image-writer to use is [Etcher](https://www.balena.io/etcher/).
5. Plug the microSD card with the OS-ie (for my Australian friends) into the Raspberry Pi.
6. Connect all the external hardware.<br>
7. Boot it UP! <br>
## Let's begin.<br>
### Preparation for microSD card formatting:<br>
You will need a [micro-SD card](https://www.amazon.com/SanDisk-Extreme-microSDHC-UHS-3-SDSQXAF-032G-GN6MA/dp/B06XWMQ81P/ref=sr_1_11?s=electronics&ie=UTF8&qid=1543857708&sr=1-11&keywords=micro+card+sd+card). (I recommend either a 32GB to 64GB card size.)<br>
You will need a [card reader](https://www.amazon.com/gp/product/B01ARAH6O0/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1).<br>
You will need an <b>image-writing</b> software _tool_ on your PC or laptop.
This tool is used to transfer(write) the new Raspbian file image onto a formatted microSD card that is inserted in the card reader awaiting it's brain... thingy do...  stuff.<br> 
* For Windows you can download the <b>Win32 Disk Imager</b> from Sourceforge [here](https://sourceforge.net/projects/win32diskimager/).<br>
*<b>Etcher</b> is also a good open source choice.<br>
* On the MAC, you can use the <b>Disk Utility</b> application and the <b>Terminal</b> which is easy enough to do the job.<br> (No need to fret, I'll help you out if needed!)<br><br>

### Formatting the microSD card: <br>
I recommend the SD Association card formatter. It's very reliable. Does the job every time. With other formatters that I have used, I seem to get error messages popping up more often on read/write issues. (It's just me!)

   * WINDOW USERS: [SD Association](https://www.sdcard.org/downloads/formatter_4/index.html ) Memory Card Formatter for both Mac and Window users. <br>You can also open the Windows <b>File Manager</b> and select the Drive Letter for the USB device. (To make extra sure you are selecting the correct drive letter, just take out the micro-USB card from the card-reader, wait-a-second, or two.. or three, or more, and plug it back in, all the while watching the Drive Letter pop open in the File Manager. (P.S. you will not hurt anything)<br>
*[Etcher](https://www.balena.io/etcher/) is a card reader tool that works with Mac OS, Linux and Windows. It is the easiest to use. Does it all. Gets the job done. 
* MAC USERS: <b>Disk Utility</b>.<br>
Open the **Disk Utility** app by either using the 'Spotlight Search' tool located at the top-right corner of your computer display screen. It's the <b>magnifier icon</b>, OR from; Finder > Application > Utilities > Disk Utility.app.<br>
1) After opening the Disk Utility app plug your card reader into a USB port with an already inserted microUSB card. You can also insert the microUSB card _after inserting the card-reader_. Plugging in the card reader will auto-generate a pop-up window showing a sub-menu with an "External" section in the Disk Utility. It will show the plugged in microUSB card information. Take notice of the <b>'Device: disk2sl'</b> or whatever is displayed. You will need this later. Write it down.<br>
2) Another way to check for the USB device name is: 
<br>Click on the white <b>Apple-icon</b> at the top-left of the screen and select the <b>'About this Mac'</b>; then select </b>'System Report'</b>, then under the **Hardware** menu list look for and select the '**USB**'. Look for your Storage Device. It will show capacity, file system, mount point, and MOST IMPORTANTLY the <b>BSD</b> name.<br> For example: the BSD name looks like this --> **disk2sl**. The word 'Device' is directly in front of it.<br> For example: <b>'Device: disk3sl'</b>.<br>
3) Another approach is to use the Terminal. Open the terminal. Enter $ `df -h`, or $ `lsusb` on the command line and read from there.  

4) To format the microUSB card using the Disk Utility;<br>
 Click the 'Erase' tab and select the format MS-DOS(FAT32 or FAT16).<br>
* NOTE: The **RPi bootloader** has support for reading from _FAT filesystems_ and unable to boot from exFAT filesystem. <br>
**If using a card 64GB or larger you need to format the card as FAT32.**

 
### Raspbian Stretch OS download.
### MAC users:<br>
1. After the Raspbian Stretch OS file has completely downloaded a pop-up display window opens where you have a choice to either <b>save</b> the file, or <b>open</b> it with your choice of available software. I always choose to 'Save' the file. This will save the .ZIP file by default to your Downloads directory folder. Now, simply go find the downloaded image file with a (suffix: .full.img) and double-click it. Mac OS has built-in tools and will extract the zip file right there in the Downloads directory. You can then drag the unzipped file to wherever you want. I usually my working file out to the Desktop to make things easier and delete the downloaded zip file later</b>.<br>



### Windows users:<br>
1. ZIP file download:<br>
After the Raspbian Stretch 'ZIP' file has fully downloaded a 'file manager' window pops up showing the downloaded ZIP file as: <b>2018-11-13-raspbian-stretch-full.img</b>.<br>  
The Windows operating system (I use here Windows 10) selects an <b>absolute path</b> defaulting to:  [UserName] > AppData > Local > Temp > 2018-11-13-raspbian-stretch-full.zip. <br><b>DON'T DO ANYTHING YET</b>.
* Click the <b>'Extract'</b> menu button under the <b>'Compressed Folder Tools'</b>. _A popup window will open._
* In the 'Extract to' window on the left scroll down and select(click-on) your "Desktop" directory folder to make things simple. Windows will automatically start extracting the file image to your Desktop. You should then see a folder on your desktop with text under it: <b>'2018-11-13...'</b><br>