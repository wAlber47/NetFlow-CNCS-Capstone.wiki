In our final sprint, we will attempt to troubleshoot the issues that we continue to face in our project and reach a solid ending for our project's deliverables. Hopefully, we will end the project having malicious NetFlow logs generated and be able to view them within our Kibana dashboards. At this stage in the project it is unknown whether we will have the time to integrate an alerting system, however we will see how much time is left when the logs are generated within Kibana.

## Ubiquiti NetFlow
Moving away from Softflowd, we've set up the integrated NetFlow generator on the Ubiquiti Router. Below are the configuration steps that we took to accomplish this. 

### Configuration
1. SSH into Router and enter configuration mode.
2. Enter the following commands:
```
set system flow-accounting interface <interface>
set system flow-accounting netflow version 9
set system flow-accounting netflow sampling-rate 128
set system flow-accounting netflow server <elk-ip> port <elk-port>
commit
save
exit
```
3. You can then use `tcpdump` to view the NetFlow traffic.

### Logs
Logs appeared the same in fashion that they did from Softflowd. The difference between the two services that we noticed was just how many logs/flows the Ubiquiti NetFlow service created. In about a 15 minute capture of NetFlow traffic, over a million logs were generated. Not sure if this is intended to be happening or an internal issue with our environment. 

Due to this large amount of traffic, we ran into an issue with the Router crashing and having to reboot. This completely stopped the traffic from being sent to the ELK Stack. Most likely due to the limited amount of resources that the router has to work with. 

Below is how the logs appear through this service:
![image](https://user-images.githubusercontent.com/31737046/164995492-06b1706b-ebf6-4dc5-857f-57f53b7baeb3.png)

## Kibana
The logs in Kibana flow into the stack and look the exact same way as the Softflowd logs. 

![image](https://user-images.githubusercontent.com/31737046/164996079-f5b50ba8-34cf-4bb5-a1e9-9e60aac23fe7.png)

Here, we can see that the traffic from the desired devices is coming through. `192.168.1.200` is the Kali Virtual Machine serving as the threat actor. Previously, there wasn't traffic from this address coming in on our logs. Although it's unable to see yet if the traffic from our attacks is coming through and generating activity, having this is a good first step.

We also spent some time working with the Kibana Visualizations system, as neither of us had worked with it before and we wanted to get some experience under our belt. In our week or so spent on this we watched walkthroughs online and read some documentation/guides for the setup. Overall we created a few  visualizations that we added to our dashboard.

![image](https://user-images.githubusercontent.com/31737046/164996301-e5d08bf2-cdba-4e18-ab6e-0d123fa9a645.png)

These two visualizations 

## Malicious Logs
