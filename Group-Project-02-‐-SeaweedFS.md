# Navigation

* [Main Project](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#main-project)
    * [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#overview)
    * [Objectives](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#objectives)
    * [Architecture](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#architecture)
    * Completing the project

* [Deliverables](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#deliverables)
    * [Document Submission](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#document-submission)
    * [Build Documentation](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#build-documentation)
    * [Tech Demo](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#tech-demo)
    * [Slide Deck](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#slide-deck)
    * [Reflection](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS#reflection)
* Further Research

# Main project
## Overview

This project involved deploying as service that uses a remote file system for its storage. For our project we decided to use SeaweedFS for our file system to host the files for an Apache server.

**What is SeaweedFS**

SeaweedFS is an open-source distributed storage system designed to store and serve large-scale files with high availability and reliability. It is primarily used for managing unstructured data such as images, videos, and documents in web-scale applications. SeaweedFS employs a simple architecture where files are stored across a cluster of servers called "Volume Servers." These servers store file data and metadata independently, allowing for horizontal scalability. The Metadata Server, also known as the Master Server, manages metadata such as file locations and replication information.

## Objectives
* Install and configure both SeaweedFS and Apache
* Set up a share that is replicated between both CONTROLLER & DOCKER01-isaiah
* Execute test scripts to indicate a working environment

## Architecture

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/5c00ec60-50f8-4897-9f41-8378f4d6e9b5)

***

# Deliverables

### Document Submission

Our team's Document Submission covering all aspects of this project can be found at [this link here](https://docs.google.com/document/d/1kmuy35IoVszZ5pD48RishO75o8cgS5nM59KPMakHQ0g/edit?usp=sharing).

### Build Documentation

Our team's Build Documentation covering the configuration and build of our project can be found at [this link here](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/wiki/Group-Project-02-%E2%80%90-SeaweedFS-%E2%80%90-Build-Documentation).

### Tech Demo

Our team's Tech Demo where we showcase our test script, as well as cover our project, can be viewed at [this link here](https://drive.google.com/file/d/1cgfLg9Zq5oSHVVxV8E_GiLMr89xWJApc/view?pli=1).

### Slide Deck

Our team's Slide Deck which covers some of the general areas of the project can be viewed at [this link here](https://docs.google.com/presentation/d/15Zo6d-1td3-cCOxNZcuDcPPvT9tHhqLjzd9wkZB8_FI/edit).

### Reflection

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II/assets/122812369/22ffe96a-3b29-48a4-8b66-101257b45f4e)

Overall, SeaweedFS seems like a flexible, efficient, and scalable file storage system. While it might be overwhelming for someone who is not familiar with File Systems or comfortable within a Linux environment, it is relatively quick and simple to deploy with very few dependencies. There are plenty of other features of SeaweedFS that our lab did not touch, including filer servers and FUSE integration. These allow for users to integrate SeaweedFS well within a larger environment in a way that synergizes with a plethora of other applications. 

Perhaps the biggest con of SeaweedFS is the limited documentation and support that is found online. This made it difficult to cipher the internet for the resources we needed to find. As a project I feel overall it went well, with the biggest issue being in our limited time. If our team had not lost time swapping topics, I believe we would have more time to delve into some of these other features, as well as build a better integration between Apache and SeaweedFS. 

***

# Further Research

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>

