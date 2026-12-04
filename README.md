# ALB
Implemented an AWS Application Load Balancer (ALB) to distribute HTTP traffic across two EC2 instances. Practiced Target Groups, Health Checks, Security Groups, Listeners, and traffic distribution across Availability Zones.

# AWS Application Load Balancer (ALB) – Hands-on Implementation

I implemented an Application Load Balancer (ALB) in AWS to distribute incoming HTTP traffic across two EC2 instances.

In this hands-on project, I configured two Apache web servers, created a Target Group, deployed an internet-facing Application Load Balancer, configured Security Groups, and tested traffic distribution using the ALB DNS name.

## 2. AWS Services Used

- Amazon EC2 – To host web servers.
- Application Load Balancer – To distribute incoming traffic.
- Target Groups – To manage backend EC2 instances.
- Amazon VPC – To provide network connectivity.
- Security Groups – To control inbound traffic.
- Availability Zones – To distribute resources across zones.

## 3. Hands-on Implementation

### Step 1: Launch Two EC2 Instances

- Launched two EC2 instances using Amazon Linux 2023.
- Selected the same VPC and two different Availability Zones.
- Configured SSH access through Security Groups.
- Connected to both instances using SSH.

**Purpose:** Created two backend servers to handle incoming application traffic.

### Step 2: Install and Configure Apache

Installed Apache HTTP Server on both EC2 instances.

**Commands executed on both instances:**

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

Created different web pages to identify which server responds to incoming requests.

**EC2 Instance 1:**

```bash
echo "<h1>Welcome to Web Server 1</h1>" | sudo tee /var/www/html/index.html
```

**EC2 Instance 2:**

```bash
echo "<h1>Welcome to Web Server 2</h1>" | sudo tee /var/www/html/index.html
```

**Purpose:** Configured two web servers with different responses to test load balancing.

### Step 3: Create a Target Group

- Navigated to EC2 → Target Groups → Create Target Group.
- Selected Instances as the target type.
- Entered the name `ALB-TG`.
- Selected HTTP protocol and port 80.
- Selected the same VPC used by the EC2 instances.
- Configured the health check path as `/`.
- Registered both EC2 instances.

**Purpose:** Created a group of backend servers where the Load Balancer forwards incoming requests.

### Step 4: Configure Security Groups

Created separate Security Groups for the ALB and EC2 instances.

**ALB Security Group:**

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |

**EC2 Security Group:**

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | ALB Security Group |
| SSH | 22 | My IP (/32) |

**Purpose:** Allowed internet traffic to reach the ALB while restricting backend HTTP access to traffic originating from the ALB security group.

### Step 5: Create an Application Load Balancer

- Navigated to EC2 → Load Balancers → Create Load Balancer.
- Selected Application Load Balancer.
- Entered the name `Basic-ALB`.
- Selected Internet-facing scheme and IPv4.
- Selected the VPC and two Availability Zones with public subnets.
- Attached the ALB Security Group.
- Configured an HTTP listener on port 80.
- Set the default forwarding action to `ALB-TG`.
- Created the Load Balancer.

**Purpose:** Created an entry point through which users can access the application without directly accessing individual EC2 instances.

### Step 6: Verify Target Health

- Opened EC2 → Target Groups.
- Selected `ALB-TG`.
- Navigated to the Targets tab.
- Checked the health status of both registered instances.

**Expected Result:** Both EC2 instances should show `Healthy`.

**Purpose:** Verified that the ALB can communicate with both backend servers and that their health checks are passing.

### Step 7: Test Application Through ALB DNS

- Opened EC2 → Load Balancers.
- Selected `Basic-ALB`.
- Copied its DNS name.
- Opened the DNS name in a web browser using HTTP.

Example:

```text
http://your-load-balancer-dns-name
```

Refreshed the browser and checked the responses from the backend servers.

**Expected Responses:**

```text
Welcome to Web Server 1
```

```text
Welcome to Web Server 2
```

**Purpose:** Verified that application requests could be forwarded to both registered EC2 instances through the ALB.

Note: Responses may not alternate on every refresh because ALB routing and connection reuse affect which target handles a request.

## 4. Challenges & Troubleshooting

During the hands-on implementation, I focused on:

- Configuring communication between ALB and EC2 Security Groups.
- Understanding Target Group registration.
- Troubleshooting unhealthy target status.
- Verifying Apache service and HTTP connectivity.
- Understanding listener-to-target-group forwarding.

## 5. Key Learnings

- Practical configuration of Application Load Balancer.
- Traffic distribution across multiple EC2 instances.
- Target Groups and health checks.
- Listener configuration and forwarding rules.
- Security Group communication.
- High Availability using multiple Availability Zones.

## 6. Project Outcome

Successfully configured and tested a basic AWS Application Load Balancer with two EC2 web servers.

Through this project, I gained practical experience in configuring traffic distribution, monitoring backend health, and understanding how load balancing supports application availability in AWS.

## 7. Screenshots

1. Two EC2 instances running.
2. Apache web server configuration.
3. Target Group with registered instances.
4. Target Health showing Healthy.
5. Application Load Balancer configuration.
6. ALB DNS showing the application response.
