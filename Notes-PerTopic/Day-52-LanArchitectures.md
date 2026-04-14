
##### **Network Design**
- The answer to most general questions about network design is 'it depends'.

**Common Terminologies**
- **Star** Topology: When several devices all connect to one central device, they can be drawn in a 'star' shape like below, so this is often called a 'Star topology'. The actual layout of the wiring and devices does not matter, rather the logical view can be a star, and the physical could be literally any shape depending on how the network was laid out.
- Full Mesh: When each device is connected to each other device. 
- Partial Mesh: When some devices are connected to each other, but not all.

##### **Two-Tier Campus LAN Design**
- The two tier LAN design consists of two hierarchical layers:
	- Access Layer
	- Distribution Layer
- Also, called a 'Collapsed Core' design because it omits a layer that is found in the Three Tier Design: the Core Layer.

- **ACCESS LAYER:** 
	- The layer that end hosts connect to (PCs, printers, cameras etc.)
	- typically access layer switches have lots of ports for end hosts to connect to
	- QoS marking is typically done here
	- Security services like Port Security, DAI, etc. are typically performed here
	- Switchports might be PoE-enabled for wireless APs, IP phones, etc.
- **DISTRIBUTION LAYER (sometimes called Aggregation Layer)**
	- aggregates connections from the Access Layer Switches  
	- typically is the border between Layer 2 and Layer 3

- However, in a Two-Tier Campus LAN Design, if there are more than 3 distribution layer switches (there's only 1 distribution layer), it become incredibly hard and sophisticated to scale the network, and the FULL MESH topology connecting the distribution layer switches grows rapidly requiring too many connections. 
  
  This is where a CORE LAYER is added in, which thus makes a THREE-TIER CAMPUS LAN DESIGN.

##### **Three-Tier Campus LAN Design**
- The three-tier LAN design consists of three hierarchical layers:
	- Access Layer
	- Distribution Layer
	- Core Layer
	
- **CORE LAYER**
	- Connects Distribution Layers together in large LAN networks
	- The focus is speed ('fast transport')
	- CPU-Intensive operations such as security, QoS marking/classification, etc. should be avoided at this layer
	- Connections are all Layer 3. No spanning-tree
	- Should maintain connectivity throughout the LAN even if devices fail.

### **Spine-Leaf Architecture**
- Data Centers are dedicated spaces/buildings used to store computer systems such as servers and network devices.
- Traditional data center designs used a three-tier architecture (Access-Distribution-Core) like we just covered.
- This worked well when most traffic in the data center was North-South.
- With the precedence of virtual servers, applications are often deployed in a distributed manner (across multiple physical servers), which increases the amount of East-West traffic in the data center.
- The traditional three-tier architecture led to bottlenecks in bandwidth as well as variability in the server-to-server latency depending on the path the traffic takes.
- To solve this, Spine-Leaf Architecture has become prominent to solve this issue.
- It is two tier but with different features.

##### ****Rules about Spine-Leaf Architecture
- Every Leaf switch is connected to every Spine switch.
- Every Spine switch is connected to every Leaf Switch.
- Leaf Switches do not connect to other Leaf Switches.
- Spine Switches do not connect to other Spine Switches.
- End hosts (servers etc.) only connect to Leaf Switches.

- The path taken by the traffic is randomly chosen to balance the traffic load among the Spine Switches.
- Each server is separated by the same number of hops (except those connected to the same Leaf), providing consistent latency for East-West Traffic.

##### **SOHO Network (Small Office/Home Office)**
- Small Office/Home Office (SOHO) refers to the office of a small company, or a small home office with few devices.
	- Doesn't have to be an actual home 'office', if my home has a network connected to the internet, it is considered a SOHO network.
- SOHO networks don't have complex needs, so all networking functions are typically provided by a single device, often called a 'home router' or 'wireless router'.
- This one device is not actually only a 'router' rather it server all in one functions of:
	- Router
	- Switch
	- Firewall
	- Wireless Access Point (WAP) [For connecting Laptops/PCs/Mobiles]
	- Modem [To connect my PC to the Internet using a cable - that's bare bones explanation but A MODEM's job is to convert signals between your ISP's network and a home network] 
		- For example, the ISP can deliver internet over a physical medium like coaxial cable, phone (DSL), or fiber.
		- The signal on that medium is not directly usable by a router/devices.
		- The modem modulates/demodulates the signal to bridge that gap.
		- REMEMBER, there are some MODEMs that can actually take a physical SIM card provided by the ISP, so basically functioning like a phone that connects to the internet using the ISP's sim and then letting a PC connect to the internet through a RJ-45 port present on the MODEM, kind of like Ethernet Tethering with your mobile phone.
	FUN FACT: MODEM means Modulator Demodulator