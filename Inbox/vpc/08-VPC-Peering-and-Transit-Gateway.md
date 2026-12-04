# VPC Peering and Transit Gateway

## VPC Peering

### What Problem Does VPC Peering Solve?

Suppose your company has two separate applications in two different VPCs:
- **VPC A:** `merudesk-vpc` (`10.0.0.0/16`)
- **VPC B:** `reporting-vpc` (`172.16.0.0/16`)

By default, two VPCs are isolated—even in the same AWS account and region. **VPC Peering** creates a private network connection between two VPCs so instances can communicate using private IP addresses.

> [!example] Industry Example
> A company runs its main product (`merudesk-vpc`) in one VPC and a shared analytics/reporting service (`reporting-vpc`) in another VPC (or AWS account) and connects them via **VPC Peering**; when an enterprise grows to 20+ VPCs and on-premises offices, it switches to **Transit Gateway** as a central hub.

### Example Setup

| Configuration   | VPC A          | VPC B           |
| --------------- | -------------- | --------------- |
| VPC name        | `merudesk-vpc` | `reporting-vpc` |
| CIDR            | `10.0.0.0/16`  | `172.16.0.0/16` |
| Application EC2 | `10.0.1.10`    | `172.16.1.10`   |

```mermaid
flowchart LR
    A["merudesk-vpc\n10.0.0.0/16\nEC2: 10.0.1.10"] <-->|"pcx-xxxxxxxx\nVPC Peering"| B["reporting-vpc\n172.16.0.0/16\nEC2: 172.16.1.10"]
```

### How It Works Internally

Creating the peering connection (`pcx-xxxxxxxx`) alone is not enough. You need:

1. **VPC A Route Table:**
   - `10.0.0.0/16 → local`
   - `172.16.0.0/16 → pcx-xxxxxxxx`
2. **VPC B Route Table:**
   - `172.16.0.0/16 → local`
   - `10.0.0.0/16 → pcx-xxxxxxxx`
3. **Security Groups:** Both sides must permit the required traffic (e.g., destination SG allows port `8080` from VPC A).

> [!warning] Important VPC Peering Limitations
> - **Non-overlapping CIDRs:** VPC CIDR ranges must not overlap.
> - **Non-transitive:** You cannot use one VPC as a router to reach another VPC through an existing peering connection. If `A ↔ B` and `B ↔ C` are peered, **A cannot communicate with C through B**—you need a separate peering connection `A ↔ C`.
> - **Cross-account / Cross-region:** Peering connections can connect VPCs across AWS accounts and regions.

---

## VPC Peering vs Transit Gateway

In larger AWS environments with many VPCs, **Transit Gateway** acts as a central hub instead of managing many point-to-point peering connections.

| Feature            | VPC Peering                                           | Transit Gateway                        |
| ------------------ | ----------------------------------------------------- | -------------------------------------- |
| Architecture       | Direct connection                                     | Hub and spoke                          |
| Transitive routing | No                                                    | Yes, with suitable routing             |
| Management         | More connections to manage                            | Centralized                            |
| Cost               | No hourly peering charge; data transfer charges apply | Attachment and data processing charges |
| Best suited for    | Smaller environments                                  | Larger environments                    |

### Where This Fits in a Production Project
- One VPC can host your production Java Full Stack application.
- Another VPC can host shared internal services.
- VPC Peering can privately connect them.
