# Practical 1 — Create Your First VPC

## What Problem Does a VPC Solve?

In AWS, thousands of customers share the same underlying physical cloud infrastructure. Without network isolation, your servers, databases, and internal services wouldn't have a private, controlled network boundary—you wouldn't be able to define your own private IP ranges, control who can reach your resources, or separate public-facing components from private backend systems.

A **VPC (Virtual Private Cloud)** solves this by giving you your own logically isolated virtual network inside AWS, where you have full control over IP addressing, routing, and security.

> [!example] Industry Example
> A fintech or SaaS company (like Razorpay or a production Java app) creates separate VPCs for `prod`, `staging`, and `dev` so a misconfiguration or traffic spike in staging can never reach production databases.

## Concept Explanation

- **VPC (Virtual Private Cloud):** Your private, isolated network in an AWS region. Nothing inside it is reachable from the internet unless you explicitly configure routing and gateways.
- **IPv4 CIDR Block (`10.0.0.0/16`):** CIDR defines the private IP address range available inside your VPC. A `/16` block gives `65,536` IPv4 addresses (`10.0.0.0` to `10.0.255.255`) that we can later divide into smaller subnets.
- **Default Resources:** Whenever you create a VPC, AWS automatically creates a **Main Route Table** (for internal VPC routing), a **Default Network ACL**, and a **Default Security Group**—so resources inside the VPC can talk locally, but it has **no internet connectivity** until you attach an Internet Gateway.

---

## Practical Implementation: Create VPC in AWS Console

### Step 1: Open AWS Console

1. Open [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in to your AWS account.
3. Search for **VPC** in the search bar and open the VPC service.
4. Make sure you're working in the Mumbai region (`ap-south-1`) (or your preferred region).

### Step 2: Create VPC

1. In the left navigation panel, select **Your VPCs**.
2. Click **Create VPC**.
3. Select **VPC only**.

> [!info] Why "VPC only"?
> AWS also provides a **VPC and more** option that automatically creates several networking components. Selecting **VPC only** lets us understand each component individually by creating them manually.

### Step 3: Configure VPC

Enter the following configuration:

| Setting                | Value              |
| ---------------------- | ------------------ |
| Name tag               | `production-vpc`   |
| IPv4 CIDR manual input | `10.0.0.0/16`      |
| IPv6 CIDR block        | No IPv6 CIDR block |
| Tenancy                | Default            |

Click **Create VPC**.

### Step 4: Observe What AWS Created

Open your newly created VPC and inspect its details:
- VPC ID
- IPv4 CIDR (`10.0.0.0/16`)
- Main Route Table ID
- Network ACL ID
- Default Security Group ID

AWS automatically creates some associated networking resources when you create a VPC:

| Resource               | Automatically created? |
| ---------------------- | ---------------------- |
| VPC                    | Yes                    |
| Main Route Table       | Yes                    |
| Default Network ACL    | Yes                    |
| Default Security Group | Yes                    |
| Internet Gateway       | No                     |
| NAT Gateway            | No                     |
| Custom Subnets         | No                     |

> [!important] Key Observation
> Your VPC exists, but it doesn't have internet connectivity yet because we haven't created or attached an Internet Gateway.

> [!warning] Cost Awareness
> Creating a VPC itself is free. However, NAT Gateways, EC2 instances, ALBs, RDS, and other resources can incur charges. Avoid creating chargeable resources until needed, monitor costs, and clean up everything when finished. In particular, NAT Gateways incur charges even when idle.
