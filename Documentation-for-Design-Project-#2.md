**This is the main page for hosting the documentation that we have from our second milestone's deliverables.**
***
## New Switch Configuration
After talking with Adam about our issues with the Cisco switch and it's lack of ability to generate NetFlow, we received a new **Juniper EX4200** that could be configured within our environment.
![image](https://user-images.githubusercontent.com/31737046/141654699-0d43d6b5-5eb8-4ea3-acc8-1b23effe670e.png)
Setting up this device on the network and completing the initial configuration was really simple, as the only new thing to become familiar with was the command line interface and it's differences from Cisco IOS.

Upon further research we concluded that this switch is not compatible with Netflow, it is geared towards another program named SFlow. It seems that the only Juniper models that would work with NetFlow would the MX models. Although we do have NetFlow up and successfully running on the router. We will either have to choose whether to just use the logs that we get from the router, or incorporate SFlow into the ELK Stack.

## Remote Access
To allow remote access to the network, we set up a new Google account and downloaded Chrome Remote desktop onto the laptop. This allows for SSH and RDP into other systems, as well as the ability to connect to the switch through the management port.

## ELK Setup
In the last milestone, we had trouble setting up the ELK stack on the Raspberry Pi due to a lack of memory on the device. Now the issues are coming from installing the services that ELK needs to function on a Windows machine. The dependencies that are required seem to not work for us, it could be due to the laptop being old or us configuring something wrong. Due to this, we are now attempting to run the ELK Stack on a Virtual Machine that is being run on the laptop.

