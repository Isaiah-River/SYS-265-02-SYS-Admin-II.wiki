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

After this I made sure I was in the `/SYS265/DOCKER01` directory, where I ran the command `echo "DOCKER01 Configuration" >> README.md` to create a readme file within the `/DOCKER01` directory. I then ran the command `git add .` to ready my changes to the GitHub, and then the command `git status` to view these changes. However I ran into an issue,

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/559366d4-f11e-4461-984a-4e5d7414e390)

### Part 0X - Deliverables

# Further Research

### Topic
> Research
> 
> Source - Link