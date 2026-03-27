## **NAT (Network Address Translation):**

* IPv4 doesn't provide enough addresses for all devices that need an IP address in the modern world.
* Three main short-term solutions:

&#x09;1. CIDR

&#x09;2. Private IPv4 addresses

&#x09;3. NAT

* RFC 1918 specifies the following IPv4 address ranges as private.

&#x09;1. 10.0.0.0/8 (10.0.0.0 to 10.255.255.255) --------CLASS A

&#x09;2. 172.16.0.0/12 (172.16.0.0 to 172.31.255.255) ----CLASS B

&#x09;3. 192.168.0.0/16 (192.168.0.0 to 192.168.255.255) ---- CLASS C

* Network Address Translation (NAT) is used to modify the source and/or destination IP addresses of packets.
* There are various reasons to use NAT, but the most common reason is to allow hosts with private IP addresses to communicate with other hosts over the internet.



###### **STATIC (Source) NAT:**

* STATIC NAT involves statically configuring one-to-one mappings of private IP addresses to public IP addresses.
* An inside local IP address is mapped to an inside global IP address.

&#x09;- Inside Local - The IP address of the inside host, from the perspective of the local

&#x09;network. \* the IP address actually configured on the inside host, usually a private add.

&#x09;- Inside Global - The IP address of the inside host, from the perspective of outside 	hosts. \* the IP address of the inside host after NAT, usually a public address.

* STATIC NAT allows devices with private IP addresses to communicate over the Internet. However, because it requires a one-to-one IP address mapping, it doesn't really help preserve IP addresses. (You could just configure that public IP address on the host itself instead of translating every time).



COMMANDS TO CONFIGURE STATIC NAT:

* *int g0/1*
* \*ip nat inside (\*These two commands go together and define the 'inside' interface(s) connected to the internal network)



* *int g0/0*
* *ip nat outside* (Define the 'outside' interface(s) connected to the external network.



* *ip nat inside source static 192.168.0.167 100.0.0.1* (configure the one-to-one ip address mappings. ip nat inside source static inside-local-ip inside-global-ip)
* *ip nat inside source static 192.168.0.168 100.0.0.2* (so basically 192.168.0.168 was mapped to 100.0.0.2)



* *show ip nat translations* (show command to see the inside local to inside global, inside local, outside local, and outside global)
* *clear ip nat translation \** (use it to clear all nat translations added to the NAT table) (only clears the dynamically added NAT translations not manually (static) configured)



In an IP address any number after the : (say 192.168.1.4:55, then 55 is the port number)



* *show ip nat statistics* (shows the total active translations, peak translations: x (where x is the highest number of entries that have been in the NAT table).



## 

## **DYNAMIC NAT:**

Dynamic Network Address Translation



* In dynamic NAT, the router dynamically maps inside local addresses to inside global addresses as needed.
* An ACL is used to identify which traffic should be translated. 

  * (ACLs can be used to block or allow what traffic to forward)
  * But it can also be used to identify which traffic is what
  * If the source IP is permitted by the ACL, the source IP will be translated.
  * If the source IP is denied by the ACL, the source IP will not be TRANSLATED, \* the traffic will be dropped.
* A NAT pool is used to define the available inside global addresses.
* Although they are dynamically assigned, the mappings are still one-to-one (one inside local IP address per inside global IP address).
* If there aren't enough inside global IP addresses available (= all are currently being used), it is called 'NAT pool exhaustion'.

  * If a packet from another inside host arrives and needs NAT but there are no available addresses, the router will drop the packet.
  * The host will be unable to access outside networks until one of the global IP addresses become available.
  * DYNAMIC NAT entries will time out automatically if not used, or you can clear them manually.



**COMMANDS:**

* *int g0/1*
* *ip nat inside*



* *int g0/0*
* *ip nat outside*



* *access-list 1 permit 192.168.0.0 0.0.0.255* (standard ACL entry)



* *ip nat pool pool\_name 100.0.0.0 100.0.0.255 prefix-length 24* (instead of prefix-length, you can also use netmask 255.255.255.0 command)



* *ip nat inside source list acl\_name\_or\_number pool pool\_name*



## **DYNAMIC PAT:**

PORT ADDRESS TRANSLATION

* PAT (aka NAT overload) translates both the IP address and the port number (if necessary)
* By using a unique port number, for each communication flow, a single public IP address can be used by many different internal hosts. (port numbers go up to 16 bits so 65536 total values)
* The router will keep track of what inside local address is using which inside global address and port.



SO basically say (let the IP address and port number being used by device A and B be 192.168.0.167:54321 and 192.168.0.168.:54322 respectively), both devices are using the same Ephemeral port number and there are no more public IP addresses available (NAT overload),


The internet router (one forwarding inside traffic to outside networks over the internet) will assign the same public IP address to both the devices (say 100.0.0.1 but change the port number for one of the inside-local IP addresses, for e.g. 192.168.0.167:54321 to 100.0.0.1:54321 and 192.168.0.168:54321 to 100.0.0.1:54322). This way, when the hosts receive a response back, the router can see the different port numbers in the replies to know what inside IP address (192.168.0.167 for 54321 and 192.168.0.168 for 54322) to transfer the reply back to.



###### **PAT CONFIGURATION (using Pools):**

* *int g0/1*
* *ip nat inside*



* *int g0/0*
* *ip nat outside*



* *access-list acl\_number permit 192.168.0.0 0.0.0.255*



* *ip nat pool pool\_name lowest-ip highest-ip prefix-length (length)* (or use *netmask a.b.c.d.* instead of *prefix-length x)*

*NOTE:* The lowest-ip to highest-ip is the pool of public IP addresses (allotted to a company) here.



* *ip nat inside source list acl\_number pool pool\_name overload* 



NOTE: Basically, only the overload keyword is added at the end to enable DYNAMIC PAT incase of NAT overload and the router starts to translate port addresses so that two devices may share a single public IP address.





###### **PAT Configuration (Using Interface):**

* *int g0/1*
* *ip nat inside*



* *ip g0/0*
* *ip nat outside*



* *access-list acl\_number permit 192.168.0.0 0.0.0.255*



* *ip nat inside source list acl\_number interface int-id overload*

NOTE: This means that the inside hosts will use the public address configured on the outside interface. 

So, really only one public IP address is shared by the inside hosts. 

MANY inside local Addresses to ONE public IP address (MANY to ONE).









































































