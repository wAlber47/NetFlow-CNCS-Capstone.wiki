**This is the main page for hosting the documentation that we have from our first milestone's deliverables.**
***
## GNS3
When first creating the idea for our project, our thought was to use GNS3. This is at it's base a network software emulator. It can use a combination of virtual and real devices, but at the end of the day, we struggled a little bit to use this software and ran into issues with it commonly. We figured it would be a better use of our time to focus on utilizing physical technology rather than trying to learn how to use a new technology. 

## Physical Devices
With GNS3 out of the way, we talked through what devices we think we would need to implement our design. After talking with Adam as well, we focused on a **Cisco 3750G** switch and a **Ubiquiti Edge-Router X**. In addition to these devices, we will be using two **Raspberry Pi's**, (to start). The first will be used to host our **ELK stack**, and the second will be used later down the line to host a vulnerable **web application**. In order to generate the necessary logs, the infrastructure will host all of my apartment's personal computers.

With all that implemented, our network configuration would look something like this:

![image](https://user-images.githubusercontent.com/31737046/136672649-5a3ed60b-d174-4008-a88b-d0d42897fe4f.png)

In person, it looks something like this:

##### Ubiquiti Router Setup
![image](https://user-images.githubusercontent.com/31737046/137228425-61ada46a-074f-4d29-b1ed-39da7dd48747.png)
##### Cisco Switch Setup (without all PC's connected)
![image](https://user-images.githubusercontent.com/31737046/137228451-e6af5759-87c6-411e-8db5-0b35752a9fd2.png)

## Cisco Configuration
For this, we used the basic configuration and didn't do much on the backend in order to get the network up and running at it's base. 

However, after spending a lot of time attempting to get NetFlow running on this device. We stumbled across an forum that stated that NetFlow was not supported on this device. There are many links within our [resources](https://github.com/wAlber47/NetFlow-CNCS-Capstone/wiki/References) page that specify this. 

**This `flow monitor <monitor-name>` should be the first step in gathering NetFlow.**

![image](https://user-images.githubusercontent.com/31737046/136674406-0863bac0-6745-45e3-aa2b-b88ad30d6f9d.png)

Our plan moving forward with this is to meet with Adam and either acquire a new switch, or continue forward with just the Ubiquiti router generating NetFlow. In my opinion, the later seems like a better option in my opinion as the Ubiquiti router seems to generating plenty of logs on it's own. We're also fairly certain that many of the logs that would be gathered would be very similar if not the same.

## Ubiquiti Configuration
After going through the basic routing wizard and getting the network running. We used `softflowd` to generate NetFlow logs on this system. It was a fairly straightforward process that involved just simply installing the package and running a few commands. 

The first thing that needed to be done was to add Debian Packages to the EdgeRouter. In order to do this, we entered **configuration mode** and inserted these commands:
```
set system package repository stretch components 'main contrib non-free' 
set system package repository stretch distribution stretch
set system package repository stretch url http://http.us.debian.org/debian
commit ; save
sudo apt-get install updates
```
This allows us to utilize the networking features on this device while SSH'ing into it, among other things. We needed to implement this in order to install the `softflowd` package. 

We installed `softflowd` with `sudo apt-get install softflowd`, then set the parameters with `sudo vi /etc/default/softflowd`. Once we got to this step, configuring this machine to send generate NetFlow logs was just about reading through the [man page](http://manpages.ubuntu.com/manpages/bionic/man8/softflowd.8.html) and figuring out the flags to use. Although it will change once the ELK stack is configured, our configuration file looked like this when first starting out:

![image](https://user-images.githubusercontent.com/31737046/136673638-ce2221ca-d904-4d19-880a-13d01cbd7334.png)

From here, `softflowd` can be run through a few methods that we figured out. The first it just through debug mode, which spits out the logs as fast as they come in. This can be useful, but you can also remove debug mode and have `softflowd` run in the background. We hope that a little bit down the line we can use this method to quietly send the NetFlow logs to our ELK stack.

#### Output of the `sudo /etc/init.d/softflowd restart` command with the debug flag in the configuration file.
![image](https://user-images.githubusercontent.com/31737046/136673291-f5eb60a0-ba80-4fae-a508-a97275027b7d.png)

#### Output of the `sudo /etc/init.d/softflowd restart` + `sudo softflowctl dump-flows` command without the debug flag in the configuration file.
![image](https://user-images.githubusercontent.com/31737046/136673162-bfb1db1b-a809-46ab-acb1-05f5e2fdaa24.png)

#### Output of the `sudo /etc/init.d/softflowd restart` + `sudo softflowctl statistics` command, (must be run while `softflowd` is running without the debug flag).
![image](https://user-images.githubusercontent.com/31737046/136673823-0f6f4fb0-b432-4aef-b385-6bab291fac72.png)

## ELK Configuration

#### Raspberry Pi
As stated earlier, hosting an ELK stack on a Raspberry Pi isn't something that we're entirely sure you can do, but this section of the document will host our attempted configuration. After doing some brief research, it seems like most Raspberry Pi models do not have enough RAM in order to host an ELK stack. Even after seeing this, we continued to try to implement the stack. If it doesn't work we may have to implement a Virtual Machine or a new hosted system that can run the service. 

First thing to do with the Pi was to get an Operating System loaded onto the SD Card. We chose to work with **Raspbian Buster**. It is a very basic Raspberry OS, the version we downloaded was the Lite version, meaning we only had command line access.

After booting up for the first time and configuring SSH access, (and a few other things), with `sudo raspi-config`. We could now connected headlessly into the machine allowing for easy access in the future.

We spent some time working through a lot of other error messages that we were receiving, once we got to this one:

![image](https://user-images.githubusercontent.com/31737046/137147712-ef7a0ee1-1190-48f9-aee1-ae6a7e9aa54c.png)

The `status=127` error symbolizes an "Out of Memory" error. Meaning that our original thoughts when attempting this were true. 

With this problem in our way, we are going to scrap the ELK stack on a Raspberry Pi idea, and boot up a Virtual Machine that will run and contain our ELK stack within a new hosted system. One that ideally has more than 1GB of RAM. 

#### Laptop
After talking briefly, we've decided that while the Raspberry Pi's will still be used later, for this stage we will host the ELK Stack on a Virtual Machine running on an old laptop that I possess. 

By loading an ISO onto VMWare player and using a bridged connection, we can set this up as if it was a device on the network. 

## Field Analysis
As stated in our objectives, we want to look into the data that NetFlow provides in order to specify which pieces will be the most important in the later stages of our project. This table breaks down the basic information that the service provides:
| Data                   | Description                                                                                                              |
|------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Source IP Address      | Where the packets are sent from                                                                                          |
| Destination IP Address | Where the packets are going                                                                                              |
| Source Port            | What port the packets are sent from                                                                                      |
| Destination Port       | What port the packets are going to                                                                                       |
| Protocol Number        | Represents the packet type, chart found [here](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml) |
| Size                   | The size, in bytes, of the packet                                                                                        |

Obviously, from these the destination and sources will all be important, as we will be able to tell which protocols are being used as well as which hosts are performing activity on the network.