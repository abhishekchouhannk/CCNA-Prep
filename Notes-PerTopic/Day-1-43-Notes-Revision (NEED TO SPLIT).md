#### **TRIVIA (PHYSICAL LAYER):**



**UTP Cable IEEE standards and maximum cable lengths:**



**Maximum length for a UTP (copper) cable is always 100mbps, even if speed is better (by using better technology).**



#### **CISCO CONSOLE PORT SETTINGS:**



Flow control - NONE

#### 

#### **IEEE STANDARDS FOR CABLES:**



**IEEE 802.i**

* **10BASE-T (Copper based so 100 metres max)**



**IEEE 802.u**

* **100BASE-TX (speed increased yet still copper based so 100 metres)**
* **100BASE-FX (Fiber introduced)**



**IEEE 802.ab**

* **1000BASE-T (copper based so 100 metres)**
* 

**IEEE 802.3z**

* 1000BASE-LX - 550 metres for multi-mode, 5kms for single-mode?



**IEEE 802.an (10 Gigs speed on copper medium)**

* **10GBASE-T (100 metres)**



**IEEE 802.3ae (Fiber based for 10Gigs speed)**

* 10GBASE-SR - 400 metres in length (SR - Short range)
* 10GBASE-LR - 10kms in length      (LR - Long  range)
* 10GBASE-ER - 40kms in length      (ER - Extended range)



Copper based cables still have a distance limitation of 100 metres but better technology (higher frequencies, more advanced modulation, echo cancellation {which is rebound of signal} and forward error correction gave us a better way to process signals and thus increase speeds over the same UTP cables.





#### **ETHERNET STANDARDS:**

* Classic Spanning Tree - 802.1D (PVST-only used ISL, PVST+ - both ISL and 802.1q encap. CISCO based on this)
* MST - 802.1s (Multiple Spanning Tree)
* RSTP - 802.1w (Rapid Spanning Tree Protocol) (CISCO RAPID PVST+ based on this)
* LACP (Link Aggregation Protocol) is 802.3ad
* PAgP - Cisco Proprietary Ether Channel Protocol
* Ethernet uses CSMA/CD (Carrier Sense Multiple Access with Collision Detection) to detect and prevent collisions on half-duplex interfaces.



#### **ETHERNET FRAME:**

* **Minimum Size - 64 (including Header + Payload + Trailer)**
* Header: Includes fields

 	1. Preamble (7 bytes): Sequence of 7 '10101010' 8-bits for initial synchronisation

 	2. SFD (1 byte - Start Frame Delimiter): As the name suggests, marks the end of the 	synchronisation process and marks the beginning of the actual content of the ethernet header 	(and frame)

 	3. Destination MAC address (6 bytes)

 	4. Source MAC address (6 bytes)

 	5. Type/Length

* Trailer - Only field in the trailer (FCS - Frame Check Sequence, which uses CRC (Cyclic Redundancy Check) to check if the frame is valid or not). It is 4 bytes in length and is used only for error detection; not error correction.
* Ethernet Type values

 	- IPv4 - 0x0800

 	- IPv6 - 0x86DD

 	- ARP  - 0x0806

* VLAN (802.1Q) TPID (16bits) - 0x8100 (This is not the etherType value rather the TPID within the vlan Tag added after the source MAC and the Original EtherType/Length field.



#### **BASIC COMMANDS FOR IOS:**

* *show logging*
* *default interface int-id* (reset an interface to its default configuration)
* *show running-config*
* *show startup-config*
* *COMMANDS TO SAVE THE CONFIGURATION:*

  *1. write*

  *2. write memory*

  *3. copy running-config startup-config* (copy running-config to startup-config, essentially saving it for 	later use (when booting up the device)

* *enable secret password-string* (configure an MD5-encrypted password)
* *bandwidth kilobits-per-second* (configure the bandwidth of an interface)

#### 

  #### **BASIC SWITCH CONFIGURATION COMMANDS:**

* clear mac address-table dynamic interface int-id
* *switchport mode access*



  #### **BASIC ROUTER CONFIGURATION COMMANDS (INCLUDING VLANS):**

* ***encapsulation dot1q vlan-number***
* ***encapsulation dot1q vlan-number native* (command to configure native vlan on a router subinterface)**





  #### **VLANs:**



  **VLAN CONFIGURATION:**

* *name vlan-name* (Configure name of a VLAN (config-vlan mode)).
* *vlan vlan-number* (create a vlan)
* *switchport access vlan vlan-name* (configure the VLAN of a switch access port).



  **VLAN TRUNKING:**

* Encapsulation types: ISL (Inter-Switch Link, Cisco Proprietary) and IEEE802.1Q (Industry standard)
* 802.1Q tag is 4 bytes total. TPID (2 bytes) and TCI (Tag Control Information)

   	- TPID is 16 bits total and almost always has the value 0x8100 (to mark frame as VLAN-tagged).

   	- TCI  is 16 bits as well and has 3 sub-fields

   		- PCP (Priority Code Point 3 bits) - For prioritizing services

   		- DEI (Drop Eligible Indicator 1 bit) - To indicate that if network is congested this 		packet can be dropped

   		- VLAN ID (12 bits) - Identifies VLAN (1-4094, remember 0 and 4095 are reserved).

* When using ISL (Inter-Switch Link, Cisco's proprietary VLAN trunking protocol), the DTP frames are sent in VLAN 1.



  #### **VTP (VLAN Trunking Protocol):**

* Three VTP modes: Server, Client, Transparent
* VTP servers will synchronise their VLAN database with a VTP server with a higher revision number.

#### 

  #### **STP (Spanning Tree Protocol - IEEE 802.1D)**

* Protocol version identifier for CLASSIC STP BPDU - 0
* All IEEE STP PROTOCOLS AND STANDARDS:

   	1. CLASSIC STP - IEEE 802.1D

   	2. RSTP (Rapid Spanning Tree Protocol) - IEEE 802.1w

   	3. MST (Multiple Spanning Tree Protocol) - IEEE 802.1s (this came after RSTP, kinda counter-	intuitive serialization but it is more complex than RSTP and used in large enterprise or 	service provider networks). I haven't learned this one in detail and it won't be tested a lot	in CCNA, only need to know it groups VLANs into instances. MST Scales better than RAPID PVST+.

* ALL CISCO STP PROTOCOLS:

   	1. PVST (Per-VLAN STP - based on 802.1D) - One STP instance per VLAN (old ISL Trunking)

   	2. PVST+ (Based on 802.1D) - Same as PVST but works over 802.1Q encapsulated trunks as well

   	3. RAPID PVST+ (Based on 802.1w) - Cisco's per-vlan version of RSTP

* Destination MAC addresses to which STP BPDUs are sent to:

   	1. Classic STP (IEEE-802.1D) - 0180.c200.0000

   	2. RSTP        (IEEE-802.1W) - 0180.c200.0000

   	3. PVST+       (Cisco Prop.) - 0100.0ccc.cccd

   	4. RAPID PVST+ (Cisco Prop.) - 0100.0ccc.cccd

   	ALSO SOME TRIVIA (LLDP - IEEE's Layer 2 discover protocol hello messages are sent to

   								0180.c200.000E

   	and CDP (Cisco's layer 2 discovery protocol uses 	0100.0ccc.cccc)

* There must be one designated port per collision domain.
* RSTP point-to-point is used for full-duplex connections.
* Default Bridge Priority - 32768 (Quick way to Calculate this is to remember how Bridge IDs work: Bridge 	priority (first 4 bits) + extended system ID (VLAN ID 12 bits) is 16 bits + 48 bits MAC address.

   	Bridge priority can only change in multiples of 2^12 = 4096 (as only the first 4 bits can 	change 	and the next 12 bits are fixed for VLAN ID), so the default value is halfway 2^16 / 2 = 	65536 / 	2 = 32768

* Switch with the lowest BRIDGE ID becomes the root bridge.
* STP Forward Delay Timer: 15 seconds
* STP default Hello Timer: 2 seconds
* STP default max age timer: 20 seconds (10 \* hello timer)
* PVST+ BPDUs are sent to Destination MAC - 0100.0ccc.cccd



  PORT FEATURES:

* STP NON-designated ports are in BLOCKING state.
* PORTFAST should not be enabled on a port connected to a SWITCH.



  STP ROOT PORT SELECTION:

   	1. Lowest Root COST

   	2. Lowest Neighbor bridge ID

   	3. Lowest Neighbor PORT ID



  PORT BEHAVIOUR:

* Interfaces in DISABLED (administratively shutdown/shutdown can't do anything at all)
* Interfaces in BLOCKING STATE do not send BDPUs and do NOT learn MAC addresses.
* Interfaces in LISTENING STATE send/receive BPDUs and do NOT learn MAC addresses. Does not forward traffic
* Interfaces in LEARNING STATE send/receive BPDUs and DO learn MAC addresses. Does not forward traffic
* Interfaces in FORWARDING STATE send/receive BPDUs AND learn MAC addresses, and forward traffic (obv).





  SOME FEATURES OF STP:

* bpdufilter:

   	- When enabled on an interface (individually through interface config mode), it makes the port ignore 	all BPDUs and drop them completely. The port also does not share its own BPDUs, and it will 	completely stop participating in STP because it is completely ignoring BPDUs from other connections 	(STP DEAF).

   	- When enabled globally by default (the bpdufilter behaves a bit differently). Now if a BPDU is 	received on a portfast enabled port, the bpdufilter will be disabled along with portfast and the port

   	will automatically switch to a normal functioning STP port and start participating in spanning-tree

   	updates.

* loopguard: This feature is used to prevent a loop on a link in case of uni-directional failure, where a non-blocking port might stop receiving BPDUs and think that it needs to switch to a forwarding state, which can cause a loop and broadcast storm. Therefore, when a STP port that is in the blocking state stops receiving BPDUs, loopguard places the port into (BKN - loop inconsistent) state.
* rootguard: This featuer is used to prevent a new switch with lower bridge id from taking over as the root. If a port receives superior BPDUs, the rootguard will place the port into (BKN - root inconsistent) state and the link will not be usable. This is to prevent a rogue switch or another device from modifying the STP topology. Once superior BPDUs stop arriving, the port automatically returns to normal operation.
* bpduguard: Used on ports that are not meant to be connected to a switch and rather only end-devices like PCs, printers etc. This feature will error disable the interface (such as an access or portfast enabled port) if it ever receives BPDUs which it should not. Requires Manual Shutdown/No shutdown or errdisable recovery to restore the interface back again.



  **INTERFACE STP COSTS (CLASSIC STP 802.1D):**

* 1O MBPS  - 100
* 100 MBPS - 19
* 1 GBPS   - 4
* 2 GBPS   - 2



  #### **RSTP (Rapid Spanning Tree Protocol - IEEE 802.1W)**

* STP optional features that were built in to RSTP to allow ports to move directly to a forwarding state (in certain cirumstances): UplinkFast, BackboneFast, Portfast



  **PORTCOSTS:**

* 10   MBPS = 2,000,000
* 100  MBPS =   200,000
* 1000 MBPS =    20,000 (1 GBPS)
*   10 GBPS =     2,000
*  100 GBPS =       200
*    1 TBPS =        20 (1000 GBPS)
*   10 TBPS =         2

   

  #### **STP COMMANDS:**

* *spanning-tree bpduguard enable* (enable bpduguard on a port)
* *spanning-tree portfast \[edge] bpduguard default (enable bdpuguard globally on all portfast ports)*
* *spanning-tree bpdufilter enable* (enable bpdufilter on a port) - if enabled on an interface individually, the port just ignores the received BPDUs
* *spanning-tree loopguard default* (enables loopguard on all ports, this is not related to portfast and a loop can form on any port)
* *spanning-tree link-type point-to-point*
* *spanning-tree guard root*
* *spanning-tree guard loop*
* *spanning-tree guard none*
* *spanning-tree vlan vlan-id root primary* (sets the STP priority to 24576, or 4096 less than the current root's priority)
* *spanning-tree vlan vlan-id port-priority priority-num* (to configure the port-priority of a port which is used in tie-breaking (for choosing the designated port, not the root port)
* *spanning-tree vlan vlan-id cost cost-num* (to configure the cost for root calculation).



  ## **ETHERCHANNEL:**

* Two Protocols for configuring etherchannels - LACP (Link Aggregation Protocol, industry standard 802.3ad) and PAgP (Port Aggregation Protocol, CISCO Proprietary). LACP uses active/passive mode while PAgP uses desirable, auto and there is also a static channel (which uses keyword ON).



  **COMMANDS: (first select a group of interfaces using, *int range (say, int f0-2), then use channel-group to group them together into an ETHERCHANNEL, then you can configure trunk mode on them***

  **LACP-**

* channel-group group-number mode active
* channel-group group-number mode passive

  PAgP-

* channel-group group-number mode desirable
* channel-group group-number mode auto

  Static-

* channel-group group-number on

  \---

  **MORE COMMANDS:**

* *port-channel load-balance method;* where method is src-ip, dst-ip, src-dst-ip, src-mac, dst-mac, src-dst-mac
* *channel-protocol \[LACP|PAgP]* (manually configure the EtherChannel protocol used on an interface)



  Then the etherchannel grouped port can be configured as a trunk or an access port.

  However, there are also some conditions:

1. Same Speed
2. Same Duplex
3. Same switchport mode (all access or trunk)
4. Same VLAN (if access, in trunking mode they obviously have to carry different vlan-tagged frames)
5. Same channel-group mode (LACP, PAgP, or ON)
6. Same STP settings (Portfast, BPDU Guard, etc.)
7. Same allowed features (e.g. storm control, QoS trust settings)



   #### **LAYER 3 ETHERCHANEL:**

   COMMANDS:

* In sequence: 1. *no switchport* 2. *channel-group group mode* mode (mode could be





  #### **CLOCK/Calendar related commands**

* **Meaning of asterisk(\*) - The time is not authoritative (when displayed next to the time in output of show clock). This simply means the device is keeping its own time and not synced with a proper time source like an NTP server hence this time can't be trusted.**
* *show clock* (display the software clock)
* *show clock detail* (to show clock settings and the source of software clock time)
* show calendar (display the hardware clock)
* *clock read-calendar* (to update software clock to match the hardware's clock).
* *clock update-calendar* (to update the hardware clock to match the software clock's time)
* *clock set hh:mm:ss {day|month} year*
* *calendar set hh:mm:ss {day|month} year* (day and month can switch places, month is always in format jan, feb, mar, apr, etc.)
* *clock timezone timezone-string offset \[minutes-offset]* (the timezone-string is not verified and could be literally anything like xoxo, xox and not just standard like GMT, JTC, or PST.)
* *clock summer-time name-(e.g. PDT) recurring start end minutes-offset* - where start and end needs to be specified in format \[ *weekNumber weekday month time* for both start and end ]



  #### **IP PROTOCOLS:**

* 1 - ICMP
* 6 - TCP
* 17 - UDP
* 88 - EIGRP
* 89 - OSPF



  #### **IPv4:**



  **IPv4 Multicast IP address breakdown:**

* 224.0.0.1 = All nodes
* 224.0.0.2 = All Routers
* 224.0.0.5 = All OSPF Routers
* 224.0.0.6 = All OSPF DRs/BDRs
* 224.0.0.9 = All RIP Routers
* 224.0.0.10 = All EIGRP Routers



  **IPv4 Header:**

* Total length (16 bits) - Hence, maximum value = 2^16 - 1 = 65535
* DSCP (6 bits in length) - Differentiated Services Code Point (shares a byte with ECN (2bits)
* ECN (2 bits in length) - which is Explicit congestion notification).
* Both DSCP and ECN together form a byte for Qos (Quality of Service).
* The IHL (Internet header length) - shows the length of the IPv4 header in 4 byte increments. The 	Minimum and maximum value of the IHL field is 5 and 15 respectively.

     	Meaning the minimum length of the IPv4 header is therefore 20 and 60 bytes respectively. 20 	bytes when there are no options in the header and 40 bytes max options leading to a total of 	60 bytes length.

* Identification (16 bits in length) - used to identify and reassemble packets (if fragmented) and group them together. Assigned by the sender
* TTL (Time to Live - 8 bits) - Used to specify the maximum hop count
* Flags (3 bits) Self Explanatory -

   	0. Reserved Bit - Always 0

   	1. Don't Fragment Bit (Can be 0 or 1)

   	2. More Fragments (Can be 0 or 1)

* Minimum length of 'Options' field - 0 bits, Maximum - 40 bytes



  #### **IPv6:**

* IPv6 loopback address - ::1
* Unique local addresses begin with ***FD***
* **SLAAC - Stateless Address Auto Configuration**
* ***FE80::/10* reserved for link-local addresses in general (not only multicast link-local addresses which is FF02)**
* ***FF00::/8* reserved for Multicast addresses.**
* Typical sizes of fields for a Global Unicast Address:

   	1. Global Routing Prefix - 48 bits (usually the length of the block allocated to an 	organization 	for their unique global unicast addresses)

   	2. Subnet Identifier - 16 bits

   	3. Ínterface Identifier - 64 bits

   		Hence, total 128 bits for an IPv6 address.

* The interface ID of an IPv6 link-local address is generated using EUI-64
* The IPv6 global unicast range was originally defined as 2000::/3. However, now it includes all addresses which aren't reserved for other purposes.
* IPv6 FC00::/7 is reserved for unique local addresses. Out of which FC00::/8 (the first half is reserved for future use and not assigned, so really only the second block FD00::/8 is used for unique local addresses).
* Typically use a /64 prefix length for subnets.
* To shorten an IPv6 address, we can replace consecutive quarters of all 0s with ::, but can be done only one time.
* To use an IPv6 link-local address as a next-hop, a FULLY SPECIFIED static route must be configured.

   

  **IPv6 Multicast address breakdown**

* FF01 is IPv6 interface-local multicast scope.
* FF02 is IPv6 link-local (one side of router or one subnetwork)
* FF05 is IPv6 site-local multicast scope.
* FF08 is IPv6 organization-level multicast scope.
* FF0E is IPv6 global multicast scope.



  **IPv6 Link-Local Multicast address breakdown**

* FF02::1 = All nodes
* FF02::2 = All Routers
* FF02::5 = ALL OSPF Routers
* FF02::6 = All OSPF DRs/BDRs
* FFO2::9 = All RIP Routers
* FF02::A = ALL EIGRP Routers



  IPv6 Header:

* Total length (fixed, no variable options etc.) - 40 bytes



  **COMMANDS:**

* ***ipv6 unicast-routing* (to enable ipv6 routing on the router)**
* \*ipv6 address network-prefix/prefix-length eui-\*64 (configure an IPv6 address from a network address using EUI-64).
* *ipv6 address address-string/prefix-length*



  #### **NDP (Neighbor Discovery Protocol):**

* 3 steps to convert a MAC address into an EUI-64 identifier. This process is often used to generate the link-local address for an interface from the MAC address.

   	1. Split the address in the middle

   	2. Insert FFFE in the middle

   	3. Invert the 7th bit

* After generating the EUI-64 identifier, we can use the defined FE80::/10 prefix and plug the EUI-64 at the back to get the Link-Local address. For example: FE80::021A:2BFF:FE3C:4D5E (where 021A:2BFF:FE3C:4D5E is an example EUI-64 generated by doing the 3 steps above from the MAC of the interface).
* SOLICITED-NODE MULTICAST ADDRESS:
* 

  \*\* 	-\*\* Has the format FF02::1:FFXX:XXXX (where the last 6 HEX digits are taken from the IPv6 address of the

   	interface (or the last 24 bits).

   	- example: IPv6 address is FE80::021A:2BFF:FE3C:4D5E

   	- then, Solicited Node multicast address - FF02::1:FF3C:4D5E

* *show ipv6 neighbor* (command used to view IPv6 equivalent of an ARP table)



  NDP NS (Neighbor Solicitation)/NA (Neighbor Advertisement) and RS (Router Solicitation)/RA (RouterAd):

* NDP RS = ICMPv6 Type 133
* NDP RA = ICMPv6 Type 134
* NDP NS = ICMPv6 Type 135
* NDP NA = ICMPv6 Type 136



  **NDP Useful Tips:**

* RS/RA help a device to learn the network prefix for SLAAC. A host sends an RS (Router Solicitation) to request network information. The router responds with an RA, which includes the IPv6 prefix used for SLAAC, along with gateway and configuration flags. Only the RA provides the prefix, the RS just triggers it, making the Router send an RA immediately instead of waiting for the periodic RA.
* When trying to learn a MAC address, the NDP NS messages are sent to the neighbor's solicited-node multicast address
* NDP RA (Router Advertisement) Messages are sent to destination IP: FF02::1 (All nodes, because even if a router requests the advertisement, it is better that all devices receive it so they know this router is present in the network)
* DAD (Duplicated Address Detection) uses NS/NA messages to find a device with a duplicate (its own IP address). For that it uses its own solicited node multicast address to find such a rogue device using a duplicate address.





  #### **RIRs (Regional Internet Registries):**

* AFRINIC - Africa
* ARIN - North American Regions
* RIPE NCC - Europe/MiddleEast
* APNIC - Asia
* LACNIC - Latin America and the Carribbean





  #### **DYNAMIC ROUTING PROTOCOLS:**



* Floating Static Routes - Routes that have a higher AD than a route learned via a dynamic routing protocol - usually static routes have an AD of 1.



* *ip route network-address subnet-mask {exit-interface|next-hop-ip} ad-distance-value* (Command to configure an IPv4 route while specifying the administrative distance).

   	Can be used to configure a floating static route when the AD specified is greater than the AD 	of a route learned from a dynamic routing protocol.



  **IGPs (Interior Gateway Protocol):**

* Two distance vector routing protocols - RIP (Routing Information Protocol), EIGRP - Enchanced Interior Gateway Routing Protocol).



* Two Link State Protocols - OSPF (Open-Shortest Path First), IS-IS (Intermediate System to Intermediate System)



  **Main difference** between **Distance Vector** and **Link State Protocols**:

* Link State utilize more information and construct a link-state DB usually learning all links in a network. This makes them faster in detecting changes in a network and quicker to respond.
* Distance Vector protocols usually are called Routing by Rumour - where they use information (such as HOP count) to learn information about their indirectly connected neighbours from their directly connected neighbors (the whole info is provided by the immediately connected routers). DO NOT KNOW THE FULL TOPOLOGY OF THE NETWORK.
* Link State Protocols are heavier on the Routers (in terms of memory and performance).



  **EGP (Exterior Gateway Protocol):**

* Only one Path Vector Protocol - BGP (Border Gateway Protocol)



  ##### **ALL ADMINISTRATIVE DISTANCES for different routing protocol/types:**

  Directly Connected - 0

  Static - 1



  EIGRP - 90



  OSPF - 110

  IS-IS - 115

  RIP - 120

  EIGRP (external) - 170

  iBGP - 200



  #### **DYNAMIC ROUTING PROTOCOLS (DETAILED BREAKDOWN):**



  **RIP:**

* RIPv1 messages are broadcast to IP address - 255.255.255.255 (no multicast support)
* RIPv2 messages are multicast to IP address - 224.0.0.9 (default for all RIP communications)
* RIPv1 only advertises classful addresses.
* RIPv1 always summarizes (to the classful boundary, not the subnet boundary and there is no choice here)
* RIPv2 defaults to summarizing unless no auto-summary command is used.
* NOTE: Auto-summary effects how the routes are advertised and not how the interface range (on which the protocol will be enabled). TO BE CLEAR, RIPv1 always auto-summarizes but RIPv2 supports CIDR, VLSM and subnet masks. However, the command used to enable RIP on interfaces is still -

   	*network ip-address* (meaning if you have 192.168.1.11, it will be interpreted as 192.168.1.0

   	and all interfaces in this network will have RIP enabled, both in v1 and v2).

* RIPv2 is only different in the fact that the routes it advertises can be of the form (192.168.x.y/30, while v1 only advertises classful networks)
* RIP METRIC - HOP Count - Maximum 15, otherwise not reachable.

  COMMANDS:

* *network ip-address* (to enable RIP on a range of interfaces (only classful ranges, hence why no wild-card masks in command)).
* *router rip* (enter RIP configuration mode)
* *version 2* (enable RIPv2)
* *maximum-paths number* (Modify the number of paths RIP will perform ECMP Load-Balancing over).
* *no auto-summary* (disable RIP auto summarization of IP addresses; RIPv1 always ).
* *distance value* (command to specify the AD or administrative distance for RIP process for the router from config-router mode)



  \---

  **OSPF:**

* OSPFv2 is usually used for IPv4
* OSPF HELLO messages multicast address (IPv4) - 224.0.0.5
* OSPF DR/BDR election order of priority:

   	1. Highest OSPF interface priority

   	2. Highest OSPF Router ID

* OSPF MESSAGE TYPES (the order is the type number as well):

   	1. HELLO

   	2. DATABASE DESCRIPTIONS (DBDs)

   	3. LSRs (Link State Requests)

   	4. LSUs (Link State Updates)

   	5. LSAck (Link State Acknowledgement)

* OSPF LSA types (Order number is the type number):

   	1. Routers LSAs

   	2. Network LSAs

   	5. AS-External LSAs

* OSPF LSAs are organized in LSDB (Link State Database).
* ABR - Area Border Router (Router that is in two areas, it is recommended a router be part of at most 2 areas)
* If an OSPF password is configured on an interface, that interfaces uses that password for packet-level authentication mechanisms used between routers to ensure that only routers with the correct key can form OSPF adjacencies. OSPF passwords authenticate neighbors, not administrators, like in CISCO IOS for accessing PRIVILEDGE EXEC MODE.
* If two routers have an OSPF network type mismatch, they will form an OSPF adjacency but won't learn OSPF routes.



  **OSPF Broadcast network type:**

* Hello : 10 seconds
* Dead  : 40 seconds
* Routers which aren't DR/BDR become a DROther
* Enabled on Ethernet and FDDI interfaces by default



  **OSPF Point-to-Point network type default timers:**

* Hello : 10 seconds
* Dead  : 40 seconds
* Enabled on HDLC (High-level Data Link Control) and PPP (Point to Point Protocol) interfaces by default



  **OSPF Non-broadcast network type default timers:**

* Hello : 30 seconds
* Dead  : 120 seconds
* Enabled on Frame Relay and X.25 interfaces by default



  **OSPF STATES (and their Purpose):**

1. **Down:** Not up, no OSPF configuration or not configured properly hence OSPF neighbor learning process not on. Could be because neighbor not configured, wrong network type, wrong timers, wrong subnet or passive-int
2. **Init:** Router has received a hello message from neighbor but the neighbor hass not listed this Router's ID in its HELLO Packet. Meaning " I see you, but you don't see me yet." One way communication
3. **2-WAY:** The router sees its own ROUTER ID in the neighbor's HELLO. This is the state where DR/BDR elections occur on multi-access networks (ETHERNET).
**ON BROADCAST/NON-BROADCAST: only DR/BDR form full adjacencies.
ON POINT-TO-POINT: both routers proceed to full adjacency**
4. **Exstart:** Routers decided who is the master and who is the slave. Master = router with higher Router ID. This state begins the database exchange process.
5. **Exchange:** Routers exchange database description (DBD) packets. Purpose: Compare LSDB summaries, identify which LSAs each router is missing. This is where mismatches (MTU, options) often break adjacency.
6. **Loading:** Routers send LSR messages to request missing LSAs from their neighbor. Neighbor responds with LSU (Link state update) packets containing the requested LSAs. This stae is all about syncing LSDBs.
7. **Full:** Routers have fully synced LSDBs. Completed all LSA exchange. Established full adjacency.





   **OSPF COMMANDS:**

* *network ip-address wildcard-mask area area-number* (to configure ospf on interfaces in a specified range)
* *shutdown* (disable the ospf process on the router, from ospf config mode (config-router))
* *ip ospf network* type (Configuring network type of an OSPF interface which it is connected to)
* *ip ospf cost cost-value* (configure the ospf cost of an interface)
* *ip ospf authentication-key password* (to configure an OSPF password on an interface)
* *passive-interface default* (all interfaces to be passive by default)
* *auto-cost reference-bandwidth megabits-per-second* (configure the OSPF reference bandwidth)

  \---

  **EIGRP:**

* **AS Number** (Autonomous system no.) has to match between two EIGRP neighbors.
* EIGRP choses paths based on the **bandwidth of the slowest link + delay of all links (by default, hence the K values being set to 1 for them).**
* EIGRP default K-values: (These K values are

  K1: 1 (Bandwidth)
K2: 0 (Load)
K3: 1 (Delay)
K4: 0 (Reliability)
K5: 0 (Reliability Modifier)

* Only bandwidth and Delay matter by default hence their weights are set to 1 and the rest are set to 0.
* EIGRP Router ID Selection Priority: (ALSO TRUE FOR OSPF)

   	1. Manual Configuration

2. Highest IP address on a loopback interface

    	3. Highest IP address on a physical interface

* EIGRP feasibility condition: A route is considered a feasible successor only if it's reported distance (advertised distance) is lower than the successor route's feasible distance.



  **EIGRP COMMANDS:**

* *router eigrp autonomous-system-number*
* *network ip-address \[wildcard-mask]* (wildcard-mask is optional as EIGRP will assume the natural subnet mask)
* *eigrp router-id a.b.c.d*
* *passive-interface int-id* (prevent an interface from sending EIGRP messages out of an EIGRP-enabled interface)



  **--------------------------------------------------------------------------------------**



  **IS-IS (Intermediate-System to Intermediate-System):**

* In this protocol, all links have a metric cost of 10 by default.







  #### **SERIAL CONNECTIONS:**

* DCE (Data Communications Equipment); DTE (Data Terminal Equipment)
* show controllers interface-id (to check if a serial interface is DCE or DTE)
* The DCE side of the connection specifies the clock-rate (bits per second)
* *clock-rate bits-per-second* (configured on the DCE side of the serial connection to specify the speed of the connection)





  #### **NTP (Network Time Protocol):**

* ntp authenticate (to enable NTP authentication)
* *show ntp associations* (to show a list of configured NTP servers)
* *ntp source interface-id* (to configure the source interface of NTP messages)
* *ntp peer ip-address* (to configure NTP symmetric active mode)
* *ntp authentication-key* key-number md5 key-string (to create an NTP authentication-key)
* *show ntp status* (to display the status of NTP on the device).
* *ntp server ip-address \[prefer]* (configure the NTP server to sync to)
* *ntp master \[stratum-number]* (default stratum for master is 8)
* *ntp trusted-key key-number*
* *ntp server ip-address key key-number* (specify the ntp authentication key to use with an NTP server).
* Additional INFO:

   	- When an NTP server peers with another server at the same stratum level, this is called 	  SYMMETRIC ACTIVE mode.

   	- The distance of an NTP server from the original reference clock is called Stratum.

   	- Anything above Stratum 15 is considered unreliable and an NTP client will not synchronise 	  with such a server.

   	-



  ### **LAYER 4 PROTOCOLS:**

### 

  **Layer 4 port ranges (IANA):**

* Well-Known = 0-1023
* Registered = 1024-49151
* Ephemeral  = 49152-65535
* 

  \*\* \*\*

  #### **UDP:**

* **L4PDU for UDP is called Datagram**



  **UDP PORT-NUMBERS**

* PORT 67 - DHCP Server (Dynamic Host Configuration Protocol)
* PORT 68 - DHCP client (Dynamic Host Configuration Protocol)
* PORT 69 - TFTP (Trivial File Transfer Protocol)
* PORT 123 - NTP (Network Time Protocol)
* PORT 161 - SNMP Agent (Simple Network Management Protocol)
* PORT 162 - SNMP Manager (Simple Network Management Protocol)
* PORT 514 - Syslog (System Logging)





  #### **TCP:**

* L4PDU for TCP is called Segment



  **TCP BASICS:**

* Layer 4 source port number is randomly selected by the host that initiates the data exchange
* TCP three-way handshake order of messages (establishing a connection) - SYN ->, <-SYN-ACK, ->ACK
* TCP 4 way termination of connection - FIN ->
* Forward Acknowledgement is used to indicate the sequence number of the next segment the host expects to receive.



  **TCP HEADER:**

  Window size - TCP header field used for flow control.





  **TCP PORT-NUMBERS**

* PORT  20 - FTP Data
* PORT  21 - FTP Control
* PORT  22 - SSH (Secure Shell)
* PORT  23 - Telnet
* PORT  25 - SMTP (Simple Mail Transfer Protocol)
* PORT  80 - HTTP
* PORT 110 - POP3 (Post office protocol)
* PORT 443 - HTTPS (HyperText Transfer Protocol Secure)



  #### **ACCESS CONTROL LISTS:**

* *show access-lists* (view all access lists)
* *show ip access-lists* (view all ip protocol access lists)
* *ip access-group acl\_name/number {in|out}*
* *ip access-list resequence acl-name-or-number starting-entry-number offset*
* *access-list number {permit|deny} src-ip \[wildcard-mask]* (configuring a standard numbered ACL entry)
* *access-list number remark {remark-string}* (configure a remark for standard numbered ACL)
* *access-list number {permit|deny} protocol src-ip dst-ip* (configuring extended numbered ACL entry, also need to specify the wildcard-mask or host with both ips)
* **In Standard Named Configuration mode: (*ip access-list standard ACL\_NAME\_OR\_NUMBER)***

   	- no seq-num

* **In Extended Named Configuration mode: (*ip access-list extended ACL\_NAME\_OR\_NUMBER)***

   	- (seq-num) {permit/deny} protocol \[src-ip wildcard-mask] \[port-specification] \[destination-ip 	subnet-mask] \[port specification] (where port specification means you can specify exactly what

   	ports to match like gt, lt, geq, leq, eq, neq, range lowest highest then port number]

   	- *(seq-num) {permit|deny} ip any any* (to deny all ip traffic from any source/destination)

   	- (seq-num) {permit|deny} protocol src-ip wildcard-mask destination-ip wildcard-mask

* *show ip interface interface-id* (to view which ACLs are applied to an interface)



  *PORT COMPARISONS IN ACLs:*

* *gt port-num -* matches all ports greater than specified number
* eq port-num - matches exactly the specified port number
* lt port-num - matches all ports less than specified number



  Numbered ACL ranges:

   	1. Standard - (1-99, 1300-1999)

   	2. Extended - (100-199, 2000-2699)

  \---

  ### **FHRP (First Hop Redundancy Protocols):**



  *standby group-number ip ip-address* (to configure the virtual IP address for HSRP on an interface)



  **BASIC INFO:**

* When using an FHRP, the virtual IP address should be configured as the default gateway for hosts in the subnet. This way, even if one router is down, the other can still respond to the virtual ip address that the devices are sending messages to.
* Same for MAC address used - it is the virtual MAC address that is used by the active router to respond to ARP messages.
* FHRP-Activated Routers communicate with each other by sending MULTI-cast hello messages.



  **VIRTUAL MAC ADDRESS FORMATS:**

* HSRPv1 - 0000.0c07.acXX (XX - group number)
* HSRPv2 - 0000.0c9f.fXXX (XXX - group number again but another bit to allow more options)
* VRRP   - 0000.5e00.01XX
* GLBP   - 0007.b400.XXYY (XX - GLBP group number, YY = AVF number (Active Virtual Forwarder)



  **IPv4 multicast Addresses:**

* HSRPv1 - 224.0.0.2
* HSRPv2 - 224.0.0.102
* VRRP   - 224.0.0.18
* GLBP   - 224.0.0.102

  HSRPv2 and GLBP are same because they are CISCO's own protocols and CISCO decided to keep them consistent for some reason.



  **VRRP (Virtual Router Redundancy Protocol):**

* VRRP uses master/backup routers.





  **HSRP:**

* HSRP active router is determined in this order:

   	1. Highest Router priority (which is default 100 so basically always the same unless changed).

   	2. Highest IP address (which will mostly be the deciding factor if priority is not changed).

* Default HSRP priority is 100.
* HSRPv1 Multicast IPv4 address - 224.0.0.2
* 





  #### **Link Layer Discovery (Layer 2 addresses):**

* A device **CAN** run both CDP and LLDP on same/different interfaces at the same time.
* CDP can share VTP information because it is CISCO's own protocol while LLDP can't.



  **CDP (Cisco Discovery Protocol) - CISCO Proprietary:**

* Default version 2
* Default CDP Message Timer: 60 seconds
* Default CDP Holdtime     : 180 seconds
* Sent to MAC Address - 0100.0ccc.cccc

  COMMANDS:

* *show cdp* (to show global cdp information)
* *show cdp status*
* *show cdp traffic*
* *cdp run* (to enable cdp globally)
* *cdp enable* (to enable cdp on an interface)
* *cdp timer seconds*
* *cdp holdtime seconds*
* *cdp advertise-v2* (enable CDPv2)
* *show cdp neighbors detail* (show detailed information for all CDP neighbors)
* *show cdp entry hostname* (show detailed information for a specific CDP neighbor by their hostname)



  **LLDP (Link-Layer Discovery Protocol) - Industry Standard:**

* Can't share VTP information (as it is not a CISCO protocol).
* LLDP messages are sent to MAC address - 0180.c200.000e
* LLDP default message Timer: 30 seconds
* LLDP default holdtime     : 120 seconds
* LLDP reinitialization timer: 2 seconds
* 

  **COMMANDS:**

* *show lldp* (to show global lldp information)
* *show lldp traffic* (show information about all lldp frames sent/received)
* *show lldp status*
* *show lldp interface* (shows lldp enabled interfaces)
* *lldp timer seconds*
* *show lldp neighbors*
* *show lldp neighbors detail* (to view detailed information about all LLDP neighbors)
* *lldp holdtime seconds*
* *lldp run* (enable lldp globally)
* *lldp enable* (enable lldp on an interface)
* *lldp transmit* (enable lldp transfer on the interface)
* *lldp receive* (enable lldp reception on the interface)
* *show lldp entry host-name* (to view detailed information about a single LLDP neighbor)
* *lldp reinit seconds* (used to configure the reinitialization timer)



  #### **DNS (DOMAIN NAME SYSTEM):**

* Used to resolve human-readable names to IP addresses
* say youtube.com (easy to remember, but what is it's IP address?)
* DNS Server(s) can be manually configured or learned via DHCP (Dynamic Host Configuration Protocol)
* Standard DNS queries typicall use UDP. TCP is used when DNS messages are greater than 512 bytes. However, in either case PORT 53 is used.
* Devices will save the DNS server's resonses to a local DNS cache.



  **COMMANDS:**

* *nslookup youtube.com* (name server lookup from a dns server (for e.g. youtube.com)
* *ipconfig /displaydns* (to display the DNS cache on a windows PC)
* *ipconfig /flushdns* (to flush/clear the DNS cache, the PC will have to send another DNS query to get IP address of youtube.com now)
* *ping pc2 -n 1* ( the -n specifies the number of pings to send, in this case 1)
* *ip dns server* (to configure a router as a DNS server)

     ADDING DNS ENTRIES TO DNS TABLE:

* *ip host R1 192.168.0.1* (to add entry for R1 itself with IP address 192.168.0.1 to dns table)
* *ip host PC1 192.168.0.101* (add a DNS entry for PC1, if PC2 requests IP lookup for PC1, R1 will respond with the IP address configured in this entry)
* *ip name-server 8.8.8.8* (configure a DNS server for R1 to query if it does not have the requested record in its own host table, essentially making it a DNS client to 8.8.8.8)
* *ip domain lookup* (to enable R1 to perform DNS queries, enabled by default)
* *show hosts* (command to see all Host entries stored by the CISCO device)
* *ip domain name domain-name* (used to configure the default domain name, so when the dns server lookup happens, say ping pc1, the name will be resolved to pc1.domain-name instead)





  ### **DHCP:**



* DHCP allows DHCP clients (PCs, phones etc.) by allowing what IP addresses to use without having to manually configure them.
* A whole lot more like subnet mask, default gateway, DNS server, etc.
* A CISCO router can be a DHCP Server, Client or a DHCP Relay-Agent.
* Typically used for 'Client Devices' such as workstations (PCs), phones etc.
* Devices such as routers, servers, etc. are manually configured because they require a fixed address to perform their functions.
* In small networks (such as home networks), a router typically acts as the DHCP server for hosts in the LAN.
* For larger networks, the DHCP server is usually a windows/Linux server.



  DHCP in Windows PC:

* ipconfig/all displays DCHP enabled (by default).
* IPv4 address - 192.168.0.167 (preferred) - the preferred shows that the PC prefers being assigned this address again (like it was assigned this address the last time)
* Lease Obtained/Lease expires - DHCP servers 'lease' IP address to clients. These leases are usually not permanent, and the client must give up when it expires. It can also give up before the lease expires.
* *ipconfig /release* - to release the IP address configured on a windows PC
* *ipconfig /renew -* to request an IP address from the DHCP server again



  #### **DHCP 4 messages:**

  **(bootp flags: unicast (or broadcast) is the way the client requested the DHCP replies to be, unicast or broadcast from the server).**

1. DHCP discover - (Broadcast message from client) asking if there are DHCP servers in the network, to assign it an IP address.
SRC IP - 0.0.0.0 (basically the PC doesn't have an IP address yet), DST IP - 255.255.255.255 (Broadcast)
SRC PORT - 68 (DHCP Client) ; SRC PORT - 67 (DHCP Server) \[Both UDP ports]
2. DHCP Offer  - (Unicast message to the client, can also be broadcast if the client does not accept DHCP offers until its IP address has been configured) IP address sent by the DHCP server to the client 	(offered for use). Also, includes subnet information, default gateway etc.

    	SRC IP - DHCP Server's IP address ; DST IP - the IP suggested by the Server (also unicast on LAYER 3)

    	SRC PORT - 67 ; DST PORT - 68

   3\. DHCP Request - (Still Broadcast) Used by client to use the IP address offered by the Server to the 	client. (usually the first one is accepted right away by the client)

    	SRC IP - 0.0.0.0 (The offered IP address can't be used yet) DST IP - Broadcast (Because there 		could be multiple DHCP Servers in the network)

    	SRC PORT - 68 (DHCP Client) ; DST PORT - 67 (DHCP Server)

   Options includes : 50 - Requested IP address (say 192.168.0.167); 54 - DHCP Server Identifier (the one server it received an offer from and using that server's IP address here)



   NOTE: The client still cannot safely use the offered IP yet. Also, there could be multiple DHCP servers that sent offers. The client must inform all servers which offer it accepted and which also includes the DHCP server it accepted the offer from.



   IF THE REQUEST WERE UNICAST: Only the chosen server would hear it. Other servers would think their offered IP is still valid. This would cause IP conflicts.



   4\. DHCP Ack - Acknowledgement of the IP address chosen by the client (initially offered)



   PNEMOMIC TO REMEMBER THESE - DORA - Discover, Offer, Request, Acknowledgement

   Discover - Client -> Server - Broadcast

   Offer    - Server -> Client - Broadcast or unicast

   Request  - Client -> Server - Broadcast

   Acknow.  - Server -> Client - Broadcast or unicast



   Release  - Client -> Server - Unicast (to release the IP address taken by a client)



   #### **DHCP RELAY:**

* Routers can be used to configure each router to act as the DHCP server for its connected LANs.
* However, large enterprises often choose to use a centralized DHCP server.
* If the server is centralized, it won't receive the DHCP clients' broadcast messages, as broadcast messages don't leave the local subnet.
* To fix this, you can configure a router to act as a **RELAY AGENT.** (As the name suggest, the router will relay the broadcast DHCP messages from the client to the actual DHCP server, effectively making the router act as a mediator between the actual server and the client that wishes to engage with it.
* The router will forward the client's broadcast DHCP messages to the remote DHCP server as unicast messages.

   

  **CONFIGURING A DHCP SERVER:**

* *service dhcp* (to enable DHCP services on the router, to act as a DHCP server)
* *no service dhcp* (will disabled DHCP on the router, and no address allocation will work despite configuring everything)
* *show ip dhcp binding* (shows all DHCP clients that are currently assigned IP addresses)
* *R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10* (lowest address to highest address to reserve)
* *R1(config)# ip dhcp pool LAB\_POOL* ( create a dhcp pool, a subnet of addresses that can be assigned to a pool of clients) (Should create a separate DHCP pool for each subnet the router is acting as a DHCP server for)
* *show ip dhcp pool* (to see the detailed view of a pool's current status, how many addresses have been leased (utilization), subnet size, total addresses, leased addresses etc.)
* *show ip dhcp server statistics* (another command to see dhcp configured info)
* *show running-config | section dhcp* (to filter all commands from running-config and see all dhcp related commands already configured on the device)
* *R1(dhcp-config)# network 192.168.1.0 /24* (/24 can also be the network mask 255.255.255.0 creating the pool makes you enter the dhcp-config mode)
* *R1(dhcp-config)# dns-server 8.8.8.8* (configure the dns server for this pool (or subnet))
* *R1(dhcp-config)# domain-name jeremysitlab.com*
* *R1(dhcp-config)# default-router 192.168.1.1* (specify the default gateway for this subnet)
* *R1(dhcp-config)# lease 0 5 30* (specify the least time for an IP address assigned from this pool,

   	format is lease days hours minutes OR lease infinite (for permanent lease)



  **CONFIGURING A DHCP RELAY AGENT:**

* *interface g0/1 (enter interface config mode)*
* *ip helper-address 192.168.10.10* (will be used in relaying messages from the router as the relay agent, the IP address is the address of the DHCP server)



  **CONFURING A DHCP CLIENT:**

* *interface g0/1 (enter interface config mode)*
* *ip address dhcp* (use dhcp to configure the ip address of this interface (instead of manual configuration), however this is rare and router interfaces are usually manually configured)





  #### **SNMP (Simple Network Management Protocol):**



* Industry-Standard framework and Protocol that was released in 1988.
* SNMP can be used to monitor the status of devices, make configuration changes, etc.
* Remember, UDP ports 161 (SNMP Agent) and UDP PORT 162 - SNMP Manager
* The SNMP manager does not have to be a dedicated server management device. It could just be a normal ADMIN PC running SNMP software to manage the network and interact with the managed devices.
* There are two main types of devices in SNMP:

   	1. Managed Devices

   		- These are the devices being managed using SNMP.

   		- For example, network devcices like Routers and switches.

   	2. Network Management Station (NMS)

   		- The device/devices managing the managed devices.

   		- This is the SNMP 'server' or more accurately the Network Management Station.

* OPERATIONS: (THREE MAIN)

   	1. Managed devices can notify the NMS of events (like an interface on a switch or router going down)

   	2. The NMS can ask the managed devices for information about their current status. (like Server asking router A what is its cpu usage, to see if it is not being overloaded)

   	3. The NMS can tell the managed devices to change aspects of their configuration (for example NMS tells the Router A to change it's g0/0 interface ip add from 192.168.1.23 to 24 or anything else)



  ###### **SNMP COMPONENTS:**



  **Two parts of an SNMP Managed Device**

  **SNMP AGENT:**

* The SNMP agent is the SNMP software running on the managed devices that interacts with the SNMP Manager on the NMS.
* It sends notifications to/receives messages from the NMS.

  **MANGAMENT INFORMATION BASE:**

* It is the structure that contains the variables that are managed by SNMP.
* Each variable is identified with an object ID (OID).
* Example variables: Interface status, traffic throughput, CPU usage, temperature, etc.



  ###### **SNMP OIDS:**

* TRIVIA ABOUT OIDS:

   	1. OIDs are NOT unique per device in the network.

   	2. They are globally unique identifiers for variables (information)

   	3. The device's IP address + OID = unique data point.

   	4. Indexed OIDs help identify multiple instances (like interfaces) on the same device.

* SNMP object IDs are organized in a hierarchial structure.

   	.1  .3                      .6  .1       .2   .1    .1      .5  	\[NO     NEED]

   	.iso.identified-organization.dod.internet.mgmt.mib-2.system.sysName	\[TO MEMORIZE]



  ###### **SNMP VERSIONS:**

* SNMPv1 - The original version of SNMP.
* SNMPv2c- Many versions but this one is majorly used.

   	- Allows the NMS to retrieve large amounts of information in a single request, so it is more 	efficient.

   	- 'c' refers to the 'community strings' used as passwords in SNMPv1, removed from SNMPv2, and 	then added back to SNMPv2c

* SNMPv3 - Next major and best version so far. More secure and supports strong encryption/authentication. Whenever p ossible, use this. It makes sure that only the intended devices can read and access SNMP information and not attackers.



  ## **SNMP MESSAGES:**



* READ - Messages sent by the NMS to read information from the Managed Devices.

   	Messages:

   		1. Get: A request sent from the manager to the agent to retrieve the value of a 	variable (OID), or multiple variables. The agent will send a RESPONSE message with the current 	value of each variable.

   		2. GetNext: A request sent from the manager to the agent to discover the available 	variables in the MIB.

   		3. GetBulk: A more efficient version of the GetNext message introduced in SNMPv2

* WRITE - Messages sent by the NMS to change information on the Managed Devices (i.e. change an IP address)

   	Messages: Set - A request from manager to the agent to change the value of one or more 	variables. The agent will send a RESPONSE message with the new values (to acknowledge the 	order was followed through).

* NOTIFICATION - Messages sent by Managed Devices to the NMS to report/alert of a particular event (e.g. an interface going down)

   	Messages:

   		1. Trap - A notification sent from the agent to the Manager. The manager does not send 	a response message to acknowledge that it received the Trap, so these messages are unreliable.

   		2. Inform - A notification message that is acknowledged with a RESPONSE message from 	the SERVER.

* RESPONSE - Message sent in response to a previous NMS message/request.

   	Messages: Response - PRETTY CLEAR BRUH



  ###### **SNMPv2c Configuration:**

* R1(config)# *snmp-server contact jeremy@jeremysitlab.com* \[Optional Info]
* R1(config)# *snmp-server location Jeremy's House* \[Optional Info]
* R1(config)# *snmp-server community Jeremy1 ro* \[read-only = no Set messages allowed]
* R1(config)# *snmp-server community Jeremy2 rw* \[read-write = can use READ and SET messages]

   	NOTE: The Jeremy1, Jeremy2 strings are not encrypted and will show up in plain text when 	packets are captured using software such as Wireshark, so that is why SNMPv3 is preferred 	because it is secure and encrypted but Jeremy didn't show how to do it because it is also more 	complex.

* R1(config)# *snmp-server host 192.168.1.1 version 2c Jeremy1* \[Specify the NMS, version, and Community, so here we basically configured the host \[SNMP NMS's ip address], the version of SNMP to use and the community string Jeremy1 to only allow READ messages on this device, and Jeremy2 is not being used]
* R1(config)# *snmp-server enable traps snmp linkdown linkup* \[ traps will be sent if a link goes down or up)
* R1(config)# *snmp-server enable traps config* \[ traps to inform NMS will be sent if there are changes made to the config]



  ### **SYSLOG:**

* It is an industry standard protocol for message logging.
* On network devices, Syslog can be used to log events such as changes in interface status, changes in OSPF neighbor status, system restarts etc.
* The messages can be displayed in the CLI, saved in the device's RAM, or sent to an external Syslog server.
* Logs are essential to troubleshooting issues, examining the cause of incidents, etc.
* Syslog and SNMP are both used for monitoring and troubleshooting devices. They are complementary, but their functionalities are quite different.



  ###### **SYSLOG MESSAGE FORMAT:**

* seq: time stamp : %facility-severity-MNEMONIC : description



* seq - A sequence number indicating the order/sequence of messages.
* time stamp - A timestamp indicating the time the message was generated.

   	The above two fields might/mightnot be displayed depending on the device's configuration.

* Facility - A value that indicates which process on the device generated the message.
* severity - A number that indicates the severity of logged event.
* MNEMONIC - A short code for the message, indicating what happened. \[for e.g. LNK, means this message is about a LINK maybe going up or down)



  ###### **SYSLOG SEVERITY LEVLES: (0 being the most SEVERE, while the bottom being LEAST)**



  LEVEL 0 - EMERGENCY     - System unusable

  LEVEL 1 - ALERT         - Action must be taken immediately

  LEVEL 2 - CRITICAL      - Critical Conditions

  LEVEL 3 - ERROR         - Error Conditions

  LEVEL 4 - WARNING       - Warning Conditions

  LEVEL 5 - NOTICE        - Normal but significant condition (NOTIFICATION in CISCO IOS)

  LEVEL 6 - INFORMATIONAL - Information Messages

  LEVEL 7 - DEBUGGNIG     - Debug-Level Messages



  NOTE: ALL THESE ARE SUBJECTIVE as mentioned in RFCs even (Request for Comments docs). Different vendors might have different definition of severity for different things.



  ###### **PNEMONIC TO REMEMBER THESE:**

  Every Amazing CISCO Engineer Will Need An Icecream Daily



  ###### **EXAMPLEs OF A SYSLOG MESSAGE:**

* \*Feb 11 03:02:55.304: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up  (An interface changing state to UP)
* Feb 11 05:04:39.606: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.1.2 on GigabitEthernet0/0 from LOADING to FULL, Loading Done  (ADJCHG - means Adjacency change, 5 severity level - NOTICE, and NBR means Neighbor
* 000043: \*Feb11 05:06:43.331: %SYS-5-CONFIG\_I: Configured from console by Jeremy on console (CONFIG\_I - when you exit global config mode and return to priviledged mode)



  ###### **SYSLOG Logging Locations:**

1. Console Line: Syslog messages will be displayed in the CLI when connected to the device via the console port. By default, all messages (level 0 - 7) are displayed.
2. VTY lines: Syslog messages will be displayed in the CLI when connected to the device via Telnet/SSH. Disabled by default.
3. Buffer: Syslog messages will be saved to RAM. By default, all messages (level 0 - 7) are displayed. (can be viewed by *show logging*)
4. External Server: can configure the device to send Syslog messages to an external server.
Syslog servers will listen for messages on UDP port 514.



   ###### **SYSLOG COMMANDS:**

   All from global config mode (in all these we can use the level number or the standard keyword)

   \---

   Logging to the console line

* *logging console 6* (Using this command will enable logging for the level number configure (6 here and higher (in priority) meaning <6, debugging messages (level7) will not be displayed)

  Logging to VTY lines (Telnet/SSH)

* *logging monitor information* (information is level 6, used to log to vty lines (telent/ssh))
* *terminal monitor* (from privileged exec mode, have to enter this command every time you connect to a device using telnet/SSH)

  Logging to the buffer

* *logging buffered 8192 6* (buffer size in bytes, plus enabled for levels <=6)

  Logging to an external server

* *logging 192.168.1.100* (to log to an external Syslog server)
* *logging host 192.168.1.100* (same command, but using host keyword, use whatever)

  Configure the level of messages sent to the external server

* *logging trap debugging* (this sets the level of log messages that are to be sent to the external server, debugging here is level 7, so really we just configured all syslog messages to be sent to the server)



  Sometimes the logging happens while we are typing a command and it interrupts the characters of our typed command (printing in between the characters of the command to be executed), use the below command to correct that

* *line console 0* (to enter config-line mode)
* *logging synchronous* (from config-line mode)



* *service timestamps log ?* (to control whether sequence numbers and timestamp are to be displayed in logs)
* *service timestamps log datetime* (time the log was logged)
* *service timestamps log uptime* (time the device has been up)
* *service sequence-numbers*



  ## **SYSLOG VS SNMP:**

* Both used for monitoring and troubleshooting of devices. They are complementary but their functionalities are different.
* Syslog is used for message logging.

   	- Events that occur within the system are categorized based on facility/severity and logged. \[Levels 0-7; Emergency, Alert, Critical, Error, Warning, Notice(Standard)/Notification(CISCO), 				Informational, Debugging]

   	- Used for system management, analysis and troubleshooting.

   	- Messages are sent from the devices to the server. The server can't actively pull information from the devices (like SNMP Get) or modify varaibles (like SNMP set)

* SNMP is used to retrieve and organize information about the (SNMP managed) devices.

   	- IP addresses, current interface status, temperature, CPU usage, etc.

   	- SNMP servers can use 'Get' to query the clients and 'Set' to modify variables on the clients.





  ## **CONSOLE PORT SECURITY:**

* By default, no password is needed to access the CLI of a Cisco IOS device via the console part.
* You can configure a password on the console line.

   	- A user will have to enter a password to access the CLI via the console port.

* *line console 0* (use this command to enter console-line configuration mode)
* NOTE: line console 0 means the first console port (which you want to configure settings for). But it will always be 0, because there's really only one console port/line to connect to on a CISCO network device, and thus we are configuring the, console line 0 by doing this.
* *password ccna* (set access password for a console connection - anyone who doesn't know the password will not be able to connect to the device's console and make changes)
* *login* (tell the device to require a user to enter the configured password to access the CLI via the console port. Unless this is turned on the configured password will not work as intended)



  Alternatively, you can configure the console line to require users to login using one of the configured usernames on the device.

* *username Jeremy secret ccnp* (will use MD5 type encryption as we use 'secret' keyword)
* *line console 0*
* *login local* - (Tells the device to require a user to login using one of the configured usernames on the device)
* *exec-timeout 3 30* (automatically logout the user after 3 mins and 30s of inactivity)



  ###### **Layer 2 SWITCH - Management IP**

* Layer 2 switches don't perform packet routing and don't build a routing table. They aren't IP routing aware.
* However, you can assign an IP address to an SVI to allow remote connections to the CLI of the switch (using Telnet or SSH)



  **COMMANDS:**

* *interface vlan1*

  &#x09;*ip address 192.168.1.253 255.255.255.0*

  &#x09;\*no shutdown\*



* *ip default-gateway 192.168.1.254* (set a default gateway on the switch which will be used for management communication, otherwise the switch doesn't know where to send SNMP messages, or syslogs if the PC or server isn't in the same lan)

  Above is how you configure an IP address on the SVI (the same way it is configured on a multilayer switch).
NOTE: However, even though a layer 2 switch can have multiple SVIs, there is only one SVI active and only for management purposes (Telnet/SSH, SNMP messages, sending Syslogs etc.). Absolutely, no IP routing or layer 3 functionality can happen on these virtual interfaces)



  ## **TELNET:**

  **(REMEMBER, it is kind of opposite. The device PC through which you are connecting (say to a switch) is the Telnet client, the switch will be the Telnet server). So basically the switch or device you Telnet into will act as the server).**

  **PORT 23**

* Telnet (Teletype Network) is a protocol used to remotely access the CLI of a remote host.
* Telnet has been largely replaced by SSH, which is more secure.
* Telnet sends data in plain text. No encryption, thus the packets could be captured by a software like Wireshark and then the contents could be read easily making it a security issue.
* PORT NUMBER is always 23 for client side.



  **COMMANDS:**

* *enable secret ccna* (if an enable password/secret is not configured, you won't be able to access priv exec mode when connecting via Telnet)
* *username Jeremy secret ccna*
* *access-list 1 permit host 192.168.2.1* (Configure an ACL to limit which devices can connect to VTY lines)
* *line vty 0 15* (Telnet/SSH access is configured on the VTY lines. There are 16 lines available, so up to 16 users can be connected at once. VTY stands for Virtual TeleType).

   0 15 means we are configuring lines 0 to 15.

* *login local* (to make the device ask for locally configured username for username)
* *exec-timeout 5 0*
* *transport input telnet* (OR SSH) ( 1. telent only allows telnet connections 2. ssh - only ssh connections 3. telnet ssh - allows both 4. all - allows all connections 5. none - allows no connections)
* *access-class 1 in* \[ access-class applies an ACL to the VTY lines; ip access-group applies an ACL to an interface ]



  ## **SSH:**

  **(REMEMBER, it is kind of opposite. The device PC through which you are connecting (say to a switch) is the SSH client, the switch will be the SSH server). So basically the switch or device you SSH into will act as the server).**

  **PORT 22**

* SSH developed to replace less secure protocols like Telnet.
* SSHv2, a major revision of SSHv1, was released in 2006.
* If a device supports both version 1 and version 2, it is said to run 'version 1.99'.
* Provides security features such as data encryption and authentication. (only the end devices communicating with each other have the keys to decrypt the encrypted packet)

   

  *-show version* (command to see info of the IOS software, the output would have something like - \[Cisco IOS Software, vios 12 Software (vios\_12-ADVENTERPRISEK9-M), Version 15.2(4.0.55)E, TEST>............

* IOS images (IOS software) that support SSH will have 'K9' in their name ADVENTERPRISE---**K9-----**.
* Cisco exports NPE (no payload encryption) ios images to countries that have restrictions on encryption technologies (NORTH KOREA MAYBE?)
* NPE IOS images do not support cryptographic features such as SSH.





  **COMMANDS:**

* *show ip ssh* (shows if SSH is supported or disabled, also need to create RSA keys for enabling SSH)



  *RSA KEYS:*

  To enable and use SSH, you must generate an RSA public and private key pair.

  The keys are used for data encryption/decryption, authentication etc.



* *ip domain name jeremysitlab.com* (The jeremysitlab.com here is the FQDN, which is used to name the RSA Keys. FQDN = Fully Qualified Domain Name (hostname + domainname) = hostname.domainName)
* *crypto key generate rsa modulus length* (use this command instead of 'crypto key generate rsa' in which case the console will prompt to enter the length of the modulus to use for generate the rsa keys)

  Also, the length must be 768 bits or greater for SSHv2)

  Greater length keys are better for security but take longer to generate and use.



* *ip ssh version 2* (restrict SSH to version 2, optional but recommended)



  A full example of utilizing SSH

* *enable secret ccna*
* *username jeremy secret ccna*
* *access-list 1 permit host 192.168.2.1*
* *ip ssh version 2*
* *line vty 0* 15 (configure all vty- virtual teletype lines at once) - doing this opens the VTY lines config mode, like how we enter interface config mode)

   	ALL COMMANDS below in line (vty lines) config mode

* *login local* (login alone is not allowed for ssh and a username password pair is needed)
* *exec-timeout 5 30 (5 minutes and 30s)*
* *transport input ssh* (only allow ssh connections on all lines)
* *access-class 1 in* (applies the access-control-list on the VTY lines)





  SO BASICALLY THE WHOLE PROCESS OF CONFIGURING THE SSH CONNECTION:

1. Configure the hostname (the hostname needs to be different than the default 'Router')  ---- *hostname Router1 (could be anything)*
2. Configure DNS domain name (needs to be configured for naming the RSA keys)     - ---------- *dns domain name domain-name*
3. Generate RSA key pair - (both of the above need to be configured to do this step) --------- *crypto key generate rsa modulus length (longer than 768 for ssh v2)*
4. Configure enable PW, USERNAME/PW pair - enable secret pw ; username USERNAME secret pw
5. Enable SSHv2 (only) *---- ip ssh version 2*
6. Configure the VTY lines - *line vty 0 15*
7. *login local*
8. *exec-timeout 5 30*
9. *transport input ssh*
10. *access-class 1 in*





    COMMANDS ON WINDOWS TO CONNECT TO A CISCO DEVICE USING TELNET/SSH

* *telnet ip-address*
* 

  *-- connecting to device using SSH (both are similar but different syntax)*

  *Telling the device to login as the user 'username' or whatever*

* ssh -l username ip-address
* ssh -l username@ip-address





  ## **FTP \& TFTP**



  Purpose: File Transfer Protocol and Trivial File Transfer Protocol are industry standard protocols used to transfer files over a network.

* Both use a client-server model.

  &#x09;Clients can use FTP or TFTP to copy files from a server.

  &#x09;Clients can use FTP or TFTP to copy files to   a server.

* As a network engineer, the most common use for FTP/TFTP is in the process of upgrading the operating system of a network device.
* Can use FTP/TFTP to download the newer version of IOS from a server, and then reboot the device with the new IOS image.





  #### **TFTP:**

* The simpler version of FTP.
* Only allows a client to copy a file to/from a server.
* It was released after FTP, but is not a replacement for FTP. It is another tool to use when lightweight simplicity is more important than functionality.
* No authentication (username/PW), so servers will respond to all TFTP requests.
* No encryption, so all data is sent in plain text.
* Best used in a controlled environment to transfer small files quickly.
* TFTP servers listen on UDP PORT 69.
* UDP is connectionless and doesn't provide reliability with retransmissions.
* However, TFTP has similar built-in features within the protocol itself.



  **Reliability within UDP connectionless protocol itself:**

* Every TFTP data message is acknowledged.

  * If the client is transferring a file to the server, the server will send Ack messages.
  * If the server is transferring a file to the client, the client will send Ack messages.
* Timers are used, and if an expected messages isn't received in time, the waiting device will re-send its previous message.
* SO, if an ACK fails to reach the server/client, the device (sending the ACK messages) will send the ACK again because the receiving side of the ACk message will not send data until an ACK is received for the previous data sent.
* TFTP uses 'lock-step' communication. The client and server alternately send a message and then wait for a reply. (+ retransmissions are sent as needed, but no two data messages are sent in a row if the ACK for the previous message wasn't received).



  **TFTP 'Connections': (Three Phases)**

1. Connection: TFTP client sends a request to the server, and the server responds back, initializing the connection.
2. Data Transfer: The client and server exchange TFTP messages. One sends data and the other sends acknowledgements.
3. Connection Termination: After the last data message has been sent, a final acknowledgement is sent to terminate the connection.



   ###### **Sequence of messages exchanged, with an error ACK (not received by server example):**



   <------ read request (has information about what data is requested)



   \-------> (1st data message sent, so basically there is no acknowledgement sent for the read request, and the read request is instead implicitly acknowledged by providing the first data message)



   <-------- (ACK1)



   \----------> (Data message 2)



   <-----------(ACK2)



   \--------------> data message 3



   (Server waiting for acknowledge)<-----    didn't reach     --------- ACK3 still waiting



   <----------------------client sent ACK3 again



   \------------------> data message 4



   <----------------------ACK4 (could be final acknowledgement to terminate the connection)





   ###### **TFTP TID: (only the first msg is addressed to src port 69, after that random ephemeral ports are chosen by both server/client for communication)**

* When the client sends the first message to the server, the destination port is UDP 69 and the source is a random ephemeral port.
* This random port is called a 'Transfer Identifier' (TID) and identifies the data transfer.
* The server then also selects a random TID to use as the source port when it replies, not 69.
* When the client sends the next message, the destination port will be the server's TID, not 69.



  #### **FTP:**

* This is a protocol that is even older than IP (Internet Protocol) and obviously TFTP.
* FTP uses TCP ports 20 and 21.
* Port 20 for FTP Data, and Port 21 for FTP Control.
* Usernames and passwords are used for authentication. However, there is no encryption.
* For greater security, FTPS (FTP over SSL/TLS) can be used (UPGRADE TO FTP).
* SSH File Transfer Protocol (SFTP) can also be used for greater security.
* FTP is more complex than TFTP and allows not only file transfers, but clients can also navigate file directories, add and remove directories, list files, etc.
* The client sends FTP commands to the server, to perform these functions.



  **FTP Control Connections:**

* FTP uses two types of connections:

  * An FTP control connection (TCP 21) is established and used to send FTP commands and replies.
  * When files or data are to be transferred, separate FTP data (TCP 20) connections are established and terminated as needed.
  * How to establish FTP DATA connections: (The Control connections are always initiated by the client)

    * Active mode: The server initiates the TCP connection, and the FTP Control Connection is maintained throughout the whole process and it isn't terminated. So, there are 2 active TCP connections
    * Passive mode: The client initiates the data connection. This is often necessary when the client is behind a firewall, which could block the incoming connection from the server.

  &#x09;	Firewalls usually don't permit 'outside' devices to initiate connections. In this case, FTP passive mode is used and the client (behind the firewall) initiates the connection.



  #### **FTP VS TFTP:**

  ###### FTP:

* Uses TCP (20 for data, 21 for control) for connection -based communication
* Clients can use FTP commands to perform various actions, not just copy files
* Username/PW authentication (though still no encryption)
* More complex

  TFTP:

* Uses UDP (69) for connectionless communication (although a basic form of 'connection' is used within the protocol itself (sending data and receiving ACKs one by one)
* Clients can only copy files to or from the server.
* No authentication (no encryption duh)
* Simpler and released later as well



  ##### **IOS FILE SYSTEMS:**

* A file system is a way of controlling how data is stored and received.
* *show file systems -* View the file systems of a Cisco IOS device

  &#x09;- Disk: Storage devices such as flash memory

  &#x09;- opaque: Used for internal functions (internal software based, not actual hardware)

  &#x09;- nvram: Internal NVRAM. Startup-config is stored here (Non-volatile ram so it doesn't lose data on power loss and will preserve data on shutdown)

  &#x09;- network: Represents external file systems, for example external FTP/TFTP servers.



  Upgrading Cisco IOS:

* *show version* (view current version of IOS), K9 supports Encryption while NPE (No Payload Encryption) does not.
* *show flash* (view contents of flash)

  \-----------------------------------------------------------------------------------

  **Copying IOS file from TFTP to flash (in a Cisco device, installing it, putting it in Flash and then rebooting and deleting the old one):**



* *copy tftp: flash:* (copy source destination) \[ Below are the following questions asked by the software to help establish the TFTP connection)
* Address or name of remote host \[]? *ip-address*
* Source filename \[]? c2900-universalk9-mz.SPA.155-3.M4a.bin (need to know the exact name of the file)
* Destination filename \[c2900-universalk9-mz.SPA.155-3.M4a.bin]? (Press enter to confirm)





  Installing the copied over file:

* *show flash* (to see the new file)
* *conf t*
* *boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin* (if you don't use this command, the router will boot using the first IOS file it finds in the flash, so use this to specify which command to use)
* *exit*
* *write memory* (need to save to memory, before reloading else the boot command won't take effect)
* *reload* (to install the new IOS)



  Deleting the old version of IOS:

* *delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin* (will delete the file *c2900-universalk9-mz.SPA.151-4.M4.bin* from flash)
* *show flash* (to check the results\*)\*

  *------------------------------------------------------------------------------------------------*

  **FTP: (Commands to copy stuff and authentication etc.)**



* *ip ftp username cisco* (configure the username)
* *ip ftp password cisco* (configure the password that the device will use when connecting to an FTP server).

  *NOTE:* The same username and password needs to be configured on the server as well.

* *copy ftp: flash:* (From FTP to FLASH).

