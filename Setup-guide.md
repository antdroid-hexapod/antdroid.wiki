<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Setup guide](#setup-guide)
  - [Raspbian OS](#raspbian-os)
    - [Installing Raspbian on Rasberry Pi](#installing-raspbian-on-rasberry-pi)
      - [Remote conection with Raspi](#remote-conection-with-raspi)
      - [First boot on your raspberry](#first-boot-on-your-raspberry)
    - [Watchdog](#watchdog)
  - [ROS indigo](#ros-indigo)
    - [Installing ROS in raspbian](#installing-ros-in-raspbian)
      - [Prerequisites](#prerequisites)
        - [Setup ROS Repositories](#setup-ros-repositories)
        - [Install bootstrap dependencies](#install-bootstrap-dependencies)
        - [Initializing rosdep](#initializing-rosdep)
      - [Installation](#installation)
        - [Create a catkin Workspace](#create-a-catkin-workspace)
    - [Resolve Dependencies](#resolve-dependencies)
    - [Dependencies not available in the Raspbian stable branch](#dependencies-not-available-in-the-raspbian-stable-branch)
      - [Resolving Dependencies with rosdep](#resolving-dependencies-with-rosdep)
    - [Building the catkin Workspace](#building-the-catkin-workspace)
    - [References](#references)
  - [Arduino IDE](#arduino-ide)
    - [Installing Arduino-1.0.5](#installing-arduino-105)
    - [References](#references-1)
  - [Antdroid package](#antdroid-package)
    - [Create catkin_ws](#create-catkin_ws)
    - [Compiling antdroid packages](#compiling-antdroid-packages)
      - [Dependencies needed](#dependencies-needed)
      - [Antdroid package](#antdroid-package-1)
      - [Compiling](#compiling)
      - [Uploading firmware to arduino](#uploading-firmware-to-arduino)
    - [Executing](#executing)
    - [Upgrading](#upgrading)
    - [References](#references-2)
  - [Raspicam node](#raspicam-node)
    - [Enable RaspiCam](#enable-raspicam)
    - [Dependencies](#dependencies)
      - [Ros package image_common](#ros-package-image_common)
      - [Ros package image_transport_plugins](#ros-package-image_transport_plugins)
      - [Adding ARM libraries for interfacing to Raspberry Pi GPU](#adding-arm-libraries-for-interfacing-to-raspberry-pi-gpu)
    - [Install raspicam node](#install-raspicam-node)
  - [Ros robot_upstart](#ros-robot_upstart)
    - [Installing packages](#installing-packages)
      - [Install Upstart](#install-upstart)
      - [Updating the workspace](#updating-the-workspace)
      - [Rebuild catkin_ws](#rebuild-catkin_ws)
    - [Usage](#usage)
  - [Networking](#networking)
    - [Ad-Hoc network](#ad-hoc-network)
      - [Driver support](#driver-support)
      - [Interface configuration](#interface-configuration)
      - [DHCP server configuration](#dhcp-server-configuration)
  - [Calibration](#calibration)
    - [Default position](#default-position)
    - [Starting calibration](#starting-calibration)
    - [Sequence explanation](#sequence-explanation)
  - [Scripts](#scripts)
    - [Keyboard script](#keyboard-script)
      - [Writing the script](#writing-the-script)
      - [Execute](#execute)
    - [PS3 script](#ps3-script)
      - [Writing the script](#writing-the-script-1)
      - [Execute](#execute-1)
    - [Camera script](#camera-script)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#Setup guide

##Raspbian OS

In this section you will learn from scratch how to install Raspbian and the ROS framework in your Raspberry Pi, how to configure your OS and how to connect remotely to the hexapod from your computer.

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

#### Remote conection with Raspi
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
        pairwise=CCMP
        auth_alg=OPEN
}

```


* **proto** could be either **RSN** (WPA2) or **WPA** (WPA1).
* **key_mgmt** could be either **WPA-PSK** (most probably) or **WPA-EAP** (enterprise networks)
* **pairwise** could be either **CCMP** (WPA2) or **TKIP** (WPA1)
* **auth_alg** is most probably **OPEN**, other options are **LEAP** and **SHARED**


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
   dns-nameservers 8.8.8.8 8.8.4.4
```
**NOTE:** change addess to the IP that you want to use for your raspi and put your correct values in netmask, network and gateway according to your wifi network.

You now can access to your raspberry using ssh like this:

User/password: pi/rasberry
```bash
 $ ssh pi@192.168.0.9
```

#### First boot on your raspberry
Once you are connecting to your raspberry you must prepare it.
```bash
$ sudo raspi-config
```
You could:
* Expand filesystem.
* Change your password.
* Set up language and regional settion
* ...

### Watchdog
Now we’re going to install watchdog. Its purpose is to automatically restart RPi if it becomes unresponsive.
```bash
$ sudo apt-get install watchdog
$ sudo modprobe bcm2708_wdog
$ sudo su
$ echo 'bcm2708_wdog' >> /etc/modules
```

##ROS indigo

### Installing ROS in raspbian
#### Prerequisites

##### Setup ROS Repositories
```bash
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu wheezy main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -
```
Now, make sure your Debian package index is up-to-date:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
```
##### Install bootstrap dependencies
```bash
$ sudo apt-get install python-setuptools
$ sudo easy_install pip
$ sudo pip install -U rosdep rosinstall_generator wstool rosinstall
```
##### Initializing rosdep
```bash
$ sudo rosdep init
$ rosdep update
```
#### Installation
Now we will download and build ROS indigo.
##### Create a catkin Workspace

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
### Resolve Dependencies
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

#### Resolving Dependencies with rosdep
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

### References
* http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi

##Arduino IDE

###Installing Arduino-1.0.5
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


### References
* http://tech.cyborg5.com/2013/05/30/irlib-tutorial-part-3d-installing-the-arduino-ide-on-a-raspberry-pi/


##Antdroid package
In this section you will learn how to clone the Antdroid package from the servers of GitHub and how to install and compile it.

### Create catkin_ws
To create catkin workspace:
```bash
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace
```

You can built the workspace without packages:
```bash
$ cd ~/catkin_ws/
$ catkin_make
```

Then you must add this line to your .bashrc:
```bash
$ echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc
```

### Compiling antdroid packages

#### Dependencies needed
**Rosserial**: rosserial, rosserial_arduino, rosserial_msgs.
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-drivers/rosserial.git
```

#### Antdroid package
To install android package:
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/pando85/antdroid.git 
```
#### Compiling
To compile all, just do:
```bash
$ cd ~/catkin_ws
$ catkin_make
```

#### Uploading firmware to arduino
```bash
$ catkin_make antdroid_antfirm_firmware_antfirm-upload
```

### Executing

```bash
$ roscore
```

To inicialice Arduino open a new session and execute:
```bash
$ rosrun rosserial_python serial_node.py /dev/ttyACM0
```

### Upgrading
If updates are available you can check it with:
```bash
$ cd ~/catkin_ws/src/antdroid
$ git pull
```

If there are any changes you must recompile your firmware like before:
```bash
$ cd ~/catkin_ws
$ catkin_make
$ catkin_make antdroid_antfirm_firmware_antfirm-upload
```
**Note:** if there are new antdroid_msgs added you must to remove your build/antdroid/antdroid_firmware dir.
```bash
$ rm -rf ~/catkin_ws/build/antdroid/antdroid_antfirm
```
### References

* http://wiki.ros.org/catkin/Tutorials/create_a_workspace


##Raspicam node
The Raspberry Pi has a lot of features and one of them is his incredible (and extremely cheap) camera. Have you ever heard about FPV? Would you like to see how your AntDroid chases a green ball or runs away from a red one? Watch this.


### Enable RaspiCam
First of all we must to enable cam in our Raspberry Pi.

To do this just:
```bash
$ sudo raspi-config
```
Activate option -> *5: Enable Camera*

Finish and reboot raspberry.

### Dependencies
#### Ros package image_common
```bash
$ sudo apt-get update
$ sudo apt-get install libyaml-cpp-dev libpoco-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros/class_loader.git
$ git clone https://github.com/ros/pluginlib
$ git clone https://github.com/ros-perception/image_common.git
$ git clone https://github.com/ros-perception/image_transport_plugins
$ cd ~/catkin_ws
$ catkin_make
```

#### Ros package image_transport_plugins
```bash
$ sudo apt-get update
$ sudo apt-get install libopencv-dev python-opencv libtheora-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-perception/vision_opencv
$ git clone https://github.com/ros/dynamic_reconfigure
$ git clone https://github.com/ros/nodelet_core
$ git clone https://github.com/ros/bond_core
$ git clone https://github.com/ros-perception/image_transport_plugins
$ rm -r vision_opencv/opencv_apps  #examples of opencv usage
$ cd ~/catkin_ws
$ catkin_make
```

#### Adding ARM libraries for interfacing to Raspberry Pi GPU

```bash
$ git clone https://github.com/raspberrypi/userland.git /home/pi/userland
```

### Install raspicam node
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/fpasteau/raspicam_node.git raspicam
$ cd ~/catkin_ws
$ catkin_make
```
##Ros robot_upstart

It's a package from Clearpath Robotics that allows us to create a suite of scripts to assist with launching background ROS processes on Ubuntu Linux PCs.

### Installing packages
[Github link](https://github.com/clearpathrobotics/robot_upstart)
#### Install Upstart
The first thing that we must do it is install upstart and say good bye to sysvinit in raspbian.
```bash
$ sudo apt-get install upstart
```
Confirm all and your system will remove sysvinit and start use upstart.

#### Updating the workspace
```bash
$ cd ~/ros_catkin_ws
$ rosinstall_generator robot_upstart --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-custom_ros.rosinstall
$ wstool merge -t src indigo-custom_ros.rosinstall
$ wstool update -t src
$ rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:wheezy
$ sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo
```
#### Rebuild catkin_ws
```bash
$ cd ~/catkin_ws/
$ catkin_make
```
Reboot your sistem before using the upstart service.

### Usage
To create a service with your antdroid robot you will need to run the command:
```bash
$ rosrun robot_upstart install antdroid_bringup/launch --interface wlan0
```

Camera permissions
```bash
$ sudo su
$ echo 'SUBSYSTEM=="vchiq",GROUP="dialout",MODE="0660"' > /etc/udev/rules.d/10-vchiq-permissions.rules
$ exit
```

After that you will need to change user principal group to serial privileges group with command: 
```bash
$ sudo usermod -g dialout pi
```
**Note:**That's because robot_upstart launch roslaunch with setuidgid command before.

##Networking
The best option to connect Antdroid is to create its own Wi-Fi network and connect to it.
To get it working we will need to create an [Ad-Hoc network](https://en.wikipedia.org/wiki/Wireless_ad_hoc_network).

### Ad-Hoc network
#### Driver support
In order to set up the network we will need to know if our driver support it.

We are using EP-NG8508GS adapter which uses rt8192cu driver. This driver is not working with Ad-Hoc mode and we will need to install 8192cu instead.

In last Raspbian (2015-05-05) this driver is included in the kernel and its loaded as default.

**NOTE:**If you have an older version you can update your kernel using this command ```rpi-update```.

#### Interface configuration
To create the network we need to change ```/etc/network/interfaces```:
```bash
auto wlan0
iface wlan0 inet static
  address 192.168.100.1
  netmask 255.255.255.0
  wireless-channel 1
  wireless-essid Antdroid
  wireless-mode ad-hoc
``` 

This enable an Ad-Hoc network with ESSID Antdroid and establish the IP 192.168.100.1 for your device.
#### DHCP server configuration
If you want to get an IP automatically you will need to configure a DHCP server.

To do this we need the following package:
```bash
sudo apt-get update
sudo apt-get install isc-dhcp-server
```

And we will need to configure it editing ```/etc/dhcp/dhcpd.conf```:

```bash
ddns-update-style interim;
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;
subnet 192.168.100.0 netmask 255.255.255.0 {
  range 192.168.100.5 192.168.100.150;
}
```

After this we only need to restart the network.

If we are working with Raspbian:
```bash
sudo service networking restart; sudo service isc-dhcp-server restart
```
And now you can connect to your Antdroid only connecting to the Wi-Fi and doing ssh into 192.168.100.1 if you have used the IP of the example.


##Calibration

If your calibration is not completed you are not able to operate your hexapod.


### Default position
If you start your hexapod without calibration process completed, hexapod will write default values to servo calibration positions.

|        | Left | Right  |
|--------|------|-----|
| Coxa    | 90º    | 90º   |
| Femur | 130º    | 50º   |
| Tibia  | 90º    | 90º |

And it will move servos to that position so you can see the error.

### Starting calibration
To start a calibration just start Antdroid and it will go to default calibration position.

After that you must change the angles that you desire sending a Calibrate message:
```Args [Leg, member, angle]```

|        | From | To  |
|--------|------|-----|
| Leg    | 0    | 5   |
| Member | 0    | 2   |
| Angle  | 0    | 180 |


**Example:**
```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 2 90 
```
It will calibrate to 90 degree, tibia of leg 0.

### Completed calibration
If your servors are all in your desired neutral position just send a Calibrate message with angle = 255:

```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 2 255
```

Your calibration will be successfully completed and now you will be able to run your hexapod.

### Current Calibration

To see your current calibration stored in EEPROM you must send a Calibrate message with angle = 254:
```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 3 1 254
```
And your calibration will be listed.

### Move servos while calibrating

By default, when you start the ***calibration mode after the first calibration***, the hexapod will be in ***walk position***. That means that the angles are not the calibration ones. If you want to see the ***real angles***, you have to sen a ***Calibrate message with [angle = 253]***.

```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 0 253
```
The hexapod's servos will go to the calibration angles. If you don't turn off this mode, every time you send a new Calibration message the corresponding servo will go to the desired location.

If you **don't want to move the servo** when you calibrate it, you can turn off this mode sending a ***Calibration message with [angle = 252]***.

```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 0 252
```

##PS3 controller

###PS3 drivers in ROS

#### Dependencies
```bash
$ sudo apt-get install libspnav-dev python-cwiid libusb-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros/diagnostics
$ cd ~/catkin_ws
$ catkin_make
```
#### Source installation
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-drivers/joystick_drivers.git
$ cd ~/catkin_ws
$ catkin_make
```


###Bluetooth settings

Insert your bluetooth USB dongle. Chech if your board recognises it.

```bash
$ lsusb
```

You can see if the dongle is working

```bash
$ hciconfig
```

You should see sometingh like this 

```
 hci0:  Type: BR/EDR  Bus: USB
    BD Address: 00:1A:7D:DA:71:0B  ACL MTU: 310:10  SCO MTU: 64:8
    UP RUNNING PSCAN 
    RX bytes:902 acl:0 sco:0 events:42 errors:0
    TX bytes:944 acl:0 sco:0 commands:42 errors:0
```

If the bluetooth is turned off, you can rise up:
```bash
$ sudo hciconfig hci0 up
$ sudo hcitool scan
```

You'll see:
```
Scanning ...
    54:44:08:20:3B:AC   206
```

###PS3 default settings

####Sticks, buttons and accelerometers simbols
```
    (LS):   Left stick.
    (RS):   Right stick.
        
        Modifier (<|>):  Left / Right .
        Modifier (^|!^): Up /Down
     
    (AC): accelerometers.
    
    (X):    Cross button.
    (/\):   Triangle button.
    (O):    Circle button.
    ([]):   Square button.
    
    (St):   Start button.
    (Se):   Select button.
    (Ps):   Ps button.
    
    (>) :   D-pad right.
    (<) :   D-pad left.
    (^) :   D-pad up.
    (!^) :  D-pad down.
    
    (R1):   R1 button.
    (R2):   R2 button.
    (R3):   R3 button.
    (L1):   L1 button.
    (L2):   L2 button.
    (L3):   L3 button.
```

#### Behaviour

#####Sticks

```
    (LS):              Walk.
    (RS):              Balance (x, y axes).
    (R2) + (RS)(<|>):  Balance (z axe). 
```

#####Accelerometers
```
    (L2) + (AC):       Balance movement (z). 
```


#####Buttons

    
    Configuration buttons
```    
        (^):        Increase speed.
        (!^):       Decrease speed.
        (>):        Increase height.
        (<):        Decrease height.
    
        (R2) + (^): Increase foot distance.
        (R2) + (!^):Decrease foot distance. 
        (R2) + (>): Increase step length.
        (R2) + (<): Decrease step length.
     
        (L2) + (^): Increase the sensibility of the accelerometers.
        (L2) + (!^):Decrease the sensibility of the accelerometers.
        (L2) + (>): Unused.
        (L2) + (<): Unused.
    
        (R3):       Go to default balance position.
        (L3):       Change gait: ripple/tripod.
```    
    Movements
```   
        (R1):       Rotate right.
        (L1):       Rotate left.
```    
    Special buttons
```    
        (R2):       Action button. Has to be used with button/stick.
        (L2):       Balance button. Has to be used with button/stick.
```    
    Unused
```    
        (St):       Unused.
        (Se):       Unused.
        (Ps):       Unused.
        
        (X):        Unused.
        (/\):       Unused.
        (O):        Unused.
        ([]):       Unused.
```

##Gaits

### Change gait
To change gait you need to send Gait message.

Gait message form:
```Args [Type, leg0, leg1, leg2, leg3, leg4, leg5]```

Where type is defined like this table:

|        | Type | Sequence           |
|--------|------|--------------------|
| Custom | 0    | What you want!     |
| Tripod | 1    | {0, 1, 1, 0, 0, 1} |
| Ripple | 2    | {0, 2, 3, 1, 2, 0} |

**Note:** by default Tripod is enabled.

Sequence is only for custom type.

### Sequence explanation
Sequence is a vector that coincide it member with leg and its vaule means the turn in which the leg is going to move.

For example tripod gait with sequence: *{0, 1, 1, 0, 0, 1}*

| Leg | Turn to move |
|-----|--------------|
| 0   | 0            |
| 1   | 1            |
| 2   | 1            |
| 3   | 0            |
| 4   | 0            |
| 5   | 1            |

So, first move is *legs{0,3,4}* and second move involves *legs{1,2,5}*

##Scripts

###Keyboard script

####Writing the script
Create a new folder to hold the scripts together.

```bash
$ mkdir -p ~/your/path/Scripts
```

Copy the code below in a new empty file and add .sh extension to it

New file
```bash
$ gedit keyboard_remote_control.sh
```

Code:

```bash
#!/bin/bash
export ROS_MASTER_URI=http://192.168.x.xxx:11311
export ROS_IP=`hostname -I`

rosrun antdroid_teleop antdroid_teleop_key 
```

You have to change the 192.168.x.xxx IP for the static IP you asigned to your Raspberry Pi.

```bash
`hostname -I` for Debian and derivated.
`hostname -i` for Arch.
```

####Execute
Add execution privileges to the file
```bash
$ chmod 777 keyboard_remote_control.sh
```

And execute the script

```bash
$ ./keyboard_remote_control.sh
```

Now you should see a window with the keys you can press to controll your hexapod. Enjoy!

###PS3 script

####Writing the script
Create a new folder to hold the scripts together. (Only if you haven't done this step before).

```bash
$ mkdir -p ~/your/path/Scripts
$ cd ~/your/path/Scripts
```

Copy the code below in a new empty file and add .sh extension to it

New file:
```bash
$ gedit ps3_remote_control.sh
```

Code:

```bash
#!/bin/bash
export ROS_MASTER_URI=http://192.168.1.254:11311
export ROS_IP=`hostname -I`

roslaunch antdroid_teleop ps3_teleop.launch 
```

You have to change the 192.168.x.xxx IP for the static IP you asigned to your Raspberry Pi.

```bash
`hostname -I` for Debian and derivated.
`hostname -i` for Arch.
```

Save the file.

####Execute
Add execution privileges to the file
```bash
$ chmod 777 ps3_remote_control.sh
```

And execute the script

```bash
$ ./ps3_remote_control.sh
```

Connect you ps3 controller to your PC and have fun!


###Camera script
