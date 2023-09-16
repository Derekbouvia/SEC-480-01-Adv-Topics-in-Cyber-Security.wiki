# Lab 3.1 Single Port Tunneling
## For some reason you cannot communicate directly with a service that is running on a target.  This can occur when.
* The service is bound to an interface you cannot communicate with (like 127.0.0.1)
* The service is inaccessible due to firewalls (firewalld) or other filtering devices (a vyos or pfsense firewall).  It is possible that you have access to another target that can access the intended victim.
You just don't happen to have access to msfconsole or some of the kali built in tunneling and proxy tools.

## Scenario 1, the Forward Tunnel 
* Our first scenario involves a target based web server listening only to localhost.  We do have SSH access as a limited user to that host but cannot browse directly to the vulnerable web service.

* We will use an SSH forward tunnel to make this happen.
## SSH to rocky
* Create a traditional SSH session with rocky using your cyber.local credentials.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/5.png)
