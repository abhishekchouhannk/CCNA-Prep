### **PORT SECURITY:**



* Port Security is a security feature of Cisco Switches.
* It allows you to control which source MAC address(es) are allowed to enter the switchport.
* If an unauthorized source MAC address enters the port, an action will be taken.

  * The default action is to place the interface in an 'err-disabled' state.



* When port security is enabled on an interface with the default settings, one MAC address is allowed.

  * You can configure the allowed MAC address manually.
  * If not configured manually, the switch will allow the first source MAC address that enters the interface.



* You can change the maximum number of MAC addresses allowed.





**WHY PORT SECURITY?**

* Port Security allows network admins to control which devices are allowed to access the network.
* However, MAC address spoofing is a simple task. It is easy to configure a device to send frames with a different source MAC address.
* Rather than manually specifying the MAC addresses allowed on each port, port security's ability to limit the number of MAC addresses allowed on an interface is more useful



* Limiting the number of MAC addresses on an interface can protect against attacks like DHCP starvation where the switch's MAC address table can also become full due to such an attack.



##### **ENABLING PORT-SECURITY:**



**COMMANDS:**

* *int g0/1*

&#x09;*switchport port-security*

COMMAND REJECTED: GigabitEthernet0/1 is a dynamic port 



If the above happens, that means the port is in dynamic configuration mode 

(DTP, maybe switchport mode dynamic auto or switchport mode dynamic desirable)



For port-security to be enabled, it must be statically configured as ACCESS or TRUNK.



* *do show int g0/1 switchport* (use this command to check the status of the switchport and see the current configuration modes)



* ***switchport mode access (or trunk)***
* *switchport port-security* (should work now)



ANOTHER IMPORTANT COMMAND:

* *show port-security interface g0/1*

Output:

&#x09;Port Security: Enabled

&#x09;Port Status  : Secure-up

&#x09;Violation Mode: Shutdown

&#x09;Aging Time : 0 mins

&#x09;Aging Type: Absolute

&#x09;SecureStatic Address Aging: Disabled

&#x09;Last Source Address:Vlan : 0000.0000.0000:0 (switch has not received any mac addresses yet, so the last source address and the vlan is 0)

&#x09;Security Violation Count: 0 (means no violations have occurred yet)





RE-ENABLING the err-disabled port-secured switchport, however first make sure to disconnect the unauthorized device

* **int g0/1**

&#x09;*shutdown*

&#x09;*no shutdown*



RE-ENABLING an err-disabled interface with err-disabled recovery

* *show errdisable recovery* (disabled for all reasons by default), we can enable it with a default timer of 5 minutes for 'port-security' violation/reason



* *errdisable recovery cause psecure-violation*
* *errdisable recovery interval 180* (to change default recovery time of 300 seconds or 5 mins to 3 mins)



* *show errdisable* recovery (will now display interfaces that will be enabled at the next timeout) 



**NOTE: ErrDisable Recovery is useless if you don't remove the device that caused the interface to enter the err-disabled state! OR WORSE, the unauthorized device's MAC could become the new authorized device if the authorized MAC (on the port) was not manually configured and the switch is dynamically letting only one MAC on the interface.**





* *switchport port-security mac-address <MAC-address>* (to manually configure what MAC address to allow on the port)





#### **VIOLATION MODES:**



* There are 3 different violation modes that determine what the switch will do if an unauthorized frame enters an interface configured with port security.



1. Shutdown (Totally shutdown and stop any traffic from passing if something wrong happens)

&#x09;- Effectively shuts down the port by placing it in an err-disabled state.

&#x09;- Generates a Syslog and/or SNMP messages when the interface is disabled.

&#x09;- The violation counter is set to 1 when the interface is disabled.

2\. Restrict (Discard and Inform that Unauthorized frames were received)

&#x09;- The switch discards traffic from unauthorized MAC addresses.

&#x09;- The interface is NOT disabled.

&#x09;- Generates a Syslog and/or SNMP message each time an unauthorized MAC is detected.

&#x09;- The violation counter is incremented by 1 for each unauthorized frame.

3\. Protect (Silent ignoring and no informing that port has received unauthorized frames)

&#x09;- The switch discards traffic from unauthorized MAC addresses.

&#x09;- The interface is NOT disabled.

&#x09;- It does NOT generate Syslog/SNMP messages for unauthorized traffic.

&#x09;- It does NOT increment the violation counter.



**Violation Mode: Restrict -**

* *switchport port-security*
* *switchport port-security mac-address mac-address-number*
* *switchport port-security violation restrict* (change the violation mode from shutdown to restrict)



* *show port-security interface g0/1*



**Violation Mode: Protect -**

* *switchport port-security*
* *switchport port-security mac-address mac-address-number*
* *switchport port-security violation protect* 



In the protect mode, it will not display any Syslog/SNMP messages or even increment the Security Violation Count, it just silently drops unauthorized traffic without telling anything about what is going on.



##### **SECURE MAC ADDRESS AGING:**



* By default secure MAC addresses will not 'age out' (Aging Time: 0 mins)

  * *(switchport port-security aging time minutes)*
* The default aging type is Absolute:

  * Absolute: After the secure MAC address is learned, the aging timer starts and the MAC is removed after the timer expires, even if the switch continues receiving frames from that source MAC address (basically a lease or time given to let this device with this secure MAC to utilize this port, after which the MAC has to be re-learned and the 'lease extended)
  * Inactivity: After the secure MAC address is learned, the aging timer starts but is reset every time a frame from that source MAC address is received on the interface. 



* AGING type/timer is configured with 

  * *switchport port-security aging type* {*absolute | inactivity}*
  * *switchport port-security aging time minutes*



* Secure Static MAC aging (addresses configured with *switchport port-security mac-address x.x.x.x)* is disabled by default.

  * Can be enabled by 
  * *switchport port-security aging static* (this will enable aging for all static/sticky addresses as well)
* (This way both static, and dynamically learned mac addresses both age out)



LAST IMPORTANT COMMAND:
- *show port-security* (shows overview of all port-security enabled interfaces)





#### **STICKY SECURE MAC ADDRESSES:**



* 'Sticky' Secure MAC address learning can be enabled with the following command:

  * *switchport port-security mac-address sticky*



* When enabled, dynamically-learned secure MAC addresses will be added to the running config like this:

  * *switchport port-security mac-address sticky mac-address-number*
* The 'sticky' secure MAC addresses will never age out unless SecureStatic Address aging is on.

  * Also, they are saved in the running-config and these addresses will be lost on reload if they are saved to the startup-config to make them truly permanent



* When you issue the *switchport port-security mac-address sticky* command, all current dynamically-learned secure MAC addresses will be converted to sticky secure MACs
* If the *no switchport port-security mac-address sticky* command is issued, all current sticky secure MACs will be converted to regular dynamically-learned secure MACs.





PROPER EXAMPLE OF STICKY SECURE MACs configuration:

* *switchport port-security*
* *switchport port-security mac-address sticky*
* *do show running-config interface g0/1*





Secure MAC addresses will be added to the MAC address table like any other MAC address.

&#x09;- Sticky and Static secure MACs will have a type of STATIC

&#x09;- Dynamically-learned secure MACs will have a type of DYNAMIC

&#x09;- Can view all secure MACs with *show mac address-table secure* 























































