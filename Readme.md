# 📘 Simple VPC Design Project

## 🔹 Project Overview
This project demonstrates the creation of a Simple Virtual Private Cloud (VPC) in AWS using only Free Tier eligible resources.

The design includes:
- One VPC (10.0.0.0/16)
- One Public Subnet (10.0.1.0/24)
- One Private Subnet (10.0.2.0/24)
- Internet Gateway for public subnet access
- Route tables for traffic control
- Security groups for firewall rules

## 👩‍💻 Intern Details
- **Intern ID:** CITS3858 
- **Name:** Anushree V K    
- **Duration:** 4 Weeks 
- **Project Name:** Simple VPC Design

## 🔹 Project Scope
- Creation of a VPC with IPv4 CIDR block 10.0.0.0/16
- Configuration of two subnets:
    Public Subnet (10.0.1.0/24)
    Private Subnet (10.0.2.0/24)
- Setup of an Internet Gateway (IGW) for public subnet connectivity
- Creation and association of Route Tables for traffic control
- Definition of Security Groups for inbound and outbound rules
- Verification of connectivity and isolation between subnets

## 🔹 Architecture Diagram
![alt text](image.png)

## 🔹 Steps Implemented
- Created VPC
    CIDR block: 10.0.0.0/16
    Encryption control: None (cost‑free)

- Created Subnets
    Public Subnet: 10.0.1.0/24
    Private Subnet: 10.0.2.0/24

- Created Internet Gateway
    Attached to VPC

- Configured Route Tables
    Public Route Table: 0.0.0.0/0 → Internet Gateway
    Private Route Table: Local only (10.0.0.0/16 → local)

- Created Security Groups
    PublicSG: Allows HTTP, HTTPS from anywhere + SSH from my IP
    PrivateSG: Allows traffic only from PublicSG

## 🔹 Verification
- Public Subnet → Internet access via IGW
- Private Subnet → Isolated, only internal communication
- No NAT Gateway, EC2, or RDS used 

## 🔹 Screenshots
Screenshots are available in the `Screenshot` folder.  

## 🔹 Conclusion
This project successfully demonstrates a two‑tier VPC design using AWS Free Tier.
It provides a secure, cost‑free foundation for hosting applications with public and private components.