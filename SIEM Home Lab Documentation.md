# SOC-SIEM-Homelab

## Project Overview
This SOC home lab is designed to closely simulate an enterprise environment in which attacking and defensive techniques can be practiced.
While this lab is quite extensive as it contains quite a few configuration requirements, in this write-up I've decided to focus on the key security features including Threat Detection, Endpoint Detection & Response,.

This lab consists of 6 virtual machines (VMs) being hosted on PromoxVE :
1. OPNsense (Firewall/Routing)
2. Wazuh (XDR & SIEM)
3. Windows Server 2022 (AD DS + DNS + File & Storage)
4. Windows 11 client (Victim Machine)
5. Ubuntu Client ( Acts as jumpbox for MGMT network devices)
6. Parrot Security OS (Attacker Machine)
<br>

<img width="2420" height="1360" alt="image" src="https://github.com/user-attachments/assets/73b905f1-f856-4ab1-941f-62febf04fab3" />


#### PREPARATION

We first have to prepare our environment to perform the scenarios. We go about this by:
- Installing and setting up our  Wazuh SIEM tool, this will be handling our log ingestion and analysis.
- The installation was done performed on an Ubuntu host using the all in one install script from Wazuh installation guide.
- Here we see that we have successfully installed Wazuh and operational.
<br>

<img width="1666" height="867" alt="image" src="https://github.com/user-attachments/assets/556c2c7e-4861-40ae-bd16-cc7ed162cfe2" />
<br>
<br>
<br>

Next we will be installing the Wazuh agent on out windows endpoint we wish to monitor, but first I'm going to also windows System Monitor (Sysmon). Sysmon is a Windows system service and device driver that, once installed on a system, remains resident across system reboots to monitor and log system activity to the Windows event log.<br>
It provides detailed information about process creations, network connections, and changes to file creation time. We install Sysmon to enrich our logs by providing more detailed information .

<br>

- We installed Sysmon and ensure it's running:

<img width="479" height="122" alt="image" src="https://github.com/user-attachments/assets/db6fbd36-6f97-43e8-ac87-b2516bb63345" />
<br>
<br>
<br>

- We then installed the Wazuh Agent on our Windows Client Endpoint:

<img width="937" height="220" alt="image" src="https://github.com/user-attachments/assets/e2af5f05-437e-4f0b-93f9-ce592aa26610" />
<br>
<br>
<br>

- Here we check services to ensure that the agent is running:

<img width="1071" height="307" alt="image" src="https://github.com/user-attachments/assets/6fece188-3580-41a0-a236-df5cf81ed958" />
<br>
<br>
<br>

- Next we check Wazuh to ensure that the endpoint was enrolled and the logs are being transferred successfully:

<img width="1660" height="269" alt="image" src="https://github.com/user-attachments/assets/25f09703-98ac-4ab7-981a-6793a459c00e" />

<br>
<br>
<br>
<img width="1326" height="804" alt="image" src="https://github.com/user-attachments/assets/0232fb4d-cbef-405a-85ae-1004b99c06e7" />
<br>
<br>
<br>

- We have also disabled our Windows Client firewall and protection services to allow for the attack scenario to go a bit smoother:
<img width="1081" height="631" alt="image" src="https://github.com/user-attachments/assets/d9a7a8cf-b112-419e-b71c-9a6327dd656b" />

<br>
<br>
<br>

<img width="1058" height="631" alt="image" src="https://github.com/user-attachments/assets/16f14888-cdd4-474e-96f3-271fc61185d4" />



#### DETECTION & ANALYSIS

Now that our tools are setup we will move forward with simulating an attack scenario to test if our tools detect the suspicious activity.
<br>
- Here we create a payload called Backdoor.exe to perform a Command and Control (C&C) attack:

<img width="1286" height="334" alt="image" src="https://github.com/user-attachments/assets/5c009061-ed7c-4d09-8923-00a6688017cf" />
<br>
<br>
<br>

- Once the payload was created we copied the payload to a share location to make this simulation a bit easier:

<img width="592" height="189" alt="image" src="https://github.com/user-attachments/assets/996f586e-eb69-4fbf-8a77-15f48bfb872d" />


<img width="670" height="634" alt="image" src="https://github.com/user-attachments/assets/9b70a9c9-040f-49e9-a5d8-078d5cbac5d6" />
<br>
<br>
<br>

- Now from our windows client we navigate to the web share and download the payload file. This is to simulate the victim unknowingly downloading a malicious file:
<img width="1081" height="609" alt="image" src="https://github.com/user-attachments/assets/5c0cf2f9-8873-4512-874a-ad5e1452343f" />
<br>
<br>
<br>

Once the victim clicks and executes the downloaded backdoor file you can see that we now gained access to the users machine:

