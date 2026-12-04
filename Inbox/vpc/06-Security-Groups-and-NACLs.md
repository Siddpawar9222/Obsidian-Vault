# Practical 8 — Security Groups and Network ACLs (NACLs)

## What Problem Do Security Groups and NACLs Solve?

Once your VPC has routing and internet connectivity, any resource could potentially send or receive unwanted traffic on any port. Without traffic filtering:
- Attackers could probe open ports on your EC2 instances or database.
- A misconfigured instance could expose internal services (like PostgreSQL on port `5432`) to the public internet.
- You wouldn't be able to explicitly block a malicious IP address at the subnet boundary.

AWS provides **two complementary firewall layers**—**Security Groups** (instance level) and **Network ACLs** (subnet level)—for defense-in-depth.

> [!example] Industry Example
> In a 3-tier app, **Security Groups** allow only the ALB to talk to Spring Boot (`8080`) and only Spring Boot to talk to PostgreSQL (`5432`), while a **NACL** acts as an emergency subnet-level blocklist if a security team needs to immediately `DENY` a specific attacker IP range across the entire subnet.

## Concept Explanation

- **Security Group (Instance/ENI-Level Firewall):**
  - Attached to an EC2 network interface (ENI).
  - **Stateful:** If you allow an inbound request, the return response is automatically allowed (and vice versa).
  - **Allow-only rules:** You can only specify what to allow; everything else is implicitly denied. All rules are evaluated.
- **Network ACL / NACL (Subnet-Level Firewall):**
  - Acts like a security checkpoint at the entrance and exit of a **subnet**, protecting all resources inside it.
  - **Stateless:** Return traffic is **not** automatically allowed—you must explicitly allow both inbound and outbound rules (including ephemeral return ports).
  - **Allow and Deny rules:** Evaluated in ascending numerical order (`100`, `110`, ... `*`). The first matching rule wins and evaluation stops immediately.

---

## Security Groups vs NACL Comparison

| Feature         | Security Group        | NACL                       |
| --------------- | --------------------- | -------------------------- |
| Applied at      | ENI / instance        | Subnet                     |
| Stateful        | Yes                   | No (stateless)             |
| Allow rules     | Yes                   | Yes                        |
| Deny rules      | No                    | Yes                        |
| Rule processing | All rules             | Lowest rule number first   |
| Return traffic  | Automatically allowed | Must be explicitly allowed |

### Understand Stateless Behavior
Suppose your laptop requests a web page from an EC2 instance:
- Laptop sends request to EC2 on TCP port `8080`.
- EC2 sends response back to the laptop using an **ephemeral destination port**.

With a Security Group, return traffic is automatically allowed. With a NACL, you must allow **both directions** explicitly:
- **Inbound NACL rule:** `Rule 100 — ALLOW TCP 8080`
- **Outbound NACL rule:** `Rule 100 — ALLOW TCP 1024–65535` *(example ephemeral range for Linux clients; actual range depends on client OS)*

If outbound ephemeral ports are blocked, the request reaches EC2, but the response cannot return.

### NACL Rule Evaluation
NACL rules are evaluated in **ascending numerical order**:

| Rule Number | Type        | Port | Action |
| ----------- | ----------- | ---- | ------ |
| 100         | TCP         | 80   | ALLOW  |
| 110         | TCP         | 443  | ALLOW  |
| 120         | TCP         | 22   | DENY   |
| `*`         | All traffic | All  | DENY   |

As soon as traffic matches a rule (e.g., rule 100), AWS applies it and **stops evaluating subsequent rules**.

---

## Practical 8 — Create and Test a Custom NACL

### Step A — Create NACL
1. Navigate to **AWS Console → VPC → Network ACLs → Create network ACL**.
2. Set **Name:** `production-public-nacl` and **VPC:** `production-vpc`.
3. Click **Create network ACL**.

> [!warning] Default Deny Behavior
> A newly created custom NACL denies **all** inbound and outbound traffic until you add rules. Always configure rules *before* associating it with working subnets.

### Step B — Configure Inbound Rules
Go to **Inbound rules → Edit inbound rules** on `production-public-nacl` and add:

| Rule Number | Type  | Protocol | Port Range | Source               | Allow/Deny |
| ----------- | ----- | -------- | ---------- | -------------------- | ---------- |
| 100         | HTTP  | TCP      | 80         | `0.0.0.0/0`          | ALLOW      |
| 110         | HTTPS | TCP      | 443        | `0.0.0.0/0`          | ALLOW      |
| 120         | SSH   | TCP      | 22         | Your public IP `/32` | ALLOW      |

*(Keep the default `* DENY` rule.)*

### Step C — Configure Outbound Rules
Go to **Outbound rules → Edit outbound rules** and add:

| Rule Number | Type        | Protocol | Port Range | Destination | Allow/Deny |
| ----------- | ----------- | -------- | ---------- | ----------- | ---------- |
| 100         | All traffic | All      | All        | `0.0.0.0/0` | ALLOW      |

*(Keep the default `* DENY` rule. Allowing all outbound here is a learning configuration so responses and outbound internet requests work.)*

### Step D — Associate NACL with Public Subnets
1. Open `production-public-nacl` → **Subnet associations → Edit subnet associations**.
2. Select `public-subnet-1` and `public-subnet-2` → Click **Save changes**.

### Step E — Verify Connectivity
- Connect to `production-public-ec2` via SSH and run `sudo apt update` → **Works** (inbound SSH allowed by rule 120; outbound responses allowed by outbound rule 100).
- Connect to `production-private-ec2` via Session Manager → **Works** (private subnets still use the default NACL).

---

## Experiment — NACL Rule Priority and Traffic Blocking

To see rule ordering in action, add a higher-priority DENY rule in `production-public-nacl` → **Inbound rules**:

| Rule Number | Type | Protocol | Port | Source               | Action |
| ----------- | ---- | -------- | ---- | -------------------- | ------ |
| 90          | SSH  | TCP      | 22   | Your public IP `/32` | DENY   |

Keep existing rule `120` (ALLOW SSH) and try connecting:

```powershell
ssh -i production-ec2-key.pem ubuntu@YOUR_PUBLIC_IP
```

**Result:** SSH connection fails because **Rule 90 is evaluated before Rule 120** (lower rule numbers have higher priority). Removing Rule 90 restores SSH access.
