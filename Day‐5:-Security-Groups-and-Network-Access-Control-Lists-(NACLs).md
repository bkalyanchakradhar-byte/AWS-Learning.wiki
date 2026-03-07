# Day 5: Security Groups and Network Access Control Lists (NACLs)

# Introduction to Security Groups:

**Definition**: Security groups operate at the instance level

**Functionality**: When an application is deployed on an EC2 instance, it cannot be accessed directly. Access must be granted by configuring the Security Group to allow specific port numbers or all traffic.

**Traffic Types:**

**Inbound Traffic:** When a user accesses an application within the EC2 instance.

**Outbound Traffic:** When the application within the instance reaches out to an external site (e.g., google.com)

**Traffic Examples and Default Rules:**

**Traffic Examples:**

**Inbound**: A user accessing amazon.com is inbound traffic for that site.

**Outbound**: If amazon.com needs to access a payment gateway like Razorpay or Amazon Pay, it is considered outbound traffic.

**AWS Default Security Group Settings:**

**Inbound**: By default, every inbound request is declined.

**Outbound**: By default, all outbound traffic is allowed, with the exception of Port 25.
Port 25 Restriction: AWS blocks Port 25 (the mailing service port) by default to prevent unauthorized spamming activities

Network Access Control Lists (NACLs):

**Definition**: NACL stands for Network Access Control List. Unlike Security Groups, which are instance-level, NACLs are applied at the subnet level.
The Need for NACLs: Where a development team might ignore security best practices by opening Port 8080 to all IP addresses just to make deployment easier.

**Security Layer**: NACLs provide an additional layer of security at the subnet level where you can explicitly decline specific port numbers, or IP addresses

**NACLs vs. Security Groups:**
**NACL Purpose and Automation:**

NACLs are used to define organizational network traffic.

Applying a NACL at the subnet level automatically applies those rules to all instances within that subnet, which is useful for automation.
This removes the need to apply security configurations to every individual EC2 instance manually.

**Key Differences in Purpose:**

NACLs: Their primary purpose is to deny or allow specific kinds of traffic.

Security Groups: These are primarily used for allowing configurations







