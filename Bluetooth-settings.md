#Bluetooth settings

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [PS3 controller](https://github.com/pando85/antdroid/wiki/Setup-guide#3-ps3-controller) > [Bluetooth settings](https://github.com/pando85/antdroid/wiki/Bluetooth-settings)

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
 hci0:	Type: BR/EDR  Bus: USB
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
	54:44:08:20:3B:AC	206
```



-----------------------
See also

|[1. PS3 drivers](https://github.com/pando85/antdroid/wiki/PS3-drivers)|[3. PS3 default settings](https://github.com/pando85/antdroid/wiki/PS3-default-settings)|
|--------------|-----------|