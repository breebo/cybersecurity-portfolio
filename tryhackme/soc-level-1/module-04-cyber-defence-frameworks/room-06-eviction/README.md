# Write-up: "Eviction"

TryHackMe

Pathway: SOC Level 1

Module: Cyber Defence Frameworks

Difficulty: Easy

Write-up completed: October 2026


### Description:
Walkthrough for the room “Eviction”. 
In this room we are investigating an APT (APT28) and using the information from MITRE ATT&CK Navigator. 
There is a direct link to APT28 within the room. 
This walkthrough will go through identifying the correct answers to complete the room.

Open the provided link (in the last line of text before the questions) and you should see the following screen: 


![Mitre Att&ck Landing Page for APT28](images/eviction-01-apt28_.png)


Let’s get started!

### Question 1: 

What is a technique used by the APT to both perform recon and gain initial access?

We should start on the left to see which tactics are highlighted under Reconnaissance. 
In the leftmost column we see “Phishing for Information”. 

![Phishing for Information technique highlighted](images/eviction-02-initial_access.png)

If you hover over it, you can see more details but this isn’t our answer. 
Attached to “Phishing for Information” we can also see a subtechnique highlighted.
Check the screenshot below if you are confused about finding the subtechnique.


![Subtechnique highlighted](images/eviction-03-initial_access_technique.png)


If you are interested, feel free to hover over it again for more information about APT28’s methods to harvest credentials but we have our answer.  

<details>
<summary> Show answer </summary>

Spearphishing Link

</details>


### Question 2: 

Sunny identified that the APT might have moved forward from the recon phase. 
Which accounts might the APT compromise while developing resources?

Now we need to move to the right from recon and take a look at the "Resource Development" tactic to find which accounts are likely compromised.


![Location of next tactic highlighted](images/eviction-04-resource_development_tactic.png)


We see a few options, but only one is attached to the “Compromise Accounts” which gives us our answer.

<details>
<summary> Show answer </summary>

Email Accounts

</details>


### Question 3: 

E-corp has found that the APT might have gained initial access using social engineering to make the user execute code for the threat actor. 
Sunny wants to identify if the APT was also successful in execution. 
What two techniques of user execution should Sunny look out for? (Answer format: <technique 1> and <technique 2>)

We need to look at the “Execution” column this time. 


![Execution tactic highlighted](images/eviction-06-execution_tactic_highlighted.png)


We also know we are looking for something to do with the user. 
If we skim through, we can see a category called “User Execution” that combines our two clues and also has two techniques attached that fit in our scenario with Sunny.

<details>
<summary> Show answers </summary>

Malicious File and Malicious Link

</details>


### Question 4: 

If the above technique was successful, which scripting interpreters should Sunny search for to identify successful execution? 
(Answer format: <technique 1> and <technique 2>)

By now, it should be easier to navigate the chart, so try on your own without screenshots.

We are still within the Execution but now we need to look for any scripting interpreters. 
We see scripting interpreter mentioned near the top under “Command and Scripting Interpreter” and attached to that we can find our answers.

<details>
<summary> Show answers </summary>

PowerShell and Windows Command Shell

</details>


### Question 5: 

While looking at the scripting interpreters identified in Q4, Sunny found some obfuscated scripts that changed the registry. 
Assuming these changes are for maintaining persistence, which registry keys should Sunny observe to track these changes?
 
We are essentially following the typical behaviour of the attackers to create a logical flow. 
So now we know they have probably succeeded in Execution for let’s follow the logic over and look under Persistence. 
There we can see a few options but one mentions Registry Keys explicitly so there we have our answer.

<details>

<summary> Show answer </summary>

Registry Run Keys

</details>


### Question 6: 
Sunny identified that the APT executes system binaries to evade defences. 
Which system binary's execution should Sunny scrutinize for proxy execution?

We have all our clues again. 
We are searching for something in the framework that mentions binary proxy execution and we are likely in Defence Evasion. 
Don’t forget to scroll through the whole of the vertical framework or you might miss this one.

<details>
<summary> Show answer </summary>

Rundll32

</details>


### Question 7: 
Sunny identified tcpdump on one of the compromised hosts. 
Assuming this was placed there by the threat actor, which technique might the APT be using here for discovery?

Now we know the attackers are using tcpdump, so they are probably interested in network traffic. 
At the time of writing, I don’t see a mention of tcpdump so no trick for finding this other than knowing what tcpdump can be used for. 
Or feel free to look up tcpdump in your browser of choice and you can probably figure it out from that. 
Under Discovery, we can see a mention of network within the framework for APT28 so that should be our answer.

<details>
<summary> Show answer </summary>

Network Sniffing 

</details>


### Question 8: 

It looks like the APT achieved lateral movement by exploiting remote services. 
Which remote services should Sunny observe to identify APT activity traces?

Now we see a mention of lateral movement and remote services. 
So, following the logic we can see Remote Services under the Lateral Movement column and there is only one option highlighted under Remote Services so that should be our answer.

<details>
<summary> Show answer </summary>

SMB/Windows Admin Shares

</details>


### Question 9: 

It looked like the primary goal of the APT was to steal intellectual property from E-corp's information repositories. 
Which information repository can be the likely target of the APT?

Okay, so now we know they are collecting data to steal so we are moving to the Collection column. 
We also know they want data and intellectual property from a repository so let’s look through our framework with our keywords. 
We see “Data from Information Repositories” and next to it we can see they have used sharepoint to collect data so there is our answer for question 9.

<details>
<summary> Show answer </summary>

Sharepoint

</details>


### Question 10: 

Although the APT had collected the data, it could not connect to the C2 for data exfiltration. 
To thwart any attempts to do that, what types of proxy might the APT use? 
(Answer format: <technique 1> and <technique 2>)

For our last question, we see that they failed the C2 (Command and Control) connection and we know they may try to use proxies. 
So, let’s check under C2. 
There we see a ID Proxy with two possible techniques attached. 
Those are our last two answers!

<details>
<summary> Show answers </summary>

External Proxy and Multi-Hop Proxy

</details>


### Congratulations!
You have helped Sunny successfully thwart the APT's nefarious designs by stopping it from achieving its goal of stealing the IP of E-corp. 