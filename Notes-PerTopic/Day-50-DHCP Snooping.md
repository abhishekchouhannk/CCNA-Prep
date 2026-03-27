##### **DHCP SNOOPING:**



* DHCP Snooping is a security feature of switches that is used to filter DHCP messages received on untrusted ports.
* DHCP Snooping only filters DHCP messages. Non-DHCP messages aren't effected.
* All ports are untrusted by default.

&#x09;- Usually, uplink ports are configured as trusted ports, and downlink ports remain untrusted.



**DHCP Starvation:**

* An example of a DHCP-based attack is a DHCP starvation attack.
* An attacker users spoofed MAC addresses to flood DHCP Discover messages.
* The target server's DHCP pool becomes full, resulting in a denial-of-service to other devices.
* DHCP Discover message has a field CHADDR = Client Hardware Address -> Indicates the MAC address of the client (needed if the client is not in the local network so the client's mac address is known to the DHCP server, because say if there was a (or more) relay agents in between, the source mac address would be the last device's that forwarded the DHCP discover message to the DHCP server.



**DHCP Poisoning (Man-In-The-Middle):**

* Similar to ARP poisoning, DHCP Poisoning can be used to perform a Man-in-the-Middle attack.
* A spurious DHCP server replies to client's DHCP discover messages and assigns them IP addresses, but makes the clients use the spurious server's IP as the default gateway
* CLIENTS usually accept the first OFFER message they receive.
* This will cause the client to send traffic to the attacker instead of the legitimate default gw.
* The attacker can then examine/modify the traffic before forwarding it to the legitimate default gw.



**DHCP Messages:**

* When DHCP Snooping filters messages, it differentiates between DHCP Server messages and DHCP Client messages.
* Messages sent by DHCP Servers:

  * OFFER
  * ACK
  * NAK = Opposite of ACK, used to decline a client's REQUEST
* **Messages sent by DHCP Clients:**

  * DISCOVER
  * REQUEST
  * RELEASE = Used to tell the server that the client no longer needs its IP address
  * DECLINE = Used to decline the IP address offered by a DHCP server



DHCP Snooping Operations:

* If a DHCP message is received on a trusted port, forward it as normal without inspection.
* If a DHCP message is received on an untrusted port, inspect it and act as follows:

  * If it is a DHCP Server message, discard it. (Server should be on a trusted port)
  * If it is a DHCP Client message, perform the following checks:

&#x09;- DISCOVER/REQUEST messages: Check if the frame's src MAC and the DHCP CHADDR fields match. Match = Forward, mismatch = Discard.

&#x09;- RELEASE/DECLINE messages: Check if the packet's source IP address and the receiving interface match the entry in the DHCP Snooping Binding Table. Match = Forward, mismatch = discard



* When a client successfully leases an IP address from a server, create a new entry in the DHCP Snooping Binding Table.





###### **DHCP Snooping Rate-Limiting:**

* DHCP Snooping can limit the rate at which DHCP messages are allowed to enter an interface.
* If the rate of DHCP messages crosses the configured limit, the interface is err-disabled
* Like with Port security, the interface can be manually re-enabled, or automatically re-enabled with errdisable recovery.



###### **DHCP Option 82 (Information Option):**

* Option 82, also known as the 'DHCP relay agent information option' is one of the many DHCP options.
* It provides additional information about which DHCP relay agent received the client's message, on which interface, in which VLAN, etc.
* DHCP relay agents can add option 82 to messages they forward to the remote DHCP server.
* With DHCP snooping enabled, by default Cisco switches will add Option 82 to DHCP messages they receive from clients, even if the Switch isn't acting as a DHCP relay agent.
* By default, Cisco switches will drop DHCP messages with Option 82 that are received on an untrusted port (because clients are not allowed to add option 82 and this is very possible an attacker pretending to be a DHCP relay agent, because the switch expects a agent from uplink not downlink where the clients should be)



###### **COMMANDS:**



* *ip dhcp snooping* (have to use this to enable DHCP Snooping globally)
* *ip dhcp snooping vlan 1* (then use this to configure DHCP Snooping on a particular vlan)
* \*no ip dhcp snooping information option (\*explanation later)

&#x09;Configuring this command makes the device not add option 82 in the DHCP message, which 		basically adds more information about which relay agent received this client's message.

* *int g0/0*

  * *ip dhcp snooping trust* (all are untrusted by default, need to specify which ports to TRUST)



* *show ip dhcp snooping binding* (to display the DHCP Snooping Binding Table)



DHCP Snooping Rate-Limiting Command:

* *int range g0/1-3*

  * *ip dhcp snooping limit rate 1*



enable Errdisable recovery for DHCP rate limit

* *errdisable recovery cause dhcp-rate-limit*







ALL COMMANDS TYPED OUT FOR REVIEW:

* *ip dhcp snooping* 
* *ip dhcp snooping vlan vlan-number*
* *errdisable recovery cause dhcp-rate-limit*
* *no ip dhcp snooping information option*
* *ip dhcp snooping trust*
* *ip dhcp snooping limit rate packets-per-second*
* *show ip dhcp snooping binding* 





















































