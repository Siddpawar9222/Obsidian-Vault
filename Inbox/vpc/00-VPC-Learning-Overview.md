# AWS VPC — Practical Learning Overview

This series follows a **Learn → Implement → Observe → Understand** approach, building network infrastructure incrementally on the AWS Console rather than creating the entire production architecture in one go.

## Practical Learning Project

The goal is to build the network infrastructure for a **Production Java Full Stack Application**.

```mermaid
flowchart TB
    Internet(("Internet")) --> IGW["Internet Gateway (production-igw)"]
    IGW --> VPC

    subgraph VPC["production-vpc (10.0.0.0/16)"]
        direction TB
        subgraph Public["Public Subnets (ALB / NAT Gateway)"]
            Pub1["public-subnet-1 (10.0.1.0/24) - ap-south-1a"]
            Pub2["public-subnet-2 (10.0.2.0/24) - ap-south-1b"]
        end
        subgraph Private["Private Subnets (Spring Boot / RDS)"]
            Priv1["private-subnet-1 (10.0.11.0/24) - ap-south-1a"]
            Priv2["private-subnet-2 (10.0.12.0/24) - ap-south-1b"]
        end
        Public --> Private
    end
```

| AWS Component    | Purpose                                 |
| ---------------- | --------------------------------------- |
| VPC              | Isolated network                        |
| Public Subnets   | Internet-facing resources               |
| Private Subnets  | Backend application                     |
| Internet Gateway | Internet connectivity                   |
| Route Tables     | Traffic routing                         |
| NAT Gateway      | Outbound internet for private resources |
| Security Groups  | Resource-level firewall                 |
| Network ACL      | Subnet-level firewall                   |
| EC2              | Spring Boot application                 |
| ALB              | Distributes application traffic         |
| RDS              | PostgreSQL database                     |

---

## Implementation Milestones

1. **Create VPC** — [[01-Create-VPC]]
   - Create VPC (`10.0.0.0/16`).
   - Understand IPv4 CIDR configuration.
   - Inspect the default route table and other automatically created resources.
2. **Create Subnets** — [[02-Subnets-and-Availability-Zones]]
   - Create two public subnets and two private subnets.
   - Understand Availability Zones.
   - Observe subnet CIDR ranges.
3. **Configure Internet Gateway & Route Tables** — [[03-Internet-Gateway-and-Route-Tables]]
   - Create and attach IGW.
   - Configure public route table and add default route (`0.0.0.0/0`).
   - Understand internet connectivity.
4. **Launch EC2 in Public Subnet** — [[04-Public-EC2-SSH-and-Internet-Test]]
   - Launch Ubuntu EC2.
   - Connect using SSH.
   - Test internet connectivity.
5. **Configure NAT Gateway & Private EC2** — [[05-NAT-Gateway-and-Private-EC2]]
   - Create NAT Gateway and allocate Elastic IP.
   - Configure private route table.
   - Launch private EC2 and test internet connectivity via Session Manager.
6. **Configure Security Groups and NACL** — [[06-Security-Groups-and-NACLs]]
   - Review Security Groups and configure NACL inbound/outbound rules.
   - Test allowed and blocked traffic.
   - Understand stateful vs stateless behavior.
7. **Core Production VPC Concepts**
   - [[07-VPC-Endpoints]] — Gateway (S3) and Interface (PrivateLink) Endpoints.
   - [[08-VPC-Peering-and-Transit-Gateway]] — Private inter-VPC connectivity.
   - [[09-VPC-Flow-Logs]] — Network traffic monitoring and troubleshooting.
   - [[10-VPC-DNS-and-DHCP-Options]] — DNS Resolution, DNS Hostnames, and DHCP Options Set.

---

## AWS VPC — Learning Progress & Remaining Syllabus

### Topics Covered

| Topic                             | Learning Status  |
| --------------------------------- | ---------------- |
| VPC fundamentals and CIDR         | Covered          |
| Subnets and Availability Zones    | Covered          |
| Public vs private subnets         | Covered          |
| Internet Gateway                  | Practical done   |
| Route Tables                      | Practical done   |
| NAT Gateway                       | Practical done   |
| Public and private EC2 networking | Practical done   |
| Security Groups                   | Covered          |
| Network ACLs                      | Practical done   |
| Gateway VPC Endpoint (S3)         | Practical done   |
| Interface VPC Endpoint            | Theory covered   |
| VPC Peering                       | Theory covered   |
| Transit Gateway                   | Basic comparison |
| VPC Flow Logs                     | Theory covered   |
| DNS Resolution and DNS Hostnames  | Covered          |
| DHCP Options Set                  | Basic theory     |

### Topics Still to Cover

#### Essential — High Priority (Complete First)

| Topic                        | What to Learn                                                |
| ---------------------------- | ------------------------------------------------------------ |
| VPC troubleshooting          | Diagnose routing, SG, NACL, and connectivity problems        |
| Interface Endpoint practical | Create SSM, Secrets Manager, and other endpoints             |
| VPC Flow Logs practical      | Capture traffic and investigate ACCEPT/REJECT records        |
| NACL advanced behavior       | Ephemeral ports, return traffic, and NAT Gateway interaction |
| VPC Peering practical        | Connect two VPCs and configure routes                        |
| Route 53 DNS                 | Hosted zones, DNS records, and private hosted zones          |

#### Important — Production Networking (Medium Priority)

| Topic                        | What to Learn                                          |
| ---------------------------- | ------------------------------------------------------ |
| Transit Gateway              | Connect multiple VPCs using a central hub              |
| Egress-only Internet Gateway | Enable outbound IPv6 connectivity                      |
| IPv6 in VPC                  | IPv6 CIDRs, addressing, and routing                    |
| VPC Endpoint policies        | Restrict which resources/services can be accessed      |
| VPC DNS Resolver             | Inbound/outbound endpoints and DNS forwarding          |
| VPC sharing                  | Share subnets between AWS accounts                     |

#### Advanced — Learn When Required

| Topic                         | What to Learn                               |
| ----------------------------- | ------------------------------------------- |
| Site-to-Site VPN              | Connect on-premises networks to AWS         |
| AWS Direct Connect            | Dedicated network connection to AWS         |
| VPC IP Address Manager (IPAM) | Manage IP address allocations across VPCs   |
| VPC Traffic Mirroring         | Capture and inspect network traffic         |
| AWS Network Firewall          | Centralized network traffic filtering       |
| Gateway Load Balancer         | Deploy and scale network virtual appliances |

### Recommended Learning Order

For a production Java Full Stack application:

1. **VPC troubleshooting** — Solve real connectivity problems involving EC2, NAT, ALB, and databases.
2. **Interface Endpoint practical** — Integrate private EC2 with Systems Manager and other AWS services.
3. **VPC Flow Logs practical** — Investigate network traffic and rejected connections.
4. **Advanced NACL behavior** — Understand ephemeral ports and return traffic.
5. **VPC Peering practical** — Connect two independent VPCs.
6. **Route 53** — Understand public and private DNS in production.
7. **Transit Gateway, IPv6, and VPN** — Learn the broader enterprise networking architecture.

> [!tip] When Can You Consider VPC Complete?
> For a production-ready Java Full Stack application, the following setup is sufficient:
> - VPC with public and private subnets across two AZs
> - ALB in public subnets
> - Application EC2 or ECS in private subnets
> - Database in private subnets
> - Security Groups and NACLs configured correctly
> - NAT Gateway for required outbound connectivity
> - VPC Endpoints for private AWS service access
> - DNS and Route 53 configuration
> - VPC Flow Logs and network troubleshooting
