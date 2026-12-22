# Write-up: "Azure: Hoppity Hop"
TryHackMe

Pathway: Defending Azure

Module: Azure Security Challenges

Difficulty: Medium 


## Description:
This is a write up for the Capture the Flag “Hoppity Hop” within the Azure Security Challenges module of the Defending Azure learning path on TryHackMe.
In this CTF scenario you will engaging in a cloud penetration test of your clients Azure environment. We will start by connecting to the lab environment, this is detailed in TASK 1 below.


## TASK 1: Introduction
You are a cloud pentester and have been tasked with reconnaissance and attacking your clients cloud environment.

Connecting to the Azure cloud labs can be tricky. 
It is best to follow the tutorials within the lab precisely to ensure now errors in setup.

A few trouble shooting options:
1. Be sure to do the steps in order: Join lab → Deploy Lab → Copy and Paste the URL → sign in with provided username → use temporary access pass to finish logging in → wait a few minutes to let the lab load (optional)
2. Check deployment of the resource manager that is usually on the initial screen and see what is accessible in the lab. In this case we see LinuxVM and LinuxVM1, so go to the Virtual Machines in Computer Infrastructure. This should be on the first screen you see, if you can’t find it using the search bar. There, you will see a table where one of the columns should say “Status” where you can check that the status of the VM is “Running”. If it says “Creating” just wait a bit and use the refresh option within the “Virtual Machines” menu to refresh the table and check the status again.
3. The step(s) above were valid as of last test on: 
   
   December 2026
   

## TASK 2: Find the flag!
We are provided with the following information:
**Lab Scenario**
- During the reconnaissance, you came across a password: WhereIsMyMind$#@! 
- You don't know much about which permissions you have on the Azure Portal 
- You don't know much about which resources you can access on the Azure Portal 
- All you have is a compromised password 
- Which attack path(s) can you discover and how will you exploit them?
  
Alright, let’s begin!

Your lab environment should be set up so let’s take a look.

### NOTE: If you have already completed “Azure: Eyes Wide Shut” then some of this should be familiar. Try reconstructing the steps from Eyes Wide Shut yourself and come back here if you get stuck. It is good for you, I promise!

If you haven’t completed "Azure: Eyes Wide Shut", we’ll go through it step by step again. 
Let’s go to the Virtual Machines (VM) page and take a look around first.


![Azure landing page](images/azure-hop-01-landing_page-M.png)


I see virtual machines, so I would check there first. 
If we have or can find the right credentials to remotely log in via the virtual machines, then we might might be able to access things we shouldn't. 
We also know we found a password during recon and if we are lucky. 


![Virtual Machines page](images/azure-hop-02-vms-M.png)


We can see two machines available, but we only have one password. 
So first, let’s see what VM we can access with our password from recon: WhereIsMyMind$#@!

Start by clicking one of the VMs in Azure to get more info. I started with the LinuxVM.


![Information for LinuxVM](images/azure-hop-03-linuxvm.png)


Now, we can see a lot of information, feel free to look around, but our goal is to try to access the resource "LinuxVM" so let's navigate to the "Connect" section in our LinuxVM screen.
Expand the "Connect" section and then click "Connect" (above "Bastion").


![Information to connect via SSH](images/azure-hop-04-LinuxVM_connections-M.png)


Feel free to explore other parts of the portal, like checking the identity page within the VMs (in Azure) and seeing some restricted access to settings. 
But for now, I decided to see if I can login to this virtual machine via ssh.

Quick Note: You can start an attack box within TryHackMe and use this as your terminal for ssh and other commands.

We ssh using:

`ssh <user>@<IP>`

You can copy and paste these details directly forom the connections page in the Azure portal.


![ssh into LinuxVM with recon password](images/azure-hop-05-LinuxVM_ssh.png)


Now, let’s try authenticating to Azure and gathering more information about our VM. We will use the following command:

`curl --noproxy '*' 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/' -H 'Metadata:true'`

`--noproxy` with the wildcard (`'*'`) lets us connect directly by bypassing any proxies. 
The IP address, `169.254.169.254`, is the Azure VM instance metadata service and is always the same. 
This particular pathing navigates us to the managed identity token endpoint of our specific VM. 
The `api-version` selects the appropriate endpoint version, and the resource is the service we want to retrieve the token for. 
Lastly the `-H` adds the HTTP header which needs the `Metadata` set to `true`.


![Authenticate to Azure using curl](images/azure-hop-06-azure_authentication.png)


Now, let’s install the Azure CLI so we can handle everything in our terminal:

`curl -L https://aka.ms/InstallAzureCLIDeb | sudo bash`


![Install Azure Command Line fr Debian](images/azure-hop-07-azure_cli.png)


This downloads the CLI for Debian, `-L` follows any redirects from the short url to the download, and then we use pipe `|` to then install it using `sudo` permissions.

Now we can explore our Azure environment. First let’s login using the account we are currently using in our VM:

`az login --identity`


The `--identity` selects our current managed identity, so this command logs us into Azure using the identity of our current login. 
You could also use az login and the token you retrieved earlier to login, but no need, we already have access.


![Login with az command](images/azure-hop-08-az_login.png)


Now we can continue to explore using our terminal. 
Our ssh shell is making requests using our workload identity while on the other hand our browser portal uses the user identity we are signed in as, so it is possible that permissions that might be denied within the portal are permitted within our shell. 
So from here, I recommend seeing what you can access and see to get ideas for how to proceed.

For the walkthrough, I will skip these steps but I do recommend doing this as you might discover new locations where relevant information is stored. 
As an example, there are multiple ways within this room to find the principal ID of our Linux VM using only the CLI. 
I happened to find it while using the browser to explore the LinuxVM earlier (hint: check the "Identity" section in the Azure portal), so I will simply copy and past from there, but you could use command such as az group list, az vm list, and az identity show to find the resource group, and ultimately the principal ID without the browser at all.


![Principal ID in Identity section](images/azure-hop-09-principal_id-M.png)


My next step is to see what I can find about the other VM in my resource group and which permissions I might have. 
The goal is to find a way to hop to the other VM, LinuxVM1.

First, let’s check which role LinuxVM has, as this might let us access the other machine directly:

`az role assignment list --all --assignee-object-id <LinuxVM PrincipalId> --fill-principal-name false -o json`

This lets us gather information about our VM, bu the most important thing we want to know from this list is what is our roleDefinitionName and scope. 
This will tell us *what* we can do and *where* we can do it. 


![Check your assigned RBAC roles](images/azure-hop-10-rbac_roles-M.png)


Check the output and you will see “Virtual Machine Contributor”. 
If you have run across this built-in Azure RBAC role before, you know that this gives us a lot of power. 
If you haven’t and you want to find out, there is a command you can run to figure out what a certain role can and cannot do:

`az role definition list --name “<role name you want to know more about>” -o json`

So for us the command is:

`az role definition list --name "Virtual Machine Contributor" -o json`

Now take a look at what this account can do.


![Check role descriptions and permissions](images/azure-hop-11-check_role.png)


Check the description.
This role essentially has the ability to manage all Virtual Machines in the resource group it is in. 
This includes being able to access and manage the LinuxVM1 we are trying to hop to.

There are now a lot of options available to us. 
One option would be to reset the password for LinuxVM1 (user tyler) and set our own new password for them, allowing us to then ssh directly into LinuxVM1, but this might count as breaking our rules of engagement (don’t modify users). 
But one other option is simply to access and read the VM directly from ours.

Try the following (it may take a while to run):

`az vm run-command invoke --resource-group <rg-number> --name LinuxVM1 --command-id RunShellScript --scripts id`


![Invoke the ID script](images/azure-hop-12-invoke_id.png)


This allows us to `invoke` (essentially run) a command from LinuxVM onto LinuxVM1. 
Here, we are sending our request via Azure (and the resource group), which checks our permissions, and then once it is satisfied we have the permissions it can run the command script directly on LinuxVM1.
With `--command-id` we choose our Linux shell script handler, and ‘scripts’ contains the possible commands we can execute on the target. 
Lastly, I supply the script I want to ran, which above is the `id` script. If the script doesn’t run, try sending it bound within quotation marks ('' or "").


![Use invoke to run ID script successful](images/azure-hop-13-invoke_id_success.png)


Now, let’s try searching Tyler’s LinuxVM1 to see if he is hiding our flag. Use the following command:

`az vm run-command invoke --resource-group <resource group ID> --name LinuxVM1 --command-id RunShellScript --scripts "find /home -iname '*flag*' 2>/dev/null"`

The first part of the script should look familiar, but now once we get to the `--scripts`, we need to run a search for the flag. 
Now let’s break down our script. The `find` command searches the named directories. 
Here, we are searching across the whole file system so we simply use / – you can narrow this if you only want to search a specific directory (e.g. using /root here would search the root directory). 
Then `-iname` searches for the file with the name we specify, we added the "i" to indicate that we want to ignore cases. 
The file we are searching for is any file containing "flag" in its name, we use the wildcard characters (`*`) to say we want all results containing "flag", regardless of that what letters or numbers come before or after it. 
And lastly, `2>/dev/null` sends any error or permissions-denied messages to null (so we can read our results easier – we only want to know what we can access).


![Use invoke command search for the flag](images/azure-hop-14-invoke_flag_search-M.png)


Look what we found! Now, let’s use the same strategy to concatenate (`cat`) it:

`az vm run-command invoke --resource-group <rg-number> --name LinuxVM1 --command-id RunShellScript --scripts "cat /<file path>/flag.txt 2>/dev/null"`


![Cat the flag](images/azure-hop-15-invoke_flag_cat-M.png)


Congrats! You should have the flag!