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


## Troubleshooting #2: Subnetting
