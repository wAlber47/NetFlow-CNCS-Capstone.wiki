## Fixing Issues
First thing that needs to be done this sprint involves fixing all the issues that we encountered in our last set of objectives. This mainly involves troubleshooting the fact that our malicious packets aren't being picked up by our NetFlow logger. After a meeting, we established the following steps that we can take to troubleshoot:

* Place the Vulnerable Web Server on a Raspberry Pi as opposed to it being a Virtual Machine.
* Separate this Web Server on a different Subnet than that of the Kali Machine that will be leveraging attacks.
* Look into issues with Softflowd, (our current NetFlow generator), and find a different solution.

We hope that the first two bullets will solve our issue but we are also aware that further troubleshooting may be required.

### Raspberry Pi
