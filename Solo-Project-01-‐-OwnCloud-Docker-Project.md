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

Within this new folder I ran the command `sudo nano docker-compose.yml` to create a .yml file that will be a base in which I can edit. I then pasted the following information into the .yml:

    version: "3"
    
    volumes:
      files:
        driver: local
      mysql:
        driver: local
      redis:
    driver: local
    
    services:
      owncloud:
        image: owncloud/server:${OWNCLOUD_VERSION}
        container_name: owncloud_server
        restart: always
        ports:
          - ${HTTP_PORT}:8080
        depends_on:
          - mariadb
          - redis
        environment:
          - OWNCLOUD_DOMAIN=${OWNCLOUD_DOMAIN}
          - OWNCLOUD_TRUSTED_DOMAINS=${OWNCLOUD_TRUSTED_DOMAINS}
          - OWNCLOUD_DB_TYPE=mysql
          - OWNCLOUD_DB_NAME=owncloud
          - OWNCLOUD_DB_USERNAME=owncloud
          - OWNCLOUD_DB_PASSWORD=owncloud
          - OWNCLOUD_DB_HOST=mariadb
          - OWNCLOUD_ADMIN_USERNAME=${ADMIN_USERNAME}
          - OWNCLOUD_ADMIN_PASSWORD=${ADMIN_PASSWORD}
          - OWNCLOUD_MYSQL_UTF8MB4=true
          - OWNCLOUD_REDIS_ENABLED=true
          - OWNCLOUD_REDIS_HOST=redis
        healthcheck:
          test: ["CMD", "/usr/bin/healthcheck"]
          interval: 30s
          timeout: 10s
          retries: 5
        volumes:
          - files:/mnt/data
    
      mariadb:
        image: mariadb:10.11 # minimum required ownCloud version is 10.9
        container_name: owncloud_mariadb
        restart: always
        environment:
          - MYSQL_ROOT_PASSWORD=owncloud
          - MYSQL_USER=owncloud
          - MYSQL_PASSWORD=owncloud
          - MYSQL_DATABASE=owncloud
          - MARIADB_AUTO_UPGRADE=1
        command: ["--max-allowed-packet=128M", "--innodb-log-file-size=64M"]
        healthcheck:
          test: ["CMD", "mysqladmin", "ping", "-u", "root", "--password=owncloud"]
          interval: 10s
          timeout: 5s
          retries: 5
        volumes:
          - mysql:/var/lib/mysql
    
      redis:
        image: redis:6
        container_name: owncloud_redis
        restart: always
        command: ["--databases", "1"]
        healthcheck:
          test: ["CMD", "redis-cli", "ping"]
          interval: 10s
          timeout: 5s
          retries: 5
        volumes:
          - redis:/data

I then went under environment, and set `OWNCLOUD_TRUSTED_DOMAIN` equal to `isaiah.local`, and set both `OWNCLOUD_ADMIN_USERNAME` and `OWNCLOUD_ADMIN_PASSWORD` to my selected values.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5a5f03f4-5196-4d19-ba21-b6be31aedee7)


### Part 02 - Dockerizing OwnCloud

### Part 03 - Configuring OwnCloud

### Part 0X - Deliverables

# Further Research

### Object 1
> Description
> 
> Source -
 
