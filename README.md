# SOC-SIEM-Homelab

## Project Overview
This SOC home lab is designed to closely simulate an enterprise environment in which attacking and defensive techniques can be practiced.
While this lab is quite extensive as it contains a lot of configuration requirements, in this write-up I've decided to focus on the key security features including Threat Detection, Endpoint Detection & Response,.

This lab consists of 6 virtual machines (VMs) being hosted on PromoxVE :
1. OPNsense (Firewall/Routing)
2. Wazuh (XDR & SIEM)
3. Windows Server 2022 (AD DS + DNS + File & Storage)
4. Windows 11 client (Victim Machine)
5. Ubuntu Client ( Acts as jumpbox for MGMT network devices)
6. Parrot Security OS (Attacker Machine)

### PREPARATION

We first have to prepare our environment to perform the scenarios. We go about this by:
- Installing and setting up our  Wazuh SIEM tool, this will be handling our log ingestion and analysis.
- Here we see that we have successfully installed Wazuh and operational.

![[Pasted image 20260306224602.png|931]]

Next we will be installing the Wazuh agent on out windows endpoint we wish to monitor, but first I'm going to also windows System Monitor (Sysmon). Sysmon is a Windows system service and device driver that, once installed on a system, remains resident across system reboots to monitor and log system activity to the Windows event log. It provides detailed information about process creations, network connections, and changes to file creation time. We install Sysmon to enrich our logs by providing more detailed information .


We installed Sysmon and ensure it's running:

![[Pasted image 20260306231251.png]]


We then installed the Wazuh Agent on our Windows Client Endpoint:

![[Pasted image 20260306231425.png]]


Here we ensure that the agent is running:

![[Pasted image 20260306231543.png]]


Next we check Wazuh to ensure that the endpoint was enrolled and the logs are being transferred successfully:

![[Pasted image 20260306235750.png|1178]]

![[Pasted image 20260307000202.png|1180]]


### DETECTION & ANALYSIS

Now that our tools are setup we will move forward with simulating an attack scenario to test if our tools detect the suspicious activity.

Here a payload called Backdoor.exe was created to perform a Command and Control (C&C) attack.

![[Pasted image 20260307002311.png]]

Once the payload was created we copied the payload to a share location to make this simulation a bit easier:

![[Pasted image 20260307002539.png]]

![[Pasted image 20260307003003.png]]

We have also disabled our Windows Client firewall and protection services to allow for the attack scenario to go a bit smoother:
![[Pasted image 20260307003525.png]]


![[Pasted image 20260307003559.png]]

Now from our windows client we navigate to the web share and download the payload file. This is to simulate the victim unknowingly downloading a malicious file:
![[Pasted image 20260307003632.png]]
