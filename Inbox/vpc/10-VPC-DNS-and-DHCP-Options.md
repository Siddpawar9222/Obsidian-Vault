# VPC DNS and DHCP Options Set

## Why Do We Need DNS in a VPC?

Hardcoding private IP addresses in application configs (e.g., `jdbc:postgresql://10.0.21.10:5432/merudesk`) creates an unnecessary dependency: if the database instance is replaced and gets a new IP, you must update your configuration.

Using DNS hostnames (e.g., `jdbc:postgresql://db.internal.example.com:5432/merudesk`) lets DNS resolve the hostname to the current IP address.

> [!example] Industry Example
> In production, an RDS database failover or blue-green EC2 replacement changes the underlying private IP; because the Spring Boot app connects via a **DNS hostname** resolved by the VPC's Amazon DNS Resolver (`10.0.0.2`), the app reconnects automatically with zero code or config changes.

---

## Amazon-Provided DNS Server (Route 53 Resolver)

For an IPv4 VPC, AWS provides a default DNS resolver at **VPC network range + 2**:

- **VPC CIDR:** `10.0.0.0/16`
- **DNS Resolver:** `10.0.0.2`

```mermaid
flowchart LR
    App["Spring Boot EC2\nRequests db.internal.example.com"] -->|"DNS Query"| DNS["Amazon DNS Resolver\n10.0.0.2"]
    DNS -->|"DNS Response: 10.0.21.10"| App
    App -->|"Connects to 10.0.21.10:5432"| DB["Database EC2\n10.0.21.10"]
```

---

## VPC DNS Settings

When you create a VPC, AWS provides two important DNS attributes (found under **VPC → Select `production-vpc` → Details**):

| Feature             | DNS Resolution                         | DNS Hostnames                   |
| ------------------- | -------------------------------------- | ------------------------------- |
| Purpose             | Enables DNS queries through Amazon DNS | Enables DNS hostname assignment |
| Main responsibility | Resolve DNS names                      | Provide DNS names               |
| Typical setting     | Enabled                                | Enabled                         |

- **DNS Resolution:** Controls whether instances in the VPC can use the Amazon-provided DNS resolver (`10.0.0.2`).
- **DNS Hostnames:** Controls whether AWS assigns DNS hostnames to instances (e.g., `ip-10-0-11-10.ap-south-1.compute.internal`).

For normal AWS application environments, keep **both enabled**.

---

## DHCP Options Set

**DHCP (Dynamic Host Configuration Protocol)** provides network configuration parameters to EC2 instances (private IP, subnet mask, default gateway, DNS server).

AWS uses a **DHCP Options Set** to define these parameters for a VPC:

| Option                 | Purpose                              |
| ---------------------- | ------------------------------------ |
| `domain-name`          | Defines the DNS domain name          |
| `domain-name-servers`  | Defines DNS servers                  |
| `ntp-servers`          | Defines time synchronization servers |
| `netbios-name-servers` | Defines NetBIOS name servers         |

> [!info] Industry Use Case
> An organization using its own internal DNS servers instead of Amazon-provided DNS configures them through a custom DHCP Options Set. *(For our current project, the default DHCP Options Set does not need modification.)*

---

## Key Distinction to Remember

- **Amazon DNS Resolver:** Resolves DNS queries inside your VPC.
- **Route 53:** AWS DNS service used to manage DNS records and hosted zones.
- **DHCP Options Set:** Provides DNS and other network configuration parameters to instances.
