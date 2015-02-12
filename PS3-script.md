#PS3 script

##1. Writing the script
Create a new folder to hold the scripts together. (Only if you haven't done this step before).

```bash
$ mkdir -p ~/your/path/Scripts
$ cd ~/your/path/Scripts
```

Copy the code below in a new empty file and add .sh extension to it
Create file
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

##2. Execute
Add execution privileges to the file
```bash
$ chmod 777 ps3_remote_control.sh
```

And execute the script

```bash
$ ./ps3_remote_control.sh
```

Connect you ps3 controller to your PC and have fun!