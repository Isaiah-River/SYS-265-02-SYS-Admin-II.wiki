# Navigation
* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#objectives)
    * [Completing the Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#completing-the-lab)
        * [Part 01 - Wiring and configuring my new VMs](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-01---wiring-and-configuring-my-new-vms)
        * [Part 02 - Installing Ansible](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-02---installing-ansible)
        * [Part 03 - Adjusting Sudoers to allow password-less sudo on deployer](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-03---adjusting-sudoers-to-allow-password-less-sudo-on-deployer)
        * [Part 04 - Creating RSA keypairs](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-04---creating-rsa-keypairs)
        * [Part 05 - First Run](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-05---first-run)
        * [Part 06 - Creating a custom Ansible command](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-06---creating-a-custom-ansible-command)
        * [Part 07 - Updating inventory.txt](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-07---updating-inventorytxt)
        * [Part 08 - WebMin playbook installation](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-08---webmin-playbook-installation)
        * [Part 09 - Installing my own playbook](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-09---installing-my-own-playbook)
        * [Part 10 - Windows Automation](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-10---windows-automation)
        * [Part 11 - SSH into MGMT01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-11---ssh-into-mgmt01-isaiah)
        * [Part 12 - Software deployment using win_chocolatey](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-12---software-deployment-using-win_chocolatey)
        * [Part 13 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#part-13---deliverables)
* [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#further-research)
    * [Fixing $SHELL issues](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-04-%E2%80%90-Automation-with-Ansible#fixing-shell-issues)

# Main Lab
## Overview

In this lab I worked with Ansible to automate several tasks within my VM environment. Three new VMs were introduced to my VM environment, `CONTROLLER-isaiah`, `ANSIBLE01-isaiah`, and `ANSIBLE02-isaiah`. This lab involved setting these up, as well as working with Ansible, Ansible Galaxy, and Chocolatey to conduct various tasks within the VM enivronment. 

## Objectives
* Configure `CONTROLLER-isaiah`, `ANSIBLE01-isaiah`, and `ANSIBLE02-isaiah`
* Set up RSA key-pairs among `CONTROLLER-isaiah` and the two Ansible VMs
* Familiarize  myself with working with Ansible
* Creating an Ansible script
* Installing and connecting to Webmin 
* Automating an Apache installation
* Automating with Ansible in a Windows environment

***

## Completing the Lab

### Part 01 - Wiring and configuring my new VMs

In this weeks lab, `WEB01-isaiah`, `NMON01-isaiah`, and `DOCKER01-isaiah` have been removed. In their place are three new VMs, `CONTROLLER-isaiah`, `ANSIBLE01-isaiah`, and `ANSIBLE02-isaiah`. As per usual, my first step was to configure each of these VMs. I started by cabling them to the SYS265 LAN. 
After this I logged into each, and created a new local account, with a password. I then adjusted the network settings and joined each of them to the network. After configuring each, I ensured I was able to ping each of my Ansible VMs from controller, as well as champlain.edu. I screenshot this for my first deliverable. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d48d368d-66f2-43e3-a4e5-a8bd4ca222fb)

After this I created an account on each of my VMs called `deployer`, setting the password to the same for each. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/124b8807-b484-4cc9-9bf8-daa4dc40e0a4)

Navigating back to `CONTROLLER-isaiah`, I then ran the command `sudo su - deployer`, and then `sudo -i`. I took a screenshot for my second deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/b5b763c6-813a-4566-8af3-2f385bff377c)

### Part 02 - Installing Ansible

Now that I had my basic structure set up, I moved on to install Ansible. I started by running the command `sudo apt install ansible sshpass python3-paramiko` on `CONTROLLER-isaiah`. I then ran the command `ansible --version` to show a successful install, and then screenshotting it for my third deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9b954d46-b20b-469c-87bd-7a6b67c86ad9)

### Part 03 - Adjusting Sudoers to allow password-less sudo on `deployer`

With Ansible installed, I adjusted the settings to allow `deployer` to elevate to super user status without a password. I did this by running the command `sudo vi /etc/sudoers.d/sys265`. Here I put in the following information:

    deployer        ALL=(ALL)        NOPASSWD: ALL

I saved and quit out of vi, and secure copied the file to `ANSIBLE01-isaiah` by running the command `scp /etc/sudoers.d/sys265 root@ansible01-isaiah:/etc/sudoers.d/sys265`. I repeated this for `ANSIBLE02-isaiah`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/ca7e29e3-dcef-47ba-b033-a7e40a73739f)

### Part 04 - Creating RSA keypairs

I then moved onto creating RSA keypairs. I started on `deployer` on `CONTROLLER-isaiah` where I then ran the command `ssh key-gen -t rsa -b 4096` to generate a key pair, ensuring to include a passphrase. I then ran the command `ssh-add -t 14400` to set my authentication time to 4 hours.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/dc7ae988-1544-4fd4-bc57-d3bc24a7ae99)

I then copied my public key using the command `ssh-copy-id deployer@ANSIBLE01-isaiah`, repeating this for `ANSIBLE02-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e6a2ec1f-ee9b-4f91-abfe-7a8d41b197f0)

After this I remote connected into `ANSIBLE01-isaiah` and `ANSIBLE02-isaiah`, and elevated myself to root in each. I took a screenshot of this for my fourth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/694e97f9-0c6f-4917-8d0c-553f5a7a65c6)

### Part 05 - First Run

With my SSH keys set up, I went on to set up my file structure to prepare for my first Ansible run. I started by navigating to my user's home directory as `deployer` on `CONTROLLER01-isaiah`. I then ran the following commands:

    mkdir -p ansible/roles
    cd ansible/
    echo ansible01-isaiah >> inventory.txt
    echo ansible02-isaiah >> inventory.txt
    ansible all -m ping -i inventory.txt

This creates a the directory _ansible_, and roles. I then move into the _ansible_ directory, and echoed _ansible01-isaiah_ and _ansible02-isaiah_ into a new file called _inventory.txt_. After this I use ansible to ping the hosts found in _inventory.txt_.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e0efe460-97dc-4611-bb6a-c04305c2cfb2)

### Part 06 - Creating a custom Ansible command

For this next part I messed around with creating my own Ansible command. After some messing around I came up with the following command:

    ansible all -m shell -a "echo 'I am'; whoami; echo 'curently on'; hostname; echo 'the time is'; date; echo ' '" -i inventory.txt

This prints some text before running the `whoami`, `hostname`, and `date` commands. I took a screenshot of this and uploaded it for my fifth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a57e2ddb-257b-42f3-8d15-63e3003e7551)

### Part 07 - Updating inventory.txt

I moved onto to familiarize myself with tags inside Ansible. I did this by editing _inventory.txt_ to include a tag as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a9cc0590-e4cf-4463-8a15-bdd8648b8c42)

I then tried using an Ansible command to only run it against hosts with the matching tag by running the command `ansible webmin -m ping -i inventory.txt`:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0e76deef-5c5c-4633-b4c7-468d38d52a5e)

### Part 08 - WebMin playbook installation

I moved onto installing an Ansible Playbook. I installed Webmin with the command ansible-galaxy install semuadmin.webmin -p roles/

### Part 09 - Installing my own playbook

### Part 10 - Windows Automation

### Part 11 - SSH into `MGMT01-isaiah`

### Part 12 - Software deployment using win_chocolatey

### Part 13 - Deliverables

**Deliverable 01 - A screenshot showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu**

> This screenshot shows my successfully set up infrastructure, where I am remotely connected into my new account on controller-isaiah, and I am able to use nslookup to retrieve the DNS records for controller-isaiah and ad01-isaiah. I then successfully ping ansible01-isaiah, ansible02-isaiah, and champlain.edu.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/ea289853-df4b-4f51-a3c2-dcdffdd12bc1)

**Deliverable 02 - Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.**

> This screenshot shows me within my sudoer account isaiah-adm, where I swap to my newly created deployer account. 
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5c8f558b-91b3-40f7-b780-a626d48ab5db)

**Deliverable 03 -  Provide a screenshot indicating a successful Ansible installation.**

> This screenshot shows me running the command ansible --version after installing ansible on controller-isaiah.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5cb1a93d-074f-4ce8-9e8c-16c010d95d54)

**Deliverable 04 - Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller.  Provide a screenshot that shows passwordless authentication and then passwordless elevation to root on each system.**

> This screenshot shows my ability to remotely connect into ansible01-isaiah and ansible02-isaiah and elevate to a super user without a password.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/eaffc2a5-5a11-40fa-ae4c-e94beee3ab88)

**Deliverable 05 - Provide a screenshot of one of your executed commands (not id).**

> This screenshot shows me running my custom Ansible script running on all the hosts. My script runs some basic echo commands before the commands whoami, hostname, and date.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/bff0c53d-2179-4fa6-b52d-b4f9e19c8ff6)

**Deliverable 06 - Provide a screenshot that shows some aspect of Webmin's logged-in interface.**

> This screenshot shows me connecting through port 10000 to my dashboard for Webmin from MGMT01-isaiah, which is being hosted on ansible02-isaiah.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/22dcc5d0-a558-43ba-ae0d-f3c7750e4bd0)

**Deliverable 07 - Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution.**

> These screenshots show a successful run of my custom playbook which installs Apache on ansible01. It installs and configures the various requirements to get it running. After this I had to open up port 8080 on my firewall so I could connect through MGMT01-isaiah.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/43185f0b-0fc6-4a01-8aac-0a2b87291c23)
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/48f93fb1-c678-4249-bdfd-5f4bac9b7e49)

**Deliverable 08 - Provide a screenshot of your new service functionality from a remote client perspective.**

> This screenshot shows me connecting to my Apache server on Ansible01-isaiah after installing it through my Ansible playbook. I launched a web browser from mgmt01-isaiah and connected to ansible01-isaiah:8080, which shows the default Apache webpage. 
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/cdde57f7-059e-41e4-ba0b-52afe058d0a8)

**Deliverable 09 - Provide a screenshot that shows a successful ssh login to a powershell prompt from controller to mgmt01.**

> These screenshots show a successful ssh into my domain account on mgmt01-isaiah from controller-isaiah. I then am brought into a Powershell window after adjusting the ssh shell default.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/dbc7fa9b-43e3-489a-b99a-87c694af1c61)

**Deliverable 10 - Provide a screenshot that shows a successful win_ping from controller to mgmt01.**

> This screenshot shows me running a successful Ansible ping command to my Windows hosts (mgmt01-isaiah), providing the flags to provide a username and password.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/c9dc05a9-c6fd-4bb5-8539-9ab1ee4d8b56)

**Deliverable 11 - Rerun the playbook with successful pings on wks1 and mgmt1.**

> This screenshot shows me running a similar command as the one above, but this time adjusting my hosts to include wks01-isaiah. I had to create a config file that disables the check for host keys in order to be able to ping wks01-isaiah.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5f4c1f70-813c-41d1-aa23-28ccf8301bb0)

**Deliverable 12 - Provide a screenshot showing the successful playbook run and software Installation**

> This screenshot shows me running my windows_software.yml playbook which installs Firefox and 7zip through win_chocolatey. 
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4d6dfead-d523-4ddb-b865-ba198d1d9179)

**Deliverable 13 - Provide a screenshot from an ssh session to mgmt01 that displays installed packages similar to the one below, notepad++ should be there.**

> This screenshot shows notepad++ installed after updating and re-running my windows_software.yml playbook to install it. I run the command C:\ProgramData\chocolatey\bin\choco.exe list to list all the programs installed through Chocolatey.
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e2f52d87-ab5e-452b-a76b-4c70b2fbd445)

***

# Further Research

### Fixing $SHELL issues.

> I ran into an issue where my newly created accounts did not have their username, nor working directory listed in the terminal. In order to resolve this logged into my `isaiah-adm` account I ran the command `echo $SHELL`. This showed that my shell was defaulted to "sh" instead of "bash". In order to fix this I ran the command `sudo vi /etc/passwd` and found my `isaiah-adm` account at the bottom of the file. Here I changed `/home/isaiah-adm:/bin/sh` to `/home/isaiah-adm:/bin/bash`. I saved and quit out of vi, and logged out and back into my account. This resolved my issue.


