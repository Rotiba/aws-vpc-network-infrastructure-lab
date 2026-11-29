# AWS VPC Network Infrastructure Lab

## Project Overview

A hands-on AWS Solutions Architect lab demonstrating
the design, configuration and management of cloud
network infrastructure using Amazon Virtual Private
Cloud (VPC).

## Project Objectives

- Create and configure a custom VPC.
- Configure public and private subnets.
- Configure route tables and subnet associations.
- Configure an Internet Gateway.
- Understand NAT Gateway and Elastic IP connectivity.
- Implement network security using security groups.
- Understand secure cloud network architecture.

## AWS Services and Technologies

- Amazon VPC
- Amazon EC2
- Internet Gateway (IGW)
- NAT Gateway
- Elastic IP
- Route Tables
- Public and Private Subnets
- Security Groups
- Amazon Linux 2023
- AWS Management Console

## AWS Region

Europe (London) - eu-west-2

## Reference Architecture

The diagram illustrates the networking design
covered during the lab.

```mermaid
flowchart TD
    Internet((Internet))
    IGW[Internet Gateway]

    subgraph VPC[Custom AWS VPC]
        subgraph Public[Public Subnet]
            EC2[EC2 Instance]
            NAT[NAT Gateway]
        end

        PRT[Public Route Table]
        PRIVRT[Private Route Table]

        subgraph Private[Private Subnet]
            Workload[Private Workload - Reference]
        end
    end

    Internet --- IGW
    PRT --> IGW
    EC2 --> PRT
    NAT --> PRT
    Workload --> PRIVRT
    PRIVRT --> NAT
```

## Practical Implementation

1. Created a custom Amazon VPC.
2. Configured public and private subnets.
3. Created and attached an Internet Gateway.
4. Configured route tables.
5. Associated subnets with route tables.
6. Practised NAT Gateway and Elastic IP configuration.
7. Reviewed security group configuration.
8. Reviewed AWS resource usage and associated costs.

## Routing Configuration

| Route Table | Destination | Target |
|---|---|---|
| Public | VPC CIDR | Local |
| Public | 0.0.0.0/0 | Internet Gateway |
| Private | VPC CIDR | Local |
| Private | 0.0.0.0/0 | NAT Gateway |

## Security Considerations

- Separate public and private network resources.
- Restrict unnecessary inbound traffic.
- Apply least-privilege security group rules.
- Avoid exposing private workloads directly to the internet.
- Restrict SSH access to trusted IP addresses.
- Never publish AWS credentials on GitHub.

## Troubleshooting Approach

- Verify subnet and route table associations.
- Check Internet Gateway attachment.
- Review security group inbound and outbound rules.
- Verify public IP addressing where required.
- Check NAT Gateway configuration.
- Investigate connectivity and routing issues.

## Cost Management

- Reviewed AWS resource usage.
- Investigated unexpected AWS charges.
- Removed NAT Gateway and Elastic IP resources
  when no longer required.
- Reviewed AWS billing and Cost Explorer.

## Skills Demonstrated

- Cloud Network Architecture
- AWS Infrastructure Configuration
- IP Addressing and Subnetting
- Network Routing
- Cloud Network Security
- Infrastructure Troubleshooting
- AWS Cost Management
- Technical Documentation

## Future Enhancements

- Multi-Availability Zone architecture
- Application Load Balancer
- Auto Scaling Groups
- VPC Flow Logs
- Terraform Infrastructure as Code

## Author

Rotiba Oluwafemi David

Network Infrastructure and Cloud Technology Professional

AWS Solutions Architect Learning Portfolio
