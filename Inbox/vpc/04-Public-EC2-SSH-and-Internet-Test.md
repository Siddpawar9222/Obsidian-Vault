# Practical 4 & 5 — Public EC2, SSH, and Internet Connectivity

## What Problem Does This Solve?

So far we have configured our VPC, subnets, Internet Gateway, and public route table—but we haven't proven that traffic can actually flow in and out of the VPC. Without launching a real compute instance and testing inbound (SSH) and outbound (`apt update`, `curl`) connections, we can't verify that our routing, IP assignment, and firewall rules work together properly.

> [!example] Industry Example
> Before deploying a real app or Bastion/Jump server in a public subnet, DevOps engineers spin up a small test EC2 instance with SSH locked to the office/VPN IP (`My IP`) to verify DNS, IGW routing, and package downloads work end-to-end.

## Concept Explanation

- **EC2 (Elastic Compute Cloud):** Virtual servers in AWS. Each instance runs an OS from an **AMI (Amazon Machine Image)**—a preconfigured OS template (here, Ubuntu Server 24.04 LTS).
- **Private IP vs Public IP:**
  - **Private IP (`10.0.1.x`):** Assigned from the subnet's CIDR and used for internal VPC communication.
  - **Public IP:** Assigned by AWS EC2 networking when **Auto-assign public IP** is enabled (not by the IGW). Required for direct IPv4 communication with the internet.
- **Key Pair (`.pem`):** Asymmetric cryptographic keys used to authenticate SSH connections to the EC2 instance without a password.
- **Security Group:** An instance-level virtual firewall. Allowing SSH (port `22`) from **My IP** restricts access to only your current public IP instead of `0.0.0.0/0` (the entire internet).
- **SSH & Outbound Traffic Flow:** When you SSH in or run `sudo apt update`, traffic passes through your Security Group, uses `production-public-rt` (`0.0.0.0/0 → IGW`), and exits/enters via `production-igw` using the instance's public IP mapping.

---

## Part 1 — Launch Ubuntu EC2 in Public Subnet

### Step 1 — Open EC2 Service
1. Open AWS Console → Search for **EC2**.
2. Make sure the region is Mumbai (`ap-south-1`).
3. Click **Instances → Launch instances**.

### Step 2 — Configure EC2 Instance

| Setting       | Value                   |
| ------------- | ----------------------- |
| Name          | `production-public-ec2` |
| AMI           | Ubuntu Server 24.04 LTS |
| Architecture  | 64-bit (x86)            |
| Instance type | `t3.micro`              |
| Key pair      | `production-ec2-key`    |
| Storage       | 8 GiB `gp3`             |

- **Why Ubuntu?** We'll use Linux commands to install Java, Docker, and other application dependencies later.
- **Key Pair (`RSA`, `.pem`):** Keep the downloaded `.pem` file safe—never share it or upload it to GitHub.

### Step 3 — Configure Network Settings
Click **Edit** in the Network settings section:

| Setting               | Value             |
| --------------------- | ----------------- |
| VPC                   | `production-vpc`  |
| Subnet                | `public-subnet-1` |
| Auto-assign public IP | **Enable**        |

> [!important] Where Does the Public IP Come From?
> The Internet Gateway does **not** assign this public IP—AWS assigns it through the EC2 networking configuration.

#### Create a Security Group
Select **Create security group** (`production-public-ec2-sg`) and add this inbound rule:

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |

- **Why My IP?** Allows SSH only from your current public IP instead of `0.0.0.0/0` (which would expose SSH to the entire IPv4 internet).
- Leave the default outbound rule allowing all traffic.

### Step 4 — Verify Your EC2 Instance
Wait until **Instance state** is `Running` and **Status check** is `2/2 checks passed`, then verify:

| Field                | Expected Value         |
| -------------------- | ---------------------- |
| Private IPv4 address | `10.0.1.x`             |
| Public IPv4 address  | AWS-assigned public IP |
| Subnet ID            | Your `public-subnet-1` |
| VPC ID               | Your `production-vpc`  |

> [!warning] AWS Cost Management
> EC2 instances, EBS storage, and public IPv4 addresses can incur charges. Don't leave instances running unnecessarily, and remember terminating an instance does not necessarily delete separately retained EBS volumes.

---

## Part 2 — Connect to EC2 Using SSH (Windows PowerShell)

1. Locate your `.pem` file (usually `C:\Users\YourUsername\Downloads\production-ec2-key.pem`).
2. Open PowerShell and verify SSH is installed:

```powershell
ssh -V
```

3. Navigate to `Downloads`, lock down `.pem` file permissions, and connect (for Ubuntu, the username is `ubuntu`):

```powershell
cd $env:USERPROFILE\Downloads
icacls ".\production-ec2-key.pem" /inheritance:r
icacls ".\production-ec2-key.pem" /grant:r "$($env:USERNAME):(R)"

ssh -i ".\production-ec2-key.pem" ubuntu@YOUR_PUBLIC_IP
```

On first connection, verify the host fingerprint where possible and type `yes`.

---

## Part 3 — Test Internet Connectivity

Run the following commands inside your Ubuntu EC2 terminal:

```bash
sudo apt update
curl -I https://google.com
```

You should see `sudo apt update` download package info and `curl -I` return an HTTP response (often a `301` or `302` redirect).

```mermaid
flowchart LR
    EC2["Ubuntu EC2\n(10.0.1.x + Public IP)"] --> RT["Public Route Table\n0.0.0.0/0 → IGW"]
    RT --> IGW["Internet Gateway\n(Public IP mapping)"]
    IGW <--> Net(("Internet\nUbuntu Repo / Google"))
```

---

## SSH Troubleshooting Reference

| Error                         | Possible Reason                                                      |
| ----------------------------- | -------------------------------------------------------------------- |
| `Connection timed out`        | Route table, public IP, Security Group, or network connectivity issue |
| `Permission denied (publickey)` | Wrong PEM file or username (`ubuntu` for Ubuntu)                   |
| `Permission too open`         | PEM file permissions need correction (`icacls` / `chmod 400`)        |
| `No route to host`            | Network connectivity or routing issue                                |
