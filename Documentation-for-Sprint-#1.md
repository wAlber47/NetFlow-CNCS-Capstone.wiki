**This is the main page for hosting the documentation that we have from our first sprint's deliverables.**

# Researching Attack Types
These three attacks are the ones that we've established as being possible viable to detect via NetFlow.
***

### Denial of Service (DoS)
One of the most simplistic cyber security attacks, this attack is meant to shut down a machine or network by flooding it with traffic. This is normally done by sending information from a variety of sources, however it can be done from a single source. If a threat actor is looking to perform this, they normally use a botnet to execute the attack. One of the largest issues with DoS attacks is the fact that there isn't too much that administrators can do in order to prevent DoS attacks. There are a few things that administrators can do, however if threat actors want to perform a DoS attack on your network then there is not too much that can be done.

#### NetFlow Viability
Obviously with this attack, NetFlow should detect a large amount of traffic coming in from a variety of different sources. From our initial research, we've found some [sources](https://www.netflowlogic.com/wp-content/uploads/2018/05/NetFlow-based_DDoS_Detection_Solution_Guide_2.5.1.pdf) outlining how to utilize NetFlow to detect and alert for DoS attacks. Whether we execute this attack on a low scale from a single source, use multiple sources, or even possible utilize a BotNet, we see no scenario where NetFlow would not detect this kind of attack. 

#### Possible DDoS Simulator 
When trying to find a DDoS Simulator I searched for a significant amount of time. I mostly found services that require payment or a subscription. I eventually came across a couple open-source simulators on github and I skimmed through them to make sure that they would work. I eventually singled it down to one that I think will work. DDOSIM is the simulator that we chose to take into this next sprint. It appears to operate on layer 7, which is perfect because we are trying to DDoS a web server. The majority of the code is shell code which should work for our purposes. Although I can't access the wiki, however it seems pretty self-explanatory

***

### Man in the Middle
Another fairly basic attack, the MiTM attack focuses on a threat actor placing themselves in the middle of two communicating computers. Many times this attack is just used to eavesdrop on communications, although it can be used to steal various items like credentials, information, or to send information from the attacker's machine to the victims machine. This is straightforward in many circumstances. For example, an attacker within the reception range of an unencrypted Wi-Fi access point could insert themselves as a man-in-the-middle.

#### NetFlow Viability
We aren't entirely sure how this would work with NetFlow, however we would imagine that a MiTM attack would result in all, (or almost the flows), being sent from the same IP address. This could work well with our alerts that we could create but we also worry that this may result in a lot of false positive alerts to be sent. Due to the fact that there could be limited situations where flows are being sent from only one address.

###### Not entirely sure about the viability of this, however we would like to get some experience with it due to the interesting nature of the attack.

***

### SSH Compromise
Detecting unapproved remote connections is fairly crucial to securing any network. Threat actors who are trying to compromise a network should not be allowed access to any aspects of the network. If unwarranted connections are being made, then it is crucial that administrators are alerted to them and begin to fix the issues.

#### NetFlow Viability
One of the key aspects that NetFlow detects is the port number of a flow, meaning that our alerts could easily detect this and send notifications about any and all SSH connections. One interesting piece could be trying to create alerts that only alert on specific connections, like when a new IP Address initiates a connection, or when any connections are made outside of specific hours.

***

Overall, we believe that these three attacks allow us to do the following:

* Configure out server/network to be vulnerable to these types of attacks.
* Test these attacks by performing them on our own.
* Most importantly, creating alerts that notify us of attacks that are going on within the network.

# Configuring the Vulnerable Server
For this, we created a basic Apache website that we can then use to leverage attacks against. This was created on our local network, and for now is hosted on a Virtual Machine as we were running into issues with the Raspberry Pi and simply decided to scrap it for now.

This machine also has been secured using techniques that we have learned up until now.

In addition this, we have another virtual machine created with DVWA configured. This is in case one of our attacks doesn't work out as we hope and need to pivot to a different attack method.

# Tools & Software
Includes some of the tools that we've found that may help us in accomplishing our project goals.

### Possible DDoS Simulator 
When trying to find a DDoS Simulator I searched for a significant amount of time. I mostly found services that require payment or a subscription. I eventually came across a couple open-source simulators on GitHub and I skimmed through them to make sure that they would work. I eventually singled it down to one that I think will work. DDOSIM is the simulator that we chose to take into this next sprint. It appears to operate on layer 7, which is perfect because we are trying to DDoS a web server. The majority of the code is shell code which should work for our purposes. Although I can't access the wiki, however it seems pretty self-explanatory

### Possible WiFi Network
Due to the lack of a WiFi network within our environment, the MiTM attack will have to be emulated as if an attacker already has physical access to the environment. With this in mind NetFlow will most likely look for a large amount of packets from different services all coming from the same IP Address, as if someone is sniffing packets on the network. 