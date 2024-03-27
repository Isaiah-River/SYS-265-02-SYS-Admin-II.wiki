# Navigation

* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#objectives)
    * [Completing the lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#completing-the-lab)
        * [Part 01 - Configuring DFS01-isaiah & DFS02-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#part-01---configuring-dfs01-isaiah--dfs02-isaiah)
        * [Part 02 - Install DFS](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#part-02---install-dfs)
        * [Part 03 - Configure DFS Namespace](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#part-03---configure-dfs-namespace)
        * [Part 04 - Creating a folder in the DFS Namespace](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#part-04---creating-a-folder-in-the-dfs-namespace)
        * [Part 05 - Breaking stuff](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#part-05---breaking-stuff)
        * [Part 06 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#part-06----deliverables)
* [Further research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#further-research)
    * [What are DFS Namespaces and Nameservers?](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-06-%E2%80%90-File-Services-Lab:-DFS#what-are-dfs-namespaces-and-nameservers)

# Main Lab
## Overview

This lab served as an introduction into Distributed File Systems, sorta building off the some of the foundations of last weeks lab. Essentially we set up a share that is replicated between several computers. If one of the systems is down, the DFS share will still be up as another computer is still hosting the files.

## Objectives
* Setting up and configuring `DFS01-isaiah` & `DFS02-isaiah`
* Creating shares on each of these VMs
* Installing DFS management tools on `MGMT01-isaiah`
* Installing DFS replication on `DFS01-isaiah` & `DFS02-isaiah`
* Setting up and configuring DFS namespaces

***

## Completing the lab
### Part 01 - Configuring `DFS01-isaiah` & `DFS02-isaiah`

To start the lab, we had two new computers introduced into our environment. As per usual I had to configure them for use. I began by cabling each of them. After booting up each of them, I was prompted to change the password for the default local administrator account. After updating these accounts, I ran the command `sconfig` to pull up the server configuration. Here I adjusted my hostnames, static IP addresses, preferred DNS server, and joined the `isaiah.local` domain. I then booted up DNS manager, and ensured to create A and PTR records for my two new computers. After this I opened up _Server Manager_, and ensured to add `DFS01-isaiah` & `DFS02-isaiah` to my managed computers. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6012cca0-0748-489e-bed0-3a91214e673e)

I then went to add roles and features. Here I added the file server role on both `DFS01-isaiah` & `DFS02-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/86a7e72c-b5ce-401c-a5ec-d9854016d89a)

After an installation, I went back to _Server Manager_ and navigated to _Server Manager\File and Storage Services\Shares_ where I created a new Share for `DFS01-isaiah` named ‘dfs01’ with a folder path of _C:\dfs01-isaiah_ which allows Domain Admins full access & others read-only access. I then repeated this for `DFS02-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9858f09c-d6ff-4e6f-ad12-d59a73014d3c)

With my new shares created I logged into _isaiah.river-adm_ on `WKS01-isaiah`, and I tested access to my shares through the following commands:

    dir \\dfs01-isaiah\dfs01\
    echo "TestFile DFS01" > \\dfs01-isaiah\dfs01\dfs01.txt
    dir \\dfs02-isaiah\dfs02\
    echo "TestFile DFS02" > \\dfs02-isaiah\dfs02\dfs02.txt
    cat \\dfs01-isaiah\dfs01\dfs01.txt
    cat \\dfs02-isaiah\dfs02\dfs02.txt
    hostname
    pwd
    whoami

The _dir_ commands ensure that the shares are reachable, the _echo_ commands create a new file within each of the shares, the _cat_ commands reads the file that I created, and the _hostname_, _pwd_, and _whoami_ commands are used to validate that I am on the right VM, and the right account. I took a screenshot of this for my first deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f154bba2-1e4a-449e-a0a5-9eb7d8a1ac40)

### Part 02 - Install DFS

With my prerequisites completed, I went on to install DFS Management Tools feature as a Remote Server Admin tool for file services on `MGMT01-isaiah`. I did this by running an elevated PowerShell window, and running the command `Install-WindowsFeature "RSAT-DFS-Mgmt-Con"`. I then ran added the DFS Namespace and DFS Replication roles for file and storage services on `MGMT01-isaiah` through server manager.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/cdf83c1c-6f3d-4409-91aa-1f574258e935)

I then added added the DFS replication role on `DFS01-isaiah` & `DFS02-isaiah`. After this I opened the DFS Management Console under file & storage services on `MGMT01-isaiah`. I then opened the DFS Management Console under file & storage services on `MGMT01-isaiah`.

### Part 03 - Configure DFS Namespace

Within DFS Management Console I created a new DFS Namespace on `MGMT01-isaiah`. Here I set the namespace server to `MGMT01-isaiah`, a name of _dfsshare_, and adjusting the share permissions to allow all users to read and write.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/222f9c7a-1364-4514-9782-292e7248a515)

After this I took a screenshot of my DFS namespace for my second deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/810840bd-0016-4e78-8210-d9cd2738bc52)

### Part 04 - Creating a folder in the DFS Namespace

I then went on and created a new folder within my newly created DFS namespace. Here I set the name to _SYS265_, and addded Folder Targets from `DFS01-isaiah` & `DFS02-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/17ec52eb-12b6-46d0-9d87-26752d2eb444)

When prompted, I picked _yes_ to create a replication group to sync the folder targets. I ensured that `DFS01-isaiah` & `DFS02-isaiah` were in the DFS Replication Group. I then set the primary member to `DFS01-isaiah`, and ensured the topology was a full mesh. After confirming I tested access and my setup using the the following commands:

    whoami
    hostname
    ls \\isaiah.local\dfsshare\SYS265
    ls \\dfs01-isaiah\dfs01
    ls \\dfs02-isaiah\dfs02

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/b1249f06-c95f-4ba6-ab64-6657559fa5f9)

I then created the file dfs-share1.txt on \\isaiah.local\dfs share\SYS265, and listed the share locations with the commands:

    echo "DFSSHARE FILE" >> \\isaiah.local\dfsshare\SYS265\dfs-share01.txt
    ls \\isaiah.local\dfsshare\SYS265
    ls \\dfs01-isaiah\dfs01
    ls \\dfs02-isaiah\dfs02

I took a screenshot of this and submitted for my third deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/cd8ef740-3611-49b5-a0a1-cff50c088b6f)

### Part 05 - Breaking stuff

After this I went and disabled my network adapter on `DFS01-isaiah`. I then tried to access each of my shares with the following commands again:

    ls \\isaiah.local\dfsshare\SYS265
    ls \\dfs02-isaiah\dfs02
    ls \\dfs01-isaiah\dfs01

This showed that while I could access _\\isaiah.local\dfsshare\SYS265_ and _\\dfs02-isaiah\dfs02_, but _\\dfs01-isaiah\dfs01_ was down. I took a screenshot and submitted it for my fourth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/38ebc2d8-dd9c-419f-9392-cbd131c5c4c6)

After this I ran another test to create a file on `DFS02-isaiah` while `DFS01-isaiah` is still down, list it from both _\\isaiah.local\dfsshare\SYS265_ and _\\dfs02-isaiah\dfs02_, and then reconnect `DFS01-isaiah`, and list it to show it replicating the new file. I did this with the following commands:

    echo "DFS test 02 on DFS02" >> \\dfs02-isaiah\dfs02\dfs02-test02.txt
    ls \\dfs02-isaiah\dfs02
    ls \\isaiah.local\dfsshare\sys265
    echo "Reconnect DFS01-isaiah and hangout for a minute...
    ls \\dfs01-isaiah\dfs01

I took a screenshot and submitted it for my sixth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/863b980a-aba8-4180-8a49-5b1f59d8c7b9)

### Part 06  - Deliverables

At this point I was ready to start filling out my deliverables. My submission can be viewed at [this link](https://docs.google.com/document/d/1218RTNBQUL_-UPJsn019PgOW3taJRloHckSn2Gaiyyk/edit?usp=sharing).

**Deliverable 01 -  Screenshot showing WKS01 accessing two new shares and files. **
> This screenshot shows my ability to access both of my Distributed File System folders from WKS01-isaiah using the dir, then creating a file within each of them using the echo command. I also use the cat command to prove I am able to both read and write to these directories. After this I run the commands hostname, pwd, and whoami to verify that I am doing this from my domain isaiah.river-adm account on WKS01-isaiah.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f154bba2-1e4a-449e-a0a5-9eb7d8a1ac40)

**Deliverable 02 - Screenshot showing your domain-based DFS namespace with MGMT01-isaiah as a nameserver.**
> This screenshot shows my created DFS Namespace which designates MGMT01-isaiah as a nameserver.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/810840bd-0016-4e78-8210-d9cd2738bc52)

**Deliverable 03 - Screenshot of WKS01-isaiah showing creation and access to dfs-share1.txt using three shared paths: DFS1’s share, DFS2’s share, and via the new DFS share.**
> This screenshot shows me creating a new file within my \\isaiah.local\dfsshare\SYS265 DFS folder, I then show that the file has been replicated to both \\dfs01-isaiah\dfs01 as well as \\dfs02-isaiah\dfs02.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/516b5660-6cd4-437a-93bf-06ced48f3626)

**Deliverable 04 - Screenshot showing DFS01-isaiah down while DFS2’s share and the DFS share available.**
> In this screenshot I first disabled the network adapter on DFS01-isaiah. After this I run some ls commands showing me successfully accessing and listing the contents of \\isaiah.local\dfsshare\SYS265 and \\dfs02-isaiah\dfs02, but my inability to access  \\dfs01-isaiah\dfs01.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/38ebc2d8-dd9c-419f-9392-cbd131c5c4c6)

**Deliverable 05 - a) Explain briefly why DFS1’s local share is down and DFS2’s share & the DFS share are online? b) Also briefly explain why when the dfs share is initially assessed that only one of your test files appears?**
> a.) Explain briefly why DFS1’s local share is down and DFS2’s share & the DFS share are online?
DFS01-isaiah’s share is down as it no longer has any sort of connection to the other computers when the adapter is turned off. Despite DFS01-isaiah being the primary member, I am still able to access the shares located at isaiah.local and DFS02-isaiah as they still contain the replicated files from the DFS01 share before the network adapter was turned off.
> 
> b.) Also briefly explain why when the dfs share is initially assessed that only one of your test files appears?   
I presume that the reason is that when initializing the DFS share, and setting DFS01-isaiah as the primary member, it replicated the contents of that share over DFS02-isaiah, essentially wiping and replacing the contents of DFS02-isaiah.

**Deliverable 06 - Provide a screenshot that illustrates this test**
> This screenshot shows a test where I started with DFS01-isaiah’s network adapter still disabled. I then run an echo command to create a new file at \\dfs02-isaiah\dfs02\dfs02-test02.txt. I then list the contents at \\dfs02-isaiah\dfs02\dfs02-test02.txt and \\isaiah.local\dfsshare\sys265. I then reconnect my network adapter, and wait some time and list the contents of \\dfs01-isaiah\dfs01, which shows my dfs02-test02.txt file has been replicated.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/38ebc2d8-dd9c-419f-9392-cbd131c5c4c6)

***

# Further Research

## What are DFS Namespaces and Nameservers?
