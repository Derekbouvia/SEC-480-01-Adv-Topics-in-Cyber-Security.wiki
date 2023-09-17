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
* Create some html content (1) and run the python web server on an arbitrary high port(2).  If it is taken, take another in the 8000-9000 range.

* Attempt to access the webpage (3) This should faile.  Despite the python web server listening on 0.0.0.0.  This is because of the rocky linux default firewall configuration.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/6.png)
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/7.png)

## Forward Tunnel
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/8.png)

* On Kali, Invoke an additional SSH session, using the syntax below.  Replace the 8111 with the port your python web server is listening on.

 - N means don't execute a remote command
 - L binds kali local address 0.0.0.0 port 9111 to remote address 10.0.17.200 port 8111 (change this to yours)
* The ssh server does not have to be the same system as the target but could be an intermediary between attacker and target.. 
# Deliverable 1.  Observe the screenshot below, be sure to pick a different remote port for your python web server and bind to that port using your ssh command.  Provide a screenshot similar to the one below.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/9.png)
## Scenario 2, the Reverse Tunnel
* Let's say you don't have direct ssh access to the target but rather you have an interactive console like a reverse shell that you acquired during the process of landing a foothold on the target.  Maybe the target doesn't have ssh services running at all.  We can still use the ssh client on the target to create a tunneling condition with the target.  In this case Kali would be the ssh server.  Great care needs to be taken so that your target doesn't actually reach over and exploit you.

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/11.png)
* Step 1.  Let's replicate that limited shell scenario from a traditional ssh session with rocky.
1. determine your IP on kali (10.0.17.0/24)
2. create a netcat listener on kali
3. invoke a bash reverse shell on rocky
4. catch the shell on kali (this simulates our limited non/ssh shell)
# Deliverable 2.  Provide a screenshot similar to the one below that shows the invocation and catching of the reverse shell.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/12.png)
* Step 2.  Create a limited user on kali without a password.  The only way to ssh will be via public key.

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/13.png)
* Step 3.  Create a keypair on the target without interactive prompts
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/14.png)![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/15.png)
* Step 4.  Transfer the public key to the throwaway user's authorized_keys file.  You will need to apply permissions to the .ssh folder and the authorized_keys file.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/16.png)
# Deliverable 3.  Provide a screenshot similar to the one below that shows the ssh reverse tunnel from rocky to kali being invoked (1) and the evidence of a successful curl through the tunnel (2).
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/Deliv3.png)