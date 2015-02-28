#Arduino IDE

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [Raspbian OS](https://github.com/pando85/antdroid/wiki/Setup-guide#1-raspbian-os) > [Arduino IDE](https://github.com/pando85/antdroid/wiki/Arduino-ID)

##1. Installing Arduino-1.0.5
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


##2. References
* http://tech.cyborg5.com/2013/05/30/irlib-tutorial-part-3d-installing-the-arduino-ide-on-a-raspberry-pi/

See also

|[1. Raspbian OS](https://github.com/pando85/antdroid/wiki/Raspbian-OS)|[2. ROS indigo](https://github.com/pando85/antdroid/wiki/ROS-indigo)|
|-----------|-----------|