# Navigation

# Main Lab

## Overview

## Objectives

## Completing the Lab

### Part 01 - Configuring `DOCKER01-isaiah`

I started this lab by configuring my newly added VM, `DOCKER01-isaiah`. As per usual, I began by cabling it to the SYS265 LAN.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9f010eb4-fc15-4ece-ac47-cac01ab4b5ab)

I then proceeded to run into some issues resolving the login, but after scouring some other tech journals, I found the logon username was `champuser` and the password was `Ch@mpl@1n!22`. After logging in, I began by adjusting my network settings. I did this by running the command `sudo vi /etc/netplan/00-installer-config.yaml`. Here I adjusted the file with the new lines as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3bfa2069-efa2-468c-b71a-8c58a8741c18)

I saved and quit out of vi, and moved onto adjusting the hostname by using the command `sudo vi /etc/hostname`, and adjusting it from `ubuntu` to `DOCKER01-isaiah`. I saved and quit out of vi, and ran the command `hostnamectl` to ensure the change was made.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/882f4604-aa56-40f8-91e9-12424adf1da4)

I then needed to add a new local user. I did this by running the command `sudo adduser isaiah-adm`, providing a password when prompted.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3d3e5197-4141-48cf-8c88-7725c458bc78)

I then needed to add my newly created local user `isaiah-adm` account to the administrative group. I did this with the command `sudo usermod -aG adm isaiah-adm`. I then ran the command `id isaiah-adm` to ensure that I've added the account to confirm I've made the changes.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f2dc7a6f-82b9-404c-898a-d88fea38e302)


### Part 02 - 

### Part 03 - 

### Part 0X - Deliverables

# Further Research

### Object 1
> Description
> 
> Source -
 
