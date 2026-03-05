# Day 4: Virtual Private Cloud (VPC)

# Introduction to VPC:
Virtual Private Cloud (VPC) and outlines four key learning areas: 
what it is, the need for it, its components, and how they interact.

**Foundational Knowledge:** It illustrates AWS's structure using the Mumbai Region as an example. It shows that AWS builds its own Data Centers containing multiple servers and virtual machines (VMs).
Resource Allocation: When a client (e.g., "a.com") requests resources, such as 10 data centers, AWS provides them as EC2 instances within the specified region

* AWS Infrastructure: A large outer box represents AWS, containing the Mumbai Region.
* Data Center & Servers: Inside the region, there is a box for a Data Center which houses Server 1.
* Virtual Machines (VMs): Within Server 1, several individual VMs are shown, labeled DC1 VM through DC5 VM.
* VPC Representation: A separate box labeled VPC is shown within the same region, containing small squares representing resources or instances.
* Client Requests: On the right side of the page, stick figures represent clients a.com, b.com, and c.com who are "Looking for Data Centers".
* Specific Example: A note at the bottom explains that when a.com requested 10 Data Centers (DC), they were provided with 10 EC2 instances in the Mumbai region

# Security and Subnets
**The Problem:** Without a VPC, if a hacker enters a server with a false request, they could potentially access all virtual machines within that server
The Solution: AWS created the VPC to solve this security breach

# Networking Components:
**VPC Size:** Defined by an IP Address range (e.g., 122.16.0.0/16).
Subnets (SN): Created by splitting the VPC's IP address range for multiple or sub-projects.
Internet Gateway: Created so no one can access the network without approval. The Public Subnet is the first point a user can access and connect to using this gateway

# Traffic Flow and Routing
User Access: Users access applications through the public subnet, where a load balancer forwards requests based on current load.
Route Tables: In AWS, the path a request takes is defined by a route table
Request Hierarchy: Outline the specific flow for a request:
* Gateway
* Public Subnet
* Load Balancer
* Target group of the application
* Route table
* EC2 instance (protected by a Security Group)

# Security Groups and Private Subnets
**Security Groups:** These act as a firewall, checking the port and IP address of an incoming request before allowing it to reach the application
**Accessing Private Subnets:** To reach an application in a private subnet, a request must:
1. Pass through the Internet Gateway.
1. Enter the Public Subnet.
1. Reach the Load Balancer (attached to the public subnet).
1. Follow the Route Table path to the private subnet, where the Security Group of the EC2 instance performs a final check on the host and IP

# NACLs and NAT Gateways
* NACLs (Network Access Control Lists): These are used for automation to security groups, allowing the same security configurations to be applied to multiple applications (EC2 instances) within a subnet.
* NAT Gateways: Introduced to solve the problem of how an application in a private subnet can access the internet (e.g., to reach google.com) without exposing its private IP address.
* IP Masking: A NAT Gateway masks the private IP address of the EC2 instance so that the external website or internet does not know the internal server's identity

# NAT Gateway and SNAT
* IP Translation: The process involves changing a private IP address to a public IP address.
* Methods: This can be done using a Load Balancer (called 'SNAT') or a Router (called 'NAT Gateway').
**Primary Function:** The NAT Gateway's main role is to help download resources from the internet while simultaneously masking the private IP address











