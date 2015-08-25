The best option to connect Antdroid is to create its own Wi-Fi network and connect to it.
To get it working we will need to create an [Ad-Hoc network](https://en.wikipedia.org/wiki/Wireless_ad_hoc_network).

# Ad-Hoc network
## Driver support
In order to set up the network we will need to know if our driver support it.

We are using EP-NG8508GS adapter which uses rt8192cu driver. This driver is not working with Ad-Hoc mode and we will need to install 8192cu instead.

In last Raspbian (2015-05-05) this driver is included in the kernel and its loaded as default.

**NOTE:**If you have an older version you can update your kernel using this command ```rpi-update```.

## Interface configuration
To create the network we need to change ```/etc/networking/interfaces```:
```bash
auto wlan0
iface wlan0 inet static
  address 192.168.100.1
  netmask 255.255.255.0
  wireless-channel 1
  wireless-essid Antdroid
  wireless-mode ad-hoc
``` 

This enable an Ad-Hoc network with ESSID Antdroid and establish the IP 192.168.100.1 for your device.
## DHCP server configuration
If you want to get an IP automatically you will need to configure a DHCP server.

To do this we need the following package:
```bash
sudo apt-get update
sudo apt-get install isc-dhcp-server
```

And we will need to configure it editing ```/etc/dhcp/dhcpd.conf```:

```bash
ddns-update-style interim;
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;
subnet 192.168.100.0 netmask 255.255.255.0 {
  range 192.168.100.5 192.168.100.150;
}
```

After this we only need to restart the network.

If we are working with Raspbian:
```bash
sudo service networking restart
sudo service isc-dhcp-server restart
```
And now you can connect to your Antdroid only connecting to the Wi-Fi and doing ssh into 192.168.100.1 if you have used the IP of the example.