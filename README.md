# Active Directory SOC Automation Lab
*Guided by MyDFIR's Active Directory Project series*

## Objective
The goal of this project was to build a fully functional Active Directory environment in the cloud, ingest Windows security logs into Splunk, detect unauthorized logins, and automate security responses using Shuffle. This project simulates a realistic SOC workflow from start to finish. It includes building the infrastructure, configuring a domain controller, forwarding logs to Splunk, creating alert logic for suspicious authentication activity, and orchestrating automated responses such as Slack alerts and disabling compromised accounts.

This hands-on build helped me strengthen my understanding of enterprise environments, Windows authentication telemetry, SIEM alerting, and SOAR automation.

## Skills Learned
- Deploying Windows Server and Linux infrastructure in a cloud environment
- Configuring Active Directory, joining hosts to a domain, and managing identities
- Installing and configuring Splunk Enterprise and the Splunk Universal Forwarder
- Parsing and filtering Windows authentication logs, including EventCode 4624
- Creating SIEM alerts for unauthorized RDP logins
- Building automated workflows using Shuffle to send Slack notifications and disable AD accounts
- Troubleshooting connectivity, firewall rules, DNS issues, and system services
- Understanding how SOAR platforms tie together SIEM events and response actions

## Tools Used
- Vultr Cloud for hosting all virtual machines
- Windows Server 2022 for the domain controller and Windows test machine
- Ubuntu Server as the Splunk Enterprise host
- Active Directory Domain Services
- Splunk Enterprise 9.4 and Splunk Universal Forwarder
- Splunk Add-on for Microsoft Windows
- Shuffle SOAR for automation
- Slack for alerting and SOC notifications

## Steps
### Planning and Logical Diagram
I started the project by watching the first video in the MyDFIR series and creating the logical diagram for my environment. I chose Vultr as the cloud provider and planned to use three VMs.
  - IR-ADDC01: Windows Server domain controller
  - vultr-guest: Windows client for testing logons
  - IR-Splunk: Ubuntu server running Splunk Enterprise

I drew out the private network and the flow of telemetry between machines.

<img width="1582" height="548" alt="Logical Network Diagram" src="https://github.com/user-attachments/assets/727ed79c-b570-4bcb-a694-2796ea52c7d0" />

> Ref 1: Logical Network Diagram

### Creating the VMs and Fixing Networking
I then created the three machines on Vultr and set up a VPC to give them private IP addresses. I also configured firewall rules so that only my public IP could access SSH and RDP.

Once everything was created, I tested connectivity between hosts.

<img width="709" height="213" alt="image" src="https://github.com/user-attachments/assets/5c97781e-dcd7-4e59-b5d7-2ec33bab1361" />

> Ref 2: Ping errors between machines

This is where I hit my first major issue. Pinging between machines gave me Destination Host Unreachable. After checking the Windows machines, I found that their network adapters were still set to obtain an IP automatically, and the private IPs from the VPC were not applied. 

<img width="397" height="260" alt="Screenshot 2025-12-02 184016" src="https://github.com/user-attachments/assets/75f2e858-b1fb-4bbf-9424-3d7146a52052" />

> Ref 3: Setting static IPs from the VPC

<img width="576" height="226" alt="Screenshot 2025-12-02 184220" src="https://github.com/user-attachments/assets/6d090083-b7a1-4cbf-8ff4-41bd522ad9de" />

> Ref 4: Successful connectivity between machines

I manually set the static IPs from the VPC on each Windows NIC and connectivity started working immediately.

### Active Directory Setup and Domain Join
Next, I installed Active Directory Domain Services on IR-ADDC01 and promoted it to a domain controller. I created a new forest called IR.local and added a test user named Jenny Smith (JSmith) with a weak password so I could generate authentication events later.

When I tried to join the vultr-guest machine to the domain, I got an error. After looking into the network settings, I noticed the Preferred DNS Server field was empty. I filled it with the IP of the domain controller and tried again. The domain join succeeded this time.

After rebooting the client, I logged in as JSmith. I also tried an RDP connection but got a permissions error. 

<img width="374" height="329" alt="Screenshot 2025-12-02 185217" src="https://github.com/user-attachments/assets/8244f224-97e2-4abe-b867-fa9990e9192a" />

> Ref 5: Adding user JSmith under RDP settings

I resolved this by adding JSmith under the Remote Desktop settings on the Windows client.

### Splunk Setup and Telemetry Ingestion
I installed Splunk on the Ubuntu server and tried to access it from my local machine. Initially I got Server error. I checked firewall rules, UFW settings, and Splunk status. Everything looked correct. Eventually I found that Splunk 9 and later use HTTPS by default on port 8443, not HTTP on 8000. When I tried https I was able to log in.

Inside Splunk I configured a new index called ir-ad and enabled receiving on port 9997. I also installed the Splunk Add-on for Microsoft Windows.

Then I moved to the two Windows machines and installed the Splunk Universal Forwarder on each one. Inside the forwarder path I copied the default inputs.conf into the local directory and added the following:
```ini
[WinEventLog://Security]
index = ir-ad
disabled = false
```
I changed the SplunkForwarder service to log on as Local System Account and restarted it. At first I did not see any events in Splunk, so I allowed TCP port 9997 through UFW on the Ubuntu server. Right after that, telemetry started coming in.

<img width="973" height="857" alt="Screenshot 2025-12-02 190134" src="https://github.com/user-attachments/assets/5a336332-8871-400c-97cc-f22ed7a8e69f" />

> Ref 6: Logs being received into Splunk

I repeated the exact process on the domain controller and soon had logs from both machines arriving in Splunk.

Next, I wanted to detect unauthorized successful logins. Windows uses EventCode 4624 for successful authentication, and Logon Types 7 and 10 are relevant for this project. I also filtered out logons that originated from my real public IP.

My detection search was:
```ini
index=ir-ad EventCode=4624 (Logon_Type=7 OR Logon_Type=10) Source_Network_Address=* Source_Network_Address!="-" Source_Network_Address!=69.*
```
To clean the results I used:
```pgsql
| stats count by _time ComputerName Source_Network_Address user Logon_Type
```
I saved the alert as IR-Unauthorized-Successful-Login-RDP.

To generate telemetry I temporarily opened my firewall to allow RDP from anywhere. Using a different network, I RDPed into the vultr-guest machine as JSmith, which produced the exact log I needed. The alert triggered successfully in Splunk.

<img width="1280" height="770" alt="Screenshot 2025-11-21 202111" src="https://github.com/user-attachments/assets/2823306e-6642-4714-8da6-64944540f27e" />

> Ref 7: Splunk alert successfully triggering

### Automation with Slack and Shuffle
With detection working, I moved into automation using Shuffle SOAR.

I created a Slack App, gave it chat write permissions, and installed it to my workspace. In Shuffle I set up the Slack App using the Client ID, Client Secret, and the base URL https://slack.com. This matters because Shuffle appends /api automatically. I tested a simple Post Message action and confirmed it worked.

I then created a webhook trigger in Shuffle and pointed the Splunk alert action at it. When Splunk triggers an alert, Shuffle receives the payload.

<img width="1077" height="389" alt="Screenshot 2025-12-02 192031" src="https://github.com/user-attachments/assets/35ca72a1-f50f-4dde-883e-81e3ed550ecd" />

> Ref 8: Shuffle workflow

The workflow steps:
 - Webhook receives the alert
 - Slack message is posted showing the unauthorized login
 - Shuffle sends an email to the SOC analyst asking whether to disable the account\
 - If the analyst chooses to proceed, Shuffle connects to the domain controller and disables the user
 - Slack receives a final confirmation message

#### The Shuffle Issue
The MyDFIR tutorial uses a User Input step that sends an approval email with two links. Shuffle recently changed how these links work and unfortunately the auto-appended links do not resume the paused workflow correctly. They start a fresh run with empty context, which is why my Slack channel would show an empty second alert.

The correct links appear in the execution JSON under “links,” but they are unique for each run and not available to the text box that creates the email. The SOC analyst has to manually open the JSON in Shuffle and click either the continue or abort URL.

Once the correct link is clicked, the workflow continues normally and the AD account is automatically disabled.

<img width="461" height="148" alt="Screenshot 2025-12-02 192351" src="https://github.com/user-attachments/assets/e1eece76-9d51-4747-9ff7-ad6e9dffb9fb" />

> Ref 9: Slack messages notifying of alert and account disabling

Despite the broken links, the full workflow functions correctly when the right link is used.

## Final Result and How Everything Works Together
Here is the final flow:
  1. A suspicious RDP login happens on a Windows host.
  2. Windows logs Event 4624 and forwards it to Splunk.
  3. Splunk detects the unauthorized login and raises an alert.
  4. Splunk sends the alert to Shuffle via webhook.
  5. Shuffle posts a real-time alert to Slack.
  6. A SOC analyst receives an approval email to disable the account.
  7. The analyst clicks the correct approval link.
  8. Shuffle disables the AD user account on the domain controller.
  9. Shuffle posts a confirmation in Slack.

This project demonstrates end-to-end coverage including detection, alerting, human validation, and automated response.

## Credits
All credit for the structure and inspiration goes to MyDFIR on YouTube. Their Active Directory Detection 2.0 series is what this entire project is based on. My write-up focuses on the steps I personally completed, the issues I ran into, and the fixes I applied along the way.
