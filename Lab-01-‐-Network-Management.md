# Navigation

* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#objectives)
    * [Completing the Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#completing-the-lab)
        * [Part 01 - Configuring FW01-isaiah's SNMP Service](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-01---configuring-fw01-isaiahs-snmp-service)
        * [Part 02 - Configuring NMON01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-02---configuring-nmon01-isaiah)
        * [Part 03 - Installing SNMP Client on NMON01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-03---installing-snmp-client-on-nmon01-isaiah)
        * [Part 04 - Configuring WEB01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-04---configuring-web01-isaiah)
        * [Part 05 - Install SNMPD on WEB01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-05---install-snmpd-on-web01-isaiah)
        * [Part 06 - Installing SNMP Service on AD01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-06---installing-snmp-service-on-ad01-isaiah)
        * [Part 07 - Install SNMP Tools on MGMT01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-07---install-snmp-tools-on-mgmt01-isaiah)
        * [Part 08 - Enable Remote Management on AD01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-08---enable-remote-management-on-ad01-isaiah)
        * [Part 09 - SNMP Service Security Properties on AD01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-09---snmp-service-security-properties-on-ad01-isaiah)
        * [Part 10 - Querying AD01-isaiah from NMON01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-10---querying-ad01-isaiah-from-nmon01-isaiah)
        * [Part 11 - Capturing SNMP packets from NMON01-isaiah to WEB01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-11---capturing-snmp-packets-from-nmon01-isaiah-to-web01-isaiah)
        * [Part 12 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#part-12---deliverables)
* [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#further-research)
    * [Community String](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#community-string)
    * [SNMP Traps](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#snmp-traps)
    * [Object Identifiers (OID)](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-01-%E2%80%90-Network-Management#object-identifiers-oid)

# Main Lab
## Overview
In this lab, I configured SNMP services on `FW01-isaiah`, `WEB01-isaiah`, and `AD01-isaiah`.  I also configured a network monitoring system called `NMON01-isaiah`, which was used in querying our systems for SNMP properties.

## Objectives
* Set up and configure SNMP services `FW01-isaiah`, `WEB01-isaiah`, and `AD01-isaiah`.
* Set up and configure `NMON01-isaiah`.
* Familiarize myself with SNMP services.

***

## Completing the Lab

### Part 01 - Configuring `FW01-isaiah`'s SNMP Service

To begin this lab, I had to configure SNMP services on pfSense. I did this by navigating to `10.0.5.2` in a web browser, and signing into pfSense. After this I navigated to "Services" and then to "SNMP". Here I enabled SNMP Daemon, and ensured the polling port was set to 161. I then set the System Location to `Lakeside`, the System Contact to `Isaiah River`, and Read Community String to `SYS265`. Finally I set the Interface Binding to LAN, and saved my configuration.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0fd0d0e1-9cc1-43ad-ba38-ce8ef5907dad)

After saving my configuration, I had to restart SNMP services. I did this by accessing the shell on `FW01-isaiah`, and running the command `/usr/local/sbin/pfSsh.php playback svc restart SNMP`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0cf31b40-b3e1-42d5-81dd-dc00f5a14bc4)

Now I was ready to move onto configuring `NMON01-isaiah`.

### Part 02 - Configuring `NMON01-isaiah`
 
I started by wiring `NMON01-isaiah` to the SYS265-02 LAN, and booted it up, and logged in with the default credentials. I started first by changing the `root` account password with the command `passwd root`. I then added a new local account named `isaiah-adm` with the command `useradd isaiah-adm`, I then changed its password with the command `passwd isaiah-adm`. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/90c58962-1a7a-47c2-88ae-5642f15de3cd)

I then had to give my newly created `isaiah-adm` account administrative privileges. I did this by running the command `usermod -aG wheel isaiah-adm`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0d1f4866-e982-47a7-9459-1c3d1297d9be)

I then ran the command `nmtui` to configure the hostname and network settings. I started by setting the hostname to `NMON01-isaiah`. I then went to "Edit a connection" and chose to edit the ethernet connection `ens192`. Here I changed the IPv4 configuration to manual, and gave it an address of `10.0.5.11/24`, a default gateway of `10.0.5.2`, a DNS server of `10.0.5.5`, and a domain of `isaiah.local`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/dfd5cab2-f4c0-4d3e-b3a6-8550fe014222)

After this I needed to create appropriate A and PTR records for `NMON01-isaiah`. I did this by logging into `MGMT01-isaiah`, and navigating to DNS manager. Here I navigated to `AD01-isaiah`, "Forward Lookup Zones", and then to `isaiah.local`, and created a new A record. Here I gave it the name `NMON01-isaiah`, an IP address of `10.0.5.11`, and made sure to check "Create associated pointer (PTR) record".

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/445dd718-ad65-42fb-9be5-be8ecfc1b37d)

At this point I went to disable SSH into the `root` account. I did this by going onto `NMON01-isaiah`, and running the command `sudo vi /etc/ssh/sshd_config` to pull up the SSH configuration. Here I went underneath the Authentication section, and replaced `#PermitRootLogin yes` with `PermitRootLogin no`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4b9b9227-8580-4d76-a40d-5f3efba45dde)

I then saved and quit out of vi, and ran the command `systemctl restart sshd` to restart the SSH service. At this point the ability to SSH into the `root` account is disabled. I returned to `MGMT01-isaiah`, booted up PowerShell and used the command `ssh isaiah-adm@NMON01-isaiah` to remote connect to `NMON01-isaiah` with my recently created administrative account `isaiah-adm`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/80dbb923-24c2-4761-beb9-7386d4ecdd22)

At this point I went on to install a SNMP client on `NMON01-isaiah`. 
 
### Part 03 - Installing SNMP Client on `NMON01-isaiah`

I began in an SSH session into NMON0-isaiah from my MGMT01-isaiah VM. Here I ran the command `sudo yum install net-snmp-utils` to install SNMP Client.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/29321857-296d-4ade-8487-75492cb3d6bc)

After the install I installed the SNMP client, I ran the command `snmpwalk -Os -c SYS265 -v2c FW01-isaiah system` to print out some of the SNMP values from `FW01-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a5f101fe-9b48-4bfb-951d-042056db92f3)

After this I was ready to go and configure `WEB01-isaiah`. 

### Part 04 - Configuring `WEB01-isaiah`

I started configuring `WEB01-isaiah` by logging in with the default `root` credentials. From here I configured the computer similarly to how I configured `NMON01-isaiah`. I started by changing the root password with the command `passwd root`. I then used the command `useradd isaiah-adm` to create a new user, the command `passwd isaiah-adm` to change its password, and the command `usermod -aG wheel isaiah-adm` to give the user administrative privileges.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/07430058-4246-4fbe-8fd9-b76dbef95222)

I then needed to configure the hostname, IPv4 settings, and join the domain. I did this by once again using the command `nmtui` to open Network Manager TUI. Here I set the hostname to `WEB01-isaiah`. After this I navigated to "Edit a connection" and then edited the "ens192" ethernet connection. Here I changed the IPv4 configuration to manual, gave it an address of `10.0.5.200/24`, a default gateway of `10.0.5.2`, a DNS server of `10.0.5.5` and a domain of `isaiah.local`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/de129e3b-a63b-422a-abd3-06e479bf36fc)

After this I needed to create appropriate A and PTR records for `NMON01-isaiah`. I did this by logging into `MGMT01-isaiah`, and navigating to DNS manager. Here I navigated to `AD01-isaiah`, "Forward Lookup Zones", and then to `isaiah.local`, and created a new A record. Here I gave it the name `WEB01-isaiah`, an IP address of `10.0.5.200`, and made sure to check "Create associated pointer (PTR) record".

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2525f86c-78b1-46c6-9c62-80dde683bd97)

At this point I had to once again go and disable the ability to SSH into the `root` account. I did this by going onto `WEB01-isaiah`, and running the command `sudo vi /etc/ssh/sshd_config` to pull up the SSH configuration. Here I went underneath the Authentication section, and replaced `#PermitRootLogin yes` with `PermitRootLogin no`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/645cbd45-e298-460e-baf3-611bbfcef1a3)

I then saved and quit out of vi, and ran the command `systemctl restart sshd` to restart the SSH service. At this point the ability to SSH into the `root` account is disabled. I returned to `MGMT01-isaiah`, booted up PowerShell and used the command `ssh isaiah-adm@WEB01-isaiah` to remote connect to `WEB01-isaiah` with my recently created administrative account `isaiah-adm`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e70be9b1-92b3-4187-8f9b-f9daceb76f64)

I was now ready to move onto setting up SNMPD.

### Part 05 - Install SNMPD on `WEB01-isaiah`

I started by installing SNMPD with the command `sudo yum install net-snmp-utils net-snmp`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2c4424b1-bfc3-4f8a-b327-124f53c7387b)

After my install, it was time to configure SNMPD. I started by backing up the configuration files by navigating to the `/etc/snmp/` with the command `cd /etc/snmp/`. After this I ran the command `sudo mv snmpd.conf snmpd.conf.backup` to rename the file `snmpd.conf` to `snmpd.conf.backup`. I then ran the command `sudo vi snmpd.conf` to create and edit a new configuration file.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3861701e-c988-4cf9-b5cd-896617b2fcdd)

Here I put the following code into the configuration.

    com2sec myNetwork 10.0.5.0/24 SYS265
    group myROGroup v2c myNetwork
    view all included .1 80
    access myROGroup "" any noauth exact all none none

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/be831f95-96fa-40ae-b7f4-b8000fdd8f7a)

I then saved and quit out of vi editor, and enabled and started the SNMPD service. I did this by first running the command `systemctl enable snmpd` and then the command `systemctl start snmpd`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5f4d2eac-2f9a-4936-913c-d2b2ce2daade)

After this, I used the command `systemctl status snmpd` to ensure that SNMPD was up and running correctly. I then added port 161/udp to the firewall using the command `sudo firewall-cmd --zone=public --add-port=161/udp --permanent`, and restarted the firewall with the command `sudo firewall-cmd --reload`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/889dc4bf-ccd9-49a9-a596-4133e6399cdc)

After this I exited out of WEB01-isaiah, and remote connected to NMON01-isaiah. Here I ran the command `nslookup 10.0.5.200`, after this I ran the command `snmpwalk -Os -c SYS265 -v2c web01-isaiah system`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7bb47858-ac8c-464d-aa19-58f945fec084)

Now I was ready to move onto installing SNMP services on `AD01-isaiah`.

### Part 06 - Installing SNMP Service on `AD01-isaiah`

I started installing SNMP services on `AD01-isaiah` by navigating to server manager on `MGMT01-isaiah`. After this I went to "Add roles and features". Here I selected `AD01-isaiah`, and skipped through the wizard until I got to the features. Here I enabled SNMP services, and finished through the wizard.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d31d872c-5e04-4f79-8269-9c0b11d695a2)

I now needed to install SNMP tools on `MGMT01-isaiah`. 

### Part 07 - Install SNMP Tools on `MGMT01-isaiah`

In order to install SNMP tools, I once again went into server manager on `MGMT01-isaiah`, and then to the "Add roles and features" wizard. Here I selected `MGMT01-isaiah` in the server selection, and went to "Features". I then expanded "Remote Server Administration Tools", and expanded "Feature Administration Tools". Here I enabled "SNMP Tools", and finished the wizard and installation. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f93f8e90-1264-485c-ab94-f3085ef98468)

I now needed to actually enable remote management on `AD01-isaiah`.

### Part 08 - Enable Remote Management on `AD01-isaiah`

I started by going into server manager, and under "AD DS" I right clicked `AD01-isaiah`, and selected computer management.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4190fa51-2254-4205-be26-3f447ea6a637)

After an attempt at connecting, I recieved an error message.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0ceb783f-5ab9-4aba-9ba2-5d38242f8d3e)

In order to resolve this I needed to adjust the Firewall properties on `AD01-isaiah`. In order to accomplish this I first launched PowerShell on `MGMT01-isaiah`. I then used the command `ssh isaiah.river-adm@isaiah.local@AD01-isaiah` to log into the domain account `isaiah-adm` on `AD01-isaiah`. However, this did not work. In order to resolve this I needed to allow the ability to SSH into `AD01-isaiah`. I did this by booting up `AD01-isaiah`, here I ran the command `Powershell` to initiate a PowerShell. I then ran the commands `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0` and `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` to install SSH capabilities.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d3ba5878-50e5-4ccd-a3ca-58dd5599ab47)

After this I needed to configure SSH for my initial use, I did this by running the command `Start-Service sshd` to start the SSH service, and then the command `Set-Service -Name sshd -StartupType 'Automatic'` to set the startup type to automatic.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/297cf57c-bd07-4323-8737-93b787e4ebf2)

At this point I should be able to SSH into `AD01-isaah`. I went back to `MGMT01-isaiah`, and ran the command `ssh isaiah.river-adm@isaiah.local@AD01-isaiah` to log into the domain account `isaiah-adm` on `AD01-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a59dd075-16d0-4510-b95f-92f74f210245)

Now I was remote connected into `AD01-isaiah`, I ran the command `Powershell` to start a PowerShell session. I then ran the command `NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True` to enable remote event log management, and resolving the issue when trying to remote manage `AD01-isaiah` from the server manager.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7d4e237d-2af2-45d3-ba11-9854ddd6dbd7)

I once again attempted to remote manage `AD01-isaiah`, this time with success. I was then ready to move on to adjust my SNMP properties.

### Part 09 - SNMP Service Security Properties on `AD01-isaiah`

After starting Computer Management for `AD01-isaiah`, I expanded "Services and Applications", and navigated to "Services" and then "SNMP Services". I right clicked "SNMP Services" and selected properties. Underneath the "Security" tab, I added a new accepted community string named `SYS265`, and underneath "Accept SNMP packets from these hosts" edited `localhost` to `NMON01-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/cb50c600-6384-4391-ace7-68fde022e6ba)

I applied and saved my adjustments and restarted SNMP services by expanding "SNMP Services" in the right bar of "Computer Management". Here I selected "More Actions" and selected "Restart".

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2c7fe2df-88dd-4693-992a-9a54a496bd84)

Next up was querying `AD01-isaiah` while remotely connected to `NMON01-isaiah` for a deliverable.

### Part 10 - Querying `AD01-isaiah` from `NMON01-isaiah`

I started by remote connecting into the local `isaiah-adm` account on `NMON01-isaiah` by using the command `ssh isaiah-adm@nmon01-isaiah`. I then ran the command `snmpwalk -Os -c SYS265 -v2c AD01-isaiah | wc -l` to print out how much SNMP information was available. In my case, there were 11981 lines.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9ced9403-5c48-4c0f-9f85-2f736a379c9e)

After this I ran the command `snmpwalk -Os -c SYS265 -v2c ad01-isaiah system`, and screenshotted the output for a deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7f713706-d989-4052-b64b-2692e7b2b5f8)

For my next deliverable I went to capture some SNMP packets between `NMON01-isaiah` and `WEB01-isaiah`

### Part 11 - Capturing SNMP packets from `NMON01-isaiah` to `WEB01-isaiah`

I started by opening a remote connection on `WEB01-isaiah` with the command `ssh isaiah-adm@web01-isaiah`. I then ran the command `sudo tcpdump -i ens192 port 161 -c10 -AAA` to start listening to port 161 on the ethernet connection for a count of 10 packet. In order to receive some packets, I then opened another PowerShell window, and remote connected to `NMON01-isaiah` with the command `ssh isaiah-adm@nmon01-isaiah`. I then ran the a similar system query as before, but this time on `WEB01-isaiah` instead of `AD01-isaiah`. I did this with the command `snmpwalk -Os -c SYS265 -v2c web01-isaiah system`. I then saw the SNMP packets pop up on the `WEB01-isaiah` PowerShell window.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/cf937e4d-ed83-4858-9c7b-5dd9aefe999c)

### Part 12 - Deliverables

At this point I was ready to start capturing screenshots for my deliverables. [My submission can be viewed at this link.](https://docs.google.com/document/d/1blIe-ptyAmP6d6s0AsZ7qYycRKgBAmPXYjhrpatGI_s/edit?usp=sharing)

**Deliverable 1 - Output that shows some of the SNMP values from `FW01-isaiah`**

> For this deliverable I had to screenshot of the output of running the command `snmpwalk -Os -c SYS265 -v2c FW01-isaiah system` on `NMON01-isaiah` which shows some of the SNMP values from FW01-isaiah including information such as the system contact, name, and location.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/88755092-af2b-419c-8464-ff8adea81aab)

**Deliverable 2 - Provide the output from the commands `nslookup 10.0.5.200` and `snmpwalk -Os -c SYS265 -v2c WEB01-isaiah system` run on `NMON01-isaiah`**

> In this deliverable, I had to provide the output from running the commands `nslookup 10.0.5.200`, and then `snmpwalk -Os -c SYS265 -v2c web01-isaiah system` on `NMON01-isaiah`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e9a215c4-86be-42d6-88bf-da240662c12d)

**Deliverable 3 -  Provide the output of the SNMP system values on `AD01-isaiah`**

> For this deliverable I had to provide the output of the SNMP system values on `AD01-isaiah` by running the command `snmpwalk -Os -c SYS265 -v2c ad01-isaiah system` from `NMON01-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6bf915bf-0687-41c5-8651-6cd757bbaac2)

**Deliverable 4 - Provide a screenshot from the tcpdump session on `WEB01-isaiah` that shows the clear text community string.**

> For this last deliverable I had to connect to `WEB01-isaiah` and run the command `sudo tcpdump -i ens192 port 161 -c10 -AAA` to start listening to port 161 on the ethernet connection for a count of 10 packet. In order to receive some packets, I then opened another PowerShell window, and remote connected to `NMON01-isaiah` with the command `ssh isaiah-adm@nmon01-isaiah`. I then ran the a similar system query as before, but this time on `WEB01-isaiah` instead of `AD01-isaiah`. I did this with the command `snmpwalk -Os -c SYS265 -v2c web01-isaiah system`. I then saw the SNMP packets pop up on the `WEB01-isaiah` PowerShell window.


![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/51c3816a-aa8f-425f-8e3b-f50dd0636803)

After successfully finishing capturing my deliverables, I ensured to capture snapshots on each of my VMs.

***

# Further Research
### Community String
> A community string is used by SNMP in order to identify device statistics. Community strings are only used by ICMP v1 and v2 devices. ICMP v3 makes use of a username and password for authentication
> 
> Source - https://www.paessler.com/whatisansnmpcommunitystring

### SNMP Traps
> An SNMP trap is a "trap" that is triggered when certain conditions are met. This then sends a message to the SNMP management system containing information about the event. These traps might include variables such as whether or not the device is still up and running, or if certain storage or network thresholds have been passed.
> 
> Source - https://www.netreo.com/blog/snmp-traps-definition-types-examples-best-practices/

### Object Identifiers (OID)
> An object identifier is essentially a tag for a certain object. For example if you are trying to measure if a storage space on a remote device passes a threshold by using SNMP, you would need to set up a trap making use of the OID that refers to the storage space on that device.
> 
> Source - https://www.dpstele.com/snmp/what-does-oid-network-elements.php

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>