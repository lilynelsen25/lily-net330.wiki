# Lab 2-1: Subnet Design 

## Introduction:

**Assigned Network:** 10.4.0.0/16

1. Design Addressing

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address |
| -- | -- | -- | -- | -- | -- |
| 200 | StuWireless | 900 | 10.4.0.0 | 255.255.252.0 | 10.4.0.1 |
| 210 | FSWireless | 650 | 10.4.4.0 | 255.255.252.0 | 10.4.4.1 |
| 110 | Student | 450 | 10.4.8.0 | 255.255.254.0 | 10.4.8.1 |
| 1 | Management | 250 | 10.4.10.0 | 255.255.255.0 | 10.4.10.1 |
| 100 | FacStaff | 200 | 10.4.11.0 | 255.255.255.0 | 10.4.11.1 |
| 130 | StuLab1 | 35 | 10.4.12.0 | 255.255.255.192 | 10.4.12.1 |
| 140 | StuLab2 | 35 | 10.4.12.64 | 255.255.255.192 | 10.4.12.65 |

## Lab:

1. Edge Configuration

Configure Edge Switches

* Add VLANs to the VLAN database.
  * 100 & 110 to all
  * 130 (Lab 1) to East-02 switch ONLY
  * 140 (Lab 2) to West-02 switch ONLY
* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

Useful Commands

` enable `

` config t `

`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`

`(config-if-range)switchport access VLAN x (defines the VLAN for all ports in the range)`

Configure End User Devices

* Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
* Assign Student PC's IP's from VLAN 110
* Assign Lab PC's appropriate IP's

**Verification**

* Ping devices on the same VLAN and the same switch.
* Not able to ping different VLANs or different switch

2. Configure Trunking

* Configure Trunk Ports for Core switches
  * Add VLANs 100, 110, 130, and 140 to the VLAN database on Core Switches
  * Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate VLANs
* Configure Trunk Ports for Edge Switches
  * Configure FastEthernet 0/1 as trunk port for the appropriate VLANs

3. Connect Edge Switches to Core Switches
  * Create Cross-over cable connection between edge switch and core switch trunk ports

**Verification**

You should now be able to ping between two systems on the same VLAN on different switches

4. Enable Routing

* The Core Switches are multi-layer and can route
* We will use the EAST-Core Switch as the Router
* Enable routing on the the East-Core Switch
* Assign the router addresses from the table in step 1 to:
  * VLANs 100,110,130, 140 to East-Core

Useful Commands

` (config)ip routing (turns on routing on multilayer switches) `

` (config)interface vlan 100 (brings you into vlan interface config mode) `

` (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch) `