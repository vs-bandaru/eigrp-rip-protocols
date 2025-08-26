# Network Protocols
Authors: Vagdevi Sahasra Bandaru

## Types of Protocols
- EIGRP
- RIP V1
- RIP V2

## Configurations
The configurations for the protocols are images in the tables format that can be found under the configurations folder named from table-1 to table-15 as per implementation steps.

## Implementing RIP V1 Protocol
1) Open Cisco Packet Tracer and select devices as shown in table I.
2) Create a network topology as shown in Fig.3
3) Connect all the devices as shown in the topology using the connections given in table V.
4) Click on PC then click on Desktop and select IP configuration
5) Configure the PCs as in table IIby entering the IP address, subnet mask and default gateway.
6) Configure the router-switch connections by following table III. Click on the router and select CLI to follow the commands below:
• enable
• hostname (router-name)
• config t
• interface (gigabitEthernet) (interface-number)
• ip address (ip-address) (subnet-mask)
• no shutdown
7) Repeat he same for the second newtwork
8) Configure the router-router connection by following table IV. Click on the router and select CLI to follow the commands below:
• enable
• config t
• interface serial (interface-number)
• ip address (ip-address) (subnet-mask)
• no shutdown
9) Configure the protocol by entering the following commands into the router’s CLI.
• enable
• config t
• router rip
• version 1
• network (network-1...n)
• exit
10) To verify the routing table enter ”show ip route” in the router’s CLI. To test the network you can use the ping option or simple PDU to visually see how packets are delivered.

## Implementing RIP V2 Protocol
1) Open Cisco Packet Tracer and select devices as shown in table VI.
2) Create a network topology as shown in Fig.4
3) Connect all the devices as shown in the topology using the connections given in table X.
4) Click on PC then click on Desktop and select IP configuration
5) Configure the PCs as in table VII by entering the IP address, subnet mask and default gateway.
6) Configure the router-switch connections by following table VIII. Click on the router and select CLI to follow the commands below:
• enable
• hostname (router-name)
• config t
• interface (gigabitEthernet) (interface-number)
• ip address (ip-address) (subnet-mask)
• no shutdown
7) Repeat he same for the second newtwork
8) Configure the router-router connection by following table IX. Click on the router and select CLI to follow the commands below:
• enable
• config t
• interface serial (interface-number)
• ip address (ip-address) (subnet-mask)
• no shutdown
9) Configure the protocol by entering the following commands into the router’s CLI.
• enable
• config t
• router rip
• version 2
• network (network-1...n)
• exit
10) To verify the routing table enter ”show ip route” in the router’s CLI. To test the network you can use the ping option or simple PDU to visually see how packets are delivered.

## Implementing EIGRP Protocol
1) Open Cisco Packet Tracer and select devices as shown in table XI.
2) Create a network topology as shown in Fig.5
3) Connect all the devices as shown in the topology using the connections given in table XV.
4) Click on PC then click on Desktop and select IP configuration
5) Configure the PCs as in table XII by entering the IP address, subnet mask and default gateway.
6) Configure the router-switch connections by following table XIII. Click on the router and select CLI to follow the commands below:
• enable
• hostname (router-name)
• config t
• interface (gigabitEthernet) (interface-number)
• ip address (ip-address) (subnet-mask)
• no shutdown
7) Repeat he same for the second newtwork
8) Configure the router-router connection by following table XIV. Click on the router and select CLI to follow the commands below:
• enable
• config t
• interface serial (interface-number)
• ip address (ip-address) (subnet-mask)
• no shutdown
9) Configure the protocol by entering the following commands into the router’s CLI.
• enable
• config t
• router eigrp 10
• network (network-1...n)
• exit
10) To verify the routing table enter ”show ip route” in the router’s CLI. To test the network you can use the ping option or simple PDU to visually see how packets are delivered.

## Output
The output of the network is shown in the form of images in the output folder