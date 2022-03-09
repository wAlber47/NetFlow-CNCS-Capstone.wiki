**This is the main page for hosting the documentation that we have from our second sprint's deliverables.**
***
## Preparation
In order to actually run the attacks against our environment, we needed yet another system to the network. To accomplish this, we added a Kali Virtual Machine, `kali-capstone`. This will run on my Main PC, with the following settings:

| Memory |   Processors  | Hard Disk Size |     Network Adapter     |
|:------:|:-------------:|:--------------:|:-----------------------:|
|  4 GB  | 2 Total Cores |      20 GB     | Bridged (192.168.1.200) |

This machine being on the network should allow Mason to remotely connect as well and leverage attacks on his own. 

The setup for this machine followed the defaults, the reason that we chose Kali was due to the amount of tools that come pre-installed and ready to go on this Linux distribution. This will allow us to easily leverage our attacks; SSH Connections, Brute Force (newly added), and Denial of Service. Hopefully all of these attacks should go smoothly, but if one doesn't work out the way we hope then we hope that utilizing three of them suffices for the project.

Overall, this sprint will consist of us leveraging the attacks two times each. The first time will be testing it to see how it works and **if** it works. Once it is confirmed to be working we will then run it again while collecting NetFlow on the environment to see how the data looks in Kibana. These two phases should play out in a fashion very similar to us being the threat actors, then us being the threat hunters. 

## Leveraging Attacks 
### SSH Compromise
Certainly the easiest of the attacks that we have planned on our network. Here, we will gain access to the network through a basic SSH connection, this will consist of us both successfully and unsuccessfully attempting to connect. Any network should be alerting on SSH connections, especially those which result in repeated unsuccessful connections.
#### Attacking the Network

_Simulating an attack with known credentials_ **(Successful Connection)**<br/>
![image](https://user-images.githubusercontent.com/31737046/156898482-1f80278f-7d69-47c9-881f-ab2bd6554caf.png)

_Simulating an attack with unknown credentials_ **(Unsuccessful Connection)**<br/>
![image](https://user-images.githubusercontent.com/31737046/156898568-98694e70-5c4e-4c8c-a546-7acd26bf761a.png)

#### Threat Hunting
🚧 🔥 🚧 Issues 🚧 🔥 🚧 
***
### Brute Force 
In a similar fashion to the SSH Compromise, however this will involve us attempting to gain access through a dictionary attack of the vulnerable box. 
#### Attacking the Network
_Initiating and completing the Brute Force Attack using Hydra_ **(Successful)**<br/>
![image](https://user-images.githubusercontent.com/31737046/156900004-7517e727-9087-4d56-981f-c5d429b72ca0.png)

#### Threat Hunting
🚧 🔥 🚧 Issues 🚧 🔥 🚧 
***
### Denial of Service (DoS)
By using a commercial or open source tool, we will attempt to slow or take down the web server. 
#### Attacking the Network
In our efforts to DoS the vulnerable web server, we attempted to use two tools during the initial attacks. They are both open-source network testers which can be used to simulate the effects of a DoS attack as we are doing here.

_GoldenEye DoS Attack_ **(Claims Success, but Site Never Crashes)**<br/>
![image](https://user-images.githubusercontent.com/31737046/156903428-907302a2-0419-45fa-aa8e-1d1923bb69b2.png)

_Low Orbit Ion Cannon Attack_ **(Claims Success, but Site Never Crashes)**<br/>
![image](https://user-images.githubusercontent.com/31737046/156903442-19d7a803-fef0-4d68-a519-8ca549270701.png)

Although with these the sites never crashed, they should still serve their purpose. Over 4,000,000 logs were sent by Low Orbit Ion Cannon and GoldenEye sent over 200,000. It should still show up in our ELK Stack no matter if the site/server/service crashes or not.

#### Threat Hunting
🚧 🔥 🚧 Issues 🚧 🔥 🚧 
*** 
## Issues and Mitigations
The threat hunting period of this project led us into a lot of unforeseen issues that may force us to pivot our project slightly or require new hardware to be implemented. The following is a short explanation of the issues that we've been tackling in the past week of the sprint.

![image](https://user-images.githubusercontent.com/31737046/156937365-3c93da7d-d4cd-4f66-a080-25f4b7ca6555.png)

Above is the diagram of our environment. As previously explained, our goal is to send malicious traffic from the Kali machine to the vulnerable server. However, since the NetFlow is being generated on the router, the desired traffic never passes through that device and the NetFlow is never generated. We first noticed this after completing the first stage of our attacks and beginning to locate the desired traffic. When we noticed nothing was populating in the NetFlow logs, we ran it in debug mode to confirm what we thought. 

After a little trial and error we began troubleshooting the issue. Our first step involved us modifying the environment to look as follows:

![image](https://user-images.githubusercontent.com/31737046/156937574-27dd206f-d7a6-45a9-b718-1d890628d84d.png)

Since our original idea to generate NetFlow on the switch didn't pan out, we decided to remove this aspect from the environment. We hoped that this would fix the issue as it forces the traffic to travel through the router. However, this was not the case, we ran our Brute Force attack, which should generate a lot of logs and at the very least one NetFlow session. All we saw in the logs was traffic being sent to the Kali machine, there were no flows which listed Kali as the sender. 

At this point we were very confused and weren't quite sure where to proceed to. Our troubleshooting then had us comparing softflowd, (our NetFlow generation program), to sFlow and the real NetFlow available on Cisco routers. One of the biggest differences we found is that softflowd and sFlow sometimes have trouble collecting packets whereas NetFlow is the most reliable of the three. 

We firmly believe that this is our issue, and that leads us to a few solutions that we've thought of that can help get the project back on track.

##### Acquire NetFlow Compatible Hardware
If we were able to utilize a switch with NetFlow capabilities then we believe that we could generate NetFlow at that level and it would pick up our required information.

##### Packet Tracer Implementation
From initial research, it seems like Packet Tracer has the ability to run and generate NetFlow, while this would require a slight shift in scope, we could implement this in a larger environment. Another possibility includes finding a way to generate the same data and export it in a way. 

##### Wireshark Data
This program also includes the ability to view Data as NetFlow, however we're not sure if it allows us to collect NetFlow or just view data in the Wireshark. After some research we think that we can use Wireshark to generate the NetFlow with some tweaks but we're not sure if that would solve the overarching problem. 

#### Layer 3 Boundary
- pi on apache - plug in and give separate subnet
#### pfSense Softflowd
#### fully virtual