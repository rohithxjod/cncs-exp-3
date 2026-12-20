# SUBNETTING AND VLAN IMPLEMENTATION

## 1. IMPLEMENTATION OF SUBNETTING

### AIM
To implement IP subnetting and divide a network into multiple logical subnets.

### EQUIPMENTS REQUIRED
1. PC with Cisco Packet Tracer.
2. Router.
3. Switches.
4. Ethernet cables.

### ALGORITHM
1. Start the program.
2. Open Cisco Packet Tracer.
3. Create the required network topology.
4. Select the network IP address.
5. Calculate the subnet mask.
6. Divide the network into required subnets.
7. Assign IP addresses to each device.
8. Configure the subnet mask.
9. Configure the default gateway.
10. Test connectivity using the ping command.
11. Verify communication between devices.
12. Stop the program.

### PROGRAM / CONFIGURATION
```
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.128
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.1.129 255.255.255.128
no shutdown
exit

end
write memory
```
### OUTPUT
<img width="2340" height="1379" alt="2" src="https://github.com/user-attachments/assets/bbb82ecd-5582-464e-8b6b-f47fe0ff1723" />



### RESULT
Thus, subnetting is implemented successfully by dividing a network into multiple subnets and verifying connectivity.

---

## 2. IMPLEMENTATION OF VLAN

### AIM
To implement Virtual Local Area Network (VLAN) using Cisco Packet Tracer.

### EQUIPMENTS REQUIRED
1. PC with Cisco Packet Tracer.
2. Switches.
3. PCs.
4. Ethernet cables.

### ALGORITHM
1. Start the program.
2. Open Cisco Packet Tracer.
3. Create the required network topology.
4. Connect PCs to the switch.
5. Open the switch CLI.
6. Create VLAN 10 and VLAN 20.
7. Assign the required switch ports to VLAN 10.
8. Assign the remaining switch ports to VLAN 20.
9. Configure the switch ports.
10. Assign IP addresses to the PCs.
11. Verify VLAN configuration using `show vlan brief`.
12. Test connectivity using the ping command.
13. Observe communication between VLANs.
14. Stop the program.

### PROGRAM / CONFIGURATION
```

enable
configure terminal

vlan 10
name ECE
exit

vlan 20
name CSE
exit

vlan 30
name EEE
exit

interface range fastEthernet 0/1-4
switchport mode access
switchport access vlan 10
exit

interface range fastEthernet 0/5-8
switchport mode access
switchport access vlan 20
exit

interface range fastEthernet 0/9-10
switchport mode access
switchport access vlan 30
exit

end
write memory
```
### OUTPUT
<img width="1600" height="900" alt="WhatsApp Image 2026-12-20 at 6 16 08 PM" src="https://github.com/user-attachments/assets/1bde3bd4-79fc-49b3-8a9b-021056909da8" />


### RESULT

Thus, VLAN is implemented successfully using Cisco Packet Tracer and communication between VLANs is verified.
