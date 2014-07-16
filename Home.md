#### Installation of GNU Radio Companion (GRC) and the UHD driver on Ubuntu 14.04 64-bits

Install Ubuntu and update the system by 
`sudo apt-get update && sudo apt-get upgrade`

Install GRC from Synaptics: 
`sudo apt-get install gnuradio`

***
#### Installation of the UHD driver (http://ettus-apps.sourcerepo.com/redmine/ettus/projects/uhd/wiki):

```
sudo bash -c 'echo "deb http://files.ettus.com/binaries/uhd_stable/repo/uhd/ubuntu/'lsb_release -cs' 'lsb_release -cs' main" > /etc/apt/sources.list.d/ettus.list'> 
```

`sudo apt-get update`

`sudo apt-get install -t 'lsb_release -cs' uhd`

For the present case it appears that not all the required packages where installed automatically. To ensure that everything is installed, run the command:

***
#### Fixing the USB driver
If a USB device is used, such as the Ettus USRP1 is used, the driver must have root access. This is described in http://gnuradio.org/redmine/projects/gnuradio/wiki/UdevConfig 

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

Verify the setup
Power cycle the usrp device and:

`lsusb | grep fffe:0002`

You should see an entry with ID: fffe:0002

`ls -lR /dev/bus/usb`

You should see a device file with group usrp and mode crw-rw----
