# Navigation
* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#objectives)
    * [Completing the Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#completing-the-lab)
        * [Part 01 - Prepare an OU, user & workstation](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#part-01---prepare-an-ou-user--workstation)
        * [Part 02 - Preparing to deploy software via GPO](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#part-02---preparing-to-deploy-software-via-gpo)
        * [Part 03 - Deploying Software via GPO](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#part-03---deploying-software-via-gpo)
        * [Part 04 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#part-04---deliverables)
* [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-05-%E2%80%90-AD-Group-Policy-&-Software-Deployment#further-research)
    * [Object one]()

# Main Lab
## Overview

In this short lab I worked to familiarize myself with how to deploy software through group policies. 

## Objectives
* Set up a share on `MGMT01-isaiah` to deploy software
* Editing OUs through PowerShell
* Set up a group policy for deploying software
* Use PowerShell to filter through event logs

***
## Completing the Lab

### Part 01 - Prepare an OU, user & workstation

To start I booted up MGMT01-isaiah, and navigated to _Active Directory Users and Computers_. Once here I made a new OU underneath `isaiah.local` named _Test OU_. I then added both my `isaiah` account and `WKS01-isaiah` to the OU.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a0e7c04e-9338-4e2e-8e43-0601782751a4)

After this I booted up PowerShell to create a new OU named _Software Deploy_, and move my objects out of _Test OU_ into my newly created OU, and then delete _Test OU_. I did this by running the following commands:

    # Create OU called Software Deploy under isaiah.local domain
    New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=isaiah,DC=local"
    
    # Move computer WKS01-isaiah into the Software Deploy OU
    Move-ADObject -Identity "CN=WKS01-isaiah,OU=Test OU,DC=isaiah,DC=local" -TargetPath "OU=Software Deploy,DC=isaiah,DC=local"
    
    # Move account "Isaiah River" into the Software Deploy OU
    Move-ADObject -Identity "CN=Isaiah River,OU=Test OU,DC=isaiah,DC=local" -TargetPath "OU=Software Deploy,DC=isaiah,DC=local"

    # Delete the OU named "Test OU"
    Get-ADOrganizationalUnit -identity "OU=Test OU,DC=isaiah,DC=local" | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false

After this I took a screenshot of each command and their output for my first deliverable. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8930cc5d-5a73-4774-bc2d-1bc38966960a)


### Part 02 - Preparing to deploy software via GPO

I moved onto deploying software through Group Policy Objects, but before I had to set up a share for doing so. I started by downloading the installer for Putty via `MGMT01-isaiah`. After this I opened up Server Manager, and navigated to "Add roles and features". I then ensured that under server roles I had enabled File Server and File Server Resource Manager under File and Storage Services > File and iSCSI Services. After an install, I opened up PowerShell and ran the command `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes` to allow file shares through the firewall. Going back into Server Manager, I navigated to File and Storage Services, and then to Shares. Here I created a new share named "Software" for `MGMT01-isaiah`, and after creating the share I moved the .msi file for Putty inside of the share. I then logged into my `isaiah.river` account on `WKS01-isaiah`. I then navigated to my file share, booted up up command prompt, and ran the commands `hostname` and `whoami`. I took a screenshot for my second deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3dd2e196-2fb3-4d31-a375-e897a6c99890)

### Part 03 - Deploying Software via GPO

I began this part by first starting up  Group Policy Management on MGMT01-isaiah. I then navigated under Forest _isaiah.local > Domains > isaiah.local > Software Deploy_, and right clicking Software Deploy, I selected "Create a GPO in this domain and link it here", naming it "Deploy SW".

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/45eeb1c5-af87-481c-ad94-356bfb71cb58)

After this I edited the newly created GPO by right clicking it, and selecting "Edit". I navigated to _Computer Configuration > Policies > Software Settings > Software Installation_, and created a new package linked to the Putty .msi file located within my share.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/7bdaf799-6aef-4261-affb-7bba01f0bfe5)

I then went to `WKS01-isaiah`, and opened up command prompt. Here I ran the command `gpupdate /force` to force an update of the GPOs on the system. After selecting "Yes" to a restart, I had Putty installed on `WKS01-isaiah`.

### Part 04 - Deliverables

At this point I was ready to start capturing screenshots for my deliverables. [My submission can be viewed at this link.](https://docs.google.com/document/d/1fbTicZd--WD0JqINO1mqsTH3WUswiTn7T3tLAJZlH34/edit)

**Deliverable 01 - Screenshot showing only your Powershell commands & output on AD01 via MGMT01.**
> This screenshot shows me first running the command:
> 
> `New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=isaiah,DC=local"`
> 
> to create a new OU named Software Deploy within isaiah.local. I then move the computer object WKS01-isaiah, and the user object Isaiah River out of Test OU and  into the new Software Deploy OU with the commands:
> 
> `Move-ADObject -Identity "CN=WKS01-isaiah,OU=Test OU,DC=isaiah,DC=local" -TargetPath "OU=Software Deploy,DC=isaiah,DC=local"`
> 
> `Move-ADObject -Identity "CN=Isaiah River,OU=Test OU,DC=isaiah,DC=local" -TargetPath "OU=Software Deploy,DC=isaiah,DC=local"`
> 
> At the end I delete Test OU by first getting the OU with a Get-ADOrganizationalUnit command. I then pipe on a Set-ADObject command that disables the protection from deletion, and finally piping on a Remove-ADOrganizationalUnit which actually deletes the OU itself:
> 
> `Get-ADOrganizationalUnit -identity "OU=Test OU,DC=isaiah,DC=local" | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false`
> 
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/964793e5-da17-4e42-9cd1-7fa3e307c0ab)

**Deliverable 02 - Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it.**

> This screenshot shows me logged into my isaiah.river domain account on WKS01-isaiah, where I am accessing the share I set up on MGMT01-isaiah, which includes the .msi installer for PuTTY.
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/c370bee5-c854-4399-823d-f1cbb78d2776)

**Deliverable 03 - One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates the successful install of PuTTY from the policy Deploy on WKS01, and another similar screenshot pulling the log through PowerShell.**

> The first screenshot shows me accessing the event log showing the successful installation of PuTTY from the Deploy Software policy on WKS01-isaiah. The second screenshot shows me running a PowerShell script which pulls the system event logs, and pulls the ones that include “The install of application PuTTY release 0.80”, I then sorted and selected the first one as I had several of the same install logs as I thought the event were not being generated (I actually was just looking in the wrong place for them).

> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2dafd1b4-1148-4a31-b135-8cd5ac2af7b5)
> 
> ![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5dae6b4d-0358-4fc6-bdd7-250648f59341)

***

# Further Research

### Object 1
