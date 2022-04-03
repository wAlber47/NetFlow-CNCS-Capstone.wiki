# Fixing Issues
First thing that needs to be done this sprint involves fixing all the issues that we encountered in our last set of objectives. This mainly involves troubleshooting the fact that our malicious packets aren't being picked up by our NetFlow logger. After a meeting, we established the following steps that we can take to troubleshoot:

* Place the Vulnerable Web Server on a Raspberry Pi as opposed to it being a Virtual Machine.
* Separate this Web Server on a different subnet than that of the Kali Machine that will be leveraging attacks.
* Look into issues with Softflowd, (our current NetFlow generator), and find a different solution.

We hope that the first two bullets will solve our issue but we are also aware that further troubleshooting may be required.

## Troubleshooting #1: Raspberry Pi Configuration
Using the 3B Pi that we originally were utilizing to host the ELK Stack, (which failed due to lack of memory), we installed a RaspianOS Lite distribution that would host the web server. After configuring the HTML content the same way we had the original server configured. To start at least, we had this server's IP Address as `192.168.1.15`, which is the same as the original. We wanted to see if just creating the physical device effected the Softflowd program at all before seeing if the different subnet affects the logs.

After configuring the web server we now had a web server that looks like this:

![image](https://user-images.githubusercontent.com/31737046/161432312-bbeb3df5-46d0-4647-8bc9-71e488871b20.png)

From here we began testing the attacks against the network once again to see if they were fixed. In order to successful do this we tried to limit the amount of other traffic being generated so that we wouldn't miss any important logs.

### SSH Compromise
**Successful Attacks?** Yes ✅ 

![image](https://user-images.githubusercontent.com/31737046/161432762-748157db-cc6b-409c-b20e-74a9f8716cf3.png)
![image](https://user-images.githubusercontent.com/31737046/161432817-320e4c35-5e97-42aa-b902-8aa57c27e947.png)

**Generated Logs?** No ❌ 

![image](https://user-images.githubusercontent.com/31737046/161433236-53989738-e672-47eb-b822-7c63407f6947.png)

### Brute Force
**Successful Attacks?** Yes ✅ 

![image](https://user-images.githubusercontent.com/31737046/161433625-02631bbc-ab67-45ca-950e-1be4714e0e11.png)

**Generated Logs?** No ❌ 

![image](https://user-images.githubusercontent.com/31737046/161433800-f1b5a445-827b-441a-b610-de30e2138639.png)

### DoS (Denial of Service)
**Successful Attacks?** Yes ✅ 

![image](https://user-images.githubusercontent.com/31737046/161443814-331859b4-7d3d-44cf-a94a-6c81d17a83f1.png)

**Generated Logs?** No ❌

![image](https://user-images.githubusercontent.com/31737046/161443842-026f8cb4-4003-43d3-b2c7-d92e5387067a.png)

## Troubleshooting #2: Subnetting
After just setting the Web Server up on a Raspberry Pi, we saw no changes to the logs that were coming in and out of the network. From here, our next step is to place the web server on a separate subnet to see if that changes things. Our thought is that the logs are not being generated because the flows are not crossing a layer-3 boundary.

### SSH Compromise
We know the attacks work, so there is no need to provide proof of this. 
**Generated Logs?** No ❌ 
![image](https://user-images.githubusercontent.com/31737046/161444211-a73225f9-0bac-4fd0-b591-ccdac695a5c3.png)

### Brute Force
**Generated Logs?** No ❌ 
We know the attacks work, so there is no need to provide proof of this. 
![image](https://user-images.githubusercontent.com/31737046/161444249-81c46776-ee86-4d3e-b875-739f341bc10e.png)

### DoS (Denial of Service)
We know the attacks work, so there is no need to provide proof of this. 

**Generated Logs?** No ❌
![image](https://user-images.githubusercontent.com/31737046/161444272-d94762ff-8824-4721-b704-026820491cde.png)

## Troubleshooting #3: Packet Tracer Proof of Concept
At this point, we want to make sure that our issue isn't stemming from the Softflowd program that we are using on our router. In order to do this, we figured the best way would be to utilize Cisco Packet Tracer as it has NetFlow support on the hardware within it. Initially, our model looked like this and we were able to generate the NetFlow traffic:

**Packet Tracer Layout**

![image](https://user-images.githubusercontent.com/31737046/161445022-0271c8c7-0cc1-455f-9e3d-c47a33805cdf.png)

**NetFlow Data**

![image](https://user-images.githubusercontent.com/31737046/161445057-6fad3027-a8cc-4310-a1f6-11f8b3d32e59.png)

## Further Steps: 

We will continue to troubleshoot the issues that we are having with the physical devices but as the project end is approaching we need to figure out a way to get this to work. One option we talked about was committing to the packet tracer route and generate flows using that. Or possibly seeing if we can generate the flows in packet tracer and the exporting them to the ELK stack so that our work with the physical devices is not in vain.