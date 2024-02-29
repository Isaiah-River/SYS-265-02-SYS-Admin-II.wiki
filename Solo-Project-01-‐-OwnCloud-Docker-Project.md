# Navigation

* [Brief Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-OwnCloud-Docker-Project#brief-overview)
* [Build Documentation](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-OwnCloud-Docker-Project#build-documentation)
    * [Part 00 - Prerequisites](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-OwnCloud-Docker-Project#part-00---prerequisites) 
    * [Part 01 - Building a customized ownCloud Docker image ](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-OwnCloud-Docker-Project#part-01---building-a-customized-owncloud-docker-image)
    * [Part 02 - Connecting to Dockerized ownCloud](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-OwnCloud-Docker-Project#part-02---connecting-to-dockerized-owncloud)
    * [Part 03 - Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-OwnCloud-Docker-Project#part-03---deliverables)

# Brief Overview

For my project I decided to install a Dockerized version of ownCloud, a free and open-source software for sharing and syncing files. In my project I needed to customize the trusted domains to allow for computers other than `DOCKER01-isaiah` to be able to access ownCloud. I also adjusted the ownCloud administrator username and password.

My demonstration video for this project can be viewed at this link [here](https://drive.google.com/file/d/1stmCU-OI10WakhzDk2wr8hbxHScV8pBS/view?usp=sharing).

# Build Documentation

For my build, I followed the installation guide provided by the ownCloud docs, which can be found [here](https://doc.owncloud.com/server/next/admin_manual/installation/docker/).

## Part 00 - Prerequisites 

### Ensure `DOCKER01-isaiah` is connected to the `isaiah.local` domain

Launch PUTTY on `MGMT01-isaiah`, and start a remote session into `DOCKER01-isaiah`:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/4eab8bc1-ddfd-462c-a9a5-423d2e0a6d66)

Ping `MGMT01-isaiah` to ensure that `DOCKER01-isaiah` is able to resolve by name:

    ping -c1 mgmt01-isaiah

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/47c493be-8a2e-4712-a362-5266f7fdb6f3)

### Test ownCloud connectivity:

Ensure that `isaiah-adm` has Docker permissions:

    sudo usermod -aG docker isaiah-adm

Run a temporary owncloud Docker server for testing purposes:

    docker run --rm --name oc-eval -d -p8080:8080 owncloud/server

Navigate out of the remote session and open a web browser. Navigate to:

    http://docker01-isaiah:8080

If all is well, you should be presented with a ownCloud page stating "You are accessing the server through an untrusted domain.":

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f94176d4-63c7-4015-abed-4ffde5b545af)

Navigate back to the remote session into `DOCKER01-isaiah`. Remove this temporary ownCloud instance with:

    docker kill oc-eval

Ensure that Docker is not running ownCloud anymore:

    docker ps

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/f45d9f79-347f-42aa-9ea2-5abf7af56067)

Remove any residual OpenNMS files:

    sudo docker system prune -all
    sudo docker volume prune -all

## Part 01 - Building a customized ownCloud Docker image

Create a new directory for the ownCloud server, and navigate inside of the directory:

    mkdir owncloud-docker-server
    cd owncloud-docker-server

Create and open a new `docker-compose.yml` file with nano:

    sudo nano docker-compose.yml

Paste in the following settings (docker-compose.yml can be found [here](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/blob/main/Solo%20Project%2001%20-%20Docker%20-%20ownCloud%20Configuration%20Files/docker-compose.yml)), adjusting the commented parts accordingly:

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
          - OWNCLOUD_ADMIN_USERNAME=Isaiah-adm # Adjust the owncloud admin name
          - OWNCLOUD_ADMIN_PASSWORD=AdminPassword # Adjust the owncloud admin password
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
        image: mariadb:10.11 # Ensure mariadb is not below the minimum required version of 10.9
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
        image: redis:latest # Update from 'redis:6' to 'redis:latest' to resolve issues during installation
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

Save and quit out of nano. Create a `.env` file within the folder using the command:

    sudo nano .env

Inside the file, paste the following content (.env can be found [here](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/blob/main/Solo%20Project%2001%20-%20Docker%20-%20ownCloud%20Configuration%20Files/.env)), adjusting commented section appropriately:

    cat << EOF > .env
    OWNCLOUD_VERSION=10.13
    OWNCLOUD_DOMAIN=localhost:8080
    OWNCLOUD_TRUSTED_DOMAINS=localhost, 10.0.5.5, ad01-isaiah, 10.0.5.12, docker02-isaiah, 10.0.5.10, mgmt01-isaiah  # Adjust the trusted domain to allow for connection outside of just the localhost
    ADMIN_USERNAME=admin
    ADMIN_PASSWORD=admin
    HTTP_PORT=8080
    EOF

Save and quit out of nano. Compose the actual Docker instance of ownCloud with the following command:

    sudo docker-compose up -d

## Part 02 - Connecting to Dockerized ownCloud

Ensure that the server is up and running:

    docker ps

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/896f365b-2144-4f5d-8bae-054aa315b311)

Launch a web browser on `MGMT01-isaiah`, and navigate once again to:

    http://docker01-isaiah:8080

This time you will be presented with a login screen. Log in with the recently customized credentials:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5af991f5-8246-49e4-a7bb-121747cde04d)

Congratulations! You're now successfully connected to a Dockerized version of ownCloud from `MGMT01-isaiah`:

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/0f135c4f-6ccf-4fe4-b7e1-a3e43752d849)

## Part 03 - Deliverables

My submission for this project can be viewed at this link [here](https://docs.google.com/document/d/12T1KBOmvXRZBSTLT4qr4v-JXWKTGuVSAH5PYnfnaDkc/edit?usp=sharing)

### Deliverable 01 - Build Documentation

For my first deliverable I had to submit my build documentation, which can be found at this link [here](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Solo-Project-01-%E2%80%90-Docker-%E2%80%90-ownCloud-Build-Documentation).

### Deliverable 02 - Demonstration Video

For my second deliverable I had to submit a demonstration video, which can be found at this link [here](https://drive.google.com/file/d/1stmCU-OI10WakhzDk2wr8hbxHScV8pBS/view?usp=sharing).

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
