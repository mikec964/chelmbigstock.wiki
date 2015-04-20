This will be a more-or-less chronological list of challenges and discoveries on the Pi.

* [Install the OS](#install-the-os)
* [Start it up](#start-it-up)
* [Configure WiFi](#configure-wifi)

### Install the OS

#### Use NOOBS
Start with the basic [NOOBS Setup](https://www.raspberrypi.org/help/noobs-setup/). The instructions walk you through:

* Downloading [NOOBS](https://www.raspberrypi.org/downloads/) (Includes Raspbian Linux)
* Downloading the [SD Formater software](https://www.sdcard.org/downloads/formatter_4/)
* Formatting the SD card. (I named mine "HAWKGIRL_SD".)
* Copying the NOOBS files to the SD. (Don't forget to unzip/untar them first.)
* Install Raspbian Linux

#### Do It Yourself
Instead of NOOBS, you can select an image and install it yourself from the command line.

* [Download the image](https://www.raspberrypi.org/downloads/) (Raspbian or whatever image you'd like.)
* [Install the image](https://www.raspberrypi.org/documentation/installation/installing-images/)

### Start it up!
The default username and password are pi and raspberry.

Use `startx` to launch the GUI.

### Configure WiFi
I used the [OurLink WiFi adapter](https://www.adafruit.com/products/1012). Support was built-in to Raspbian and configuration through the GUI was easy.

### Access Pi remotely

### Change hostname

### Install xrdp.

After installing xrdp, when I launch the GUI.

  Error: Dialog box "GDBus.Error org.freedesktop.PolicyKit1.Error.Failed: Cannot determine user of subject"

  Fix: 

