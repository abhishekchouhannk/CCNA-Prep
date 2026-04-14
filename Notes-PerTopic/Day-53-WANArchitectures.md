- WAN stands for Wide Area Network.
- A WAN is a network that extends over a large geographic area.
- WANs are used to connect geographically separate LANs.
- Although the Internet itself can be considered a WAN, the term WAN is typically used to refer to an enterprise's private connections that connect their offices, data centers, and other sites together.
- Over public/shared networks like the Internet, VPNs (Virtual Private Networks) can be used to create private WAN connections.
- There have been many different WAN technologies over the years. Depending on the location, some will be available and some will not be.

##### WAN over dedicated connection (Leased Line)
- Hub-and-Spoke Topology (kind of like a star topology)
- Many enterprise/company LANs all connect to a service provider through individual leased line (serial connection) which in turn connects them to the Data Center.

##### WAN over shared infrastructure (Internet VPN)
- If the LANs are connected through the internet (for an enterprise), it will use a VPN (IPsec VPN tunnel) to encrypt its messages and establish a virtual private network over the internet.

##### Leased Lines
- A LEASED LINE is a dedicated physical link, typically connecting two sites.
- Leased lines use serial connections (PPP or HDLC encapsulation).
- There are various standards that provide different speeds, and different standards are available in different countries.
- Due to the higher cost, higher installation lead time, and slower speeds of leased lines, Ethernet WAN technologies are becoming more popular.

#### MPLS (Multi Protocol Label Switching)
- Similar to the Internet, service providers' MPLS networks are shared infrastructures because many customer enterprises connect to  and share the same infrastructure to make WAN connections.
- However, the *label* switching in the name of MPLS allows VPNs to be created over the MPLS infrastructure through the use of labels.
- Some important terms: 
	- CE router = Customer Edge Router
	- PE router = Provider Edge Router
	- P router = Provider Core Router
##### Layer 3 MPLS VPN
- The CE Routers do not use MPLS, it is only used by the PE/P routers.
- When using a Layer 3 MPLS VPN, the CE and PE routers peer using OSPF, for example, to share routing information.
- The routers in between and their routers are not learned by the CE router of office A or CE router of office B (so basically, they peer and learn OSPF routes while effectively keeping the service provider internal network transparent).

![[Pasted image 20260329100806.png]]
##### Layer 2 MPLS VPN
- When using a Layer 2 MPLS VPN, the CE and PE Routers do not form peerings.
- The service provider network is entirely transparent to the CE routers.
- In effect, it is like the two CE routers are directly connected.
	- Their WAN interfaces will be in the same subnet.
- If a routing protocol is used, the two CE routers will peer directly with each other (the service provider network effectively becomes a big switch connecting the CE routers together).

![[Pasted image 20260329100740.png]]

TECHNOLOGIES TO CONNECT TO A SERVICE PROVIDER (TO CE ROUTERS MAYBE):
- Many different technologies can be used to connect to a service provider's MPLS network for WAN service.

![[Pasted image 20260329100713.png]]

##### Internet Connections
- There are countless ways for an enterprise to connect to the Internet.
- For example, private WAN technologies such as leased lines and MPLS VPNs can be used to connect to a service provider's Internet infrastructure.
- In addition, technologies such as CATV and DSL commonly used by consumers (home Internet access) can also be used by an enterprise.

#### Digital Subscriber Line (DSL)
- DSL provides Internet connectivity to consumers over phone lines, and can share the same phone line that is already installed in most homes.
- A DSL model (modulator-demodulator) is required to convert data into a format suitable to be sent over the phone lines.
	- The modem might be a separate device or it might be incorporated into the 'home router'.
	![[Pasted image 20260329101557.png]]

#### Cable Internet
- Cable Internet provides Internet access via the same CATV (Cable Television) line used for TV service.
- Like DSL, a cable modem is required to convert data into a format suitable to be sent over the CATV cables.
	- Like a DSL modem, this can be a separate device or built into the home router.

### Redundant Internet Connections
- Single Homed - 1 Connection to 1 ISP
- Dual Homed - 2 Connections to 1 ISP
- Multi Homed - 1 Connection to each of 2 ISPs
- Dual MultiHomed - 2 Connections to each of 2 ISPs

![[Pasted image 20260329102343.png]]

## Internet VPNs
- Private WAN services such as leased liens and the MPLS provide security because each customer's traffic is separated by using dedicated physical connections (leased line) or by MPLS tags.
- When using the Internet as a WAN to connect sites together, there is no built-in security by default.
- To provide secure communications over the Internet, VPNs (Virtual Private Networks) are used.

#### Site-to-Site VPNs (IPsec)
- A 'site-to-site' VPN is a VPN between two devices and is used to connect two sites together over the Internet.
- A VPN 'tunnel' is created between two devices by encapsulating the original IP packet with a VPN header and a new IP header.
	- When using IPsec, the original packet is encrypted before being encapsulated with the new header.
Summary:
1. The sending device combines the original packet and session key (encryption key) and runs them through an encryption formula.
2. The sending device encapsulates the encrypted packet with a VPN header and a new IP header.
3. The sending device sends the new packet to the device on the other side of the tunnel. 
4. The receiving device decrypts the data to get the original packet, and then forwards the original packet to its destination.

In a 'site-to-site' VPN, a tunnel is formed only between two tunnel endpoints (for example, the two routers connected to the internet).

Limitations:
- IPsec doesn't support broadcast or multicast traffic, only unicast. This means that routing protocols such as OSPF can't be used over the tunnels, because they rely on multicast traffic.
	- Can be solved with 'GRE over IPsec'.
- Configuring a full mesh of tunnels between many sites is a labor-intensive task.
	- Can be solved with Cisco's DMVPN.

##### GRE over IPsec
- GRE (Generic Routing Encapsulation) creates tunnels like IPsec, however it does not encrypt the original packet, so it is not secure.
- However, it has the advantage of being able to encapsulate a wide variety of Layer 3 protocols as well as broadcast and multicast messages.
- To get the flexibility of GRE with the security of IPsec, 'GRE over IP sec' can be used.
- The original packet will be encapsulated by a GRE header and a new IP header, and then the GRE packet will be encrypted within an IPsec VPN header and a new IP header.
##### DMVPN
- DMVPN (Dynamic Multipoint VPN) is a Cisco-developed solution that allows routers to dynamically create a full mesh of IPsec tunnels without having to manually configure every single tunnel.
How it works to configure a full mesh and IPsec tunnels with all other routers by communicating with only one hub router (the middleman relaying information)
	1. Configure IPsec tunnels to a hub site.
	2. The hub router gives each router information about how to form an IPsec tunnel with the other routers.

![[Pasted image 20260331181733.png]]
#### Remote-Access VPNS
- Whereas site-to-site VPNs are used to make a point-to-point connection between two sites over the Internet, remote-access VPNs are used to allow end devices (PCs, mobile phones) to access the company's internal resources securely over the Internet.
- Remote-access VPNs typically use TLS (Transport Layer Security).
	- TLS also provides security for HTTPS (HTTP Secure)
	- TLS was formerly known as SSL (Secure Sockets Layer) and developed by Netscape, but it was renamed to TLS when standardized by IETF.
- VPN client software (for example Cisco AnyConnect) is installed on end devices (for example company-provided laptops that employees use to work from home)
- These end devices then form secure tunnels to one of the company's routers/firewalls acting as a TLS server.
- This allows the end users to securely access resources on the company's internal network without being directly connected to the company network.

![[Pasted image 20260331182812.png]]

##### Site-to-Site VS Remote-Access VPN
- **Site to site VPNs** typically use IPsec.
- **Remote-Access VPNs** typically use TLS.

- **Site to site VPNs** provide service to many devices within the sites they're connecting
- **Remote-Access VPNs** provide service to the one end device the VPN client software is installed on.

- **Site to site VPNs** are typically used to permanently connect two sites over the Internet
- **Remote-Access VPNs** are typically used to provide on-demand access for end devices that want to securely access company resources while connected to a network which is not secure.


