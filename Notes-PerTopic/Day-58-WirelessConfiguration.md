- WLCs (Wireless LAN Controllers) only support a static LAG (Link Aggregation Group or EtherChannel), no dynamic EtherChannel Protocols (LACP or PAgP).
- *channel-group group-number mode on* to configure a static LAG or EtherChannel.
- ![[Pasted image 20260407134238.png]]

- ![[Pasted image 20260407134640.png]]

- A WLC has ports/interfaces.
	- Ports are the physical ports or interface on the actual device itself.
	- While INTERFACES for a WLC are logical interfaces like SVIs on a multi-layer switch.

- WLCs have a few different kinds of interfaces:
	- Management Interface: Used for management traffic such as Telnet, SSH, HTTP, HTTPS, RADIUS authentication, NTP, Syslog, etc. CAPWAP tunnels are also formed to/from the WLC's management interface.
	- Redundancy Management Interface: When two WLCs are connected by their redundancy ports, one WLC is 'active' and the other is 'standby'. This interface can be used to connect to and manage the 'standby' WLC.
	- Virtual Interface: This interface is used when communicating with wireless clients to relay DHCP requests, perform client web authentication, etc.
	- Service Port Interface: If the service port is used, this interface is bound to it and used for out-of-band management. 
	- Dynamic-Interface: These are the interfaces used to map a WLAN to a VLAN. For example, traffic from the 'internal' WLAN will be sent to the wired network from the WLCs 'Internal' dynamic interface.

- REFER BACK TO JEREMY's Wireless Configuration Day 58 video to see more information. 
  
  The commands are basically the same as configuring stuff. The WLANs and their assigned VLANs are configured using the GUI (which can only be accessed through the logical interface, cannot be connected to directly using a physical port like how the console port works)
  
  the only new command to remember is
  *option 43 ip ip-address* (This command can be configured on the Switch that will act as the DCHP server, to make it advertise the said ip-address as the address that can be used by the APs to reach the WLC) 
LIKE HOW DHCP advertises the NTP, DNS and Default-gateways
