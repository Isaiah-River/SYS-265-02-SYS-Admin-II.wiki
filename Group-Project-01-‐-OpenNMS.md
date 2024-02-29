# Navigation

* [Main Project](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#main-project)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#objectives)
    * [Completing the project](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#completing-the-project)
        * [Part 01 - Installing and onfiguring PostgreSQL](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#part-01---installing-and-configuring-postgresql)
        * [Part 02 - Installing and configuring OpenNMS](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#part-02---installing-and-configuring-opennms)
        * [Part 03 - Web configuration](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#part-03---web-configuration)
        * [Part 04 - Setting up an alarm for when nodes go down](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#part-04---setting-up-an-alarm-for-when-nodes-go-down)
        * [Part 05 - Setting up an alarm for when disk usage is past a threshold](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#part-05---setting-up-an-alarm-for-when-disk-usage-is-past-a-threshold)
        * [Part 06 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#part-06---deliverables)
    * [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#further-research)
        * [GPG Key](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-01-%E2%80%90-OpenNMS/#what-is-a-gpg-key)

# Main project
## Overview
For this group project we looked into various network monitoring systems, and chose one to install, configure, and implement into our VM environment. Our group decided to focus on OpenNMS.

## Objectives
* Set up and configure PostgreSQL
* Set up and configure OpenNMS
* Configure OpenNMS through the web GUI
* Set up alarms for when two hosts go down, and for when disk space usage is beyond a certain threshold

***

## Completing the project
### Part 01 - Installing and configuring PostgreSQL

I started by logging into `MGMT01-isaiah` and starting a PowerShell session. I ran the command `ssh isaiah-adm@NMON01-isaiah` to remote connect into `NMON01-isaiah`. To avoid any issues with my configuration, I began by running the command `sudo yum update -y` to update the yum installer.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/fb814b85-89f3-4352-90c2-8c860c83eea1)

After this I had to install and configure PostgreSQL, which is a prerequisite for setting up OpenNMS. I installed PostgreSQL by running the following commands:

    # Add PostgreSQL 12 package repository
    sudo yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm

    # Install PostgreSQL 12 client and server
    sudo yum install postgresql12-server postgresql12 -y

After installing PostgreSQL, I had to configure it. To start I had to initialize the database. I did this by running the command `sudo /usr/pgsql-12/bin/postgresql-12-setup initdb`. I then enabled PostgreSQL on system boot and started it immediately with the command `sudo systemctl enable --now postgresql-12`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/626972d8-0fe4-4799-b25f-1f2997682354)

After starting PostGreSQL, I had to create an OpenNMS database user and password. I did this by running the command `sudo -i -u postgres createuser -P opennms`, which prompted to add a password to the account. This created a user named `opennms` with my selected password. I then ran the command `sudo -i -u postgres createdb -O opennms opennms` to create an empty database and set the owner to the `opennms` user.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d83f45c0-3e41-4a9a-b154-fc04aaa767ba)

I then adjusted the PostGreSQL superuser password with the command `sudo -i -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'Insert_Password';"`, replacing `Insert_Password` with my actual chosen password.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/1356b3a6-d931-4030-849c-59df6840ca47)

I then had to adjust the access policy for PostgreSQL to use MD5. I did this by opening the configuration file for PostgreSQL using the command `sudo vi /var/lib/pgsql/12/data/pg_hba.conf`. At the bottom I adjusted the settings for Horizon accessing the database over the local network, changing both IPv4 and IPv6 local connections to use `md5` instead of `ident` under method.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8f199f74-f217-49d6-b220-5b5c9ca608b3)

With my configuration file set, I ran the command `sudo systemctl reload postgresql-12` to reload PostgreSQL, and went on to install OpenNMS.

### Part 02 - Installing and configuring OpenNMS

To start, I added the OpenNMS repository, and imported the GPG key by running the following commands:

    # Add the OpenNMS repository
    sudo yum -y install https://yum.opennms.org/repofiles/opennms-repo-stable-rhel7.noarch.rpm

    # Import the GPG Key
    sudo rpm --import https://yum.opennms.org/OPENNMS-GPG-KEY

I then installed OpenNMS and the various components I needed for it by running the following commands:

    # Install OpenNMS
    sudo yum -y install opennms

    # Install epel-release
    sudo yum -y install epel-release

    # Install R-Core
    sudo yum -y install R-core

    # Install Yum-Utils
    sudo yum -y install yum-utils

After installing these components, I disabled auto updates for OpenNMS Horizon by running the command `sudo yum-config-manager --disable opennms-repo-stable-*`. With this done, I was ready to move onto configuring OpenNMS for use. I started by configuring the PostgreSQL database access with the command `sudo -u opennms vi /opt/opennms/etc/opennms-datasources.xml`. Here I adjusted the configuration in relation to the information and passwords I set up when configuring PostgreSQL as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7899d075-d1a4-48fe-85b4-36b6cad89c13)

I saved and exited out of the configuration, and ran the command `sudo /opt/opennms/bin/runjava -s` to detect and assign Java environment and persist in `/opt/opennms/etc/java.conf`. I then ran the command `sudo /opt/opennms/bin/install -dis` to initialize the database and detect system libraries persisted in `/opt/opennms/etc/libraries.properties`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8f540571-de1b-4fc6-8a94-2ebfdf27fd56)

I then enabled and started OpenNMS by running the command `sudo systemctl enable --now opennms`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8afa48e6-bd52-4620-92c2-ba6ca0ace81f)

I then had to adjust my firewall settings. I did so with the following commands:

    # Allow connection to the web UI from your network
    sudo firewall-cmd --permanent --add-port=8980/tcp
    sudo firewall-cmd --reload

    # Enable Masquerade to allow port forwarding
    sudo firewall-cmd --permanent --add-masquerade

    # Forward SNMP Trap UDP port 162 to 10162
    sudo firewall-cmd --permanent --add-port=162/udp
    sudo firewall-cmd --permanent --add-port=10162/udp
    sudo firewall-cmd --permanent --add-forward-port=port=162:proto=udp:toport=10162
    sudo firewall-cmd --reload

With my Firewall configured, I ran the command `snmptrap -v2c -c SYS265 10.0.5.11 '' 1.3.6.1.4.1.2021.991.17 .1.3.6.1.2.1.1.6.0 s "Test Trap"`

### Part 03 - Web configuration

After finishing my install of OpenNMS, I launched a browser on `MGMT01-isaiah`, and connected to `10.0.5.11:8090/opennms` to connect to connect through the web GUI. Here I logged in with the default credentials of a username of `admin`, and a password of `admin`. After this I navigated to settings in the top right corner, I then navigated to "Manually add an interface" under "Provisioning". I then added the IP addresses of `FW01-isaiah` (`10.0.5.2`), `MGMT01-isaiah` (`10.0.5.10`),  `AD01-isaiah` (`10.0.5.5`), `WEB01-isaiah` (`10.0.5.200`), and `NMON01-isaiah` (`10.0.5.11`). I then navigated to info and then nodes to confirm that each of my interfaces were there.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/ea6e6fbf-f3e5-4b1d-a779-0db842a78f0a)

I then changed the community string for each of my nodes. I did this by once again navigating to the Admin settings tab in the top right. From here I found “Configure SNMP community names by IP address”.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/774519f8-ceb2-49a4-a821-2846697e2308)

Here I looked up the IP addresses for connected nodes, and adjusted the v1/v2c specific parameters to read and write to the SYS265 community string.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9377066f-3443-453b-9ab1-e59b5e9de89a)

With my nodes correctly added, I was ready to move on  to configuring my alarms.

### Part 04 - Setting up an alarm for when nodes go down

In order to start setting up alarms, I navigated back to the "Admin" settings in the top right. I then found "Configure notifications" under "Event Management", and selected "Configure event notifications". I started by disabling the default "nodeDown" event. I then clicked the "Add new event notification" button. I then searched for `OpenNMS-defined node event: nodeDown`, selected it, and hit next.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2cf51fad-8552-4e74-a379-5e13fba6f779)

Here I set the range of IPs to the Linux systems by filling the rule in with `IPADDR IPLIKE 10.0.5.11,200`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/ee3d7ad0-6884-4883-b4da-7e5e3e5aa705)

I then clicked validate rule, and confirmed that my IP addresses for each Linux system were here and correct. I then continued to choose the path. Here I then set the path configuration as seen below:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5e517a99-7008-4e03-91dd-3c86d4d41a0c)

I clicked finish, and made sure to enable my new event notification. I then went back and repeated this step for my Windows PC's IP range, and a similar path configuration. This concluded my alarms for when nodes go down.

### Part 05 - Setting up an alarm for when disk usage is past a threshold

### Part 06 - Deliverables

[My submission can be viewed at this link.](https://docs.google.com/document/d/17qdyjN8fiYO800L0RJQFAaQ4LLrokTCLYpKMjtDHj4w/edit?usp=sharing)

**Deliverable 1 - What Server Monitoring Software are you using, and reference where you got it.**

For our group project, we decided to use OpenNMS, a free network monitoring service. The repo can be found at [this link](https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm).

**Deliverable 2 - Provide the build and configuration instructions for your clients and your Network Management Server Software, such that another SYS265 student can duplicate your installation.**

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d602c9fd-c4d0-43c3-b6f0-59005965378e)

**Deliverable 3 - Review successfully installed and configured solution.**

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/ab572a7a-2a99-4fbf-93df-59e268152a8f)

**Deliverable 4 - Develop a test that shows an alert when two of your hosts go down (test on Linux and Windows).**

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/10db1af5-42b2-41b6-9a8e-f4b99ee038ee)

**Deliverable 5 - Develop a test that shows an alert when one of your monitored assets hard drives passes a threshold (Linux or Windows).**

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/1e130ffa-5bb4-4e1e-a2e5-56a1e6bf1456)

**Deliverable 6 - What are the pros and cons of this software? Would you recommend it?**

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9660cb68-93be-4fc8-b493-46d95eae9e44)

**Deliverable 7 - Provide a team video demo**

Link to folder with Team Video Demos:

https://drive.google.com/drive/folders/1kl-YC2z7iX3J9d28_JprGqHo7bL6XjGA?usp=drive_link

Part 1 - Successfully installed and configured solution review:

https://drive.google.com/file/d/1oxBh89ucz-YFDVEOoBfLlcH3m0Sr31PV/view?usp=drive_link

Part 2 - Test that shows an alert when two of your hosts go down:

https://drive.google.com/file/d/1AX6T89r7RxcgxrdWKMRvbIRAYZLZtXng/view?usp=drive_link

Part 3 - Test that shows an alert when one of your monitored assets' hard drives passes a threshold:

https://drive.google.com/file/d/1Zdj_MhktuoMcw57CzU0vMv4vf0O6ua3J/view?usp=sharing

Part 4 - What are the pros and cons of OpenNMS:

https://drive.google.com/file/d/1lv6BveABlx99nJcQVp8EQCnetB6m3qya/view?usp=drive_link

***

# Further Research
### What is a GPG key?
> A GPG key is essentially the software equivalent to a digital certificate. It provides authentication that the software you are downloading is in fact the untampered, actual product in which you are attempting to download. GPG keys make use of a system of both "public" and "private" keys for the encryption and signing of messages or data.
> 
> Source - https://www.privex.io/articles/what-is-gpg

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>