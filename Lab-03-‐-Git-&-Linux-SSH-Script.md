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

After this I made sure I was in the `/SYS265/DOCKER01` directory, where I ran the command `echo "DOCKER01 Configuration" >> README.md` to create a readme file within the `/DOCKER01` directory. I then ran the command `git add .` to ready my changes to the GitHub, and then the command `git status` to view these changes. I ran the command `git push`, and provided my username and password. It was then I ran into an issue, I found that password authentication on GitHub has been removed since 2021. In order to resolve this, I went on to set up a GitHub access token to be able to access my repository.

### Part 04 - Setting up GitHub Token for my SYS265 GitHub Repo

I had to set up a GitHub token so that I would be able to push to my repo. I did this by launching a web browser, and logging into GitHub, and under my account navigating to settings. I then went to "Developer Settings", and found "Personal Access Tokens". I then clicked "Generate New Token (Classic)", and filled out the appropriate sections. I saved the token generated and saved it in a safe location. I then opened back up to my remote connection into `DOCKER01-isaiah`, and tried using `git push` again, this time using my personal access token in place of my password. This resolved my issue, and I took a screenshot of my uploaded README.md file for my first deliverable.

### Part 05 - Git Clone

In this next part, I familiarized myself with recovering locally deleted file. I started by deleting the README.md file from my `DOCKER01` configuration directory with the command `rm README.md`. I then recovered the file with the command `git checkout .`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9f69452f-b195-4a5c-a103-44594a348564)

I then moved onto working with Git on Windows.

### Part 06 - Git on Windows

### 

### Part 0X - Deliverables

# Further Research

### Topic
> Research
> 
> Source - Link