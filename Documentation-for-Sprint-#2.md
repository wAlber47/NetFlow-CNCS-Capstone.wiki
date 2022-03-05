**This is the main page for hosting the documentation that we have from our second sprint's deliverables.**
***
## Preparation
In order to actually run the attacks against our environment, we needed yet another system to the network. To accomplish this, we added a Kali Virtual Machine, `kali-capstone`. This will run on my Main PC, with the following settings:

| Memory |   Processors  | Hard Disk Size |     Network Adapter     |
|:------:|:-------------:|:--------------:|:-----------------------:|
|  4 GB  | 2 Total Cores |      20 GB     | Bridged (192.168.1.200) |

This machine being on the network should allow Mason to remotely connect as well and leverage attacks on his own. 

The setup for this machine followed the defaults, the reason that we chose Kali was due to the amount of tools that come pre-installed and ready to go on this Linux distribution. This will allow us to easily leverage our attacks; SSH Connections, Brute Force (newly added), Denial of Service, and Man in the Middle. Hopefully all of these attacks should go smoothly, but if one doesn't work out the way we hope then we hope that utilizing three of them suffices for the project.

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
### Man in the Middle (MiTM)
The most challenging of the attacks, here we will simulate an attacker that has gained physical access to the network and is placing themselves in the middle of network traffic.
#### Attacking the Network

#### Threat Hunting
🚧 🔥 🚧 Issues 🚧 🔥 🚧 
***
## Issues and Mitigations
