# Navigation

* Main Project
    * Overview
    * Objectives
    * Completing the lab
        * Part 01 -
        * Part 02 -
        * Part 03 -
        * Part 04 -
        * Part XX - Deliverables
* Further research
    * Object 1
    * Object 2

# Main Lab
## Overview

[Description]

## Objectives
* Objective 1
* Objective 2
* Objective 3

***

## Completing the lab
### Part 01 - Configuring `DFS01-isaiah` & `DFS02-isaiah`

To start the lab, we had two new computers introduced into our environment. As per usual I had to configure them for use. I began by cabling each of them. After booting up each of them, I was prompted to change the password for the default local administrator account. After updating these accounts, I ran the command `sconfig` to pull up the server configuration. Here I adjusted my hostnames, static IP addresses, preferred DNS server, and joined the `isaiah.local` domain. I then booted up DNS manager, and ensured to create A and PTR records for my two new computers. After this I opened up _Server Manager_, and ensured to add `DFS01-isaiah` & `DFS02-isaiah` to my managed computers. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6012cca0-0748-489e-bed0-3a91214e673e)

I then went to add roles and features. Here I added the file server role on both `DFS01-isaiah` & `DFS02-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/86a7e72c-b5ce-401c-a5ec-d9854016d89a)

After an installation, I went back to _Server Manager_ and navigated to _Server Manager\File and Storage Services\Shares_ where I created a new Share for `DFS01-isaiah` named ‘dfs01’ with a folder path of _C:\dfs01-isaiah_ which allows Domain Admins full access & others read-only access. I then repeated this for `DFS02-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9858f09c-d6ff-4e6f-ad12-d59a73014d3c)

### Part 02 - 

### Part 03 - 

### Part 04 - 

### Part XX - Deliverables
