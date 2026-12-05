# Practical 9 — VPC Endpoints (Gateway & Interface)

## What Problem Do VPC Endpoints Solve?

Suppose a Spring Boot application on a private EC2 instance needs to upload documents to Amazon S3.

- **Without a VPC Endpoint:** `Private EC2 → NAT Gateway → Internet Gateway / Internet path → Amazon S3`. This incurs NAT Gateway data-processing charges, takes an unnecessary internet-facing path, and forces you to rely on NAT just to reach AWS services.
- **With a VPC Endpoint:** `Private EC2 → Private AWS network path → VPC Endpoint → Amazon S3`. Traffic stays completely inside AWS's private network without touching a NAT Gateway or the public internet.

> [!example] Industry Example
> A media or analytics company storing terabytes of files in **Amazon S3** uses a **Gateway Endpoint** so private EC2/ECS workers read and write to S3 over AWS's private backbone—saving thousands in NAT Gateway data-processing fees and keeping sensitive files off the public internet path.

## Concept Explanation

There are two types of VPC Endpoints, depending on the AWS service you are connecting to:
- **Gateway Endpoint (S3 & DynamoDB):** Adds a prefix-list route (`pl-... → vpce-...`) directly into your route table. No ENI is created and there is no hourly endpoint charge.
- **Interface Endpoint (SSM, Secrets Manager, ECR, CloudWatch, etc.):** Powered by **AWS PrivateLink**, it creates an Elastic Network Interface (ENI) with a private IP inside your subnet and uses **Private DNS** so standard AWS service hostnames resolve to that private IP.

| Feature         | Gateway Endpoint          | Interface Endpoint                                            |
| --------------- | ------------------------- | ------------------------------------------------------------- |
| Technology      | Route table integration   | AWS PrivateLink                                               |
| Creates ENI     | No                        | Yes (with private IP in subnet)                               |
| Routing         | Prefix-list route         | Private IP routing                                            |
| DNS integration | Not required              | Private DNS available                                         |
| Pricing         | No hourly endpoint charge | Hourly and data-processing charges                            |
| Services        | **S3, DynamoDB**          | Many AWS services (SSM, Secrets Manager, ECR, CloudWatch, etc.) |

---

## Practical 9 — Create an S3 Gateway Endpoint

**Objective:** Allow `production-private-ec2` to access S3 without using NAT Gateway for S3 traffic.

### Step A — Create the Endpoint
1. Open **AWS Console → VPC → Endpoints → Create endpoint**.
2. Configure:

| Setting          | Value                         |
| ---------------- | ----------------------------- |
| Name             | `production-s3-endpoint`      |
| Service category | AWS services                  |
| Service          | `com.amazonaws.ap-south-1.s3` |
| VPC              | `production-vpc`              |
| Endpoint type    | Gateway                       |

3. Under route tables, select `production-private-rt`.
4. Keep the default full-access endpoint policy and click **Create endpoint**.

### Step B — Verify the Route Table
Open **VPC → Route Tables → `production-private-rt` → Routes**. AWS automatically adds a route:

| Destination               | Target                    |
| ------------------------- | ------------------------- |
| `10.0.0.0/16`             | local                     |
| `0.0.0.0/0`               | NAT Gateway               |
| S3 Prefix List (`pl-...`) | VPC Endpoint (`vpce-...`) |

> [!tip] Longest Prefix Match
> AWS uses the **most specific matching route**: the S3 prefix-list route takes priority over `0.0.0.0/0` (NAT Gateway) for S3 traffic, while other internet traffic still uses the NAT Gateway.

### Step C — Test from Private EC2
Connect to `production-private-ec2` via Session Manager and run:

```bash
curl -I https://s3.ap-south-1.amazonaws.com
```

Receiving an HTTP response (such as `403` or `307`) confirms network-level connectivity to S3 through the endpoint.

---

## Interface VPC Endpoints (AWS PrivateLink)

### Real-World Use Cases
Private EC2 instances often need to communicate with services like:
- **AWS Systems Manager (SSM)** — Manage private EC2 without NAT connectivity.
- **AWS Secrets Manager** — Retrieve database passwords and API keys privately.
- **Amazon CloudWatch** — Send logs and metrics privately.
- **Amazon ECR** — Pull container images privately *(note: ECR image layers also require S3 connectivity)*.

### How Private DNS Works Internally

```mermaid
flowchart LR
    App["Private EC2\nCalls ssm.ap-south-1.amazonaws.com"] --> DNS["Private DNS Resolution"]
    DNS --> ENI["Interface Endpoint ENI\n(10.0.11.50)"]
    ENI --> PL["AWS PrivateLink"]
    PL --> SSM["AWS Systems Manager"]
```

Your application continues using the normal AWS service hostname without needing to hardcode private IPs.

> [!important] Security Group & Multi-AZ HA
> - **Security Group:** Because an Interface Endpoint creates an ENI in your subnet, it has a Security Group. Allow inbound `TCP 443` from your Private EC2 Security Group (and ensure the EC2 SG allows the corresponding outbound traffic).
> - **Multi-AZ HA:** Interface Endpoints are charged per endpoint per AZ plus data processing. For high availability in production, deploy endpoint ENIs across multiple AZs (e.g., `ap-south-1a` and `ap-south-1b`).
