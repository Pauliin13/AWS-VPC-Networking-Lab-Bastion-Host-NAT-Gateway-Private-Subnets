# AWS-VPC-Networking-Lab-Bastion-Host-NAT-Gateway-Private-Subnets

# 🚀 AWS VPC Networking Lab – Bastion Host, NAT Gateway & Private Subnets

![AWS](https://img.shields.io/badge/AWS-VPC-orange)
![EC2](https://img.shields.io/badge/Amazon-EC2-yellow)
![Networking](https://img.shields.io/badge/Cloud-Networking-blue)
![Linux](https://img.shields.io/badge/Linux-Amazon%20Linux-green)
![Security](https://img.shields.io/badge/Security-Bastion%20Host-red)

## 📖 Project Overview

This project demonstrates how to design and implement a secure and segmented network architecture in AWS using Amazon VPC.

The architecture includes public and private subnets, an Internet Gateway, a NAT Gateway, and a Bastion Host to securely access private instances.

This setup represents a real-world cloud networking pattern widely used in production environments for security and isolation.

---

# 🎯 Objectives

* Create a custom Amazon VPC
* Configure public and private subnets
* Deploy and configure an Internet Gateway
* Deploy a NAT Gateway for private subnet internet access
* Launch a Bastion Host in a public subnet
* Launch a private EC2 instance
* Access private instances securely via Bastion Host
* Understand AWS network segmentation and routing

---

# 🏗 Solution Architecture

```text id="vpcarch01"
                    Internet
                        │
                Internet Gateway
                        │
              ┌───────────────────┐
              │      VPC          │
              │   10.0.0.0/16     │
              └───────────────────┘
                   │         │
     ┌─────────────┘         └─────────────┐
     │                                   │
Public Subnet                     Private Subnet
10.0.0.0/24                      10.0.2.0/23
     │                                   │
     │                                   │
Bastion Host                    Private EC2 Instance
     │                                   │
     └──────────── NAT Gateway ──────────┘
                 (Internet Access)
```

---

# ⚙️ AWS Services Used

| Service          | Purpose                        |
| ---------------- | ------------------------------ |
| Amazon VPC       | Network isolation              |
| Subnets          | Network segmentation           |
| Internet Gateway | Public internet access         |
| NAT Gateway      | Private subnet internet access |
| Amazon EC2       | Virtual machines               |
| Bastion Host     | Secure entry point             |
| Route Tables     | Traffic routing                |
| Security Groups  | Firewall rules                 |

---

# 🛠 Implementation Steps

---

# Step 1 - Create VPC

A custom VPC was created with CIDR:

```text id="vpc001"
10.0.0.0/16
```

DNS hostnames were enabled to allow EC2 instances to receive public DNS names.

---

# Step 2 - Create Subnets

## Public Subnet

| Parameter             | Value       |
| --------------------- | ----------- |
| CIDR                  | 10.0.0.0/24 |
| Auto-assign Public IP | Enabled     |

Purpose:

Hosts public resources such as Bastion Host.

---

## Private Subnet

| Parameter | Value       |
| --------- | ----------- |
| CIDR      | 10.0.2.0/23 |

Purpose:

Hosts private EC2 instances with no direct internet access.

---

# Step 3 - Internet Gateway

An Internet Gateway was created and attached to the VPC.

Purpose:

Enables public subnet resources to access the internet.

---

# Step 4 - Route Tables Configuration

## Public Route Table

Route added:

```text id="rt01"
Destination: 0.0.0.0/0 → Internet Gateway
```

Associated with:

* Public Subnet

---

## Private Route Table

Route added:

```text id="rt02"
Destination: 0.0.0.0/0 → NAT Gateway
```

Associated with:

* Private Subnet

---

# Step 5 - Bastion Host

A Bastion Host was deployed in the public subnet.

| Parameter      | Value             |
| -------------- | ----------------- |
| Name           | Bastion Server    |
| AMI            | Amazon Linux 2023 |
| Public IP      | Enabled           |
| Security Group | SSH (22) allowed  |

Purpose:

Secure entry point to access private instances.

---

# Step 6 - NAT Gateway

A NAT Gateway was deployed in the public subnet.

Configuration:

* Elastic IP allocated
* Public connectivity enabled
* Associated with VPC

Purpose:

Allows private subnet instances to access the internet (outbound only).

---

# Step 7 - Private EC2 Instance

A private EC2 instance was launched.

| Parameter      | Value                        |
| -------------- | ---------------------------- |
| Subnet         | Private Subnet               |
| Public IP      | Disabled                     |
| Security Group | SSH allowed from 10.0.0.0/16 |

---

# Step 8 - Secure Access via Bastion Host

Flow:

```text id="sshflow"
Local Machine → Bastion Host → Private EC2 Instance
```

SSH access:

```bash id="ssh001"
ssh ec2-user@<private-ip>
```

---

# Step 9 - Internet Access Test (Private Instance)

Test command:

```bash id="ping01"
ping -c 3 amazon.com
```

Result:

* Successful outbound internet access via NAT Gateway

---

# 🔐 Security Benefits

* Private instances are not exposed to the internet
* SSH access restricted via Bastion Host
* No direct public IP on private EC2
* Controlled outbound traffic via NAT Gateway
* Reduced attack surface

---

# 📚 Concepts Demonstrated

| Concept          | Description                     |
| ---------------- | ------------------------------- |
| VPC              | Isolated cloud network          |
| Subnets          | Network segmentation            |
| Route Tables     | Traffic routing rules           |
| Internet Gateway | Public internet access          |
| NAT Gateway      | Secure outbound internet access |
| Bastion Host     | Secure SSH entry point          |
| Security Groups  | Firewall rules                  |
| CIDR Blocks      | IP address allocation           |

---

# 🎓 Learning Outcomes

This project provided hands-on experience with:

* Designing secure AWS network architectures
* Implementing public/private subnet isolation
* Configuring routing and internet access
* Using Bastion Host for secure access
* Understanding NAT Gateway use cases
* Building production-like AWS environments

---

# 📂 Repository Structure

```text id="repo01"
aws-vpc-bastion-nat-lab
│
├── README.md
├── images
│     ├── vpc-architecture.png
│     ├── bastion-access.png
│     ├── route-tables.png
│     ├── nat-gateway.png
│     └── private-instance.png
│
├── scripts
│     ├── bastion-setup.sh
│     └── private-instance.sh
│
└── docs
      └── lab-notes.md
```

---

# 📌 Author

**Paulo Henrique 

AWS Cloud Practitioner Candidate | Cloud Computing Enthusiast

---

## ⭐ If you found this project useful, feel free to star the repository.
