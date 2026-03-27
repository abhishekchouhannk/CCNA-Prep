#### **Security Fundamentals:**

* Key Security Concepts
* Common Attacks
* Passwords/MFA (Multi Factor Authentication)
* Authentication, Authorization, Accounting (AAA)
* Security Program Elements





###### **Why SECURITY?**



###### CIA TRIAD: 

* Confidentiality:

&#x09;1. Only Authorized users should be able to access data.

&#x09;2. Some information/data is public and can be accessed by anyone, some is secret

&#x09;and should only be accessed by specific people.

* Integrity:

&#x09;1. Data should not be tampered with (modified) by unauthorized users.

&#x09;2. Data should be correct and authentic.

* Availability:

&#x09;1. The network/systems should be operational and accessible to authorized users.



Attackers can threaten the confidentiality, integrity and availability of an enterprise's systems and information.





VULNERABILITY, EXPLOIT, THREAT, MITIGATION:

* A Vulnerability is any potential weakness that can compromise the CIA of a system/info. A potential weakness isn't a problem on its own.
* An exploit is something that can potentially be used to exploit the vulnerability.

&#x20;  Something that can potentially be used as an exploit isn't a problem on it's own.

* A threat is the potential of a VULNERABILITY to be EXPLOITED.

&#x09;A hacker exploiting a vulnerability in your system is a threat.

* A Mitigation technique is something that can protect against threats.

&#x09;Should be implemented everywhere a vulnerability can be exploited: client devices, 	servers, switches, routes, firewalls, etc.



NOTE: NO SYSTEM IS PERFECTLY SECURE, THERE IS NO PERFECTLY SECURE SYSTEM!



### 

### **COMMON ATTACKS:**



LIST:

1. DoS (Denial of Service) 
2. Spoofing Attacks
3. Reflection/Amplification Attacks
4. Man-in-the-Middle Attacks
5. Reconnaissance Attacks
6. Malware
7. Social Engineering Attacks
8. Password-Related Attacks





###### **DoS (Denial of Service):**



* DoS attacks threaten the availability of a system.
* One common DoS attack is the TCP SYN flood
* An attacker floods the target with TCP SYN messages where the server starts sends SYN-ACK messages as response to the initial SYNs but never receives ACK messages back.

  * This fills up its current TCP connections table waiting for the connections to complete or be acknowledge making it impossible for legitimate TCP connections to form with the target.
  * The unacknowledged connections are obviously removed after a timeout however the attacker keeps sending these SYN messages keeping the target's TCP connection table occupied.

NOTE: The above is a very basic DoS attack and will usually result in the Target blocking this particular device. A more powerful version of this attack is the DDoS 


**DISTRIBUTED DENIAL of SERVICE (DDOS):**
---

* Many target computers or clients try to perform DoS thus the target would not know which computers are trying to mess with the network.



###### **Reflection/Amplification Attacks**: 

Basically, Attacker spoofs the victim’s IP and sends requests to reflectors (say a DNS Server, or NTP server), which then send legitimate (though unsolicited and unasked for) responses to the victim. If those responses are larger than the requests, it becomes an amplification attack, increasing the DoS impact.



###### **Man-in-the-Middle Attacks:** 

* E.G. ARP Spoofing or ARP Poisoning
* Say, a device (the victim) sends an ARP request (which is Broadcast). This will be heard by all devices in the broadcast domain.
* An attacker is also present, which hears the request, and then waits for a time for the actual owner of the IP address (in the ARP request) to send its MAC Layer 2 address back to the sender (our victim)
* But the attacker also follows with another ARP reply, with its own destination MAC in the ARP reply frame.
* This overwrites the legitimate IP address - MAC address entry in the ARP table of the requester to the IP address - MAC address (of the attacker)
* This way all future communications are sent to the attacker, which could then see and forward it to the actual sender (but modify them before sending)
* THIS ARP Poisoning can also be done with the actual destination HOST, where the MITM attack is fully in effect.
* And thus, both the sender and the receiver send their messsages to each other but through the attacker first, which then forwards the messages to the destination they were actually meant for.



This targets the confidentiality and integrity of the CIA triad concept. 





**Reconnaissance Attacks:**



\---- NOT A WHOLE LOT OF INFO, and NOT EVEN AN ATTACK RATHER COLLECTING PUBLICLY ACCESSIBLE INFO -----------



##### **Malware:**

Malware (Malicious Software) refers to a variety of harmful programs that can infect a computer.



* Viruses: Infect other software (a 'host program'). The virus spreads as the software is shared by users. Typically they corrupt or modify files on the target computer.
* Worms: Do not require a host program. They are standalone malware and they are able to spread on their own, without user interaction. The spread of worms can congest the network, but the 'payload' of a worm can cause additional harm to target devices.
* Trojan Horses: Harmful software that is disguised as legitimate software. They are spread through user interaction such as opening email attachments, or downloading a file from the Internet.



###### **SOCIAL ENGINEERING ATTACKS:**



* Social engineering attacks target the most vulnerable part of any system - people!
* They involve psychological manipulation to make the target reveal confidential information or perform some action.



* Phishing typically involves fraudulent emails that appear to come from a legitimate business (Amazon, bank, credit card company, etc) and contain links to a fraudulent website that seems legitimate. 



* **Spear Phishing - Targeting a specific pool of people (a company's employees)**
* **Whaling - Targeting high-worth or high-profile people**
* **Vishing (voice Phishing)**
* **Smishing (SMS Phishing)**
* **Watering Hole - Using trusted sites (and placing a malicious link on them) to fool users**
* **Tailgating - involves entering restricted, secured areas by simply walking in behind an authorized person.** 

&#x09;**Often, people will hold open the door for someone to be polite, but not realize they are not authorized to be in there.**





**- AAA (triple-A) stands for Authentication, Authorization, and Accounting.**

**- It is a framework for controlling and monitor users of a computer system (ie. a network).**



**- Authentication is the process of verifying a user's identity.**

&#x20; **→ logging in = authentication**



**- Authorization is the process of granting the user the appropriate access and permissions.**

&#x20; **→ granting the user access to some files/services, restricting access to other files/services = authorization**



**- Accounting is the process of recording the user's activities on the system.**

&#x20; **→ logging when a user makes a change to a file = accounting**



**- Enterprises typically use a AAA server to provide AAA services.**

&#x20; **→ ISE (Identity Services Engine) is Cisco's AAA server.**



**- AAA servers usually support the following two AAA protocols:**

&#x20; **→ RADIUS: an open standard protocol. Uses UDP ports 1812 and 1813.**

&#x20; **→ TACACS+: A Cisco propriety protocol. Uses TCP port 49.**









































































