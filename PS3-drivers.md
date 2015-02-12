#PS3 drivers in ROS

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