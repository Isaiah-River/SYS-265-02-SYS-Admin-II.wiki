# Main Lab
### Overview

**Objectives**
* 
***

### Part 01 - Wiring my new VMs

In this weeks lab, `WEB01-isaiah`, `NMON01-isaiah`, and `DOCKER01-isaiah` have been removed. In their place are three new VMs, `CONTROLLER-isaiah`, `ANSIBLE01-isaiah`, and `ANSIBLE02-isaiah`. As per usual, my first step was to configure each of these VMs. I started by cabling them to the SYS265 LAN. 
I decided to step through the configuration for each computer one at a time. 

### Part 02 - Configuring `CONTROLLER-isaiah`

I started by configuring `CONTROLLER-isaiah`. My first move was to add a new user with the command `sudo useradd isaiah-adm`, and changed the password with `passwd isaiah-adm`. I then ran the command `usermod -aG sudo isaiah-adm` to add my newly created `isaiah-adm` account to the list of sudo users. I then exited and swapped to my new account. I then ran the needed to adjust my network settings. I did this by running the command sudo vi /etc/netplan/00-installer-config.yaml. Here I adjusted the file with the new lines as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9959334e-36d4-4c75-b045-6282a13ba72b)


***

# Further Research

### Object 1
