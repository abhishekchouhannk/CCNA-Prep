* The purpose of QoS is to give certain kinds of network traffic priority over others during congestion.
* There are many ways to identify traffic. Some examples:

&#x09;1. An ACL. Traffic which is permitted by the ACL will be given certain treatment, other traffic 	will not.

&#x09;2. NBAR (Network Based Application Recognition) performs a deep packet inspection, looking 	beyond the Layer 3 and Layer 4 information up to Layer 7 to identify the specific kind of 		traffic.

* In Layer 2 and Layer 3 headers there are specific fields used for this purpose.

&#x09;1. The PCP (Priority Code Point) field of the 802.1Q tag (in the Ethernet Header of tagged frames) can be used to identify high/low priority traffic.

&#x09;- Only when there is a dot1q tag!
2. DSCP (Differentiated Services Code Point) in the IPv4 Header.





##### **PCP/CoS (Class of Service):**

* The PCP (3 bits) is part of the TCI (Tag Control Information) sharing 2 bytes with DEI (1bit) and VID (12 bits). The 802.1q tag total has 2 bytes (TPID) and 2 bytes for TCI.
* PCP is also known as Class of Service (CoS). Its use is defined by 802.1p.
* 3 bits = 8 possible values (2^3 = 8)



ALL VALUES:
0 - Best Effort (default)  - means there is no guarantee that data is delivered or that it meets any QoS	standard. This is regular-traffic, not high-priority.

1 - Background

2 - Excellent Effort

3 - Critical Applications

4 - Video

5 - Voice

6 - Internetwork Control

7 - Network Control



NOTE: IP phones 'mark' call signaling traffic (ringing/notification) used to establish calls as PCP3 (Critical Applications). They MARK the actual voice traffic as PCP5 (Voice).





PCP is only found in dot1q header, so it can only be used in the following connections:

1. trunk links
2. Access links with voice VLAN



##### **IPv4 ToS Byte:**

* The DSCP (Differentiated Services Code Point - 6 bits) and ECN (Explicit Congestion Notification - 	2 bits) together make up this byte (8bits).
* The ToS old byte was IPP (IP precendence) field (3 bits) and the remaining 5 bits were used for other 	cases but they weren't really used.
* Tos Byte Current is DSCP and ECN.



* The standard IPP markings were similar to PCP:

  * 6 and 7 are reserved for 'network control' traffic (i.e. OSPF messages between routers)
  * 5 = interactive voice
  * 4 = video
  * 3 = voice signaling
  * 0 = best effort
  * with 6 and 7 reserved, 6 possible values remained.
  * Although 6 are sufficient for many networks, the QoS requirements of some networks demand more flexibility. That is where DSCP comes in with 64 possible values for 'marking' priority of traffic.



RFC 2474 (1998) defines the DSCP field, and other 'DiffServ' RFCs elaborate on its use.

* With IPP updated to DSCP, new standard markings had to be decided upon (like the 8 markings in PCP and IPP (old ToS)



Here are the values to be CRAMMED:

* Default Forwarding (DF) - best effort traffic
* Expedited Forwarding (EF) - Low loss/latency/jitter traffic (usually voice)
* Assured Forwarding (AF) - A set of 12 standard values
* Class Selector (CS) - A set of 8 standard values, provides backward compability with IPP (old ToS)





###### **DF (Default Forwarding):** 

* DF is used for best-effort traffic.
* The DSCP marking for DF is 0 (000000 for the 6 bits of DSCP).



###### **EF (Expedited Forwarding):**

* EF is used for traffic that requires low loss/latency/jitter like Voice.

The DSCP marking for EF is 46 (101110, is how the DSCP bits look for this one)



###### **AF (Assured Forwarding):**

* AF defines four traffic classes. All packets in a class have the same priority.
* Within each class, there are there levels of drop precedence.

  * **Higher drop precedence = more likely to drop the packet during congestion.**
* So if we have the 6 bits of DSCP, the first 3 bits are the Class, and the next 2 are for drop precedence. The last bit in this case is always 0 for some reason.





* An example, 0 0 1 | 0 1 | 0     (first 3 bits for the class, next 2 bits for precendence)
* Since, both are 1 and 1, this is AF11 (checking each block individually), but if we calculate normally from right to left all the way, this tells us that this is DSCP 10.



* Another example, 0 0 1 | 1 0 | 0
* This is AF12 and DSCP12 as well



* Another one, 0 1 0 | 1 1 | 0
* This is AF23 and DSCP22



* ANOTHER, 0 1 1 | 1 0 | 0  (for AF take the individual blocks and calculate their values except 0)
* This is AF32, and DSCP28	       (for DSCP, calculate the binary value of the whole 6 bit no.)



* ANOTHER, 1 0 0 | 1 1 | 0
* This is AF43, and DSCP38



Within AF, the class or the drop precedence bits cannot all be 0, and the higher the number the higher the packet to likely be dropped. Traffic class 4 is the highest priority and 1 is the lowest.



###### **CS (Class Selector):**

* Defines eight values for backward compability with IPP.
* The three bits that were added for DSCP are set to 0, and the original IPP bits are used to make 8 values.
* So basically the last three bits of DSCP are 0, and the first 3 bits function as IPP (the old ToS)



* IPP  0 1  2  3  4  5  6  7 
* CS   0 1  2  3  4  5  6  7
* DSCP 0 8 16 24 32 40 48 56





#### **RFC 4954 Document Recommendations:**

* Voice Traffic: EF
* Interactive Video: AF4x
* Streaming Video: AF3x
* High Priority Data: AF2x
* Best Effort: DF



#### **Trust Boundaries:**

* The trust boundary of a network defines where devices trust/don't trust the QoS markings of received messages.
* If the markings are trusted, the device will forward the message without changing the markings.
* If the markings aren't trusted, the device will change the markings according to the configured policy.



IMPORTANT

* If an IP phone is connected to the switchport, it is recommended to move the trust boundary to the IP phones. 
* This is done via configuration on the switchport connected to the IP phone.





##### **Queuing/Congestion Management:**

* When a network device receives traffic at a faster rate than it can forward the traffic out of the appropriate interface, packets are placed in that interface's queue as they wait to be forwarded.
* When the queue becomes full, packets that don't fit in the queue are dropped (tail drop).
* RED and WRED drop packets early to avoid tail drop.



* An essential part of QoS is the use of multiple queues.

  * This is where classification plays a role. The device can match traffic based on various factors (for example the DSCP marking in the IP header) and then place it in the appropriate queue.
* However, the device is only able to forward one frame out of an interface at once, so a scheduler is used to decide which queue traffic is forwarded from next.

  * Prioritization allows the scheduler to give certain queues more priority than others.



IMPORTANT PARTS:

* A common scheduling method is weighted round-robin.

  * round-robin: packets are taken from each queue in order, cyclically.
  * weighted: more data is taken from high priority queues each time the scheduler reaches that queue
* **CBWFQ (Class-Based Weighted Fair Queuing):** Popular method of scheduling, using a weighted-round robin scheduler while guaranteed minimum amount of bandwidth, round-robin can add delay and jitter because even the higher priority queues have to wait their turn in the scheduler.
* **LLQ (Low Latency Queuing):** Designates one (or more) queues as strict priority queues.

  * This means that if there is traffic in the queue, the schedular will always take the next packet from that queue until it is empty.
  * However, it has downside of potentially starving other queues if there is always traffic in the designated strict priority queue.
  * POLICING, can control the amount of traffic allowed in the strict priority queue so that it can't take all of the link's bandwidth.



#### **SHAPING AND POLICING:**

* Traffic shaping and policing are both used to control the rate of traffic.
* SHAPING buffers traffic in a queue if the traffic rate goes over the configured rate.
* Policing drops traffic if the traffic rate goes over the configured rate.

  * 'Burst' traffic over the configured rate is allowed for a short period of time.
  * This accommodates data applications which typically are 'bursty' in nature. Instead of a constant stream of data, they send data in bursts.
  * The amount of burst traffic allowed is configurable.
* In both cases, classification can be used to allow for different areas for different kinds of traffic.





































