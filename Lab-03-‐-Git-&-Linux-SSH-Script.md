# Navigation

# Main Lab

The goal of this lab 

## Overview

## Objectives

* 
## Completing the Lab

### Part 01 - Installing Git on `DOCKER01-isaiah`

I started by installing Git on `DOCKER01-isaiah`. I did this by first running the command `sudo apt-get update` to ensure that the apt installer was up to date. After this I ran the command `sudo apt install git-all` to install Git. After a brief install I could move onto cloning my GitHub wiki to `DOCKER01-isaiah`.

### Part 02 - Cloning SYS265-Github repository to `DOCKER01-isaiah`

In order to clone my GitHub repository, I first ensured that I was in my home directory. I then ran the command `git clone https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II`, which made a copy of my SYS-265 repo within a directory of the same name.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/e75bc366-98e3-4396-929a-cb61fec39a05)

### Part 03 - An attempt at adding, committing and pushing to GitHub.

I started by creating a directory for holding all my SYS265 configuration files. I did this by first going into my newly cloned repo, and using the command `mkdir SYS265`. Within this directory I made another directory called `DOCKER01`. I then moved my files for my dockerized WordPress, as well as my dockerized ownCloud from my docker project into this newly created directory.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/6fa964c6-1724-442d-b4c9-da154b294f96)

After this I made sure I was in the `/SYS265/DOCKER01` directory, where I ran the command `echo "DOCKER01 Configuration" >> README.md` to create a readme file within the `/DOCKER01` directory. I then ran the command `git add .` to ready my changes to the GitHub, and then the command `git status` to view these changes. It was then I ran into an issue, I found that password authentication on GitHub has been removed since 2021. In order to resolve this, I went on to set up SSH keys and tokens to be able to access my repository.

### Part 04 - Setting up SSH Keys and Tokens for Docker to my SYS265 GitHub Repo

I went back to my remote `DOCKER01-isaiah` terminal, where I ran the command `ssh-keygen -t rsa -b 4096 -C “your_email@example.com”`, leaving the location to the default place, and setting a passphrase.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/a26c9313-22da-4f4f-b7d3-99f0aa4c9a8d)

After this I added the private key to my SSH agent by first initializing the agent with the command `eval "$(ssh-agent)"`, and then adding the key with the command `ssh-add /root/.ssh/id_rsa`

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f41dce43-5fea-41a5-be36-5adf15d2cced)

I then had to copy my public key. I ran the command `cat /root/.ssh/id_rsa.pub` to display the content, and copied it.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/412a9781-df2d-4b31-ab86-2cfaa32a9b5f)

With my public key copied, I opened a browser and navigated to GitHub. Under my profile, I picked settings, and went to SSH & GPG keys. Here I added a new SSH key.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/088a6cc5-2afe-48c8-ac82-94f11d1618d8)

After adding my key, I tested my SSH connection to GitHub with the command `ssh git@github.com`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/87234b9b-3abb-4e82-b2f5-a7127c5555a8)


### Part 0X - Deliverables

# Further Research

### Topic
> Research
> 
> Source - Link