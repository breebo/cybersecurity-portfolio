# Walkthrough: Azure: Eyes Wide Shut
TryHackMe

Pathway: Defending Azure

Module: Azure Security Challenges

Difficulty: Medium 

### Description:
This is a write up for the Capture the Flag “Azure: Eyes Wide Shut” within the Azure Security Challenges module of the Defending Azure learning path on TryHackMe.
In this CTF scenario you will engaging in a cloud penetration test of your clients Azure environment. We will start by connecting to the lab environment in Task 1.


## TASK 1: Introduction
You are a cloud pentester and have been tasked with reconnaissance and attacking your clients cloud environment with the following Rules of Engagement:
Even if you can after successful privilege escalation or lateral movement:
- Do NOT create additional users 
- Do NOT modify existing users 
- Do NOT tamper with this Azure tenant by any means 
- This is a shared training tenant, and hence, respect the integrity of the environment 
- Leave it as you found it 

Connecting to the Azure cloud labs can be tricky. It is best to follow the tutorials within the earlier labs precisely to ensure now errors in setup.

A few trouble shooting options:
1. Be sure to do the steps in order: 
   
   *Join lab → Deploy Lab → Copy and Paste the URL (in your own browser - open a new tab) → sign in with provided username → use temporary access pass to finish logging in → wait a few minutes for the lab to load*
2. Check deployment of the resource manager that is usually on the initial screen and see what is accessible in the lab. In this case we see LinuxVM and LinuxVM1, so go to the Virtual Machines in Computer Infrastructure. This should be on the first screen you see, if you can’t find it using the search bar. There, you will see a table where one of the columns should say “Status” where you can check that the status of the VM is “Running”. If it says “Creating” just wait a bit and use the refresh option within the “Virtual Machines” menu to refresh the table and check the status again.
3. The step(s) above were valid as of last test on: 
   
   December 2026


## TASK 2: Managed Identities
You should remember the concept of a 'managed identity' from earlier rooms. 
As a reminder, a managed identity is an identity in Microsoft Entra ID that Azure creates for a RESOURCE, such as a virtual machine or application, to allow that resource access to other Azure services without needing to store passwords or keys.
This, in effect, let's us use something like a virtual machine and not have to juggle sensitive credentials.
We effectively say "This virtual machine has been assigned this managed identity. This identity has this RBAC (role-based access control) role which gives it access to these certain services; anyone accessing this virtual machine can potentially access those services based on the permissions of the machine or applications."
This means developers don't need to store and rotate passwords manually, which overall makes the environment more secure and simplifies access. 

There are two types of managed identities: system-assigned managed identities and user-assigned managed identities.

A system-assigned managed identity is DEPENDENT (tied to) on that resource.
These are recommended when a workload (a group of application resources, code, data, and supporting infrastructure that work together) is contained within a single resource or when each resource has its own identity.
When it the resource that the system-assigned managed identity is attached is deleted, the identity is also deleted.
This helps prevent orhpaned identities (when an identity remains in the environment even though it is not in use) which can present a security risk.

A user-assigned managed identity is an identity that is INDEPENDENT of and managed seperately to a specific resource.
A user-assigned managed identity can be shared by several resources so is best when several resources should have the same permissions or when the identity needs to be managed separately.
This is the type of managed identity recommended by Microsoft for most scenarios.

I like to think of it as an ID card vs a physical key within a building. 
The ID card is tied to the person, if that person is fired from the company then their identity is also terminated so they can't use their ID to tap through rooms in the building anymore. 
But if you have a physical key this can be copied and used by different people and it doesn't matter if that person has been fired or not - the key will still work.

This isn't necessarily the best way to think of it, but this is what helped me remember the difference when I first learned about managed identities.


### Question
**What type of managed identity's life cycle is independent from the resource?** 

Remember a managed identity is an identity specifically attached to a resource. There are two main types of managed identities - system-assigned and user-assigned.
Which of these is independent, meaning it doesn't rely on the resource for the identity? 
For example, if a managed identity is independent from the resource it would be possible to delete a resource without deleting the identity attached to it.

<details>
<summary>Show Answer</summary>

user-assigned

</details>


## TASK 3: Attack Scenarios
This task covers attack scenarios that specifically target managed identities (see Task 2 if you don't know what those are).

A quick reminder about Lateral Movement vs Privilege Escalation: both are tactics used by attackers, but **Lateral Movement** involves moving through a system to expand *where* an attacker can act and is horizontal (sideways) while **Privilege Escalation** involves expanding *what* an attacker can do and is vertical (move up to gain more permissions/rights on a system).
Knowing the difference will help you navigate this room.

Here is a quick summary of the attack scenarios covered within this room:

1. Privilege Escalation via Over-Permissioned Managed Identities

   This involves taking advantage of a managed identity with privleged RBAC roles with extensive permissions such as: **Contributor** (grants full access to manage all resources, but *cannot* assign RBAC roles), **Owner** (Contributor roles + assigning RBAC roles), or **Key Vault Administrator** (can perform actions on key vault contents such as secrets, keys, and certificates, *cannot* manage key vault resources or identities).
   If an attacker can gain access to the managed identity with one of the above RBAC roles, then they can perform high-priveleged actions such as accessing keys/secrets, creating, modifying, or deleting resources, or in the case of an Owner even assigning RBAC roles. 
   


2. Lateral Movement Between Resources
   
   Once an attacker gets an initial foothold, one of their goal is often to get access to other systems/apps/resources.
   One way for them to do this within Azure is by using managed identity tokens to access resources like Key Vaults, Databases, or Storage.
   This is done by accessing the Instance Metadata Service (IMDS) and this i explained more within the next attack scenario.
   


3. Token Theft via Instance Metadata Service (IMDS)
   
   The Instance Metadata Service (IMDS) in Azure is a service that allows a resource to retrieve information about itself using an HTTP(S) request to the IP address `169.254.169.254` from within the Azure VM. 
   This IP address is non-routable so it can only be accessed from a running Azure VM and it is a fixed address so it is always the same. 
   An attacker can query the IMDS to find tokens for managed identities assigned within a Virtual Machine, and these tokens can then be used to access other Azure services.


4. Persistance Through Managed Identity Abuse
   
   Persistance allows an attacker to stay within a system, so if the attacker can gain access to a managed identity with higher permissions (such as write access) then they can use these elevated privileges to establish backdoors or Command and Control servers.


5. Misuse of User-Assigned Managed Identities (UAMI)
   
   Since user-assigned managed identities are not attached to a specific resource, it can be attached to a new resource and a resource can have more than one UAMI.
   This could allow an attacker to assign a new UAMI to a resource they already have control over, then use this new token.



### Question
**Where can the attackers obtain a token of managed identity if a resource is compromised?**

This one should be straightforward, but if you need a hint just look for an attack scenario that involves token theft and you should find your answer.

<details>
<summary>Show Answer</summary>

Instance Metadata Service

</details>

## TASK 4: Attack
We are provided with the following information:
**Lab Scenario**
- During the reconnaissance, you came across a password: WhereIsMyMind$#@! 
- You don't know much about which permissions you have on the Azure Portal 
- You don't know much about which resources you can access on the Azure Portal 
- All you have is a compromised password 
- How far can you get?
- Which attack path(s) can you discover and how will you exploit them?
  
Alright, let’s begin!

Your lab environment should be set up so let’s take a look.


![Azure landing page](images/azure-ews-01-landing_page-M.png)


I see virtual machines, so I would check there first. 
If we have or can find the right credentials to remotely log in via the virtual machines, then we might might be able to access things we shouldn't. 


![Virtual Machines](images/azure-ews-02-virtual_machines.png)


We see one Virtual Machine called LinuxVM, so let’s see if we can access the VM we can access with our password from recon: WhereIsMyMind$#@!

Start by clicking the LinuxVM in Azure to get more info.


![LinuxVM information](images/azure-ews-03-LinuxVM_info-M.png)


Now, we can see a lot of information, feel free to look around, but our goal is to try to access the resource "LinuxVM" so let's navigate to the "Connect" section in our LinuxVM screen.
Expand the "Connect" section and then click "Connect" (above "Bastion").


![Navigate to Connect Page](images/azure-ews-04-LinuxVM_connections-M.png)



With the "Connect" section open on the right, you should see a section near the bottom called "SSH Command" that shows us how we can connect to this VM via SSH.

Quick Note: You can start an attack box within TryHackMe and use this as your terminal for ssh and other commands.

It already shows the exact command to ssh, but we can build our own command by using:
`ssh <user>@<IP>`


You should be able to copy and paste directly from your portal using the copy button. 
Paste that into your terminal and hit enter.
It will prompt you for a password so let's try to password we found during recon (If it doesn't prompt, type yes and press enter to get past the "Are you sure you want to continue connecting" prompt).


![SSH into LinuxVM](images/azure-ews-05-LinuxVM_ssh.png)


Now, let’s try authenticating to Azure and gathering more information about our VM. We will use the following command:

`curl --noproxy '*' 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/' -H 'Metadata:true'`

`--noproxy` with the wildcard lets us connect directly by bypassing any proxies. 
The IP address, `169.254.169.254`, is the Azure VM instance metadata service and is always the same. 
This particular pathing navigates us to the managed identity token endpoint of our specific VM. 
The `api-version` selects the appropriate endpoint version, and the `resource` is the service we want to retrieve the token for. 
Lastly the `-H` adds the HTTP header which needs the `Metadata` set to `true`.


![Authenticate to Azure](images/azure-ews-06-azure_authentication.png)


Now, let’s install the Azure CLI so we can handle everything in our terminal.

`curl -L https://aka.ms/InstallAzureCLIDeb | sudo bash`

This downloads the CLI for Debian, `-L` follows any redirects from the short url to the download, and then we use pipe  `|`  to then install it using sudo permissions.

Wait for the installation process to finish and then we can explore our Azure environment.

This tool gives us access to the command line interface for Azure so we can do everything remotely from our own machine.

First let’s login using the account we are currently using in our VM.

`az login --identity`

The `--identity` selects our current managed identity, so this command logs us into Azure using the identity of our current login. 
You could also use az login and the token you retrieved earlier to login, but no need, we already have access.


![Azure Login CLI](images/azure-ews-07-az_login.png)


Now take a look at your output.
There are a few things to notice.
First, we can now see information about subscription and identity which should match what we saw in our Azure portal.


![Confirm Azure Portal Details](images/azure-ews-08-confirm_azure_details-M.png)


Great, now we have confirmed we are logged in correctly.
Now we should set our subscription to the value in the 'id' field above (also labelled as our subscription in the Azure portal).
This is just an extra step to set the Azure CLI to use this subscription by default.

`az account set --subscription <subscription ID>`

**NOTE:** This isn't always necessary, but the first time I did this CTF I needed to do this to avoid issues. 
If you are having trouble, try this. Otherwise, skip it.

Now let's explore which resources we have access to:

`az resource list --resource-group <your resource group id> -o table`

This tells Azure to `list` the resources associated with our `resource-group` and display them to us (`-o` asks it to output the results) as a `table`.


![Check what we can access](images/azure-ews-10-check_access-M.png)


Here we can see several things, but the one that should interest us is the key vault as that is probably where our flag is.

Let's try to access that key vault:

`az keyvault show --name <vault name as in resource list> --resource-group <your resource group id>`


![Show Key Vault](images/azure-ews-11-show_keyvault.png)


Great, it looks like we have `"enableRbacAuthorization"` set to `true` which means that RBAC roles control Key Vault access. 
If it were set to `false` then policies control access, but if RBAC authorization is enabled then all we need is the correct RBAC role to access these.

Let's find which role we have.
To do that, we should figure out our Principal ID:

`az vm identity show --name LinuxVM --resource-group <your resource group id> --query principalId -o tsv`

Let's break down the command: `az` calls the Azure CLI, `vm identity show` retrieves the managed identity of the virtual machine, `--name LinuxVM` specifies which virtual machine by name, `resource-group` identitifies the resource group that the VM belongs to, and `--query principalId` exrtracts the principalId field form this and outputs (`-o`) it at tab-seperated values (`tsv`).

Your query will be case sensitive, so if nothing comes back check your cases in the command.


![Retrieve Principal ID](images/azure-ews-12-show_principalId.png)


Great, now that we have our Principal ID, we can use that to see what RBAC roles we have as the LinuxVM.

`az role assignment list --all --assignee-object-id <LinuxVM PrincipalId> -o json`

Breaking this one down: `az` calls the Azure CLI, `role assignment list` lists assigned RBAC roles, `--all` asks for every role, `--assignee-object-id` specifies to use the Principal ID, and output this (`-o`) in `json` format.


![RBAC role list 1](images/azure-ews-13-show_RBAC-M.png)

![RBAC role list 2](images/azure-ews-14-show_RBAC-2-M.png)


Looks like we have two roles: Key Vault Data Access Administrator and Reader.
The Key Vault Data Access Administrator should let us change role assignments for Key Vault access, so let's give it a try:

`az role assignment create --assignee <PrincipalID> --role "Key Vault Secrets User" --scope "/subscriptions/<subscription>/resourceGroups/<resource group id>/providers/Microsoft.KeyVault/vaults/<vault name>"`


This tells Azure to add a role assigmnent to the `--assignee` specified by the Principal ID we add and `--role` specifies which role we want to add. 
In his case, we are making our LinuxVM a "Key Vault Secrest User" which will let us read the secrets in our Key Vault. 
The `--scope` tells us where we want to allow the role's permissions to apply, in our case we are specifying that we want to be able to read secrest in the Key Vault we found earlier.


![Add Key Vault Secrets User role](images/azure-ews-15-add_KVSU.png)


Let's check our assigned roles again and see if it updated.
You can use the up arrow key to cycle up to our earlier command or type it anew:

`az role assignment list --all --assignee-object-id <LinuxVM PrincipalId> -o json`


![View Key Vault Secrets User role](images/azure-ews-16-view_KVSU-M.png)


And there it is! 
We should be able to look into the Key Vault secrest now within our current LinuxVM:

`az keyvault secret list --vault-name <Key Vault ID>`

This commands tells Azure to `list` the secrest within the vault specified with `--vault-name` 


![List of Key Vault Secrets](images/azure-ews-17-secret_list-M.png)


Now look through the information and check the "id" field - it looks like we have a flag!

Let's view the flag using the following command:

`az keyvault secret show --vault-name <Key Vault ID> --name flag`

This tells Azure to who us the secrest of the specified vault as before and `--name` specifies the name of what we want to show.


![Azure: Eyes Wide Shut FLAG](images/azure-ews-19-flag_Censored.png)


And there is our flag! Congratulations!

### Question 1
**Which misconfiguration did you abuse?**

This is asking how we were able to find the flag. 
The reason we could access the secrets within th Key Vault was because the LinuxVM had the role Key Vault Data Access Administrator RBAC role, which allowed us to modify our own permissions.

<details>
<summary>Show Answer</summary>

Over-Permissioned Managed Identities

</details>
