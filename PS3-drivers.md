#PS3 drivers in ROS

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [PS3 controller](https://github.com/pando85/antdroid/wiki/Setup-guide#3-ps3-controller) > [PS3 drivers](https://github.com/pando85/antdroid/wiki/PS3-drivers)

##1. Dependencies
```bash
$ sudo apt-get install libspnav-dev python-cwiid libusb-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros/diagnostics
$ cd ~/catkin_ws
$ catkin_make
```
##2. Source installation
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-drivers/joystick_drivers.git
$ cd ~/catkin_ws
$ catkin_make
```


-----------------------
See also

|[2. Bluetooth settings](https://github.com/pando85/antdroid/wiki/Bluetooth-settings)|[3. PS3 default settings](https://github.com/pando85/antdroid/wiki/PS3-default-settings)|
|--------------|-----------|