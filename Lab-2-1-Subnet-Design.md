# Lab Description
In this lab, I focused on creating a subnet with different VLANs

***
# Working Notes

![{E6F3AA14-B591-4CDC-A08B-034AC4E43BF4}](https://github.com/user-attachments/assets/247fedf8-e54e-4610-a4dc-5c0901ab4226)


Lab 2-1: Subnet Design

Network: 10.8.0.0/16

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address |
|------|-----------|--------------|---------|---------|----------------|
| 1   |	Management | 250 | 10.8.10.0 | 255.255.255.0/24 | 10.8.10.1 |
| 100 |	FacStaff | 200 | 10.8.11.0 | 255.255.255.0/24	| 10.8.11.1 |
| 110 |	Student  | 450 | 10.8.8.0 | 255.255.254.0/23	| 10.8.8.1 |
| 130 |	StuLab1  | 35 | 10.8.12.0 | 255.255.255.224/26	| 10.8.12.1 |
| 140 |	StuLab2  | 35 | 10.8.12.64 | 255.255.255.224/26	| 10.8.12.65 |
| 200 |	StuWireless | 900 | 10.8.0.0 | 255.255.252.0/22	| 10.8.0.1 |
| 210 |	FSWireless | 650 | 10.8.4.0 | 255.255.252.0/22 | 10.8.4.1 |

All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
All edge switches assigned VLAN 110 (Student) on ports 13-20
East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

## East edge

01
- FacStaff01 - 10.8.11.2 - port 4
- FacStaff02 - 10.8.11.3 - port 5
- Student01 - 10.8.8.2 - port 13
- Student02 - 10.8.8.3 - port 14

02
- FacStaff03 - 10.8.11.4 - port 4
- FacStaff04 - 10.8.11.5 - port 5
- Student03 - 10.8.8.4 - port 13
- Student04 - 10.8.8.5 - port 14
- Lab1-01 - 10.8.12.2 - port 21
- Lab1-02 - 10.8.12.3 - port 22

## West Edge

01
- FacStaff05 - 10.8.11.6 - port4
- Student05 - 10.8.8.6 - port 13

02
- FacStaff06 - 10.8.11.7 - port4
- Student06 - 10.8.8.7 - port 13
- Lab2-01 - 10.8.12.66 - port 21

## Defining Vlans to a range
`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`
`(config-if-range)switchport access vlan x (defines the vlan for all ports in the range`

## Making Vlans talk to one-another

`(config)ip routing (turns on routing on multilayer switches)`
`(config)interface vlan 100 (brings you into vlan interface config mode)`
`(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)`

***
# Trouble Shooting and Problems 