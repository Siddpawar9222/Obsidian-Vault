# Practical 6 & 7 — NAT Gateway and Private EC2

## What Problem Do NAT Gateways and Session Manager Solve?

In a production application:
- **Application Load Balancer** sits in a public subnet.
- **Spring Boot EC2** sits in a private subnet (no public IP).
- **PostgreSQL RDS** sits in a private subnet.

This creates two challenges:
1. **Outbound internet without a public IP:** Our backend server should **not** have a public IP (so nobody on the internet can initiate connections to it), yet it still needs outbound internet access to download OS updates (`sudo apt update`), pull Docker images (`docker pull`), and call external APIs.
2. **Administrative access without SSH or a Bastion host:** Since the private EC2 has no public IP and no inbound SSH port `22`, how do we log into its terminal to manage or test it?

**Solutions:**
- **NAT Gateway** solves outbound internet connectivity for private subnets.
- **AWS Systems Manager Session Manager** solves secure terminal access without opening SSH or exposing a public IP.

> [!example] Industry Example
> A banking app's Spring Boot microservice runs in a private subnet (no public IP) and calls an external payment gateway (like Stripe) or pulls security patches via **NAT Gateway**, while DevOps engineers debug the server using **Session Manager** without ever opening port `22`.

## Concept Explanation

- **NAT Gateway (Network Address Translation):** Placed inside a **public subnet** with an **Elastic IP** (static public IPv4 address). Private EC2 instances send outbound internet traffic (`0.0.0.0/0`) to the NAT Gateway via `production-private-rt`; the NAT Gateway translates their private IP to its Elastic IP, sends the request through the Internet Gateway, and returns the response. Unsolicited inbound connections from the internet to the private EC2 are **blocked**.
- **AWS Systems Manager Session Manager:** Uses an IAM role (`production-ec2-ssm-role` with `AmazonSSMManagedInstanceCore`) and the SSM Agent on the EC2 instance to open a browser-based terminal directly from the AWS Console—no port `22` or `.pem` key needed.

### Public EC2 vs Private EC2

| Public EC2                                  | Private EC2                                                 |
| ------------------------------------------- | ----------------------------------------------------------- |
| Has public IP                               | No public IP                                                |
| Uses IGW route                              | Uses NAT Gateway route                                      |
| Can receive internet connections if allowed | Cannot receive unsolicited internet connections through NAT |
| Can access internet                         | Can access internet through NAT                             |

> [!warning] AWS Cost Warning
> Unlike a VPC or Route Table, a **NAT Gateway is a paid resource** (hourly usage + data processing + data transfer charges), even when idle. For learning, we create **one** NAT Gateway in `public-subnet-1` (instead of one per AZ for HA) and delete it when testing is complete.

---

## Part A — Create NAT Gateway

1. Open **AWS Console → VPC → NAT Gateways → Create NAT Gateway**.
2. Configure:

| Setting               | Value                    |
| --------------------- | ------------------------ |
| Name                  | `production-nat-gateway` |
| Subnet                | `public-subnet-1`        |
| Connectivity type     | Public                   |
| Elastic IP allocation | Allocate Elastic IP      |

3. Click **Create NAT Gateway** and wait until its status changes from `Pending` to `Available`.

- **Why `public-subnet-1`?** Because the NAT Gateway needs to reach the Internet Gateway (`0.0.0.0/0 → production-igw`).
- **Why Elastic IP?** A public NAT Gateway requires a public IPv4 address.

---

## Part B — Create Private Route Table

1. Navigate to **VPC → Route Tables → Create route table** (`production-private-rt` in `production-vpc`).
2. Inspect the initial route: `10.0.0.0/16 → local`.
3. Click **Routes → Edit routes → Add route**:
   - **Destination:** `0.0.0.0/0`
   - **Target:** `NAT Gateway → production-nat-gateway`
   - Save changes.
4. Open **Subnet associations → Edit subnet associations** and select:
   - `private-subnet-1`
   - `private-subnet-2`
   - Save associations.

*(In a highly available production design, you would deploy a NAT Gateway in each AZ and route each private subnet through its same-AZ NAT Gateway.)*

```mermaid
flowchart LR
    PrivEC2["Private EC2\n10.0.11.x (No Public IP)"] --> PrivRT["production-private-rt\n0.0.0.0/0 → NAT"]
    PrivRT --> NAT["NAT Gateway\n(public-subnet-1 + Elastic IP)"]
    NAT --> PubRT["production-public-rt\n0.0.0.0/0 → IGW"]
    PubRT --> IGW["Internet Gateway"]
    IGW --> Net(("Internet"))
```

---

## Part C — Launch Private EC2 Instance

Navigate to **EC2 → Instances → Launch instances**:

| Setting               | Value                                          |
| --------------------- | ---------------------------------------------- |
| Name                  | `production-private-ec2`                       |
| AMI                   | Ubuntu Server 24.04 LTS                        |
| Instance type         | `t3.micro`                                     |
| Key pair              | `production-ec2-key` (reuse your existing key) |
| VPC                   | `production-vpc`                               |
| Subnet                | `private-subnet-1`                             |
| Auto-assign public IP | **Disable**                                    |
| Security group        | `production-private-ec2-sg` (no SSH rule)      |
| IAM instance profile  | `production-ec2-ssm-role`                      |

Verify after launch:
- **Instance state:** `Running`
- **Public IPv4 address:** None
- **Private IPv4 address:** `10.0.11.x`

---

## Part D — Connect via Session Manager & Test NAT Gateway

1. Go to **EC2 → Instances → Select `production-private-ec2` → Connect → Session Manager tab → Connect**.
2. If connection fails, verify:
   - IAM role `production-ec2-ssm-role` is attached with `AmazonSSMManagedInstanceCore`.
   - SSM Agent is running (included in Ubuntu 24.04 AWS AMIs).
   - Instance has network connectivity to Systems Manager endpoints.
3. Run connectivity tests inside the browser terminal:

```bash
ip addr                          # Verify private IP in 10.0.11.x range
curl -I https://www.google.com   # Test outbound HTTPS
sudo apt update                  # Test package downloads
```

> [!important] Session Manager vs NAT Gateway
> Session Manager access and NAT Gateway internet access are separate things. **Session Manager** provides administrative access to the instance; **NAT Gateway** provides outbound internet connectivity.
