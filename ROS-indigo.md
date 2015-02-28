#ROS indigo

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [Raspbian OS](https://github.com/pando85/antdroid/wiki/Setup-guide#1-raspbian-os) > [ROS Indigo](https://github.com/pando85/antdroid/wiki/ROS-indigo)

##1. Installing ROS in raspbian
###1.1. Prerequisites

####1.1.1. Setup ROS Repositories
```bash
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu wheezy main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -
```
Now, make sure your Debian package index is up-to-date:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
```
####1.1.2. Install bootstrap dependencies
```bash
$ sudo apt-get install python-setuptools
$ sudo easy_install pip
$ sudo pip install -U rosdep rosinstall_generator wstool rosinstall
```
####1.1.3. Initializing rosdep
```bash
$ sudo rosdep init
$ rosdep update
```
###1.2. Installation
Now we will download and build ROS indigo.
####1.2.1. Create a catkin Workspace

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
##2. Resolve Dependencies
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

###2.1. Resolving Dependencies with rosdep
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

##3. References
* http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi

See also

|[1. Raspbian OS](https://github.com/pando85/antdroid/wiki/Raspbian-OS)|[3. Arduino IDE](https://github.com/pando85/antdroid/wiki/Arduino-ID)|
|-----------|-----------|