# Navigation

# Main Lab

## Overview

## Objectives

## Completing the Project

### Part 01 - Installing OwnCloud on `DOCKER01-isaiah`

I started by ensuring docker has command privileges to my `isaiah-adm` account. I did this by booting up `MGMT01-isaiah`, SSHing into `DOCKER01-isaiah`, and running the command `sudo usermod -aG docker isaiah-adm`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0f905a22-08c8-4396-a249-94a9858c2221)

After this I ran the command `docker run --rm --name oc-eval -d -p8080:8080 owncloud/server` to start a docker container with the name "oc-eval" in the background (option -d). `owncloud/server` is the docker image downloaded from Docker Hub. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/9a51c55c-d3d0-4cfe-9369-35b9db108ea9)

I then launched a web browser on Chrome and connected to `http://docker01-isaiah:8080` to connect to my Dockerized OwnCloud, which told me I needed to configure the trusted domains in the config.php.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/20d460b9-cb1d-4148-a640-7000e01f30af)

I then killed my containerized OwnCloud so that I could configure it with Docker Compose. I did this by going back into my SSH session, and running the command `docker kill oc-eval`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f9c3de49-d09e-41ba-8877-0deee5233644)

I then created a new directory for my OwnCloud Docker server. I did this by running the command `mkdir owncloud-docker-server`.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/2ad6b2b7-63d3-4b81-b5f5-ccf08b1f9150)


### Part 02 - Dockerizing OwnCloud

### Part 03 - Configuring OwnCloud

### Part 0X - Deliverables

# Further Research

### Object 1
> Description
> 
> Source -
 
