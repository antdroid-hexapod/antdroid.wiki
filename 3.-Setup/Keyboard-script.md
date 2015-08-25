#Keyboard script

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [Remote control scripts](https://github.com/pando85/antdroid/wiki/Setup-guide#5-remote-control-scripts) > [Keyboard script](https://github.com/pando85/antdroid/wiki/Keyboard-script)

##1. Writing the script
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

##2. Execute
Add execution privileges to the file
```bash
$ chmod 777 keyboard_remote_control.sh
```

And execute the script

```bash
$ ./keyboard_remote_control.sh
```

Now you should see a window with the keys you can press to controll your hexapod. Enjoy!

---------------------------------------------------

See also:

| [2. PS3 script](https://github.com/pando85/antdroid/wiki/PS3-script) | [3. Camera script](https://github.com/pando85/antdroid/wiki/Camera-script) |
|----------|----------|