
#### Server Hardware
- Although Cisco is more known for their networking devices (routers, switches, firewalls), they also offer hardware servers such as UCS (Unified Computing System).
- The largest vendors of hardware servers include DELL EMC, HPE, and IBM.

#### Servers before Virtualization (how they work)
- Before virtualization, there was a one-to-one relationship between a physical server and an operating system.
- In that operating system, apps providing services such as a web server, email server, etc. would run.
- One physical server would be used for the web server, one for the email server, one for the database server, etc.
- This is inefficient for multiple reasons: 
	- Each physical server is expensive and takes up space, power, etc.
	- The resources on each physical server (GPU, RAM, Storage, NIC) are typically under-used.

#### Virtualization (Type 1 Hypervisor)
- Virtualization allows us to break the one-to-one relationship of hardware to OS, allowing multiple OS's to run on a single physical server.
- Each instance is called a VM (Virtual Machine).
- A hypervisor is used to manage and allocate the hardware resources (CPU, RAM, etc.) to each VM.
- Another name for a Hypervisor is VMM (Virtual Machine Monitor).
- The type of Hypervisor which runs directly on top of the hardware is called a Type 1 Hypervisor.
	- Examples include VMWare ESXi, Microsoft Hyper V, etc.
- Type 1 Hypervisors are also called bare-metal hypervisors because they run directly on the hardware (metal). 
	- Another term is native hypervisor.
- This is the type of Hypervisor used in data center environments.

#### Type 2 Hypervisor
- Type 2 Hypervisors run as a program on an operating system like a regular computer program.
	- Examples include VMware Workstation, Oracle VirtualBox, etc.
- The OS running directly on the hardware is called the Host OS, and the OS running in a VM is called a Guest OS.
- Another name for a Type 2 Hypervisor is hosted Hypervisor.
- Although Type 2 Hypervisors are rarely used in data center environments, they are common on personal-use devices (for example, if a MAC/Linux user needs to run an app that is only supported on Windows, or vice versa).

#### Why Virtualization
- Partitioning: Run multiple operating systems on one physical machine.
			- Divide system resources between virtual machines.
- Isolation: Provide fault and security isolation at the hardware level.
			- Preserve performance with advanced resource controls.
- Encapsulation: Save the entire state of a virtual machine to files.
			- Move and copy virtual machines as easily as moving and copying files
- Hardware Independence: Provision or migrate any virtual machine to any physical server.

#### Connecting VMs to the Network
- VMs are connected to each other and the external network via a virtual switch running on the hypervisor.
- Just like a regular physical switch, the vSwitch's interfaces can operate as access or trunk ports and use VLANs to separate the VMs at Layer 2.
- Interfaces on the vSwitch connect to the physical NIC (or NICs) of the server to communicate with the external network.

#### Cloud Services
- Traditional IT infrastructure deployments were some combination of the following:
	1. On-Premises: (Everything owned by the organization and cooling, electricity, space, etc managed by the company)
	2. Colocation: Data centers rent out space for customers to put their infrastructure (servers, network devices etc.) The data center provides the space, electricity, and cooling. The servers, network devices, etc are still the responsibility of the end customer, although they are not located on the customer's premises.
	Cloud Services are becoming a great alternative to the above.

## Cloud Computing

#### The five Essential Characteristics of Cloud
- On-demand Self-Service:
	- A consumer can unilaterally provision computing capabilities, such as server time and network storage, as needed automatically without requiring human interaction with each service provider. 
	- The customer is able to use the service (or stop using the service) freely (via a web portal) without direct communication to the service provider).
- Broad Network Access:
	- Capabilities are available over the network and accessed through standard mechanisms that promote use by heterogenous thin or thick client platforms (e.g., mobile phones, laptops, and workstations).
	- The service is available through standard network connections (i.e. the Internet or private WAN connections), and can be accessed through many kinds of devices.
- Resource Pooling:
	- The provider's computing resources are pooled to serve multiple consumers using a multi-tenant model, with different physical and virtual resources dynamically assigned and reassigned according to consumer demand. There is a sense of location independence in that the customer generally has no control or knowledge over the exact location of the provided resources but may be able to specify location at a higher level of abstraction (e.g. country, state, or datacenter). Examples of resources include storage, processing, memory and network bandwidth.
	- A pool of resources is provided by the service provider, and when a customer requests a service (for example creates a new VM), the resources to fulfill that request are allocated from the shared pool.
- Rapid Elasticity:
	- Capabilities can be elastically provisioned and released, in some cases automatically, to scale rapidly outward and inward commensurate with demand. To the consumer, the capabilities available for provisioning often appear to be unlimited and can be appropriated in any quantity at any time.
	- Customers can quickly expand the services they use in the cloud (for example, add new VMs, expand storage, etc) from a pool of resources that appears to be infinite. Likewise, they can quickly reduce their services when not needed.
- Measured Service:
	- Clouds systems automatically control and optimize resource use by leveraging a metering capability at some level of abstraction appropriate to the type of service (e.g. storage, processing, bandwidth, and active user accounts). Resource usage can be monitored, controlled, and reported, providing transparency for both the provider and consumer of the utilized service.
	- The cloud service provider measures the customer's usage of cloud resources, and the customer can measure their own use as well. Customers are charged based on usage (for example, X dollars per gigabyte of storage per day).

#### The three Service Models of Cloud
- In cloud computing, everything is provided on a 'service' model.
- For example, rather than the end user buying a physical server, mounting it on a rack, installing a hypervisor, creating the VMs, etc, the service provider offers all of this as a service.
- There are a variety of services referred to as *'___ as a Service'* or *'_aaS'*

- The three service models of Cloud Computing are:
	- Software as a Service (SaaS)
	- Platform as a Service (PaaS)
	- Infrastructure as a Service (IaaS)

#### Software as a Service (SaaS)


 

