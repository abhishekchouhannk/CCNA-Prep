# **Quality of Service**



###### **IP Phones:**

* Traditional phones operate over the public switched telephone network (PSTN).
* Sometimes this is called POTS (Plain Old Telephone Service).
* IP phones use VoIP (Voice over IP) technologies to enable phone calls over an IP network, such as the internet.
* IP phones are connected to a switch just like any other end host.



* They have an internal 3-port switch.

  * 1 port is the 'uplink' to the external switch.
  * 1 port is the 'downlink' to the PC.
  * 1 port connects internally to the phone itself.
* This allows the PC and the IP phone to share a single switch port. Traffic from the PC passes through the IP phone to the switch.
* It is recommended to separate 'voice' traffic (from the IP phone) and 'data' traffic (from the PC) by placing them in separate VLANs.

  * This can be accomplished using a voice VLAN.
  * Traffic from the PC will be untagged, but traffic from the phone will be tagged with a VLAN ID.



* **CONFIGURATION:**

&#x09;**-** *int g0/0*

&#x09;*- switchport mode access*

&#x09;*- switchport access vlan 10*

&#x09;\*- switchport voice vlan 11 (\*This voice vlan messages will be tagged, even though a static access port never vlan tags anything and is transparent to vlan tags (only trunk does))



So, if PC1 is in vlan 10, it will send traffic untagged, as normal.

SW1 will use CDP to tell PH1 to tag PH1's traffic in VLAN 11.

&#x09;- *show interfaces g0/0 switchport*

&#x09;(doing this will show the details of the switchport g0/0)



&#x09;- *show interfaces trunk* (even this will confirm that g0/0 is not a trunk port)



###### **Power over Ethernet:**

PoE (Power over Ethernet) allows standard Ethernet cables to deliver both data and electrical power to small devices, eliminating the need for a separate power adapter.



* PoE allows Power Sourcing Equipment (PSE) to provide power to Powered Devices (PD) over an Ethernet cable.
* Typically the PSE is a switch and the PDs are IP phones, IP cameras, wireless access points, etc.
* The PSE receives AC power from the outlet, converts it to DC power, and supplies the DC power to the PDs.



* Too much electrical current can damage electrical devices.
* PoE has a process to determine if a connected device needs power, and how much power it needs.

  * When a device is connected to a PoE-enabled port, the PSE (Switch) sends low power signals, monitors the response, and determines how much power the PD needs.
  * If the device needs power, the PSE supplies the power to allow the PD to boot.
  * The PSE continues to monitor the PD and supply the required amount of power (but not too much)



###### **Power policing**

* *power inline police*

&#x09;- Configures power policing with the default settings: disable the port and 	send a Syslog message if a PD draws too much power.

* *power inline police action err-disable* (both of these commands are equivalent,

&#x09;and the interface will be put in an 'error-disabled' state and can be re-enabled with shutdown and then no shutdown)

* *power inline police action log* (this will not cause it to shutdown but it will simply restart the interface if the PD draws too much power, then the PD can re-negotiate its power needs).



**COMMANDS:**

* *conf t*
* *int g0/0*
* *power inline police action log*
* *show power inline police g0/0* (this will show the action (err-disable by default, and log in case of action log)





This technology was originally developed by CISCO (Cisco Inline Power) which got standardized later for other company manufacturers.





#### **QoS (Quality of Service):**



QoS is used to manage the following characteristics of network traffic:

1. Bandwidth:

   * The overall capacity of the link, measured in bits per second (Kbps, Mbps, Gbps, etc.)
   * QoS tools allow you to reserve a certain amount of a link's bandwidth for specific kinds of traffic. For e.g. 20% voice traffic, 30% for specific kinds of data traffic, leaving 50% for all other traffic.
2. Delay:

   * The amount of time it takes traffic to go from src to dest = one way delay
   * The amount of time it takes traffic to go from src to dest and return = two-way delay

3\. Jitter:

* The variation in one-way delay between packets sent by the same application.
* IP Phones have a 'jitter buffer' to provide a fixed delay to audio packets. (If the jitter is too high, it will overrun the buffer and ruin the audio quality)

4\. Loss:

* The % of packets sent that do not reach their destination.
* Can be caused by faulty cables.
* Can also be caused when a device's packet queues get full and the device starts discarding packets.



RECOMMENDED STANDARDS FOR ACCEPTABLE INTERACTIVE AUDIO (i.e. phone call) quality:

1. One-way Delay: 150ms or less
2. Jitter: 30ms or less
3. Loss  : 1% or less





##### **QoS - Queuing** 

* If a network device receives messages faster than it can forward them out of the appropriate interface, the messages are placed in a queue.
* By default, queued messages will be forwarded in a FIFO.

  * Messages will be sent in the order they are received.
* If the queue is full, new packets will be dropped. (this is called Tail drop, new ones are dropped instead of already ones in queue)



* Tail drop is harmful because it can lead to TCP global synchronisation.
* Sliding Window:

  * Hosts using TCP use the 'Sliding Window' increase/decrease the rate at which they send traffic as needed.
  * When a packet is dropped it will be re-transmitted.
  * When a drop occurs, the sender will reduce the rate it sends traffic
  * It will then gradually increase the rate again.
* When the queue fills up and tail drop occurs, all TCP hosts sending traffic will slow down the rate at which they send traffic.
* They will all then increase the rate at which they send traffic, which rapidly leads to more congestion, dropped packets, and the process repeats again. 

This effectively leads to waves of globally synchronized TCP-hosts underutilizing and then congesting the network all at once (in sync, hence the name TCP global sync).




SOLUTION:

* A solution to prevent tail drop and TCP global sync is RED (Random Early Detection).
* When the amount of traffi









































































































