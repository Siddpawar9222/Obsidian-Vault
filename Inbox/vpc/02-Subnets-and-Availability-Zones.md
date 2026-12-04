# Practical 2 — Subnets and Availability Zones

## What Problem Do Subnets and Availability Zones Solve?

Having one big flat network (`10.0.0.0/16`) creates two major problems for a production application:
1. **No separation between public and private resources:** You don't want your backend Spring Boot servers or PostgreSQL database sitting in the same network segment as internet-facing load balancers.
2. **Single point of failure:** If all your servers are in a single data center (one Availability Zone) and that data center has an outage, your entire application goes down.

**Subnets** and **Availability Zones (AZs)** solve both problems by splitting your VPC into smaller, isolated network segments and distributing them across multiple physically separate data centers.

> [!example] Industry Example
> An e-commerce site puts its Load Balancers in **public subnets** across `ap-south-1a` and `ap-south-1b`, and its payment APIs and PostgreSQL database in **private subnets** across both AZs—so even if one AWS data center goes down during a sale, the other AZ keeps serving orders.

## Concept Explanation

- **Subnet:** A smaller IP range carved out of your VPC's CIDR block (for example, `10.0.1.0/24` inside `10.0.0.0/16`). Each `/24` subnet has `256` IPv4 addresses, of which **AWS reserves 5** (for network address, VPC router, DNS, future use, and broadcast).
- **Availability Zone (AZ):** One or more discrete data centers with redundant power, networking, and connectivity within an AWS Region (such as `ap-south-1a` and `ap-south-1b`). A subnet always belongs to **one** specific AZ.
- **Public vs Private Subnet:** Naming a subnet `public-subnet-1` or `private-subnet-1` does **not** make it public or private. By default, every new subnet is associated with the VPC's **Main Route Table**. A subnet only becomes public or private based on how its **Route Table** routes traffic.

```mermaid
flowchart LR
    subgraph VPC["production-vpc (10.0.0.0/16)"]
        subgraph AZ1["ap-south-1a"]
            Pub1["public-subnet-1\n10.0.1.0/24"]
            Priv1["private-subnet-1\n10.0.11.0/24"]
        end
        subgraph AZ2["ap-south-1b"]
            Pub2["public-subnet-2\n10.0.2.0/24"]
            Priv2["private-subnet-2\n10.0.12.0/24"]
        end
    end
```

---

## What Can We Keep Inside a VPC Subnet?

A VPC and its subnets are **not limited to EC2 instances**. A subnet is a logical network segment inside a VPC, so any AWS resource that needs network connectivity within your VPC can be deployed into subnets.

### Common AWS Resources Placed in Subnets

| Resource                   | Role in Architecture                                                                                     |
| -------------------------- | -------------------------------------------------------------------------------------------------------- |
| **EC2 Instances**          | Virtual machines where you deploy applications such as Spring Boot, Node.js, or Python apps              |
| **RDS Database**           | Managed databases (PostgreSQL, MySQL, Oracle) deployed into a VPC using DB subnet groups                 |
| **Load Balancer (ALB/NLB)**| Distributes incoming traffic across multiple application instances using subnets in your VPC             |
| **NAT Gateway**            | Allows resources in private subnets to access the internet without unsolicited inbound connections       |
| **ElastiCache**            | Managed Redis or Memcached caching services                                                              |
| **ECS / EKS Workloads**    | Containerized applications running inside your VPC using ENIs and networking interfaces                  |

### Practical Example: Production Java Application

Suppose you are deploying a Spring Boot application with PostgreSQL on AWS:

| Subnet              | Resources                 | Purpose                         |
| ------------------- | ------------------------- | ------------------------------- |
| `public-subnet-1`   | Application Load Balancer | Receives internet traffic       |
| `public-subnet-1`   | NAT Gateway               | Outbound internet access        |
| `private-subnet-1`  | EC2 instance              | Runs Spring Boot application    |
| `private-subnet-2`  | EC2 instance              | Runs another application instance|
| `private-db-subnet-1`| RDS PostgreSQL           | Stores application data         |
| `private-db-subnet-2`| RDS PostgreSQL standby   | Supports database availability  |

> [!note] RDS Subnet Groups
> RDS uses a **DB subnet group** spanning multiple subnets. The standby placement depends on the configured deployment mode.

### Does Every AWS Resource Belong to a Subnet?

No. AWS resources fall into three categories:

| Category                                               | Examples                             |
| ------------------------------------------------------ | ------------------------------------ |
| **Deployed into subnets**                              | EC2, RDS, ElastiCache, ECS tasks     |
| **Associated with or using subnets**                   | ALB, NAT Gateway, VPC endpoints      |
| **Regional/global services (not inside your subnet)**  | S3, IAM, CloudWatch, Route 53        |

- **S3:** You don't deploy an S3 bucket inside your subnet; you access it privately using an S3 VPC Gateway Endpoint.
- **IAM:** Manages permissions and identities, not subnet placement.
- **CloudWatch:** Collects monitoring data; it doesn't reside inside your subnet.

> [!important] Remember This Concept
> **VPC → Subnet → Network Interfaces (ENI) → AWS Resources**
> - **VPC:** Your isolated virtual network.
> - **Subnet:** A smaller network segment inside your VPC.
> - **ENI (Elastic Network Interface):** Provides network connectivity to resources.
> - **AWS Resources:** EC2, RDS, ECS tasks, and others.
>
> A subnet is **not an EC2 container**—it is a network range where AWS resources obtain network connectivity through network interfaces.

---

## Practical Implementation: Create Subnets

### Subnet Plan

Your VPC (`10.0.0.0/16`) gives **65,536 total IPv4 addresses**. We divide it into four `/24` subnets:

| Subnet Name        | IPv4 CIDR      | Availability Zone |
| ------------------ | -------------- | ----------------- |
| `public-subnet-1`  | `10.0.1.0/24`  | `ap-south-1a`     |
| `public-subnet-2`  | `10.0.2.0/24`  | `ap-south-1b`     |
| `private-subnet-1` | `10.0.11.0/24` | `ap-south-1a`     |
| `private-subnet-2` | `10.0.12.0/24` | `ap-south-1b`     |

> [!note] Naming ≠ Routing
> At this stage, these are just subnet names. We will make them truly public or private through route table configuration in the next practical.

### Step 1 — Open Subnets
1. Open AWS Console and search for **VPC**.
2. In the left navigation panel, click **Subnets**.
3. Click **Create subnet**.

### Step 2 — Select Your VPC
From the VPC selection dropdown, select `production-vpc (10.0.0.0/16)`.

### Step 3 — Create the First Subnet

| Configuration     | Value             |
| ----------------- | ----------------- |
| Subnet name       | `public-subnet-1` |
| Availability Zone | `ap-south-1a`     |
| IPv4 CIDR         | `10.0.1.0/24`     |

Click **Create subnet**. This creates a smaller network (`10.0.1.0/24`, 256 IPv4 addresses with 5 reserved by AWS) inside `ap-south-1a`.

### Step 4 — Create the Remaining Three Subnets

| Subnet name        | Availability Zone | IPv4 CIDR      |
| ------------------ | ----------------- | -------------- |
| `public-subnet-2`  | `ap-south-1b`     | `10.0.2.0/24`  |
| `private-subnet-1` | `ap-south-1a`     | `10.0.11.0/24` |
| `private-subnet-2` | `ap-south-1b`     | `10.0.12.0/24` |

*(If the exact AZ names are unavailable in your account, choose two different Availability Zones offered in `ap-south-1` and use them consistently.)*

### Step 5 — Observe Default Route Table Association
Open each subnet and inspect its details (Subnet ID, VPC ID, Availability Zone, IPv4 CIDR, Route Table, Network ACL).

> [!important] Key Observation
> All four subnets are associated with the **same Main Route Table**, because AWS automatically associates newly created subnets with the VPC's main route table unless you explicitly associate another one.
