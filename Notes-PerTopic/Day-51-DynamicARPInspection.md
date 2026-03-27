##### **ARP Review**
- ARP is used to learn the MAC address of another device with a known IP address.
- For example, a PC will use ARP to learn the MAC address of its default gateway to communicate with external networks.
- Typically it is a two message exchange: Request and Reply.
**Gratuitous ARP Message**
- A Gratuitous ARP message is an ARP reply that is sent without receiving an ARP request.
- It is sent to the broadcast MAC address (standard ARP replies are unicast to the original requester)
- It allows other devices to learn the MAC address of the sending device without having to send ARP requests.
- Some devices automatically send GARP messages when an interface is enabled, IP address is changed, MAC address is changed, etc.

#### **Dynamic ARP Inspection**
- DAI is a security feature that is used to filter ARP messages received on untrusted ports.
- DAI only filters ARP messages. All other NON-ARP messages aren't affected.
- All ports are UNTRUSTED by default.
	- Typically, all ports connected to other network devices (switches, routers) should be configured as TRUSTED, while interfaces connected to end hosts should remain untrusted.

##### **ARP Poisoning ATTACK** (Man-in-the-Middle)
- Similar to DHCP Poisoning, ARP Poisoning involves an attacker manipulating targets' ARP tables so traffic is sent to the attacker.
- The attacker can send gratuitous ARP messages using another device's IP address.
- Other devices in the network will receive the GARP and update their ARP tables, causing them to send traffic to the attacker instead of the legitimate destination.

##### **DAI Operations**
- DAI inspects the sender MAC and sender IP fields of ARP messages received on UNTRUSTED ports and checks that there is a matching entry in the DHCP snooping binding table.
	- If there is a matching entry, the ARP message is forwarded normally.
	- If there isn't a matching entry, the ARP message is discarded.
- DAI doesn't inspect messages received on TRUSTED ports. They are forwarded as normal.
- ARP ACLs can be manually configured to map IP addresses/MAC addresses for DAI to check. 
	- Useful for hosts that don't use DHCP.
- DAI can be configured to perform more in-depth checks also, but these are optional
- Like DHCP Snooping, DAI also supports rate-limiting to prevent attackers from overwhelming the switch with ARP messages.
	- DHCP Snooping and DAI both require work from the switch's CPU.
	- Even if the attacker's messages are blocked, they can overload the switch CPU with ARP messages.

##### **DAI Configuration**
- *ip arp inspection vlan vlan-number*
- int range g0/0 - 1
	- *ip arp inspection trust*
NOTE: As you can see, DAI only requires one command *ip arp inspection vlan vlan-number* to enable DAI while DHCP requires both 1. *ip dhcp snooping* 2. *ip dhcp snooping vlan vlan-number* for enabling DHCP snooping on the interface and the switch

- *show ip arp inspection interfaces*
DAI rate limiting is enabled on untrusted ports by default with a rate of 15 packets per second. It is disabled on trusted ports by default. DHCP Snooping rate limiting is disabled on all interfaces by default.

DHCP snooping rate limiting is configured like this: ***x packets per second***

The DAI burst interval allows us to configure rate limiting like this: ***x packets per y seconds***

If ARP messages are received faster than the specified rate, the interface will be err-disabled. It can be re-enabled in two ways:
	*1. shutdown / no shutdown*
	*2. errdisable recovery cause arp-inspection*

How to configure DAI rate limiting 
- *int range g0/1 - 2*
	- *ip arp inspection limit rate 25 burst interval 2* 
	(Note: The burst interval is optional. If it is not specified, the default is 1 second)
##### **DAI Optional Checks**
- DAI checks the src IP and MAC in the DHCP Snooping Binding Table.
- But we can add some additional optional checks to DAI 
	- dst-mac, ip or src-mac

- *ip arp inspection validate dst-mac*
- *ip arp inspection validate ip*
- *ip arp inspection validate src-mac*
NOTE: These commands overwrite each other, so if need to configure these checks for DAI together use the command below (order won't matter)
- *ip arp inspection validate dst-mac ip src-mac*
##### **ARP ACLs**
- *arp access-list ARP-ACL-1*
- *permit ip host 192.168.1.100 mac host 0c29.2f1e.7700* (an example)

HOW TO APPLY: ***ip arp inspection filter ARP-ACL-1 vlan 1***

TO SHOW: *show ip arp inspection*
THIS COMMAND will display some details like Vlan, Configuration (if it is enabled for this vlan), Operation (active/disabled), ACL MATCH (the name of the ACL configured to filter traffic in this vlan), Static ACL (no, yes)

NOTE FOR STATIC ACL: If the static ACL is set to yes, the implicit deny at the end of the ARP ACL will take effect. (However, if it is not configured the implicit deny will not take effect and DAI will fall back to checking the DHCP Snooping Binding table to validate ARP packets). Default value is NO, Implicit deny will not take effect and DAI will check the DHCP Snooping binding table instead.


ALL THE COMMANDS LEARN TODAY:
- *ip arp inspection vlan vlan-number*
- *errdisable recovery cause arp-inspection*
- *ip arp inspection validate { src-mac | ip | dst-mac }*
- OR use *ip arp inspection validate src-mac ip dst-mac* (Order won't matter for the values) 
- *ip arp inspection trust*
- *ip arp inspection limit rate packets-number [burst interval seconds]*
- *arp access-list name*
- *permit ip host ip-address mac host mac-address*
- *ip arp inspection filter arp-acl-name vlan vlan-number*
- *show ip arp inspection*
- *show ip arp inspection interfaces*
- 
