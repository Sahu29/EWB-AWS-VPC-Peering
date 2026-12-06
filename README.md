# EWB Courses - AWS VPC Peering Project

Student Name:Partha Sarathi Sahoo
Batch:B2
AWS Region: us-east-1 (N. Virginia)

## Project Overview
This repository contains the final project report for the AWS VPC Peering lab. 

The objective of this project was to establish private connectivity between two separate Virtual Private Clouds (VPC A and VPC B) using AWS VPC Peering. Traffic was securely routed between private EC2 instances using custom route tables, while a public Bastion host was used for administrative SSH access via ProxyJump.

## Repository Contents
* **[YourName]_EWB_VPC_Peering.pdf**: The full project report. It contains the architecture diagram, resource inventory, route table configurations, security group rules, and all verification tests (Baseline failure, Forward/Reverse ping success, and SSH ProxyJump).

## Key Implementations
* Non-overlapping CIDR block planning (`10.10.0.0/16` and `10.20.0.0/16`).
* Bidirectional route table configuration for the Peering Connection.
* Strict Security Group rules (allowing ICMP and SSH only from specific private IPs).
* SSH ProxyJump configuration on Windows to access private instances.
