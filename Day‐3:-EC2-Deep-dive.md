# Day - 3 EC2 Deep dive
# Practical Topics:
* How to create an EC2 instance.
* How to connect to an EC2 instance.
* How to deploy an application on an EC2 instance.
* How to access the application from the outside world

# Theoretical Topics:
* What is an EC2 instance?
* Why use EC2?
* Types of EC2.
* Regions & Availability Zones

# What is an EC2 instance?
EC2 stands for Elastic Cloud Compute.
It allows users to get a cloud virtual server consisting of CPU, RAM, and Disk.
The "Elastic" part means the server is scalable (can be scaled up or down).
AWS maintains physical servers across the world; a user is essentially requesting AWS to provide a virtual server from that physical infrastructure
# Why use an EC2 instance?
It addresses timely upgrades, security issues, and server management.
Using EC2 reduces management effort and cost.
It operates on a Pay-as-you-go model
# Types of EC2 Instance: 
There are 5 commonly used types:
* General purpose.
* Compute optimized: For high compute operations.
* Memory optimized: For high memory operations.
* Storage optimized.
* Accelerated.
# Regions:
AWS has Data Centers across the world.
Users can select servers at their preferred location to keep data close to them.
# How to Create an EC2 Instance(Part 1)
The steps to initiate a new instance include:
1. Go to EC2 in the AWS Console.
1. Click on instances, then click on launch instance.
1. Provide a Name for the instance.
1. Choose the Operating System (Example: Ubuntu).
1. Select a free AMI (Amazon Machine Image) that is free tier eligible (Example: Ubuntu server).
1. For Instance type, select only the free tier, such as t2.micro.
1. Key Pair: This is a combination of a public and private key used to login to the instance.

# How to Create an EC2 Instance (Part 2)
The final steps and connection notes include:
1. Click on "Create new key pair".
1. Use RSA token and enter a name for the Key Pair.
1. Click on "create Key Pair".
1. Under Key Pair (login), select the one you just created.
1. Do not change anything for now under network settings.
1. Click on "launch instance".
1. Connection Note: For Windows users, you need to use PuTTY or MobaXterm to connect to the instance





