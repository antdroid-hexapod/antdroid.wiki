#Raspicam node

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [Raspberry camera](https://github.com/pando85/antdroid/wiki/Setup-guide#3-ps3-controller) > [Raspicam node](https://github.com/pando85/antdroid/wiki/Raspicam-node)

##1. Enable RaspiCam
First of all we must to enable cam in our Raspberry Pi.

To do this just:
```bash
$ sudo raspi-config
```
Activate option -> *5: Enable Camera*

Finish and reboot raspberry.

##2. Dependencies
###2.1. Ros package image_common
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

###2.2. Ros package image_transport_plugins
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

###2.3. Adding ARM libraries for interfacing to Raspberry Pi GPU

```bash
$ git clone https://github.com/raspberrypi/userland.git /home/pi/userland
```

##3. Install raspicam node
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/fpasteau/raspicam_node.git raspicam
$ cd ~/catkin_ws
$ catkin_make
```
