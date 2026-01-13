# Cloud-Security-Infrastructure-Lab

## Project Overview
This repository documents the architectural design and implementation of a secure cloud environment within AWS. The core objective is to demonstrate proficiency in cloud networking, automated security controls, and infrastructure-as-code principles.

## Architecture Description
I manually architected a **multi-tier architecture** within an AWS VPC to ensure the logical separation of web and data layers. By utilizing **network segmentation** through public and private subnets, I created isolated environments for sensitive workloads. The entire perimeter is governed by the principle of **least privilege**, using refined Security Groups and Network ACLs to strictly control ingress and egress traffic.

## Technical Components
* **VPC:** Custom 10.0.0.0/16 IPv4 CIDR block.
* **Subnets:** Tiered public (ingress) and private (isolated) segments.
* **Gateways:** Internet Gateway (IGW) for public routing and NAT Gateway preparation.
* **Routing:** Custom Route Tables configured for granular traffic flow management.

## Security Controls
* **Stateful Filtering:** Security Groups acting as instance-level firewalls.
* **Stateless Filtering:** Network ACLs providing an additional layer of defense at the subnet boundary.
