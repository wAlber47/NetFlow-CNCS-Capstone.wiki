**This is the main page for hosting the documentation that we have from our second milestone's deliverables.**
***
## Network Configuration
![image](https://user-images.githubusercontent.com/31737046/141690033-557562cf-7ff1-41eb-a533-b9bc07e1b98d.png)

## New Switch Configuration
After talking with Adam about our issues with the Cisco switch and it's lack of ability to generate NetFlow, we received a new **Juniper EX4200** that could be configured within our environment.

![image](https://user-images.githubusercontent.com/31737046/141654699-0d43d6b5-5eb8-4ea3-acc8-1b23effe670e.png)

Setting up this device on the network and completing the initial configuration was really simple, as the only new thing to become familiar with was the command line interface and it's differences from Cisco IOS.

Upon further research we concluded that this switch is not compatible with Netflow, it is geared towards another program named SFlow. It seems that the only Juniper models that would work with NetFlow would the MX models. Although we do have NetFlow up and successfully running on the router. We will either have to choose whether to just use the logs that we get from the router, or incorporate SFlow into the ELK Stack.

## Remote Access
To allow remote access to the network, we set up a new Google account and downloaded Chrome Remote desktop onto the laptop. This allows for SSH and RDP into other systems, as well as the ability to connect to the switch through the management port.

## ELK Setup
In the last milestone, we had trouble setting up the ELK stack on the Raspberry Pi due to a lack of memory on the device. Now the issues are coming from installing the services that ELK needs to function on a Windows machine. The dependencies that are required seem to not work for us, it could be due to the laptop being old or us configuring something wrong. Due to this, we are now attempting to run the ELK Stack on a Virtual Machine that is being run on the laptop.

Right off the bat we were faced with some new issues, Kibana and Logstash both ran without much issue. However, Elasticsearch continuous killed itself with status code nine. While doing some initial research, it seemed to be an arbitrary error message, but after spending a lot of time researching, we discovered it was due to the amount of RAM we were allocating to the server. We attempting to max out of amount of RAM we could give to our Virtual Machine, but it didn't make any difference when trying to start the service. There were times where the service would start initially but drastically slow down the machine before killing the process after a few minutes. 

Due to this, we moved back to trying to fix the issues that popped up when trying to configure the ELK stack on Windows. After spending time and figuring out the issues with ELK on Windows, we successfully had it up and running. 

![image](https://user-images.githubusercontent.com/31737046/141688998-4d420446-3002-408d-9b40-1155ad6fad3d.png)

Above we have the ELK dashboard, and below is the information regarding our Elasticsearch instance.

![image](https://user-images.githubusercontent.com/31737046/141689008-dd1bffc6-2ea3-4a71-b845-7625702fb04a.png)

## Sending Logs
For our first batch of NetFlow logs, we will be generating logs by doing a variety of things like:
- Watching Videos
- Streaming Music
- Browsing to Websites

All of these things should generate a good amount of logs that we can use to look into the basics of the logs within Kibana. These logs will also only be taken from the LAN of our router, done by utilizing the interface flag within `softflowd`. 

Here we can see the logs uploaded to ELK's dashboards:

![image](https://user-images.githubusercontent.com/31737046/141700670-05d4e98e-43d2-47f3-8a88-5707b7dba94c.png)

## Apache Server
Very simple setup, website hosted on the Raspberry Pi, (`192.168.1.50`). Right now just holds a very simple HTML site, will expand later to hold a exploitable site of sorts.

