# Navigation

* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#objectives)
    * [Completing the Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#completing-the-lab)
        * [Part 01 - Configuring DOCKER01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-01---configuring-docker01-isaiah)
        * [Part 02 - Installing Docker](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-02---installing-docker)
        * [Part 03 - Hello World](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-03---hello-world)
        * [Part 04 - Installing Docker Compose](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-04---installing-docker-compose)
        * [Part 05 - Making a "Hello SYS265" Docker image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-05---making-a-hello-sys265-docker-image)
        * [Part 06 - Docker Arch Linux Container](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-06---docker-arch-linux-container)
        * [Part 07 - Docker Web Application](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-07---docker-web-application)
        * [Part 08 - Docker Networking](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-08---docker-networking)
        * [Part 09 - Dockerized Wordpress](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-09---dockerized-wordpress)
        * [Part 10 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#part-10---deliverables)
 * [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#further-research)
    * [What's the purpose of the 127.0.1.1 loopback address vs the 127.0.0.1 loopback address?](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-02-%E2%80%90-Docker#further-research)

# Main Lab

## Overview

The goal of this lab was to set up and configure our newly created `DOCKER01-isaiah` VM, and to install and familiarize ourselves with Docker.

## Objectives

* Set up and configure the newly created `DOCKER01-isaiah` VM
* Install and configure Docker
* Familiarize myself with Docker with the hello-world Docker application
* Set up a simple networking Python Docker application
* Set up Dockerized Wordpress

## Completing the Lab

### Part 01 - Configuring `DOCKER01-isaiah`

I started this lab by configuring my newly added VM, `DOCKER01-isaiah`. As per usual, I began by cabling it to the SYS265 LAN.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9f010eb4-fc15-4ece-ac47-cac01ab4b5ab)

I booted up `DOCKER01-isaiah`, and then proceeded to run into some issues resolving what the login was, but after scouring some other tech journals, I found the logon username was `champuser` and the password was `Ch@mpl@1n!22`. After logging in, I began by adjusting my network settings. I did this by running the command `sudo vi /etc/netplan/00-installer-config.yaml`. Here I adjusted the file with the new lines as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3bfa2069-efa2-468c-b71a-8c58a8741c18)


I saved and quit out of vi. I then updated the netplan with the command `sudo netplan apply`, and then running the command `ip addr` to ensure my IP address was updated.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/067ad301-81e3-439d-9f1c-2c247c70888e)

Moving on to adjust the hostname, I ran the the command `sudo vi /etc/hostname`, and adjusted it from `ubuntu` to `DOCKER01-isaiah`. I saved and quit out of vi, and ran the command `hostnamectl` to ensure the change was made.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/882f4604-aa56-40f8-91e9-12424adf1da4)

I then needed to add a new local user. I did this by running the command `sudo adduser isaiah-adm`, providing a password when prompted.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3d3e5197-4141-48cf-8c88-7725c458bc78)

I then needed to add my newly created local user `isaiah-adm` account to the administrative group. I did this with the command `sudo usermod -aG adm isaiah-adm`. I then ran the command `id isaiah-adm` to ensure that I've added the account to confirm I've made the changes.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f2dc7a6f-82b9-404c-898a-d88fea38e302)

I then added `isaiah-adm` to the sudo user group by running the command `sudo usermod -aG sudo isaiah-adm`, once again reconfirming with `id isaiah-adm`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/163a28b3-7dbd-4f7f-8527-334d711d3f3f)

I then switched users into my new sudo user account with `su isaiah-adm` and providing my password.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f0bc9fb2-06ea-4b3b-8703-a5a8f6593ef8)

I then ran the command `sudo vi /etc/cloud/cloud.cfg` and adjusted the `preserve_hostname` setting to true rather than false.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/03185a28-558b-4221-b0c7-328fc9ed0ea7)

Saving and exiting out of vi, I went to disable `root` SSH logon. I did this by running the command `sudo vi /etc/ssh/sshd_config` to edit the SSH configuration file. I then uncommented out `PermitRootLogin`, and set it equal to `no`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/41f9768a-7d54-4daa-8709-62e3aaea1552)

I saved and quit out of vi, and I then ran the command `sudo service ssh restart` to restart the SSH service.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a419124c-5693-4b58-9c8c-1e63038b6ba1)

I then needed to add `DOCKER01-isaiah` to the domain. I started by running the command `sudo /etc/hosts`, and adjusting the loopback address, 127.0.0.1, to `DOCKER01-isaiah.isaiah.local DOCKER01-isaiah`, and the private loopback address, `127.0.1.1`, to `DOCKER01-isaiah` instead of `ubuntu`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/b0ff74b9-20b5-4d2f-a006-8efd393756d2)

I then needed to install the required packages. I ran the command `sudo apt-get update` to update the package handling tool. I then ran the command `sudo apt-get install krb5-user samba sssd sssd-tools libnss-sss libpam-sss ntp ntpdate realmd adcli` to install the actual packages. During the installation, I was prompted with the domain that should be used, which I ensured was `ISAIAH.LOCAL` (keep this in uppercase for this installation).

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/821fb1b2-e2e1-4d2f-9993-ce700f067646)

I then was prompted with the hostname of Kerberos servers in the `isaiah.local` domain, which I set to `AD01-ISAIAH`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3850291e-b76c-4d50-9ebd-4d7f42618922)

I was then prompted for the administrative server which I once again set to `AD01-ISAIAH`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0e5161c4-7770-43fd-8838-c6f7be12f429)

After restarting services at the end of the installation, I ran the command `sudo vi /etc/ntp.conf`, and went to the bottom of the configuration settings. Here I added the line `server isaiah.local` and saved and quit out of vi editor.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/1950f8b5-4637-4d75-8a23-f354cf3f6cef)

I then needed to ensure that time was synced with the managed domain. I did this with the following commands

    sudo systemctl stop ntp
    sudo ntpdate aaddscontoso.com
    sudo systemctl start ntp

I then went onto creating the appropriate DNS records for it by booting up DNS manager on `MGMT01-isaiah`. Here I created a new A record in the isaiah.local forward lookup zone. Here I added the name `DOCKER01-isaiah`, and set the IP to `10.0.5.12`, ensuring to create a PTR record with it.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e834cf36-91d9-44a6-81ee-48e4ed5ce1f4)

Booting up PowerShell, ran the command `ssh isaiah-adm@DOCKER01-isaiah.isaiah.local` to login as my `isaiah-adm` domain account, and ran the command `sudo -i`, and then ran the command `ping -c 1 champlain.edu`. I screenshotted this for my first deliverable. I then moved onto installing Docker.

### Part 02 - Installing Docker

I began by updating packages with the command `sudo apt update`, and then installed packages which would let APT use packages over HTTPS with the command `sudo apt install apt-transport-https ca-certificates curl software-properties-common`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/262c9424-9334-4283-8d68-6186d1feb15a)

I then added the GPG key for docker with the command `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`. I then ran the command `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"` to add the Docker repository to APT sources.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e27ffcde-7682-40c3-b89b-70d5e685ff8e)

I then ran the command `apt-cache policy docker-ce` to Make sure I was about to install from the Docker repo instead of the default Ubuntu repo, and I then ran the command `sudo apt install docker-ce` to install Docker. I ensured Docker was up and running by running the command `sudo systemctl status docker`. I took a screenshot of this for my second deliverable. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/1efd04ad-472e-4e1d-9905-bc5461abeedd)

I then added my `isaiah-adm` account to the Docker group with the command `sudo usermod -aG docker ${USER}`, I applied this group change with the command `su isaiah-adm` to log back into my `isaiah-adm` account. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/fab53ff4-0a3d-4b15-a3cb-3db128b54923)

I then ran the command `docker version` to show information from Docker, and proove that my account now had permissions to view this. I took a screenshot for my third deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/77e0c53d-a3b3-49ca-a15e-dcca8bb0147a)

### Part 03 - Hello World

Now that Docker was installed and configured properly, I ran the command `docker run hello-world` to run a basic "Hello world!" program. As seen below, in the first part it shows that it is unable to locally find the hello-world application. It then goes and pulls hello-world image from the docker hub. After finishing downloading it, the hello-world image is put into a container which then actually executes the hello-world output. Docker then hands this to the terminal that I am in. I took a screenshot of this and submitted it for my fourth deliverable. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/73d70e21-00be-46f8-bb74-31a4480c40c7)

With this finished, I went on to install Docker Compose. 

### Part 04 - Installing Docker Compose

I installed Docker Compose by running the command `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`, and then set the correct permissions so that the docker-compose command is executable with the command `sudo chmod +x /usr/local/bin/docker-compose`. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6252b868-63fe-4928-a951-b2d370fa6d88)

I then ran the command `docker-compose --version`, and took a screenshot for my fifth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/09643d55-deba-4886-ae46-3104081d412f)

### Part 05 - Making a "Hello SYS265" Docker image.

I then ran the command `docker run --rm archlinux:latest /bin/echo "Hello SYS-265 NOT SO SNOWY DAYS"` to first pull down an Arch Linux image, before evoking the echo command with a custom message. I took a screenshot of this for my sixth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a8473675-a483-4fac-8874-596c14532ac0)

I then ran the command `docker images` to show all the availably downloaded images I have.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/57169a87-7542-44e6-8beb-e2067e902558)

### Part 06 - Docker Arch Linux Container

For this section, I ran the following commands to print out the current version of Ubuntu on `DOCKER01-isaiah`, print out the current version of `DOCKER01-isaiah`'s Linux kernel, invoke a container of the stored Ubuntu image as well as an interactive bash command prompt, and print out the kernel being used by the Ubuntu container:

    cat /etc/lsb-release
    echo "Current kernel is $(uname -a)"
    docker run -it archlinux /bin/uname -a

I took a screenshot of this for my seventh deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/033c12a7-6e11-4c8e-b1a0-016385739425)

### Part 07 - Docker Web Application

After analyzing the containerization of Docker, I moved onto setting up a basic Docker web application. I started by running the command `docker run -d -P training/webapp python app.py` to pull down the image, application and dependencies associated with a simple python web application.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6e26c140-56e2-4a2d-974a-573eb3d993e0)

For deliverable eight, I analyzed what the flags `-d` and `-P` mean. In order to resolve this I ran the command `docker run --help`, and found the entries for the two flags in question.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/dec56bc5-1ccc-405a-b6cb-db7c809a1935)

Essentially `-d` detaches the container, so that way I can still access the terminal, and `-P` is used to publish all the exposed ports within the container to a random port on the host machine, in my case port 32768.

### Part 08 - Docker Networking

With the networking application running in the background, I needed to add my newly forwarded port to my firewall. I started by running the command `sudo apt install firewalld`, to install the firewall package. I then added the port by running the command `sudo firewall-cmd --permanent --add-port=32768`. I then disabled the default Ubuntu firewall with the command `sudo ufw disable`. I then booted up a web browser, and connected to `http://docker01-isaiah:32768` to connect to the running Docker Networking program. I ran a `whoami` command in a new PowerShell session showing that I was on `MGMT01-isaiah`. I then took a screenshot for my ninth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/1eeea4a1-2204-4768-817d-6403dc0382d3)

After this I stopped the docker networking program with the command `docker stop exciting_mahavira`, running `docker ps` before and after.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8694c6bd-88f3-4713-9816-c2bc5423ea82)

I then moved onto setting up a Dockerized Wordpress.

### Part 09 - Dockerized Wordpress

I started by downloading the default configuration .yaml for Wordpress, by running the command `wget https://raw.githubusercontent.com/docker/awesome-compose/master/wordpress-mysql/compose.yaml`. I then edited this file with the command `sudo vi compose.yaml` and confirmed it matched the document found [here](https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml). I then ran the command `sudo systemctl restart docker` to restart docker, and then ran the command `docker compose up -d` to deploy it with docker compose.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/ab6071b8-04b5-47a2-982d-c03cd4b7b957)

Moving on, I booted up a browser on `MGMT01-isaiah`, and navigated to `http://docker01-isaiah:80`, and navigated through the WordPress installer. After a brief set up, I customized a really barebones page, and took a screenshot for my final deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/c31f1bfd-3fb8-4af8-9f3f-ed274cd2b408)

### Part 10 - Deliverables

At this point I was ready to start capturing screenshots for my deliverables. [My submission can be viewed at this link.](https://docs.google.com/document/d/1vpJqr4Q6zgFX9JtR5vakbFO0VJ4OcSfKpyjk0p9ebCg/edit?usp=sharing)

**Deliverable 01 - Screenshot showing PuTTY or powershell SSH session from `MGMT01-isaiah`.**

> This screenshot shows me remote connecting into the isaiah-account on DOCKER01-isaiah, after setting up, configuring, and joining it to the domain. I then run the command `sudo -i` to elevate to root. I then run a ping command on champlain.edu, showing that I am in fact connected to the internet and able to receive packets.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7b01ff46-b94b-4e00-b249-b11ec0b18c1b)

**Deliverable 02 - Confirm the Docker Service is running and provide a screenshot.**

> This screenshot shows me running the command sudo systemctl status docker, showing Docker up and running after my installation.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/302ac082-02c4-44f0-b21a-ecdb45c58202)

**Deliverable 03 - Confirm that your sudo user can access and print out version information.**

> This screenshot shows me running the command docker version, highlighting that my account now has the permissions to view this after adding it to the Docker group.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a7ccd46f-e851-4e65-8d95-02980cad84b1)

**Deliverable 04 - After running the docker hello world application as your named user, explain what has happened.**

> In this screenshot I run the command docker run hello-world. In the first part it shows that it is unable to locally find the hello-world application. It then goes and pulls hello-world image from the docker hub. After finishing downloading it, the hello-world image is put into a container which then actually executes the hello-world output. Docker then hands this to the terminal that I am in.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/73d70e21-00be-46f8-bb74-31a4480c40c7)

**Deliverable 05 - Provide a screenshot that shows the docker-compose version.**

> This screenshot shows me running the command docker-compose --version showing the current installed version of Docker Compose after its installation.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/09643d55-deba-4886-ae46-3104081d412f)

**Deliverable 06 - Provide a screenshot showing your custom Docker "Hello Message"**

> This screenshot shows me running the command docker run --rm archlinux:latest /bin/echo “HELLO SYS-265 NOT SO SNOWY DAYS”, which pulls down an Arch Linux image, evokes the echo command, and then prints out my custom message.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4a3f522e-8f68-4119-aeb6-e90d036884de)

**Deliverable 07 - Run the following commands, and answer this: based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?**

> In this screenshot I run the command `cat /etc/lsb-release`, which prints out the current version of Ubuntu. Afterwards, I run the command `echo “Current Kernel is $(uname -a)”` which prints out the kernel being used by DOCKER01-isaiah. I then run `docker run -it archlinux /bin/uname -a` to evoke a docker container and print out it’s kernel. As you can see,  the actual kernel information is the same. This is because the kernel is what’s essentially at the core of the operating system controlling the various physical computer components. I’m assuming docker essentially hands down the kernel information into the Arch Linux image, so that it is able to use these parts in the same way `DOCKER01-isaiah` does.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/13ad8f5f-d310-45aa-9d4a-1c6c51a309ea)

**Deliverable 08 - Research the docker run command.  What does the -d and -P mean?**

> Essentially `-d` detaches the container,  and runs the application in the background so that way I can still access the terminal, and `-P` is used to publish all the exposed ports within the container to a specific port on the host machine.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/173528c5-0773-4595-840d-fa8147c33ad3)

**Deliverable 09 - Screenshot showing a browsing session between `MGMT01-isaiah` and `DOCKER01-isaiah` on the port shown in docker ps.**

> This screenshot shows me connecting to the basic networking python docker application by connecting docker01-isaiah on port 32768 (the random port selected from deliverable 8). I then run a hostname command in powershell to show that I’m connected from MGMT01-isaiah.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a1c678ce-2393-4834-b529-28c70cf11d4a)

**Deliverable 10 - Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.**

> This screenshot shows MGMT01-isaiah connected to docker01-isaiah/welcome-to-isaiah-rivers-dockerized-wordpress, which is my very barebones dockerized wordpress page. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/562f5481-fd2f-4183-ba1f-2797e43b5041)

# Further Research

### What's the purpose of the `127.0.1.1` loopback address vs the `127.0.0.1` loopback address?
> The `127.0.1.1` address is used for systems without a permanent IP address as a workaround for some software. This is because some software expect the system hostname to be resolvable to an IP address with a canonical fully qualified domain name. This does not always work as system hostnames and domain names are two different things, and therefore a loopback address of `127.0.1.1` stored in the `/etc/hosts` file is used to resolve the issue.
> 
> Source - https://unix.stackexchange.com/questions/731630/what-is-the-purpose-of-the-127-0-1-1-entry-in-etc-hosts

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
 
