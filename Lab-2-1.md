# Lab 2-1: Subnet Design 

## Introduction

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