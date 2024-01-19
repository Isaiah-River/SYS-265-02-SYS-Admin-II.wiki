# Main Lab
## Overview
My goal for this lab is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

## Objectives
* Item 1
* Item 2

***

## Completing the Lab
### Part 01 - Configuring FW01-isaiah

This lab essentially involves setting up a very similar environment to the one I built in SYS Admin I. I began setting up this environment by adding a new network cable to `FW01-isaiah`, and wiring it to the SYS-265-02 LAN. 

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/b7c04773-21b7-452d-a139-b5509cdc77a3)

After this I booted up `FW01-isaiah`, and after a brief start up I had to configure my PFsense firewall. I began by selecting option `1` to assign the network interfaces.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/18f2d1da-e9a1-4aa7-8fc5-571e6da88b96)

After this I was prompted if I would like to set up VLANs now, which I opted out of. I then set the WAN interface name to `em0`, and the LAN interface name to `em1`. I then proceeded when prompted.

![image](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-2/assets/122812369/ced6dffe-e08c-4c18-aac1-5d2d4c1cde7c)

After letting the configuration finish, I was brought back to the selection menu, in which I selected option `2` to set the interfaces IP addresses. I began by selecting `1` to edit my WAN interface. When prompted if I would like to configure the IPv4 through DHCP I selected no. I then set the WAN IPv4 address to `10.0.17.108`, and gave it a 24 bit subnet.
### Part 02 -
### Part 03 -

***

# Further Research
### Example 01
### Example 02
