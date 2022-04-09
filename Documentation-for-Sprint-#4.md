# Fixing Previous Issues
Our first focus in this Sprint needs to be the successful capture and viewing of the malicious activity. This problem has been ongoing since the second Sprint and we have not found an applicable solution. This will involve a lot of troubleshooting as to why our NetFlow logger isn't picking up the traffic. We have already tried a variety of things including:

* Placing the Vulnerable Web Server on a Raspberry Pi as opposed to it being a Virtual Machine.
* Separating this Web Server and moving it to a different subnet than that of the Kali Machine that will be leveraging attacks.

However this work arounds did not result in the successful capture of malicious flows. After a meeting with Adam he gave us new solutions to try including:

* 
* 