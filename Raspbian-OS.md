#Raspbian OS

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [Raspbian OS](https://github.com/pando85/antdroid/wiki/Setup-guide#1-raspbian-os) > [Raspbian](https://github.com/pando85/antdroid/wiki/Raspbian-OS)

##1. Installing Raspbian on Rasberry Pi
First of all, download the last raspbian version from:
http://www.raspberrypi.org/downloads/

In our case we use: *2014-12-24-wheezy-raspbian*

Insert the Rasp SD card to your pc and you can copy your image like if you are a linux user:
```bash
$ sudo umount /dev/sdb
$ sudo dd bs=1M if=2014-12-24-wheezy-raspbian.img of=/dev/sdb
```
**NOTE:** you can see other methods in http://www.raspberrypi.org/documentation/installation/installing-images/README.md 

###1.1. Remote conection with Raspi
You can prepare your raspbian to auto connect your wifi network and using a static IP to find it easy.

To do this you need to introduce your SD Card with raspbian in a pc.

Mount sdX2 to /mnt:
```bash
$ sudo mount /dev/sdb2 /mnt
```
And edit these files:
```bash
$ sudo nano /mnt/etc/wpa_supplicant/wpa_supplicant.conf
```
If you din't mount the image in /mnt, you'll have to edit the file in
```bash
$ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="NAME_WIFI_NETWORK"
        psk="PASSWORD"
        proto=RSN
        key_mgmt=WPA-PSK
        pairwise=TKIP
        auth_alg=OPEN
}

```
```bash
$ sudo nano /mnt/etc/network/interfaces
```
```
auto lo

iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet static
   address 192.168.0.9
   netmask 255.255.255.0
   network 192.168.0.0
   gateway 192.168.0.1 
```
**NOTE:** change addess to the IP that you want to use for your raspi and put your correct values in netmask, network and gateway according to your wifi network.

You now can access to your raspberry using ssh like this:

User/password: pi/rasberry
```bash
 $ ssh pi@192.168.0.9
```

###1.2. First boot on your raspberry
Once you are connecting to your raspberry you must prepare it.
```bash
$ sudo raspi-config
```
You could:
* Expand filesystem.
* Change your password.
* Set up language and regional settion
* ...

##2. Watchdog
Now we’re going to install watchdog. Its purpose is to automatically restart RPi if it becomes unresponsive.
```bash
$ sudo apt-get install watchdog
$ sudo modprobe bcm2708_wdog
$ sudo su
$ echo 'bcm2708_wdog' >> /etc/modules
```

See also

|[2. ROS indigo](https://github.com/pando85/antdroid/wiki/ROS-indigo)|[3. Arduino IDE](https://github.com/pando85/antdroid/wiki/Arduino-ID)|
|----|-----|