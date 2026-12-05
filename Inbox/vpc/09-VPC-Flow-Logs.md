# VPC Flow Logs

## What Problem Do VPC Flow Logs Solve?

Imagine your production environment has an ALB, Spring Boot EC2 instances, a PostgreSQL database, Security Groups, and NACLs—and suddenly the application cannot connect to the database.

**VPC Flow Logs** capture metadata about IP traffic flowing to and from network interfaces in your VPC, helping you answer:
- Is traffic reaching the database subnet?
- Which source IP and destination port are involved?
- Is traffic `ACCEPT`ed or `REJECT`ed?

> [!example] Industry Example
> During a production outage where the Spring Boot API times out reaching RDS PostgreSQL, a DevOps engineer checks **VPC Flow Logs** in CloudWatch and immediately spots `action: REJECT` on port `5432`—proving a Security Group or NACL rule is blocking the traffic rather than a database crash.

---

## Information Captured in a Flow Log Record

| Field      | Meaning                     | Example             |
| ---------- | --------------------------- | ------------------- |
| `srcaddr`  | Source IP address           | `10.0.11.10`        |
| `dstaddr`  | Destination IP address      | `10.0.21.10`        |
| `srcport`  | Source port                 | `49152`             |
| `dstport`  | Destination port            | `5432`              |
| `protocol` | Protocol number             | `6` (TCP)           |
| `action`   | Traffic decision            | `ACCEPT` / `REJECT` |
| `bytes`    | Number of bytes transferred | `2048`              |
| `packets`  | Number of packets           | `15`                |

### Understanding `ACCEPT` vs `REJECT`

Suppose Application EC2 (`10.0.11.10`) connects to Database EC2 (`10.0.21.10`) on port `5432`:
- **`action: ACCEPT`** → Traffic was accepted by network controls (Security Group / NACL).
- **`action: REJECT`** → Traffic was blocked by a network control such as a Security Group or NACL.

> [!important] `ACCEPT` ≠ Application Connected
> `ACCEPT` does **not** guarantee the database connection succeeded. PostgreSQL could still be stopped, not listening on the port, or rejecting invalid credentials.

---

## Destinations and Enablement Levels

### Supported Destinations
1. **Amazon CloudWatch Logs** — View and query records using CloudWatch Logs Insights.
2. **Amazon S3** — Store Flow Logs for long-term retention, auditing, and analysis.
3. **Amazon Data Firehose** — Deliver logs to supported destinations for further processing.

### Enablement Levels

| Level                   | What It Monitors                                 |
| ----------------------- | ------------------------------------------------ |
| VPC                     | Traffic across network interfaces in the VPC     |
| Subnet                  | Traffic across network interfaces in that subnet |
| Network Interface (ENI) | Traffic associated with a specific interface     |

---

## How It Works Internally

1. Network traffic flows through an EC2 network interface.
2. AWS captures metadata about the traffic over an aggregation interval (commonly 1 minute or 10 minutes—**not** real-time packet captures).
3. Flow Log records are generated periodically and delivered to your configured destination.

> [!note] Metadata Only
> Flow Logs do **not** capture actual packet payloads, HTTP request bodies, or passwords.

---

## Real-World DevOps Troubleshooting Steps

If Spring Boot cannot connect to PostgreSQL:
1. Check whether the PostgreSQL service is running.
2. Check whether the database Security Group allows TCP `5432` from the application Security Group.
3. Check the relevant subnet NACL rules.
4. Inspect VPC Flow Logs for traffic involving the database IP and port `5432`.
5. Investigate any records with `action: REJECT`.
