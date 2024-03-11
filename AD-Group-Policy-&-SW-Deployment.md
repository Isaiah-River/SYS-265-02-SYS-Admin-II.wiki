# Main Lab
### Overview

**Objectives**
* 
***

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


### Part 02 - Deploying Software via GPO

### Part 0X - Deliverables

Deliverable 01 -

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/964793e5-da17-4e42-9cd1-7fa3e307c0ab)


***

# Further Research

### Object 1
