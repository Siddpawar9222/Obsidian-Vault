# **What is AWS Systems Manager Session Manager?**

**AWS Systems Manager Session Manager (SSM)** is an AWS service that allows you to securely connect to and manage your EC2 instances **without using SSH, opening port 22, or managing SSH keys.**

Think of it as an alternative to connecting to an EC2 instance using SSH.

Let's understand why it is useful in real-world projects.

## **Traditional approach: SSH connection**

Suppose you have deployed your Spring Boot application on an EC2 Ubuntu instance.

Normally, you connect to the EC2 instance using SSH:

```
ssh -i my-key.pem ubuntu@<EC2-PUBLIC-IP>
```

For this connection, you generally need:

- EC2 public IP address.
- SSH private key (`.pem` file).
- Security Group allowing inbound traffic on port 22.
- Network connectivity to the EC2 instance.

[Connect EC2 using SSH Client. In my earlier story, I explained how we… | by Venkatgiri Sasanapuri | Medium](https://images.openai.com/static-rsc-4/HilWFdr_jTtq7NNtUKkeZZTeZAQvS62vJzvMCai5Vy5RoD0mCem4fI7tg5Ondey-XCVF5fPbeI7A5JREQ-fdcZB6DlbrZEiLNXI5O-2jcqleaAmdNo4_0MKw6Pi2htRzpKc1fpgHz-1OPz9Jcatht6uxYqWtXIw4NQmEiYkSnGI?purpose=inline)

[medium.com](https://medium.com/%40venkatagiri.sasanapuri/connect-ec2-using-ssh-client-dd60730caeb1?utm_source=chatgpt.com)

### **Problems with traditional SSH**

Imagine you have 20 EC2 instances running in your production environment.

You need to:

- Manage SSH private keys.
- Distribute keys securely among team members.
- Maintain SSH access permissions.
- Keep port 22 accessible.
- Monitor who accessed which server.

This increases the security and management overhead.

## **How Session Manager solves this problem**

Session Manager allows you to connect to your EC2 instance directly through the AWS Management Console or AWS CLI.

For example:

1. Open AWS Management Console.
2. Navigate to Systems Manager.
3. Open Session Manager.
4. Select your EC2 instance.
5. Click Connect.

You get an interactive terminal in your browser.

[Red Hat Enterprise Linux on AWS Cloud - DEV Community](https://images.openai.com/static-rsc-4/6rrQZTDEBLUsubWO00Yh9KF4AsfXDF8xuZqLKwCi66q72tbO-NVm7rpCqwhsexz4s-tISDEe5lq2g1pHt9pPG-dvalvOId2TtP0mYLGgAmT_pwlhczmlBXB3rbsTUxweuIDowTcQJ73jFzgw390LWyfhrvVPGF6y_4qxFOUSaD8?purpose=inline)

[dev.to](https://dev.to/aws-builders/red-hat-enterprise-linux-on-aws-cloud-56gb?utm_source=chatgpt.com)

You can execute Linux commands just like you do through SSH.

```
whoami

ls -la

sudo systemctl status nginx

sudo journalctl -u production-app -f

df -h

free -m
```

**The important part:** You don't need an EC2 public IP, SSH key, or inbound port 22.

## **How does Session Manager work internally?**

This is the most important part to understand.

Session Manager uses an AWS component called **SSM Agent**.

[AWS Session Manager connect to EC2 instance | 隔叶黄莺 Yanbin's Blog - 软件编程实践](https://images.openai.com/static-rsc-4/7Ix1zZhqle9rk1kNTkNOTOYC8bijV8NfIs0NvoJyZql3eXINY75zZgUid3F08keHPDUZwFyamf-AAlmgwI3_Xf-9nLmECQEBz2ajryMnegvEfcxYpdIotW90BE7veT80dFlT-GTneL08KHzZb21p8OKMA6cd8MJJ0t7NJ6FSBKE?purpose=inline)

[yanbin.blog](https://yanbin.blog/english-aws-session-manager-ec2-instance/?utm_source=chatgpt.com)

Let's understand the flow.

**Step-by-step internal working:**

- **Step 1:** You launch an EC2 instance.
- **Step 2:** SSM Agent runs on the EC2 instance.
- **Step 3:** The agent establishes outbound HTTPS communication with AWS Systems Manager endpoints.
- **Step 4:** You request a session from the AWS Console.
- **Step 5:** AWS Systems Manager verifies your IAM permissions.
- **Step 6:** Systems Manager establishes a secure session with the agent.
- **Step 7:** You receive an interactive terminal.

Notice something important:

The EC2 instance initiates the outbound connection. You don't need to open an inbound SSH port.

### **What is SSM Agent?**

SSM Agent is software installed on the EC2 instance.

Its responsibility is to communicate with AWS Systems Manager and execute authorized management operations.

Many AWS-provided AMIs already include SSM Agent.

For Ubuntu instances, you should verify that it is installed and running.

```
sudo systemctl status snap.amazon-ssm-agent
```

The exact service name can vary depending on how the agent was installed.

## **What are the requirements for Session Manager?**

You need three important things.

**SSM Agent**

Must be installed and running on your EC2 instance.

**IAM Instance Profile**

Attach an IAM role to EC2 with the `AmazonSSMManagedInstanceCore` policy.

**Network connectivity**

EC2 must reach the Systems Manager endpoints over HTTPS (port 443).

This can be through an Internet Gateway/NAT Gateway or VPC interface endpoints.

## **SSH vs AWS Session Manager**

| Feature            | SSH                                         | Session Manager                    |
| ------------------ | ------------------------------------------- | ---------------------------------- |
| SSH private key    | Required                                    | Not required                       |
| Public IP          | Usually required for direct internet access | Not required                       |
| Inbound port 22    | Required                                    | Not required                       |
| IAM integration    | Not native                                  | Yes                                |
| Browser terminal   | Not by default                              | Yes                                |
| Session logging    | Additional setup                            | Supported                          |
| Private EC2 access | Requires network access                     | Supported through SSM connectivity |

## **Real-world usage in your Spring Boot project**

Consider your production architecture:

[How to re-platform and modernize Java web applications on AWS | AWS Compute Blog](https://images.openai.com/static-rsc-4/jsXqakFKznPvHfKN5mHGpxUfL_5MdvHg5ITeNNc2n_wBAjO308inB3mDmFwjx41kNakoXT0W1N74ko_iasVObKVWNirGtNYYXzP9dRT7JRqWCRA9AcZ9hI2tWwCNMVLcSFLveyYpPHr5vIuk69hxyPWiplU1V9wKfsIT9edV8mw?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/compute/re-platform-java-web-applications-on-aws/?utm_source=chatgpt.com)

Suppose you have:

- Application Load Balancer.
- Two EC2 instances in private subnets.
- Spring Boot application running on port 8080.
- Nginx running as a reverse proxy.

One day, your application starts returning HTTP 500 errors.

You need to investigate.

Using Session Manager, you can connect to the private EC2 instance and execute:

```
# Check Spring Boot application
sudo systemctl status production-app

# Check application logs
sudo journalctl -u production-app -f

# Check Nginx
sudo systemctl status nginx

# Check disk utilization
df -h

# Check memory
free -m

# Check application port
sudo ss -tulnp
```

You can troubleshoot your production server without exposing SSH access to the internet.

This is one of the biggest advantages of Session Manager.

## **Other useful capabilities**

Session Manager is not limited to opening a terminal.

It also supports:

- **Session logging:** Record session activity in CloudWatch Logs or S3, subject to logging configuration.
- **Port forwarding:** Access services running on private EC2 instances through an SSM tunnel.
- **IAM-based access:** Control which developers can access which instances.
- **Auditability:** Track session activity through AWS logging and CloudTrail.

For example, you can access a PostgreSQL database running inside a private EC2 instance using port forwarding without exposing its database port publicly.

## **Let's check your understanding**

**Suppose your production EC2 instance is running inside a private subnet. It does not have a public IP address.**

You want to connect to it and troubleshoot your Spring Boot application.

Which approach can help you?

AWS Systems Manager Session Manager

Direct SSH using public IP

Open inbound port 22 to the internet

Attach an Elastic IP

Submit answer

**My recommendation:** Since you are deploying Spring Boot applications on EC2 using Terraform and GitHub Actions, learn Session Manager and start using it instead of opening SSH access on your production EC2 instances.

---

-- Port Forwarding :

What you used yesterday is called **AWS Systems Manager Port Forwarding**.

This is one of the most useful features of Session Manager, especially when working with applications deployed on EC2 instances inside private subnets.

Let's understand it from your React application scenario.

## **The scenario you experienced**

Suppose you deployed your React frontend on a private EC2 instance.

Your architecture looks something like this:

**Your local laptop**

Browser: [http://localhost:3000](http://localhost:3000?utm_source=chatgpt.com)

SSM encrypted tunnel

**Private EC2 instance**

React application running on port 3000

Normally, you cannot directly access the private EC2 instance from your laptop because it doesn't have a public IP address.

But SSM Port Forwarding solves this problem.

You establish a secure tunnel between your laptop and the EC2 instance.

When you open:

```
http://localhost:3000
```

Your browser communicates with the React application running on the remote EC2 instance.

**Important:** Your React application is not running locally. Only the browser is running locally. The application is served by the remote EC2 instance.

## **How does port forwarding work internally?**

Let's break it down.

Suppose:

- Your laptop is running on your local network.
- EC2 is running inside a private subnet.
- React application is running on EC2 port 3000.
- You want to access it through your laptop's port 3000.

The flow is:

1. **You execute an AWS CLI command**

   You request AWS Systems Manager to establish a port-forwarding session with your EC2 instance.

2. **AWS validates your IAM permissions**

   AWS checks whether you are authorized to start the session.

3. **SSM Agent establishes communication**

   The agent on EC2 communicates with AWS Systems Manager through outbound HTTPS connectivity.

4. **A secure tunnel is established**

   Your local port 3000 is forwarded to the EC2 instance's port 3000.

5. **You access localhost**

   Your browser sends requests to localhost:3000, and those requests travel through the SSM tunnel to the React application.

## **The actual command**

You probably executed something similar to this:

```
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["3000"],"localPortNumber":["3000"]}'
```

Let's understand each parameter.

| Parameter         | Meaning                                 |
| ----------------- | --------------------------------------- |
| `start-session`   | Starts an SSM session                   |
| `--target`        | EC2 instance ID                         |
| `--document-name` | Specifies port forwarding functionality |
| `portNumber`      | Port on remote EC2                      |
| `localPortNumber` | Port on your laptop                     |

After executing this command, open:

```
http://localhost:3000
```

Your React application should be accessible.

_Note: The remote application must actually be listening on the specified port, and the local port must be available._

## **Understand local port vs remote port**

This is particularly important.

Imagine your React application is running on EC2 port 5173, but you want to access it locally through port 8080.

You can execute:

```
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["5173"],"localPortNumber":["8080"]}'
```

## **8080**

Your laptop — local port

SSM port forwarding

## **5173**

EC2 — remote application port

Now access:

```
http://localhost:8080
```

Even though the React application is running on EC2 port 5173, you access it locally using port 8080.

## **Why is this better than exposing application ports?**

Consider two approaches.

| Without SSM                                   | With SSM                                       |
| --------------------------------------------- | ---------------------------------------------- |
| Expose EC2 application port                   | No inbound application port required           |
| May need public access or VPN                 | Works through SSM connectivity                 |
| Manage network access                         | Manage IAM permissions                         |
| Application port exposed to reachable clients | Application accessed through authorized tunnel |

This is especially useful for:

- Testing React applications deployed on private EC2.
- Accessing Spring Boot Actuator endpoints.
- Debugging private applications.
- Connecting to PostgreSQL running on private EC2.
- Accessing internal administrative dashboards.

## **One more important concept: You can forward database ports too!**

Suppose PostgreSQL is running on your private EC2 instance on port 5432.

You can establish a tunnel:

```
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["5432"],"localPortNumber":["5432"]}'
```

Now configure your local database client (DBeaver, for example):

```
Host: localhost
Port: 5432
Database: production_db
```

Your database client connects through the tunnel to PostgreSQL on EC2.

This does not expose PostgreSQL port 5432 publicly.

_For a database running on a different private host, SSM also provides `AWS-StartPortForwardingSessionToRemoteHost`, which forwards traffic through the managed EC2 instance to that other host._

## **Important things to remember**

- Session Manager provides secure access to EC2 without traditional SSH.
- Port forwarding is a feature of Session Manager.
- Local port is the port on your laptop.
- Remote port is the port where the application is listening.
- SSM Agent facilitates communication.
- Your port-forwarding session must remain active while you use the tunnel.
- IAM permissions and network connectivity are still required.
