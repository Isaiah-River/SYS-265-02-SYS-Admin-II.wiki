# Main Lab
## Overview
For this group project we looked into various network monitoring systems, and chose one to install, configure, and implement into our VM environment. Our group decided to focus on OpenNMS.

## Objectives
* Set up and configure OpenNMS

***

## Completing the Lab
### Part 01 - Installing OpenNMS

To start I had to install OpenNMS. I did this by first remote connecting into `WEB01-isaiah` with the command `ssh isaiah-adm@web01-isaiah`. I then had to install Java as it was a requirement for OpenNMS. I did this by running the command `sudo yum install java-11-openjdk-devel`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9ce9fe51-2e64-42bf-ae2c-8410197ec11c)

After installing Java, I had to actually go and install OpenNMS. I did this by first adding the OpenNMS GitHub repository, and then installing it with the following commands:

     sudo yum install -y epel-release

***

     sudo yum install -y https://yum.opennms.org/repofiles/opennms-repo-stable-rhel8.noarch.rpm

***

     sudo yum install -y opennms

### Part 0X - Deliverables
**Deliverable 1 - Description**

***

# Further Research
### Item 1
> Description
> 
> Source -