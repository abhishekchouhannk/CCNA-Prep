
-     Software Defined Networking is an approach to networking that centralizes the control plane into an application called a controller.
- Traditional control planes use a distributed architecture.
- An SDN controller centralizes control plane functions like calculating routes.
- The controller can interact programmatically with the network devices using APIs.
- The SBI is used for communications between the controller and the network devices it controls.
- The NBI is what allows us to interact with the controller with our scripts and applications.

SDN Architecture:
- Application Layer: Contains scripts/applications that tell the SDN controller what network behaviors are desired.
- Control Layer: Contains the SDN Controller that receives and processes instructions from the application layer.
- Infrastructure Layer: Contains the network devices that are responsible for forwarding messages across the network.

#### SD-Access
- Cisco SD-Access is Cisco's SDN solution for automating campus LANs.
	- ACI (Application Centric Infrastructure) is their SDN solution for automating data center networks.
	- SD-WAN is their SDN solution for automating WANs.
- Cisco DNA (Digital Network Architecture) Center is the controller at the center of SD-Access.

![[Pasted image 20260414080726.png]]


##### Fabric
- The **underlay** is the underlying physical network of devices and connections (including wired and wireless) which provide IP connectivity (i.e. using IS-IS).
	- Multilayer switches and their connections.
- The **overlay** is the virtual network built on top of the physical underlay network.
	- SD-Access uses VXLAN (Virtual Extensible LAN) to build tunnels.
- The fabric is the combination of the overlay and the underlay; the physical and virtual network as a whole.

