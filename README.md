# Scalable & Highly Available Multi-VPC Web App Architecture on AWS

This project demonstrates deploying a fault-tolerant, scalable web application on AWS using a **Multi-VPC architecture**, **VPC Peering**, **Bastion Host**, **Golden AMI**, **Application Load Balancer (ALB)**, and **Auto Scaling Group (ASG)**.

It is optimized for **AWS Free Tier / zero-cost practice environments** by replacing paid networking components (Transit Gateway, NAT Gateway, and Route 53 Hosted Zones) with free native alternatives while preserving production-grade network isolation.

---
<img width="1362" height="761" alt="image" src="https://github.com/user-attachments/assets/a009c4d5-c460-4d8f-8570-0e2f72118240" />


## Architecture Diagram

```text
                        [ Internet Users ]
                                |
                          (HTTP Port 80)
                                v
                  +---------------------------+
                  | Application Load Balancer |  (Public Subnets)
                  +---------------------------+
                         /             \
                        v               v
             +---------------+     +---------------+
             | Private EC2 1 |     | Private EC2 2 |  (Auto Scaling Group)
             | (ap-south-1a) |     | (ap-south-1b) |  (Private Subnets)
             +---------------+     +---------------+
                      ^                     ^
                      |    (VPC Peering)    |
                      +----------+----------+
                                 |
                         (SSH Port 22 / HTTP)
                                 |
                  +---------------------------+
                  |       Bastion Host        |  (Bastion VPC - Public Subnet)
                  +---------------------------+
                                 ^
                                 |
                        [ DevOps Engineer ]


Architecture Overview

The infrastructure is split across two isolated VPCs in the Asia Pacific (Mumbai) ap-south-1 region:
1. Bastion VPC (192.168.0.0/16):
	• Hosts a Bastion Host (Jump Server) inside a Public Subnet (192.168.1.0/24).
	• Acts as the sole administrative entry point for SSH access into private application servers.

2. Application VPC (172.32.0.0/16):
	• Public Subnets (172.32.1.0/24 in ap-south-1a, 172.32.2.0/24 in ap-south-1b): Host the internet-facing Application Load Balancer (ALB).
	• Private Subnets (172.32.3.0/24 in ap-south-1a, 172.32.4.0/24 in ap-south-1b): Host the Auto Scaling Group EC2 instances running Apache (httpd) with no direct internet exposure.

3. VPC Peering (Bastion-to-App-Peering):
	• Connects Bastion-VPC and App-VPC privately with custom route table entries (172.32.0.0/16 and 192.168.0.0/16) for secure cross-VPC SSH and health checks.

AWS Services Used

• Amazon VPC: Custom VPCs, Public/Private Subnets, Internet Gateways (IGW), Route Tables, and VPC Peering.

• Amazon EC2: t3.micro instances (Bastion Host & App Servers), Golden AMI, Launch Template, and Security Groups.

• Elastic Load Balancing (ALB): Internet-facing Layer-7 Load Balancer and Target Group (App-TG).

• EC2 Auto Scaling (ASG): Multi-AZ scaling across private subnets (Min: 2, Desired: 2, Max: 2).


Step-by-Step Deployment Guide


Step 1: Build the Golden AMI

1. Launch a temporary t3.micro Amazon Linux 2023 instance (Base-Web-Server) with HTTP (80) and SSH (22) open.

2. Connect via EC2 Instance Connect and install Apache + deploy the web app:

sudo dnf update -y
sudo dnf install -y httpd git
sudo systemctl start httpd
sudo systemctl enable httpd
git clone https://github.com
sudo cp -r DevOps-Projects/DevOps-Project-02/html-web-app/* /var/www/html/

3. Create an AMI named DevOps-02-Golden-AMI from Base-Web-Server.
4. Once the AMI status becomes Available, terminate Base-Web-Server.

Step 2: Configure VPCs, Subnets & VPC Peering

1. Create Bastion-VPC (192.168.0.0/16):
	• Create Bastion-Public-Subnet (192.168.1.0/24, ap-south-1a) with auto-assign public IP enabled.
	• Attach Bastion-IGW and add route 0.0.0.0/0 -> Bastion-IGW in Bastion-Public-RT.
2. Create App-VPC (172.32.0.0/16):
	• Create 2 Public Subnets (172.32.1.0/24, 172.32.2.0/24) and 2 Private Subnets (172.32.3.0/24, 172.32.4.0/24) across ap-south-1a and ap-south-1b.
	• Attach App-IGW and associate Public Subnets with App-Public-RT (0.0.0.0/0 -> App-IGW).
	• Associate Private Subnets with App-Private-RT (no IGW route).
3. Create & Accept VPC Peering (Bastion-to-App-Peering):
	• Connect Bastion-VPC (Requester) to App-VPC (Accepter) and accept the request.
	• Update Bastion-Public-RT: Add 172.32.0.0/16 -> Bastion-to-App-Peering.
	• Update App-Private-RT: Add 192.168.0.0/16 -> Bastion-to-App-Peering.


Step 3: Security Groups, Bastion, ALB & Auto Scaling
1. Security Groups:
	• Bastion-SG (Bastion-VPC): Allow Inbound SSH (22) from 0.0.0.0/0.
	• ALB-SG (App-VPC): Allow Inbound HTTP (80) from 0.0.0.0/0.
	• App-Server-SG (App-VPC): Allow Inbound HTTP (80) from ALB-SG and SSH (22) from 192.168.0.0/16.
2. Bastion Host:
	• Launch Bastion-Host (t3.micro) in Bastion-Public-Subnet with Bastion-SG.
3. Launch Template (DevOps-02-Launch-Template):
	• Select DevOps-02-Golden-AMI, t3.micro, key pair, and App-Server-SG (in App-VPC).
4. Target Group (App-TG) & Load Balancer (App-ALB):
	• Create HTTP:80 Target Group in App-VPC.
	• Create an internet-facing App-ALB mapped to App-Public-1 and App-Public-2 with ALB-SG, forwarding HTTP:80 traffic to App-TG.
5. Auto Scaling Group (App-ASG):
	• Use DevOps-02-Launch-Template, select App-Private-1 and App-Private-2, attach to App-TG, and set Desired: 2, Min: 2, Max: 2.


Validation & Testing

• Public Web Access: Open http://<App-ALB-DNS-Name> (or resolve the ALB Public IP via nslookup) in a browser to verify the live web application.
• Cross-VPC Private HTTP Check: From the Bastion Host terminal, verify internal connectivity:

curl -I http://<Private-EC2-IP>
# Output: HTTP/1.1 200 OK


Private SSH Access via Bastion: Copy your .pem key to the Bastion Host (chmod 400 key.pem) and connect to the private instances:

ssh -i key.pem ec2-user@<Private-EC2-IP>



Resource Cleanup Order (Zero-Bill Checklist)

To avoid lingering AWS charges, delete resources in strict dependency order:
1. Delete Auto Scaling Group (App-ASG) and wait for private instances to terminate.
2. Delete Application Load Balancer (App-ALB) and Target Group (App-TG).
3. Terminate Bastion Host (Bastion-Host).
4. Delete Launch Template (DevOps-02-Launch-Template), deregister Golden AMI (DevOps-02-Golden-AMI), and delete its associated EBS Snapshot.
5. Delete custom Security Groups (ALB-SG, App-Server-SG, Bastion-SG).
6. Delete VPC Peering Connection (Bastion-to-App-Peering), followed by Bastion-VPC and App-VPC.

