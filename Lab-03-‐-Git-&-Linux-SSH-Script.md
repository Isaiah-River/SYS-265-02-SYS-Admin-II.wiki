# Navigation

* [Main Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#main-lab)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#objectives)
    * [Completing the Lab](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#completing-the-lab)
        * [Part 01 - Installing Git on DOCKER01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-01---installing-git-on-docker01-isaiah)
        * [Part 02 - Cloning SYS265-Github repository to DOCKER01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-02---cloning-sys265-github-repository-to-docker01-isaiah)
        * [Part 03 - An attempt at adding, committing and pushing to GitHub](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-03---an-attempt-at-adding-committing-and-pushing-to-github)
        * [Part 04 - Setting up GitHub Token for my SYS265 GitHub Repo](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-04---setting-up-github-token-for-my-sys265-github-repo)
        * [Part 05 - Git Clone](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-05---git-clone)
        * [Part 06 - Git on Windows](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-06---git-on-windows)
        * [Part 07 - Pulling from DOCKER01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-07---pulling-from-docker01-isaiah)
        * [Part 08 - Installing Git on WEB01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-08---installing-git-on-web01-isaiah)
        * [Part 09 - Creating SSH key pair](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-09---creating-ssh-key-pair)
        * [Part 10 - Configuring Git on WEB01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-10---configuring-git-on-web01-isaiah)
        * [Part 11 - Hardening Script](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-11---hardening-script)
        * [Part 12 - Testing secure-ssh.sh on DOCKER01-isaiah](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-12---testing-secure-sshsh-on-docker01-isaiah)
        * [Part 13 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#part-13---deliverables)
* [Further Research](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Lab-03-%E2%80%90-Git-&-Linux-SSH-Script#further-research)

# Main Lab

## Overview

The goal of this lab was to familiarize ourselves with working with Git, and pushing and pulling from a GitHub repository. Towards the end of the lab, I set up a .sh script that was an introduction into streamlining automation across various systems.

## Objectives

* Install and configure Git on `DOCKER01-isaiah`, `WEB01-isaiah`, and `MGMT01-isaiah`.
* Familiarize ourselves with using Git.
* Creating and implementing SSH keys.
* Create a script that:
    * Creates a user with a provided parameter.
    * Creates a home directory, and copying a public SSH key into the home directories .ssh folder,
    * Changes the permissions of the .ssh folder and public key.
    * Disables the ability to login through the root account.

## Completing the Lab

### Part 01 - Installing Git on `DOCKER01-isaiah`

I started by installing Git on `DOCKER01-isaiah`. I did this by first running the command `sudo apt-get update` to ensure that the apt installer was up to date. After this I ran the command `sudo apt install git-all` to install Git. After a brief install I could move onto cloning my GitHub wiki to `DOCKER01-isaiah`.

### Part 02 - Cloning SYS265-Github repository to `DOCKER01-isaiah`

In order to clone my GitHub repository, I first ensured that I was in my home directory. I then ran the command `git clone https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II`, which made a copy of my SYS-265 repo within a directory of the same name.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e75bc366-98e3-4396-929a-cb61fec39a05)

### Part 03 - An attempt at adding, committing and pushing to GitHub.

I started by creating a directory for holding all my SYS265 configuration files. I did this by first going into my newly cloned repo, and using the command `mkdir SYS265`. Within this directory I made another directory called `DOCKER01`. I then moved my files for my dockerized WordPress, as well as my dockerized ownCloud from my docker project into this newly created directory.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6fa964c6-1724-442d-b4c9-da154b294f96)

After this I made sure I was in the `/SYS265/DOCKER01` directory, where I ran the command `echo "DOCKER01 Configuration" >> README.md` to create a readme file within the `/DOCKER01` directory. I then ran the command `git add .` to ready my changes to the GitHub, and then the command `git status` to view these changes. I ran the command `git push`, and provided my username and password. It was then I ran into an issue, I found that password authentication on GitHub has been removed since 2021. In order to resolve this, I went on to set up a GitHub access token to be able to access my repository.

### Part 04 - Setting up GitHub Token for my SYS265 GitHub Repo

I had to set up a GitHub token so that I would be able to push to my repo. I did this by launching a web browser, and logging into GitHub, and under my account navigating to settings. I then went to "Developer Settings", and found "Personal Access Tokens". I then clicked "Generate New Token (Classic)", and filled out the appropriate sections. I saved the token generated and saved it in a safe location. I then opened back up to my remote connection into `DOCKER01-isaiah`, and tried using `git push` again, this time using my personal access token in place of my password. This resolved my issue, and I took a screenshot of my uploaded README.md file for my first deliverable.

### Part 05 - Git Clone

In this next part, I familiarized myself with recovering locally deleted file. I started by deleting the README.md file from my `DOCKER01` configuration directory with the command `rm README.md`. I then recovered the file with the command `git checkout .`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9f69452f-b195-4a5c-a103-44594a348564)

I then moved onto working with Git on Windows.

### Part 06 - Git on Windows

Opening a web browser on `MGMT01-isaiah`, I went and downloaded the latest 64-bit version of Git. After an installation, I made a directory on my desktop called "GitHub", and then navigated within the folder through Git. I then ran the command `git clone https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II` to make copy of my repo on `MGMT01-isaiah`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/037fd037-1a4f-4b11-9e08-1c3c25270d88)

I then navigated inside my "SYS265" folder, and made a new directory called "MGMT01". I then ran the command `echo hostname >> README.md` to create the README.md file with the content "hostname".

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/1018b16a-9b64-411a-94cf-6bc5ac182ca1)

I then ran the commands `git add .` to add README.md to the files to be pushed, `git commit -m "Added a readme from MGMT."` to add a commit message, and then finally `git push`, providing my token when prompted. This pushed my file to my GitHub, which I screenshotted for my third deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/c7ab4f97-3abe-496b-b973-f87ee083d2ab)

The README.md file simply had text saying "hostname" instead of reading "mgmt01-isaiah" as intended. In order to correct this I removed the README.md file with the command `rm README.md`, and then ran the command `echo $(hostname) >> README.md` to actually put the hostname into the file as intended. I once again added, committed, and pushed the file, this time giving it a message reading "oops.". I screenshot the upload for my fourth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/b42da472-9261-4e78-bc59-305a0f9b89ef)

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/baeac2a9-a461-4ffd-95b0-3d34f7366f1a)

### Part 07 - Pulling from `DOCKER01-isaiah`

Now that I pushed on `MGMT01-isaiah`, `DOCKER01-isaiah` was out of sync. In order to resolve this I went back to my connection into `DOCKER01-isaiah`, and ran the command `git pull` to pull the latest version of the repo. I took a screenshot of `DOCKER01-isaiah` pulling the new README.md file for my fifth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e3d2914a-edc0-44a5-8dfa-fa13d387a4b6)

With this done, I moved on to installing Git on WEB01-isaiah.

### Part 08 - Installing Git on `WEB01-isaiah`

I started by opening up a remote connection to `WEB01-isaiah`. Here I ran the command `sudo yum install git-all` to install Git. After a brief install, I then cloned my repository to `WEB01-isaiah` with the command `git clone https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6780bf6b-144d-4110-9085-44f4b723e9c7)

After this I navigated into the cloned directory, and ran the command `mkdir -p linux/{public-keys,centos7}` to make the directory "linux" and two sub directories: "public-keys", and "centos7". I then made a file within the centos7 directory called "secure-ssh.ss". This file is going to be used to automatically create a new SSH user, copy a public SSH key into the accounts .ssh directory, and disables the ability to remote connect into root. I then moved on to create my private and public SSH keys that I will use in order to finish my script.

### Part 09 - Creating SSH key pair

I started by navigating to my "public-keys" directory, and running the command `ssh-keygen -t rsa -C "SYS265"` to generate a public and private SSH key with the comment "SYS265", leaving the default location, and skipping past the passphrase. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/b50cb092-68be-402e-9f2c-50a56a432239)

I then made a copy of my public key within the "public-keys" directory with the command `cp ~/.ssh/id_rsa.pub .`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/046b6168-dfc6-44ba-abd9-ee4ddc19634e)

Before I could push my key to my GitHub, I had to once again configure my account.

### Part 10 - Configuring Git on `WEB01-isaiah`

I started by configuring Git by running the following commands:

    git config --global user.name "Isaiah-River"
    git config --global user.email "isaiah.river@mymail.champlain.edu"

I then ran the following commands to push my public key to my GitHub repo, making sure to sign in with my username, and token from before:

    git add .
    git commit -m "Adding a public key to GitHub Repo"
    git push

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2767eb8a-8288-4b1b-9c4f-2ddf340f2f74)

I then took a screenshot of the uploaded public key for my seventh deliverable:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/21d7599e-ed2e-43c9-b2f1-bddd94f6f184)

With my public key uploaded, it was time to go back and update my SSH script from earlier.

### Part 11 - Hardening Script

Going into my "centos7" directory, I opened my secure-ssh.sh script. Here I filled it out with the following code:

    #!/bin/bash
    #secure-ssh.sh
    #author isaiah-adm
    #creates a new ssh user using  $l parameter
    #adds a public key from the local repo or curled from remote repo
    #removes root abilitiy to ssh in
    
    # Provide instruction, and set $1 to the input from user.
    echo "This script does the folowing:"
    echo "  1. Creates a new ssh user using a parameter from the user."
    echo "  2. Adds a public key from a local repo."
    echo "  3. Removes the ability to SSH into root."
    echo " "
    echo "Creating a user with the name $1"
    
    # Create a new SSH user using the parameter $1
    sudo useradd -m -d /home/$1 -s /bin/bash $1
    
    # Create .ssh directory for the new user:
    sudo mkdir /home/$1/.ssh
    
    # Copy the public key out of the /home/isaiah-adm/.ssh/ directory to the new users .ssh directory.
    sudo cp /home/isaiah-adm/SYS-265-02-SYS-Admin-II/SYS265/linux/public-keys/id_rsa.pub /home/$1/.ssh/authorized_keys
    
    # Adjust the permissions of the .ssh key so that the its owner read/write/execute only
    sudo chmod 700 /home/$1/.ssh
    sudo chmod 600 /home/$1/.ssh/authorized_keys
    
    # Adjust the owner to the newly created user.
    sudo chown -R $1:$1 /home/$1/.ssh

    # Disable PermitRootLogin within the sshd_conf file
    sudo sed -i.bak -re 's/^(\#)(PermitRootLogin)([[:space:]]+)(.*)/\2\3\4/' /etc/ssh/sshd_config
    sudo sed -i.bak -re 's/^(PermitRootLogin)([[:space:]]+)yes/\1\2no/' /etc/ssh/sshd_config
    
    # Let the user know the script is finished
    echo " "
    echo "Script has finished!"

I then added, committed, and pushed it to my GitHub repo. With my script uploaded, I took a screenshot of it on my GitHub for my sixth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6a395fbc-27b6-423a-a586-2032fcd3c9a9)

With this done, I went on to test the script on `DOCKER01-isaiah`.

### Part 12 - Testing secure-ssh.sh on `DOCKER01-isaiah`

I started by opening a remote SSH into `DOCKER01-isaiah`, I then went into my Git repo directory, and used the command `git pull` to update my repo.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6ea07a16-bd33-4fc7-82c5-8f3993d22125)

I then navigated to my "centos7" directory, and ran the command `chmod +x secure-ssh.sh` to allow the file to be executed.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4ff17f6d-2ead-4e0f-a206-f8af53666331)

I then ran the command with `./secure-ssh.sh SYS265` to run the script with the input "SYS265" to create a user with the same name. After running the command, I navigated to a remote connection into `WEB01-isaiah`, and I ran the command `ssh SYS265@docker01-isaiah`, which did not require a password to login. I took a screenshot of this for my eighth deliverable.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/452210e7-53d4-451d-9402-d69ef89e4bd8)

### Part 13 - Deliverables

At this point I was ready to start capturing screenshots for my deliverables. [My submission can be viewed at this link.](https://docs.google.com/document/d/1_xv_px0HiNbKIip2_3IEtzis_Xh0Wht5nOoPTiLFWXQ/edit?usp=sharing)


**Deliverable 01 - A screenshot that shows the configuration files added to your GitHub site.  Note how the README.md is displayed.**

> This screenshot shows my README.md file within my DOCKER01 Configuration directory after pushing it to my GitHub repo.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/c4119244-af14-4547-b47b-8c2220d65c00)

**Deliverable 02 - A screenshot that shows the deletion of README.md and the use of `git checkout .` to redownload it.**

> This screenshot shows me deleting my README.md file, and then using the command `git checkout .` to redownload it from my repo.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/98c7ffd1-eb66-4529-9459-5eaaefa82425)

**Deliverable 03 - A screenshot that shows README.md pushed to your GitHub repo.**

> This screenshot shows the README.md file that I pushed from MGMT01-isaiah, showing the text “hostname” rather than the actual hostname.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d96d6347-96c7-4195-baba-8862e2627617)

**Deliverable 04 - A screenshot that shows a re-commit of README.md with a corrected hostname and the comment “oops”.**

> This screenshot shows my README.md file reuploaded after changing my `echo hostname `command to `echo $(hostname)` so that it actually adds MGMT01’s hostname instead of some text reading “hostname”.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/76297602-e729-48ba-9a53-9d7949bb7372)

**Deliverable 05 -  Provide a screenshot that shows README.md being pulled.**

> This screenshot shows DOCKER01-isaiah pulling the newly created README.md file by running the command `git pull`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/d8eabc15-09b6-4cea-af61-d70b497e228c)

**Deliverable 06 - Provide a screenshot that shows your submitted secure-ssh.sh file**

> This screenshot shows my secure-ssh.sh script pushed to my GitHub repo.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/c52ab3af-7f7a-4c68-bc53-91052aec9a30)

**Deliverable 07 - Provide a screenshot that shows your public key on GitHub.**

> This screenshot shows my SSH public key pushed to my GitHub repo.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/91d52940-e0cf-4a50-a68c-494cae72d87f)

**Deliverable 08 - Provide a screenshot showing the password-less login.**

> This screenshot shows a successful password-less SSH into the newly created SYS265 account after running my secure-ssh.sh script.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5cf9da86-d982-4984-8740-9c62aaf9deef)

**Deliverable 09 - Cat the script syntax, show a test running of your script on `DOCKER01-isaiah`, and the password-less SSH login from `WEB01-isaiah`.**

> These screenshots show me using the command cat secure-ssh.sh to show the syntax for my script.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4d006445-665e-4e57-bf3f-08431d7f5360)

>This screenshot shows me running the command ./secure-ssh.sh Deliverable09 while on DOCKER01-isaiah to run my secure-ssh.sh script with the parameter “Deliverable09” which:
> * Creates a user with the provided parameter.
> * Creates a home directory, and copying a public SSH key into the home directories .ssh folder,
> * Changes the permissions of the .ssh folder and public key.
> * Disables the ability to login through the root account.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/3a28f847-7f41-4d17-84db-f419971f3128)

> This screenshot shows a successful password-less SSH into the newly created Deliverable09 account on DOCKER01-isaiah.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/8f1cbe15-83ee-4449-bca6-750d752d78ca)

# Further Research

### Topic
> Research
> 
> Source - Link

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>