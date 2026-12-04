# Practical 3 — Internet Gateway and Route Tables

## What Problem Do Internet Gateways and Route Tables Solve?

By default, a VPC is completely isolated from the internet—all four subnets only know how to talk to each other inside `10.0.0.0/16`. Even if you launch an EC2 instance inside `public-subnet-1`, it cannot reach the internet and users on the internet cannot reach it.

We need two things to solve this:
1. A **doorway** between our VPC and the public internet (**Internet Gateway**).
2. **Traffic rules** that tell AWS which subnets are allowed to send outbound traffic through that doorway (**Route Tables**).

> [!example] Industry Example
> In a web platform, only the **public route table** (used by ALB/web subnets) has `0.0.0.0/0 → IGW` so customers can open the website, while the **private route table** (used by internal databases) has no IGW route so databases are never directly reachable from the internet.

## Concept Explanation

- **Internet Gateway (IGW):** A horizontally scaled, redundant VPC component that allows communication between your VPC and the internet. You create it separately and attach it to your VPC.
- **Route Table:** A set of rules (routes) that determine where network traffic from a subnet is directed.
  - **Local route (`10.0.0.0/16 → local`):** Automatically created in every route table so resources inside the VPC can communicate with each other.
  - **Default internet route (`0.0.0.0/0 → production-igw`):** Tells AWS: *"If traffic is destined for any IP outside the VPC (`0.0.0.0/0`), send it to the Internet Gateway."*
- **Subnet Association:** One Route Table can be associated with multiple subnets. Associating `public-subnet-1` and `public-subnet-2` with `production-public-rt` is what actually makes them **public subnets**, while `private-subnet-1` and `private-subnet-2` stay on the Main Route Table (no IGW route).

> [!important] Public IP Still Required
> A route to the IGW enables internet routing, but an EC2 instance still needs a **public IPv4 address** and **Security Group rules** to communicate over the internet.

---

## Practical Implementation

### Part A — Create & Attach Internet Gateway

1. Open **AWS Console → VPC → Internet Gateways → Create internet gateway**.
2. Set **Name tag:** `production-igw` → Click **Create internet gateway**.
3. Attach it to your VPC:
   - Select `production-igw` → **Actions → Attach to a VPC**.
   - Select `production-vpc` → Click **Attach internet gateway**.

### Part B — Create a Public Route Table

1. In VPC left navigation, click **Route Tables → Create route table**.
2. Configure:

| Setting | Value                  |
| ------- | ---------------------- |
| Name    | `production-public-rt` |
| VPC     | `production-vpc`       |

3. Open the **Routes** tab on `production-public-rt` and verify the default local route (`10.0.0.0/16 → local`).
4. Click **Edit routes → Add route**:
   - **Destination:** `0.0.0.0/0`
   - **Target:** `Internet Gateway → production-igw`
   - Click **Save changes**.

| Destination   | Target           |
| ------------- | ---------------- |
| `10.0.0.0/16` | local            |
| `0.0.0.0/0`   | `production-igw` |

### Part C — Associate Public Subnets

1. Open `production-public-rt` → **Subnet associations → Edit subnet associations**.
2. Select both public subnets:
   - `public-subnet-1` (`10.0.1.0/24`)
   - `public-subnet-2` (`10.0.2.0/24`)
3. Click **Save associations**.

Now both public subnets use `production-public-rt`, while the private subnets remain associated with the Main Route Table.

---

## Architecture Summary

```mermaid
flowchart TB
    Internet(("Internet")) <--> IGW["Internet Gateway (production-igw)"]
    IGW <--> PubRT["production-public-rt\n10.0.0.0/16 → local\n0.0.0.0/0 → IGW"]
    PubRT --> Pub1["public-subnet-1\n10.0.1.0/24"]
    PubRT --> Pub2["public-subnet-2\n10.0.2.0/24"]

    MainRT["Main Route Table\n10.0.0.0/16 → local"] --> Priv1["private-subnet-1\n10.0.11.0/24"]
    MainRT --> Priv2["private-subnet-2\n10.0.12.0/24"]
```
