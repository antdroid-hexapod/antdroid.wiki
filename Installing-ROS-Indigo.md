# Installing ROS Indigo on Raspberry Pi with Antdroid dependencies

## Preparing Raspberry Pi
###Installing Raspbian on Rasberry Pi
First of all, download the last raspbian version from:
http://www.raspberrypi.org/downloads/

In our case we use: *2014-12-24-wheezy-raspbian*

Insert the Rasp SD card to your pc and you can copy your image like if you are a linux user:
```bash
$ sudo umount /dev/sdb
$ sudo dd bs=1M if=2014-12-24-wheezy-raspbian.img of=/dev/sdb
```
**NOTE:** you can see other methods in http://www.raspberrypi.org/documentation/installation/installing-images/README.md 

###Connecting to your Raspi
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

### First boot on your raspberry
Once you are connecting to your raspberry you must prepare it.
```bash
$ sudo raspi-config
```
You could:
* Expand filesystem.
* Change your password.
* Set up language and regional settion
* ...

####Watchdog
Now we’re going to install watchdog. Its purpose is to automatically restart RPi if it becomes unresponsive.
```bash
$ sudo apt-get install watchdog
$ sudo modprobe bcm2708_wdog
$ sudo su
$ echo 'bcm2708_wdog' >> /etc/modules
```


## Installing ROS in raspbian
### Prerequisites

####Setup ROS Repositories
```bash
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu wheezy main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -
```
Now, make sure your Debian package index is up-to-date:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
```
####Install bootstrap dependencies
```bash
$ sudo apt-get install python-setuptools
$ sudo easy_install pip
$ sudo pip install -U rosdep rosinstall_generator wstool rosinstall
```
####Initializing rosdep
```bash
$ sudo rosdep init
$ rosdep update
```
### Installation
Now we will download and build ROS indigo.
#### Create a catkin Workspace

In order to build the core packages, you will need a catkin workspace. Create one now:
```bash
$ mkdir ~/ros_catkin_ws
$ cd ~/ros_catkin_ws
```
Next we will want to fetch the core packages so we can build them. We will use wstool for this.
We will install **ROS-Comm** (ROS package, build, and communication libraries without GUI tools)+ Rosserial (needed to comunicate with arduino rosnode):
```bash
$ rosinstall_generator ros_comm diagnostics joystick_drivers robot_upstart bond_core dynamic_reconfigure nodelet_core rosserial class_loader image_common vision_opencv image_transport_plugins --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-antdroid-wet.rosinstall
$ wstool init -j8 src indigo-antdroid-wet.rosinstall
```
**NOTE:** If wstool init fails or is interrupted, you can resume the download by running:
```
$ wstool update -j 4 -t src
```
## Resolve Dependencies
Before you can build your catkin workspace you need to make sure that you have all the required dependencies. We use the rosdep tool for this, however, first, a couple of dependencies not available in the repositories must be manually built.
###Dependencies not available in the Raspbian stable branch
We need install libconsole-bridge-dev and liblz4-dev for Ros_Comm:
These packages can be built from source in a new directory (Also install checkinstall and cmake):
```bash
$ mkdir ~/ros_catkin_ws/external_src
$ sudo apt-get install checkinstall cmake
```
**libconsole-bridge-dev:** Install with the following:
```bash
$ cd ~/ros_catkin_ws/external_src
$ sudo apt-get install libboost-system-dev libboost-thread-dev
$ git clone https://github.com/ros/console_bridge.git
$ cd console_bridge
$ cmake .
$ sudo checkinstall make install
```
When check-install asks for any changes, the name (2) needs to change from "console-bridge" to "libconsole-bridge-dev" otherwise the rosdep install wont find it.

**liblz4-dev: Install with the following:** Install with the following:
```bash
$ cd ~/ros_catkin_ws/external_src
$ wget http://archive.raspbian.org/raspbian/pool/main/l/lz4/liblz4-1_0.0~r122-2_armhf.deb
$ wget http://archive.raspbian.org/raspbian/pool/main/l/lz4/liblz4-dev_0.0~r122-2_armhf.deb
$ sudo dpkg -i liblz4-1_0.0~r122-2_armhf.deb liblz4-dev_0.0~r122-2_armhf.deb
```

###Resolving Dependencies with rosdep
The remaining dependencies should be resolved by running rosdep:

```bash
$ cd ~/ros_catkin_ws
$ rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:wheezy
```
**NOTE:** Rosdep may report that python-rosdep, python-catkin-pkg, python-rospkg, and python-rosdistro failed to install; however, you can ignore this error because they have already been installed with pip.
###Building the catkin Workspace
Once you have completed downloading the packages and have resolved the dependencies, you are ready to build the catkin packages.

**NOTE:** before this you must be interesting in using a program like screen to close your ssh connexion if you want and raspi continues working
http://raspi.tv/2012/using-screen-with-raspberry-pi-to-avoid-leaving-ssh-sessions-open

Invoke catkin_make_isolated:
```bash
$ sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo
```
Now ROS should be installed! Remember to source the new installation:
```bash
$ echo 'source /opt/ros/indigo/setup.bash' >> ~/.bashrc
```
Then you must reboot or execute:
```bash
$ source /opt/ros/indigo/setup.bash
```

## Installing Arduino-1.0.5
```bash
$ sudo apt-get install arduino
$ cd /tmp
$ wget http://arduino.googlecode.com/files/arduino-1.0.5-linux32.tgz
$ tar zxvf arduino-1.0.5-linux32.tgz
$ cd arduino-1.0.5
$ rm -rf hardware/tools
$ sudo su
$ cp -ru lib /usr/share/arduino
$ cp -ru libraries /usr/share/arduino
$ cp -ru tools /usr/share/arduino
$ cp -ru hardware /usr/share/arduino
$ cp -ru examples /usr/share/doc/arduino-core 
$ cp -ru reference /usr/share/doc/arduino-core
```



## References

* http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi
* http://tech.cyborg5.com/2013/05/30/irlib-tutorial-part-3d-installing-the-arduino-ide-on-a-raspberry-pi/

