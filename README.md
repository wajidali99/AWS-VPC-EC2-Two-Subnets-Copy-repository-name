# AWS VPC & EC2 – Launch Instances in Two Subnets

## 📌 Project Overview

This project demonstrates how to create an Amazon Virtual Private Cloud (VPC), configure two different subnets, and launch one EC2 instance in each subnet.

The objective is to understand VPC networking, CIDR addressing, subnet allocation, and how EC2 instances are deployed within a VPC.

AWS Management Console was used to configure and verify the infrastructure.

## 🎯 Objectives

- Create a custom AWS VPC.
- Configure two subnets inside one VPC.
- Understand IPv4 CIDR blocks and subnet ranges.
- Launch one EC2 instance in each subnet.
- Verify instance placement using VPC ID and Subnet ID.
- Understand Availability Zones and private IPv4 addresses.
- Propose an additional non-overlapping subnet.

## 🛠️ AWS Services & Tools Used

- **Amazon VPC:** Create and manage a virtual private network.
- **Amazon EC2:** Launch virtual server instances.
- **AWS Management Console:** Configure and manage AWS resources.
- **IPv4 CIDR:** Network and subnet addressing.

## 🏗️ Network Architecture

| Configuration | Value |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| VPC Name | Lab-VPC |
| VPC CIDR | 192.168.10.0/24 |
| Subnet-A | 192.168.10.0/28 |
| Subnet-B | 192.168.10.32/27 |
| EC2 Instances | 2 |

### Network Structure

```text
                 Lab-VPC
              192.168.10.0/24
                     |
          +----------+----------+
          |                     |
       Subnet-A              Subnet-B
    192.168.10.0/28       192.168.10.32/27
          |                     |
        EC2-A                 EC2-B
```

## 🖥️ EC2 Instance Configuration

Two EC2 instances were launched in separate subnets within the same VPC.

| AWS Console Field | EC2-A | EC2-B |
|---|---|---|
| Instance ID | i-065a9ea1aadacd977 | i-0987561d97f1099a0 |
| VPC ID | vpc-0d1043c844ecf9071 | vpc-0d1043c844ecf9071 |
| Subnet ID | subnet-012a8b2c04e2e52c1 | subnet-0ff823bbb5e22a59d |
| Private IPv4 | 192.168.10.5 | 192.168.10.60 |
| Availability Zone | ap-south-1a | ap-south-1a |

## 📚 Understanding CIDR Blocks

### VPC CIDR: 192.168.10.0/24

The VPC contains 256 total IPv4 addresses.

### Subnet-A: 192.168.10.0/28

- Total IP addresses: 16
- Network address: 192.168.10.0
- Address range: 192.168.10.0 – 192.168.10.15

### Subnet-B: 192.168.10.32/27

- Total IP addresses: 32
- Network address: 192.168.10.32
- Address range: 192.168.10.32 – 192.168.10.63

### Why Does Subnet-B Start at .32?

A /27 subnet contains 32 IP addresses. The proposed 192.168.10.20/27 falls within the 192.168.10.0/27 range, which overlaps with Subnet-A.

Therefore, the next available non-overlapping /27 subnet starts at 192.168.10.32.

## ➕ Proposed Additional Subnet

An additional /27 subnet was proposed within the existing Lab-VPC.

| Configuration | Value |
|---|---|
| Subnet Name | Subnet-C |
| CIDR Block | 192.168.10.64/27 |
| Network Address | 192.168.10.64 |
| Last IPv4 Address | 192.168.10.95 |
| First Usable IPv4 | 192.168.10.68 |
| Last Usable IPv4 | 192.168.10.94 |

This subnet fits inside the existing VPC without overlapping Subnet-A or Subnet-B.

## 🔍 Verification & Results

The AWS Console was used to verify:

1. Both EC2 instances were successfully launched.
2. Both instances belong to the same Lab-VPC.
3. Each instance is associated with a different subnet.
4. Both instances have different private IPv4 addresses.
5. Both instances are located in Availability Zone ap-south-1a.

The VPC Resource Map confirmed the relationship between Lab-VPC, Subnet-A, Subnet-B, and their route table.

## 💡 Key Learnings

- Understanding Amazon VPC architecture.
- Creating and configuring custom subnets.
- Working with IPv4 CIDR notation.
- Avoiding overlapping subnet ranges.
- Deploying EC2 instances into specific subnets.
- Identifying VPC IDs and Subnet IDs.
- Understanding private IPv4 addresses.
- Verifying AWS infrastructure through the Resource Map.

## 👨‍💻 Author

Wajid Ali Khan**

AWS Solutions Architect – Practical Assignment

**Instructor:** Ali Mansur

## 🏁 Conclusion

This hands-on project provided practical experience in designing a basic AWS network infrastructure using Amazon VPC and EC2.

It demonstrated how multiple subnets can exist within a single VPC and how EC2 instances can be deployed into separate subnets while sharing the same virtual network.

The practical strengthened my understanding of AWS networking, subnetting, CIDR allocation, and cloud infrastructure fundamentals.
