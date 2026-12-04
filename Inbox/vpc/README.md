# AWS VPC --- Learning Path

This folder is a practical, explanation-first guide to building and understanding an AWS VPC for a production-style Java application.

## How to use these notes

Read the notes in numerical order. Each note explains:

1. **The problem** --- why the AWS component is needed.
2. **The concept** --- what the component does and what it does not do.
3. **The practical steps** --- how to configure it in the AWS Console.
4. **The verification** --- what to inspect or test after the change.
5. **The production lesson** --- how the learning exercise maps to a real system.

## Architecture built in this series

```text
VPC: 10.0.0.0/16
+------ Public subnets:  10.0.1.0/24 and 10.0.2.0/24
|   +------ Internet-facing test EC2
|   +------ NAT Gateway with Elastic IP
+------ Private subnets: 10.0.11.0/24 and 10.0.12.0/24
    +------ Private test EC2 with no public IP
```

The public subnets use an Internet Gateway route. The private subnets use a NAT Gateway route for outbound internet access, while inbound access is provided through Systems Manager Session Manager rather than public SSH.

## Notes

- [[00-VPC-Learning-Overview]] --- goals, milestones, and production checklist
- [[01-Create-VPC]] --- create the isolated network and choose its CIDR
- [[02-Subnets-and-Availability-Zones]] --- divide the VPC across subnets and AZs
- [[03-Internet-Gateway-and-Route-Tables]] --- make selected subnets public
- [[04-Public-EC2-SSH-and-Internet-Test]] --- prove public routing works
- [[05-NAT-Gateway-and-Private-EC2]] --- provide controlled outbound access to private resources
- [[06-Security-Groups-and-NACLs]] --- understand instance and subnet firewalls
- [[07-VPC-Endpoints]] --- reach AWS services without using the public internet
- [[08-VPC-Peering-and-Transit-Gateway]] --- connect multiple VPCs
- [[09-VPC-Flow-Logs]] --- observe traffic metadata for troubleshooting
- [[10-VPC-DNS-and-DHCP-Options]] --- understand name resolution and instance network configuration

## Important cost reminder

VPCs, route tables, security groups, and network ACLs are generally free. NAT Gateways, EC2 instances, Elastic IPs, logs, and data transfer can incur charges. Delete or stop learning resources when finished, especially NAT Gateways.
