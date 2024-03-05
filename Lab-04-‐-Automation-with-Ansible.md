# Main Lab
### Overview

**Objectives**
* 
***

### Part 01 - Wiring and configuring my new VMs

In this weeks lab, `WEB01-isaiah`, `NMON01-isaiah`, and `DOCKER01-isaiah` have been removed. In their place are three new VMs, `CONTROLLER-isaiah`, `ANSIBLE01-isaiah`, and `ANSIBLE02-isaiah`. As per usual, my first step was to configure each of these VMs. I started by cabling them to the SYS265 LAN. 
After this I logged into each, and created a new local account, with a password. I then adjusted the network settings and joined each of them to the network. After configuring each, I ensured I was able to ping each of my Ansible VMs from controller, as well as champlain.edu. I screenshot this for my first deliverable. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d48d368d-66f2-43e3-a4e5-a8bd4ca222fb)

After this I created an account on each of my VMs called `deployer`, setting the password to the same for each. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/124b8807-b484-4cc9-9bf8-daa4dc40e0a4)

<!-- Temporary
### Part 02 - Configuring `CONTROLLER-isaiah`

I started by configuring `CONTROLLER-isaiah`. My first move was to add a new user with the command `sudo useradd isaiah-adm`, and changed the password with `passwd isaiah-adm`. I then ran the command `usermod -aG sudo isaiah-adm` to add my newly created `isaiah-adm` account to the list of sudo users. I then exited and swapped to my new account. I then ran the needed to adjust my network settings. I did this by running the command `sudo vi /etc/netplan/00-installer-config.yaml`. Here I adjusted the file with the new lines as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/785ca907-9e18-45a4-a9e7-921903d99c20)

I saved and quit out of vi. I then updated the netplan with the command `sudo netplan apply`, and then running the command `ip addr` to ensure my IP address was updated.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9fb997ed-0822-43d5-88eb-1ff56b230323)

I then ran the command `sudo apt update` to update the apt installer, and then `sudo apt install network-manager` to install network manager. I then ran the command `sudo nmtui`, and adjusted my hostname to `CONTROLLER-isaiah`, and set the domain 

-->

### 

***

# Further Research

### Fixing $SHELL issues.

> I ran into an issue where my newly created accounts did not have their username, nor working directory listed in the terminal. In order to resolve this I copied the .bashrc file from `champuser`, and put it in `isaiah-adm`'s home directory. I did this by running the command `sudo cp /home/champuser/.bashrc /home/isaiah-adm/`. Logging into my `isaiah-adm` account I ran the command `echo $SHELL`. This showed that my shell was defaulted to "sh" instead of "bash". In order to fix this I ran the command `sudo vi /etc/passwd` and found my `isaiah-adm` account at the bottom of the file. Here I changed `/home/isaiah-adm:/bin/sh` to `/home/isaiah-adm:/bin/bash`. I saved and quit out of vi, and logged out and back into my account. This resolved my issue.


