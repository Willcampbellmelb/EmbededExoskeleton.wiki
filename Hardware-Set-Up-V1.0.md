# Steps

## Hardware
* BeagleBone black


## Software
### Local
* Debian Stretch 9.8 (https://www.debian.org/releases/stretch/)
*Virtual Box (https://www.virtualbox.org/)

## Create Local Desktop workbench
1. Install virtual box on a local machine and make an instance of Debian 9.8
    *  Download virtual box: [Virtual box](www.virtualbox.org)
    *  Make a new virtual machine with Memory settings:
    *  Download Debian 9.8 netinst CD image for amd64 and mount for a virtual machine.
    *  To mount follow these steps.
    *  Click run and follow Debian install instructions

2. 
## Connecting to the BBB through the Virtual Machine
1. 
    *  Download and install the VirtualBox 6.0.4 Oracle VM VirtualBox Extension Pack (https://www.virtualbox.org/wiki/Downloads)
    *  Plug in the BBB
    *  With the BBB plugged in, go to settings > ports > usb
    *  Select USB 3.0 (xHCI) Controller
    *  Select "add new USB filter" and select the BBB
    *  Double click on the BBB entry and delete all entries except for "Name", "Vendor ID" and "Product ID" ands change "remote" to "Any"
    *  In settings navigate to Network and change the Type from NAT to Bridge Adapter
    *  Disconnect the BBB and start the virtual machine
    *  Once the virtual machine is running and fully logged in, reconnect the BBB
    *  

## Connecting BBB to WiFi

* Run `connmanctl technologies` on the BBB root to see current wireless status.
* `sudo connmanctl`
* `enable wifi`
* `scan wifi` You should get a scan complete message. If there is an error run `tether wifi disable`
* `services`
* `agent on`
* `connect <wifiname>`
* `config <wifiname> --ipv4 manual <BBB wifi IP> 255.255.255.0 <router IP> --nameservers 8.8.8.8`
* `quit`
* Note that the BBB Wifi IP should belong to the Wifi subnet and is different from 192.168.7.2 that is used to connect to BBB over USB. 