#Starting with ROS
## Create catkin_ws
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

## Compiling antdroid packages

### Dependencies needed
**Rosserial**: rosserial, rosserial_arduino, rosserial_msgs.
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-drivers/rosserial.git
```

### Antdroid package
To install android package:
```bash
$ cd ~/catkin_ws/src
$ git clone https://github.com/pando85/antdroid.git 
```
### Compiling
To compile all, just do:
```bash
$ cd ~/catkin_ws
$ catkin_make
```

### Uploading firmware to arduino
```bash
$ catkin_make antdroid_antfirm_firmware_antfirm-upload
```

## Executing

```bash
$ roscore
```

To inicialice Arduino open a new session and execute:
```bash
$ rosrun rosserial_python serial_node.py /dev/ttyACM0
```

## Upgrading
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
##References

* http://wiki.ros.org/catkin/Tutorials/create_a_workspace