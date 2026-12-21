# Write-up: "Summit"

Capture the Flag (CTF)

TryHackMe

Pathway: SOC Level 1

Module: Cyber Defence Frameworks

Difficulty: Easy

Write-up completed: October 2026

### Scenario Description (directly from TryHackMe): 

**Objective**

After participating in one too many incident response activities, PicoSecure has decided to conduct a threat simulation and detection engineering engagement to bolster its malware detection capabilities. 
You have been assigned to work with an external penetration tester in an iterative purple-team scenario. 
The tester will be attempting to execute malware samples on a simulated internal user workstation. 
At the same time, you will need to configure PicoSecure's security tools to detect and prevent the malware from executing.

Following the Pyramid of Pain's ascending priority of indicators, your objective is to increase the simulated adversaries' cost of operations and chase them away for good. 
Each level of the pyramid allows you to detect and prevent various indicators of attack.

Suggested Prerequisites Rooms:
The Pyramid of Pain
MITRE

### Step 0: Start your machine

Now that we know our objective and the background we need, start your machine. 
You will need to wait until you see a blue box that says “Open Machine in Browser” which will open a new tab with your PicoSecure interface. 
This can take a while so be patient. 
If it doesn’t open, try terminating the machine and starting it up again. 

### Flag 1: Analyse sample1.exe and block it

We get our first email from Sphinx, our penetration tester, with sample1.exe attached. 


![First email from Sphinx](images/summit-01-first_email.png)


All we need to do is click the file and then we are taken to our Malware Sandbox. 
Select sample1.exe in the dropdown (should already be selected) and run the analysis and we will get our results in a few seconds.


![Select Sample 1](images/summit-02-select_sample1.png)

![Analyse Sample 1](images/summit-03-analyse_sample1.png)


We don’t have many options, so go ahead and copy any of the hashes and let’s go to our “Manage Hashes” menu and block the hash. 
Make sure you choose the corresponding hash type to whichever hash you copied.


![Where to find hash Sample 1](images/summit-04-find_hash_sample1.png)

Now you should get a green popup telling you it worked and a new email from Sphinx. 

(Note: if you get a message in a red box, something went wrong. Check your hash type or try another hash). 


Correct hash:
![Hash management successful](images/summit-05-success_hash_sample1.png)
Incorrect hash:

![Hash management failed](images/summit-06-fail_hash_sample1.png)


Your flag will be located in the next email you get from Sphinx.


![First flag from Sphinx](images/summit-07-flag1-M.png)


### Flag 2: use sample2.exe to create a Firewall Rule

Same drill, analyse sample2.exe by selecting it within your Malware Sandbox and take a look at your output.


![Email for Sample 2](images/summit-08-sample2.png)


We have more information, but the thing that stands out is the GET request and the strange ASN of the same IP address under connections. 
Let’s try blocking all outgoing traffic to the suspicious IP. Go to your “Firewall Manager” and create a new rule. 
Navigate to the page below:


![Blank firewall rule page](images/summit-09-firewall_blank_sample2.png)


We want to make sure nothing can connect to the strange Destination IP so for Source IP we should put “Any” and the corresponding suspicious IP in the Destination IP. 
Since we are blocking, make sure “Deny” is selected under Action and “Egress” for type (to block outgoing, ingress would block incoming).

Correct firewall rule:
![Filled in firewall rule for Sample 2](images/summit-10-firewall_rule_sample2.png)


Add the rule and you should get the next email from Sphinx with your flag and your next malware file.


![Flag 2 from Sphinx](images/summit-11-flag2-M.png)


### Flag 3: analyse sample3.exe and create a DNS Rule

Sphinx gave us our next file, let’s analyse it in the Malware Sandbox and repeat the same steps: select and analyse sample3, check the output. 


![Sample 3 from Sphinx](images/summit-12-sample3.png)


We have new information under the domain name/URL and we now have a Domain Name we can use to create a DNS Rule. 
So, head over to the DNS Rule and click create rule. 
Create a name for your rule, keep the category as “Malware” and the action as “Deny”, and insert the domain name you want to block. 


![DNS rule for Sample 3](images/summit-13-dns_sample3.png)


Verify and then wait for your next email from Sphinx with your new flag.


![Flag 3 from Sphinx](images/summit-14-flag3-M.png)


### Flag 4: analyse sample4.exe and create Sigma Rule

Select sample4.exe, analyse it, check the output. 


![Sample 4 from Sphinx](images/summit-15-sample4.png)


We can see Sphinx has a new domain so let’s check the new section called Registry Activity. 
The first one looks to be targeting Windows Defender and shows that there is an attempt to set “DisableRealtimeMonitoring” to 1 (so setting to true to disable the monitoring). 
We don’t want that, so let’s use this to make our next rule.


![Registry Activity Sample 4](images/summit-16-registry_activity_sample4.png)


This time, we need to use the Sigma Rule Builder. 
Click on it and you will see 4 options, select “Sysmon Event Logs” and you will get 4 more options. 
The analysis points us to registry so select the final option “Registry Modifications” and use the information from the analysis. 
Which maps directly into our rule fields, to make the rule.


![Sigma Rule for Sample 4](images/summit-17-sigma_rule_sample4.png)


Validate it and wait for your next email from Sphinx with your flag and the next file.


### Flag 5: analyse sample5.exe and outgoing_connections.log 

This time there is a log file along with sample5. 
I started the malware analysis and then realised we don’t actually need it. Start the malware analysis if you want, but the logs give us all the information we need for this task.


![Outgoing connections for Sample 5](images/summit-20-outgoing_connections_sample5.png)


The first things we can look at are the IP Destinations and port numbers and we will see that there is one recurring IP but there are also multiple other IPs in the traffic. 
The other things that stand out were time stamps, as they seem to be in steady increments directly on minute, and the associated sizes (consistently the same size). 

We can also check our analysis report, but we already have everything we need. 
Let’s make our rule.

We need to go to the Sigma Rule Builder again and we are again going to select “Sysmon Event Logs” but this time we will make a rule for “Network Connections”. 
The IP and ports seem to be changing, so let’s put “ANY” for the Remote IP and Remote Port. 
For size, let’s choose the one we saw consistently, 97 bytes, and for the timing we know need to calculate the seconds for 30 minutes which is the timing increment we observed earlier, so 60 seconds times 30 minutes is 1800 seconds. 
Lastly, we select Command and Control for the ATT&CK ID since the attackers are communicating with systems that they have successfully been able to take under their control.


![Network connection rule for Sample 5](images/summit-21-network_connections_rulesample5.png)


Again, you should get the email from Sphinx and the flag along with the last file.

### Flag 6: Understanding your attacker – use their behaviour in the Command Logs against them

The goal here is to use our knowledge of Sphinx to create a rule to frustrate them further. 
Thankfully we don’t need to do this from scratch, because they already gave us everything we need.


![Command logs for Sample 6](images/summit-22-command_logs_sample6.png)


We see that they are trying to make an exfiltration file so let’s go to our Sigma Rule Builder, select “Sysmon Event Logs” again and then “File Creation and Modification”. 
Everything we need is in the first line: we see they are creating a temporary file in %temp% (the path) called exfiltr8.log (name) and we select Exfiltration for the ATT&CK ID.


![Sigma Rule for Sample 6](images/summit-23-sigma_rule_sample6.png)


After we apply this rule, we should get our final email from Sphinx.

So check your email and there we have it - our final flag! 