# Lab 3-1

## Lab:

### Setting Up a DHCP Server

Go to the Services tab and enable DHCP
Change the Start Address of serverPool to 100 in the last octet

* serverPool is the Default Pool and cannot be removed. 
* You will use this pool for VLAN 1 Management

Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs

* Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
* Leave DNS at 0.0.0.0
* Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
* Subnet Mask for that VLAN- get this correct!
* Maximum Users - set this close to the requirements in your Subnet Table
* TFTP leave at 0.0.0.0

Should look something like this...

![image](https://github.com/user-attachments/assets/fc71d609-b937-4ce9-b8ac-8942ebff5b83)

### Configuring DHCP Relay

Make sure to set up the helper address with the commands as follows

<configure vlan 200>
<ip helper-address 123.456.789.123>

## Troubleshooting
Didn't run into any issues this time around.

