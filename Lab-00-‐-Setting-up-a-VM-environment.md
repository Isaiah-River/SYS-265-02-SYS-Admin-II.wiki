# Navigation

* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#objectives)
    * [Completing the Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#completing-the-lab)
        * [Part 01 - Configuring FW01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-01---configuring-fw01-isaiah)
        * [Part 02 - WKS01-isaiah Configuration](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-02---wks01-isaiah-configuration)
        * [Part 03 - Configuring pfSense](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-03---configuring-pfsense)
        * [Part 04 - Configuring AD01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-04---configuring-ad01-isaiah)
        * [Part 05 - Setting up and configuring Active Directory](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-05---setting-up-and-configuring-active-directory)
        * [Part 06 - Configuring MGMT01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-06---configuring-mgmt01-isaiah)
        * [Part 07 - Setting up domain user and administrator accounts](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-07---setting-up-domain-user-and-administrator-accounts)
        * [Part 08 - Setting up DNS](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-08---setting-up-dns)
        * [Part 08 - Joining WKS01-isaiah to the domain.](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-08---joining-wks01-isaiah-to-the-domain)
        * [Part 09 - Capturing deliverables for submission](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#part-09---capturing-deliverables-for-submission)
* [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#further-research)
    * [Containerization](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#containerization)
    * [Distributed Computing](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#distributed-computing)
    * [Agile Operations](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-00-%E2%80%90-Setting-up-a-VM-environment#agile-operations)

# Main Lab
## Overview
My goal for this lab is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

## Objectives
* Implement pfSense firewall
* Configure VMs similarly to SYS-Admin I
* Set up and configure active directory on `AD01-isaiah` with `MGMT01-isaiah` for managing the active directory
* Create `isaiah.local` domain
* Set up DNS with appropriate A and PTR records
* Join `WKS01-isaiah` to the newly created `isaiah.local` domain

***

## Completing the Lab
### Part 01 - Configuring `FW01-isaiah`

This lab essentially involves setting up a very similar environment to the one I built in SYS Admin I. I began setting up this environment by first accessing `https://vcenter02.cyber.local/`, navigating to my VMs for SYS-265-02. I then took snapshots of each of my computers so I had a point I could revert back to. I then added a new network cable to `FW01-isaiah`, and wired it to the SYS-265-02 LAN. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/b7c04773-21b7-452d-a139-b5509cdc77a3)

After this I booted up `FW01-isaiah`, and after a brief start up I had to configure my firewall. I began by selecting option `1` to assign the network interfaces.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/18f2d1da-e9a1-4aa7-8fc5-571e6da88b96)

After this I was prompted if I would like to set up VLANs now, which I opted out of. I then set the WAN interface name to `em0`, and the LAN interface name to `em1`. I then proceeded when prompted.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/ced6dffe-e08c-4c18-aac1-5d2d4c1cde7c)

After letting the configuration finish, I was brought back to the selection menu, in which I selected option `2` to set the interfaces IP addresses. I began by selecting `1` to edit my WAN interface. When prompted if I would like to configure the IPv4 through DHCP I selected no. I then set the WAN IPv4 address to `10.0.17.108`, and gave it a 24 bit subnet. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/52dcfe6d-6985-48b5-98d8-4091e9ba5ecc)

I gave the WAN a upstream gateway address of `10.0.17.2`, and opted out of configuring the IPv6 through DHCP6, and pressed enter to skip past configuring a IPv6 address at all. I then selected no to reverting to HTTP as the web configurator protocol. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/34e3c981-71e4-44e3-9616-893777fd7625)

This concluded my configuration for the WAN, and it was now time to set up the LAN. Once again I selected option `2`, this time selecting `2` to configure my LAN. I set my IPv4 address to `10.0.5.2`, and gave it a 24 bit subnet.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/af40fc09-6d99-451f-a97f-38a679b76049)

I then skipped past setting a upstream gateway address, and also skipped past setting up a IPv6 address. I selected no to enable the DHCP server on LAN, and no to reverting to HTTP as the web configurator. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/291bc326-eb30-4acd-b625-d16e4dbb4849)

This concluded the configuration I needed to do on `FW01-isaiah`.

### Part 02 - `WKS01-isaiah` Configuration

At this point I was ready to configure and set up `WKS01-isaiah`. I began by first wiring the VM and then changing the password for the champuser account and renaming the computer appropriately.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/3e2c8835-e0cb-425c-b8e1-7c5ee24f83d5)

After this I created two new local accounts on the computer: `isaiah` and `isaiah-adm`. I did this by navigating to lusrmgr.msc and adding the two accounts. I then added `isaiah-adm` to the object name `Administrators`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/e909762b-b028-47d8-a5bc-dae5ed8e788d)

I then logged into my newly created `isaiah-adm` account. I then went to my network and internet settings, and then to change adapter options, and edited my properties for my `Ethernet0` connection, and then edited my IPv4 settings. Here I gave an IP address of `10.0.5.24`, a subnet mask of `255.255.255.0`, and finally a default gateway and preferred DNS server of `10.0.5.2`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/2e925f51-daee-453a-8b6e-dad1ec17c4d2)

At this point I had internet on `WKS01-isaiah`, and I could move onto configuring pfSense.

### Part 03 - Configuring pfSense

I began by opening up a web browser on `WKS01-isaiah`, and navigating to `10.0.5.2`. Here I logged in with the default credentials of a username of `admin` and a password of `pfsense`. I then navigated through the setup wizard. Under general information, I set the hostname to `fw01-isaiah`, the domain to `isaiah.local`, and the primary DNS server to `8.8.8.8`. I continued with the default settings until under step four, in the RFC1918 Networks area, I ensured to uncheck block private networks from entering via WAN. I once again continued with the default settings until step 6 where I supplied an admin password. I then continued and finished with the pfSense configuration.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/ccf7a17c-6f26-4082-9409-e352df25744c)

I then ensured that W`KS01-isaiah` had connectivity by going into command prompt and using the commands `ping -n 1 10.0.5.2` to ping the default gateway, and then `ping -n 1 champlain.edu` to ping champlain.edu and ensure that it is able to resolve the name.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/b87ed991-a8be-4c15-aa3c-13c43fe45dbf)

I was now ready to configure `AD01-isaiah`.

### Part 04 - Configuring `AD01-isaiah`

I began by cabling `AD01-isaiah` to the SYS-265-02 LAN. I then booted up AD01-isaiah and logged in. I then changed the password for `Administrator` using the command `net user Administrator [my new password]`. I then needed to configure various things, I ran the command `sconfig` to pull up the server configuration. I began by selecting option `8` to configure my network settings. I then selected `1` to edit my only adapter, and `s` to configure a static IP address, which I set to `10.0.5.5`. I gave it a subnet mask of `255.255.255.0`, and a default gateway of `10.0.5.2`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/3ce1749b-bdc0-446a-ae7c-69e798b14445)

I then selected option `2` to set the DNS server, which I set to `10.0.5.2`, and left the alternative DNS server blank.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/d58a1104-1de2-4dfb-b4a1-3813b0853d59)

I then returned to the main menu by selecting `4`, and then selected `2` to change the computer name which I set to `AD01-isaiah`, and then I restarted `AD01-isaiah` when prompted.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/9441079e-e8f8-40b5-897f-69781212204f)

At this point I was ready to install Active Directory on `AD01-isaiah`.

### Part 05 - Setting up and configuring Active Directory

Now I've configured `AD01-isaiah`, I went on to install Active Directory. I began by invoking PowerShell with the command `powershell`. After this I ran the command `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` to Install AD with management tools.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/a848c316-8e0e-4a1f-9df2-001be94503d7)

I then created a new Forest with the Domain Name isaiah.local by running the command `Install-ADDSForest`. I supplied a password, and said yes to continuing with the operation.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/b7802c5e-8144-4938-8208-e5a8c304d87e)

After a lengthy restart, I was able to use the command `whoami` to show that I was now in the administrative account for `isaiah.local` domain, instead of the local administrative account. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/7587ea2a-eb42-48ab-a121-ce70baf7240d)

With `AD01-isaiah` properly configured, it was time to move onto configuring `MGMT01-isaiah`.

### Part 06 - Configuring `MGMT01-isaiah`

As per usual, I started by cabling MGMT01-isaiah to the SYS-265-02 LAN. I then changed the hostname to `MGMT01-isaiah` and restarted the VM. I then opened command prompt and used the command `sconfig`, and ensured that updates were manual. I then adjusted my IPv4 settings to use an IP address of `10.0.5.10`, a subnet mask of `255.255.255.0`, a default gateway of `10.0.5.2`, and a preferred DNS server of `10.0.5.5`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/a0d656c7-d899-4308-bbc6-9fc4da952552)

I now needed to join `MGMT01-isaiah` to my `isaiah.local` domain. I went to my system properties and set myself as a member of the isaiah.local domain, providing the credentials for my `administrator` account, and then restarted the VM. I then logged into `administrator@isaiah.local`, with my appropriate credentials. After this I booted up server manager, and went to add roles and features. Here I went to the features tab, and installed DHCP server tools, DNS server tools, and file services tools from underneath Remote Server Administration Tools, and then under Role Administration Tools.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/cdcd45cc-79fc-4c9b-8bab-e625e1bbf477)

### Part 07 - Setting up domain user and administrator accounts

After this I navigated to Server Manager, and went to "add other servers to manage", and added `AD01-isaiah` to the managed servers.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/4b29a498-3743-4b57-a46a-beedd7d54f50)

I then navigated to "Add roles and features" and installed Active Directory Lightweight Directory Services on `MGMT01-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/dcdfd1f6-eb38-4cec-81c1-d31612e70add)

After this I navigated to Active Directory Users and Computers, and under isaiah.local and in the Users folder, I created a standard user named `isaiah.river` and an administrator user named `isaiah.river-adm`. I set `isaiah.river-adm` as an administrator by right clicking the user, and under the Member Of tab I set the user as part of the `Administrators` and `Domain Admins` groups.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/387e81d6-46cc-4af2-86e6-51c1f6ca7e0c)

Now I was ready to move onto setting up the DNS.

### Part 08 - Setting up DNS

I started by booting up DNS manager. Underneath reverse lookup zones, I created a new zone, and followed through the wizard. I set the network ID to `10.0.5`, and finished through the wizard.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/ee5e1b98-c630-44d3-97e4-75d702d5de59)

I then went to my Forward lookup zones, and created a new A record for `WKS01-isaiah`, giving it the appropriate IP and name, and ensuring to create an associated pointer (PTR) record.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/bd6b778d-818c-4a86-8d4f-1c1421d0bf66)

I then ensured that MGMT01-isaiah, and AD01-isaiah had update associated PTR record checked.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/c3e20bff-9795-4cef-99be-4ab45b395534)

After refreshing my reverse lookup zone, I now saw my newly created PTR records.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/0be34314-3730-4031-9547-d1119016f762)

At this point, I should be ready to join the domain with WKS01-isaiah.

### Part 08 - Joining `WKS01-isaiah` to the domain. 

Before I was able to join the `isaiah.local` domain, I had to set my DNS server in my IPv4 settings on WKS01-isaiah to `10.0.5.5`, which is the IP address of `AD01-isaiah`, which is hosting my DNS. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/f3ee2f8c-b8df-4185-87c1-84b0bfde2cc0)

After this I navigated to my system properties, and I set the domain to `isaiah.local`, and signed in with my `isaiah.river-adm` account.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/4f56e6ed-7a34-4ad7-b12b-833da96c5fe3)

After a brief moment, I successfully joined the domain.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/ad4421ef-728e-4e38-af6f-d26488e2c82d)

I restarted my computer to finalize the changes to `WKS01-isaiah`. At this point, I was ready to move on to my deliverables.

### Part 09 - Capturing deliverables for submission

At this point I was ready to start capturing screenshots for my deliverables. [My submission can be viewed at this link.](https://docs.google.com/document/d/1qmCWCx7_ngqPbevN0_ZNgc8DXYk-_cPtz3GKtr4S0V0/edit?usp=sharing)

**Deliverable 1 - Invoke PowerShell on `MGMT01-isaiah` and query the active directory for your three Windows computers.**

> For this deliverable, I started by making sure that I was logged into `isaiah.river-adm` on `MGMT01-isaiah`. After this I booted up PowerShell. Here I ran the command `Get-ADComputer -Filter *`. This spat out my three computers connected to the `isaiah.river` domain.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/89dc5d7c-2e79-4784-a534-db92f4565e9d)

**Deliverable 2 - Enumerate the two named Domain Users.**

> This deliverable wanted me to enumerate my two domain user accounts that I created. I did this by running the command `Get-ADUser -filter 'Name -like "isaiah*"' -Properties MemberOf`. This essentially searches through the AD for members with a name that includes "isaiah" within it.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/fc53ef4a-122e-4e8c-bca4-d6265c2ff076)

**Deliverable 3 - Print your DNS Server address and DNS A Records.**

> For this deliverable I had to execute commands to print out the address for the domain name server, and it's A records. I did this by first running the command `Get-DnsClientServerAddress` which returns the IPv4 address for the DNS server. After this I had to print out the A records from the DNS by running the command `Get-DnsServerResourceRecord -ZoneName isaiah.local -ComputerName AD01-isaiah -RRType A`. This essentially grabs the A records from the `isaiah.local` domain, located on `AD01-isaiah` which is running the DNS server.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/db596114-e1ad-44ae-b430-ec4d61a4b4e3)

**Deliverable 4 - Check the first 3 hops of your route.**

> In this deliverable I had to trace the route to `champlain.edu`, if I have configured my network correctly, the first hop should go through `FW01-isaiah`'s LAN interface(`10.0.5.2`) to the WAN default gateway `10.0.17.2`, and then out through the CYBER.LOCAL default gateway on the `192.168.4.0/24` Network. I accomplished this in two separate ways. I first ran the command `Test-NetConnection champlain.edu -TraceRoute -Hops 3`. The `Test-NetConnection` cmdlet displays diagnostic information for a connection, in my case I am tracing the route to `champlain.edu` over the  course of three hops. The second way I accomplished this was running the command `tracert -h 3 champlain.edu`,  to essentially complete the same thing.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0b0e7655-44b8-405b-ac84-91cb5d772e3e)

**Deliverable 5 - Enumerate all the PTR records. Provide the command and output PTR records.**

> This deliverable was similar to what I did in deliverable 3, but instead of looking for A records, I was looking for PTR records. I retrieved these by running the command `Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName AD01-isaiah -RRType PTR`, this looks in the `5.0.10.in-addr.arpa` zone in the `isaiah.local` domain for PTR records.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8b455100-7a5c-4615-a0fc-3b64635e3c59)

After successfully finishing capturing my deliverables, I ensured to capture snapshots on each of my computers that I configured.

***

# Further Research
### Containerization

> The process of containerization entails encapsulating or bundling software/code along with its dependencies into a container. These containers have the various configurations and libraries, allowing for developers to deploy containerized packages reliably and efficiently in various environments. In this sense, the code is "abstracted" from its operating system, leaving a portable and scalable version of itself.
> 
> Source - "[What is Containerization?](https://www.checkpoint.com/cyber-hub/cloud-security/what-is-container-security/what-is-containerization/)"

### Distributed Computing

> Distributed computing is a model in which a network of interconnected computers are working collaboratively to complete a task. In a traditional centralized computing, one single computer is responsible for completing all tasks. Distributed computing allows many computers take on all the parts involved in a task, also distributing the processing power that might be required to complete that task among all the computers. This distribution allows for these networks of computers to complete complex tasks within a timely manner.
> 
> Source - ["What is Distributed Computing?"](https://aws.amazon.com/what-is/distributed-computing/)

### Agile Operations 

> Agile operations, or AgileOps, is a DevOps model of operation that revolves on agility and flexibility.  The goal of AgileOps is to allow for operations teams to focus on the deployment, and operations of services that exist in environments that rely on continuous delivery. Similarly to continuous delivery environments AgileOps look to efficiently and effectively plan, develop, and deploy changes, rather than developing time-consuming, larger-scale models.
> 
> Source - ["What is Agile Operations?"](https://www.techtarget.com/searchitoperations/definition/Agile-operations-AgileOps)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>