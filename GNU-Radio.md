### GNU Radio on the Raspberry Pi
GNU Radio Companion (GRC) can be installed on the Raspberry Pi (RPi) in several different ways. One method is to compile GRC from source. This is however a time-consuming process and it is not a guaranteed success. An alternative method is to download an image of Raspbian with GRC already installed, compiled from source.  This has been verified for both the model B+ and the new RPi 2 model B. 

The installation procedure is outlined in the following:

1. Download the image from [here](http://garethhayes.net/gnu-radio-for-raspberry-pi/)
2. Write the image to a micro SD-card (with size equal to or larger than 8 GB, preferably class 10)
3. Boot the RPi, log in to Raspbian, and run `sudo raspi-config`
4. Select "Expand the filesystem" to use all available space on the card
5. Reboot, login and run `sudo rpi-update`. This will update the firmware so that the card works with the Raspberry Pi 2 Model B
6. Reboot, login, start the window manager (`startx`), and run `gnuradio-companion` from the terminal (LXTerminal) to start GRC

Note: It is not advised to update the system with the `sudo apt-get update && sudo apt-get upgrade` commands as the dependencies for GRC might break. This, in turn, requires a rebuild of GRC.

Figure 1 shows a picture of GRC running on the Raspberry Pi 2 model B.

![](https://github.com/estorheim/grc/blob/master/raspbian_grc.png)



### Installation of GNU Radio Companion (GRC) and the UHD driver on Ubuntu 14.04 (64-bit)

Install Ubuntu, open a terminal, and update the system by 
`sudo apt-get update && sudo apt-get upgrade`

Install GRC from the package manager: 
`sudo apt-get install gnuradio`

This should install a fully functional version. However, in some cases there appears to be some missing packages which are not included in the installation. Therefore, it is necessary to install these manually. The instructions are given in http://gnuradio.org/redmine/projects/gnuradio/wiki/UbuntuInstall 

Run the command (Note: for Ubuntu 13.10, some package versions might have changed):

```
sudo apt-get -y install git-core cmake g++ python-dev swig \
pkg-config libfftw3-dev libboost1.53-all-dev libcppunit-dev libgsl0-dev \
libusb-dev libsdl1.2-dev python-wxgtk2.8 python-numpy \
python-cheetah python-lxml doxygen libxi-dev python-sip \
libqt4-opengl-dev libqwt-dev libfontconfig1-dev libxrender-dev \
libgruel3.6.1
```
***
#### Installation of the UHD driver 
The instructions are taken from http://ettus-apps.sourcerepo.com/redmine/ettus/projects/uhd/wiki

Run the following commands in the terminal:
```
sudo bash -c 'echo "deb http://files.ettus.com/binaries/uhd_stable/repo/uhd/ubuntu/'lsb_release -cs' 'lsb_release -cs' main" > /etc/apt/sources.list.d/ettus.list'> 
```

`sudo apt-get update`

`sudo apt-get install -t 'lsb_release -cs' uhd`



***
#### Fix the USB driver
If a USB device is used, such as the Ettus USRP1 is used, the driver must have root access. This is described in http://gnuradio.org/redmine/projects/gnuradio/wiki/UdevConfig and repeated here for reference.

If you're using UHD, you've probably done something like this already. This is really only necessary when using a USRP1 with the deprecated libusrp.

The udev daemon is used by some Linux distributions to handle plug/unplug events for usb devices. Follow these steps to allow users other than root to use the USRP:

Setup udev for the usrp

1. Define a group for the usrp
`sudo groupadd usrp`
2. Add users to the usrp group
`sudo usermod -a -G usrp [username]`
3. Add a new udev rule 
```
echo 'ACTION=="add", BUS=="usb", SYSFS{idVendor}=="fffe", SYSFS{idProduct}=="0002", GROUP:="usrp", MODE:="0660"' > tmpfile
sudo chown root.root tmpfile
sudo mv tmpfile /etc/udev/rules.d/10-usrp.rules
```
4. Load the new udev rule
`sudo udevadm control --reload-rules`
This might not work, but restarting the computer will.

Verify the setup
Power cycle the usrp device and:

`lsusb | grep fffe:0002`

You should see an entry with ID: fffe:0002

`ls -lR /dev/bus/usb`

You should see a device file with group usrp and mode crw-rw----


### Installation on OS/X
Gnuradio installed using Macports as discussed in http://gnuradio.org/redmine/projects/gnuradio/wiki/MacInstall

If a popup is presented when starting grc, the python path variable must be set properly. For the present case, the following is found to work by adding these two lines to the .profiles file.
```
export PYTHONPATH=/opt/local/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/
export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python2.7/site-packages/
```

### Installation on Microsoft Windows
The recommended way to install GRC on Windows is to use a Linux installation on a virtual machine, such as VMWare player (recommended) or Virtualbox.