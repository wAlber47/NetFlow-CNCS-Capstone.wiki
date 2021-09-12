![image](https://user-images.githubusercontent.com/31737046/133003132-a87c8584-50d3-4b70-886b-d5de077289b5.png)


***
**Cisco Router**
Generating the Netflow Logs
***
**VyOS Router**
Connect out of the LAN
***
**PFSense Router**
Used for the Firewall
***
**Connect VM's to Network**
Windows 10 VM, VM's to Create Monitoring System, Apache Server
***
**GNS3 Virtual Routers**
https://w7cloud.com/gns3-supported-routers-ios/
***
**Kibana**
Used to create Visualizations
***
**Elasticsearch**
Takes logs from the Computer and sends them to Logstash
***
**Logstash**
Parses for information, sends to Kibana
***
**Graylog**
https://docs.graylog.org/en/4.1/pages/architecture.html#minimum-setup
***
**Splunk**
https://workplus.splunk.com/universities
***
**Connections to Apache Server**
HTTP Server hosting basic HTML Website
***
**Packet Information**
Figure out what is important from NetFlow and what isn't useful
***
**NetFlow vs. Normal**
Could run a Wireshark capture and compare what data is and isn't getting
***
**Scrape out Data**
Only look at NetFlow data to see if it is possible to run a NetFlow only monitoring system
***
**Figure out what Actions do in NetFlow**
See what actions have what logs in NetFlow
***
**Alerts**
Alerting on possible attacks that we see below
***
**Email**
Alerting through an email system
***
**Webhooks**
Sending these alerts through a discord bot, (if possible).
***
**DDOS**
Basic Denial of Service attack, would test by flooding network with packets
***
**Brute Force**
Test for brute force log in attempts on a priviledged account
***
**Backdoors**
Place a backdoor somewhere within the network to see if NetFlow is able to see it
***
**Lateral Movement**
Move laterally from one system to another, which may require a more in depth network layout
***
**Scans**
NMAP scans on the network
