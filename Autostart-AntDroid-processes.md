#Ros robot_upstart

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [AntDroid package](https://github.com/pando85/antdroid/wiki/Setup-guide#2-antdroid-package) > [Autostart AntDroid processes](https://github.com/pando85/antdroid/wiki/Autostart-AntDroid-processes)

It's a package from Clearpath Robotics that allows us to create a suite of scripts to assist with launching background ROS processes on Ubuntu Linux PCs.

##1. Installing packages
[Github link](https://github.com/clearpathrobotics/robot_upstart)
###1.1. Install Upstart
The first thing that we must do it is install upstart and say good bye to sysvinit in raspbian.
```bash
$ sudo apt-get install upstart
```
Confirm all and your system will remove sysvinit and start use upstart.

###1.2. Updating the workspace
```bash
$ cd ~/ros_catkin_ws
$ rosinstall_generator robot_upstart --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-custom_ros.rosinstall
$ wstool merge -t src indigo-custom_ros.rosinstall
$ wstool update -t src
$ rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:wheezy
$ sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo
```
###1.3. Rebuild catkin_ws
```bash
$ cd ~/catkin_ws/
$ catkin_make
```
Reboot your sistem before using the upstart service.

##2. Usage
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


------------------------------
See also:

|[1. Antdroid package](https://github.com/pando85/antdroid/wiki/Installing-Antdroid-package)|[2. Hexapod calibration](https://github.com/pando85/antdroid/wiki/Hexapod-calibration)|[4. Custom gait](https://github.com/pando85/antdroid/wiki/Custom-gait)|
|-----|--------|--------|