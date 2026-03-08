# Real-time creation of a VPC (Virtual Private Cloud), Security Groups, and NACLs in AWS

**1. VPC Creation and Default Resource**s

The process begins with creating a VPC through the AWS console.

**VPC Setup:** Using the "VPC & more" option automatically creates default resources including public and private subnets, a route table, and an internet gateway.

**Configurations:** name the VPC (e.g., "demo-vpc"), setting an IPv4 CIDR range (e.g., 10.0.0.0/24), choosing one Availability Zone, and creating two public subnets.

**Default Behavior:** AWS automatically creates an Internet Gateway, a default NACL, and a route table upon VPC creation


**2. Launching an EC2 Instance**

Once the network infrastructure is ready, an EC2 instance named "demo-instance" is launched.
**Network Settings:** The instance is placed within the newly created VPC and specifically in a public subnet with Public IP enabled to allow external access.

**Security Attachment**: A Security Group is attached to the instance during the creation process


**3. Application Deployment and Initial Connectivity Issues**

To test security layers, a simple Python HTTP server is deployed on the instance.

**Commands:** After connecting via MobaXterm and updating the system (sudo apt update), the server is started using: python3 -m http.server 8080 (or 8000).
The Problem: Initially, the application is inaccessible via the public IP address because the default Security Group only allows inbound traffic on port 22 (SSH)

**4. Managing Security Layers (SGs vs. NACLs)**

Troubleshoot and control traffic using both Security Groups and NACLs.

**Security Group (SG) Configuration:**

**Traffic flow is described as:** Internet Gateway → NACL → Route Table → Security Group.

To allow the application traffic, an inbound rule must be added to the Security Group for Port 8000 (Custom TCP) from "Anywhere"

**5. Network ACL (NACL) Configuration:**

NACLs act as a second layer of security. If an organization wants to block a port (like 8000) at the network level, rules can be edited in the "Network ACLs" section of the VPC dashboard.

**Rule Priority:** NACL rules are processed in order based on the lowest rule number.

**Example:** If Rule 100 allows all traffic and Rule 200 denies port 8000, the server will still be accessible because the "allow" rule (100) is processe first. To effectively block traffic, the "deny" rule must have a lower number than any "allow all" rule.