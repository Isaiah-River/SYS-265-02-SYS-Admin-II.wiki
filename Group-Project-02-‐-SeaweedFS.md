# Navigation

* Main Project
    * Overview
    * Objectives
    * Completing the project
        * Part 01 -
        * Part 02 -
        * Part 03 -
        * Part 04 -
        * Part XX - Deliverables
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

### Build Documentation

Our team's Build Documentation can be found at this link here.

### Tech Demo

Our team's Tech Demo can be viewed at this link here.

### Slide Deck

### Reflection

Overall, SeaweedFS seems like a flexible, efficient, and scalable file storage system. It is relatively quick and simple to deploy with very few dependencies. There are plenty of other features of SeaweedFS that our lab did not touch, including filer servers and FUSE integration. These allow for users to integrate SeaweedFS well within a larger environment in a way that synergizes with a plethora of other applications. If our team had not lost time swapping topics, I believe we would have more time to delve into some of these other features. 

***

# Further Research


