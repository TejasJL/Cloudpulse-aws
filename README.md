# ⚡ CloudPulse — Scalable Web App with NLB & Auto Scaling

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20NLB%20%7C%20ASG-orange?logo=amazonaws)
![Python](https://img.shields.io/badge/Python-3.x%20Flask-blue?logo=python)
![Region](https://img.shields.io/badge/Region-ap--south--1%20Mumbai-green)
![Free Tier](https://img.shields.io/badge/AWS-Free%20Tier-yellow)

A real-time **server monitoring dashboard** that demonstrates AWS scalability in action. Built with Python Flask on EC2, behind a Network Load Balancer, with Auto Scaling that responds to CPU load automatically.

---

## 🌐 Live Demo

```
http://cloudpulse-nlb-93a8eaedc2e3b56c.elb.ap-south-1.amazonaws.com/
```

---

## 🎯 What This Project Does

- **Shows which EC2 instance is serving your request** — instance ID, availability zone, private IP, uptime
- **Each server gets a unique color** — refresh the page and watch the color change, proving load balancing is working
- **One-click CPU Stress Test** — spikes CPU to trigger Auto Scaling, which automatically launches new instances
- **Auto-refreshes every 5 seconds** — live view of which server handles each request

---

## 🏗️ Architecture

```
Internet User (Browser)
        ↓  HTTP :80
Network Load Balancer (Layer 4 TCP)
        ↓  distributes via flow-hash
┌─────────────────────────────────────┐
│         Auto Scaling Group          │
│  ┌──────────┐  ┌──────────┐        │
│  │ EC2 #1   │  │ EC2 #2   │  ...   │
│  │Flask:5000│  │Flask:5000│        │
│  └──────────┘  └──────────┘        │
│       ↑ scale-out when CPU > 70%   │
└─────────────────────────────────────┘
        ↑ reads
   EC2 Instance Metadata (169.254.169.254)

CloudWatch → CPU Alarm → ASG Scaling Policy
```

![Architecture Diagram](architecture/workflow-diagram.png)

---

## 🛠️ AWS Services Used (All Free Tier)

| Service | Purpose |
|---------|---------|
| Amazon EC2 (t2.micro) | Web server running Flask app |
| Network Load Balancer | Layer 4 TCP load balancing, single entry point |
| Auto Scaling Group | Automatically adds/removes EC2 instances |
| CloudWatch | Monitors CPU, triggers scaling alarm |
| EC2 Launch Template | Blueprint for new instances |
| EC2 Target Group | Registers healthy instances with NLB |

---

## 📁 Project Structure

```
cloudpulse-aws/
├── app/
│   ├── app.py                  # Flask backend — reads EC2 metadata, serves API
│   └── templates/
│       └── index.html          # Real-time dashboard frontend
├── scripts/
│   └── user-data.sh            # EC2 bootstrap script (runs on instance launch)
├── architecture/
│   └── workflow-diagram.png    # Architecture diagram
└── README.md
```

---

## ⚙️ How to Deploy

### Prerequisites
- AWS Account (Free Tier)
- GitHub account
- AWS region: **ap-south-1 (Mumbai)**

### Step 1 — Security Groups

**EC2 Security Group (`cloudpulse-ec2-sg`):**

| Port | Protocol | Source |
|------|----------|--------|
| 5000 | TCP | 0.0.0.0/0 |
| 22 | TCP | My IP |

**NLB Security Group (`cloudpulse-nlb-sg`):**

| Port | Protocol | Source |
|------|----------|--------|
| 80 | TCP | 0.0.0.0/0 |

### Step 2 — Launch Template

- EC2 → Launch Templates → Create
- AMI: Amazon Linux 2023, Instance: t2.micro
- Security group: `cloudpulse-ec2-sg`
- Paste contents of `scripts/user-data.sh` in User Data

### Step 3 — Target Group

- EC2 → Target Groups → Create
- Type: Instances, Protocol: TCP, Port: 5000
- Health check: HTTP, path `/health`

### Step 4 — Network Load Balancer

- EC2 → Load Balancers → Create → Network Load Balancer
- Scheme: Internet-facing, Protocol: TCP, Port: 80
- Select all availability zones
- Forward to: `cloudpulse-tg`

### Step 5 — Auto Scaling Group

- EC2 → Auto Scaling Groups → Create
- Launch template: `cloudpulse-template`
- Attach to `cloudpulse-tg`
- Min: 1, Desired: 1, Max: 3
- Scaling policy: Target tracking, CPU utilization, target 70%

### Access the App

```
http://cloudpulse-nlb-93a8eaedc2e3b56c.elb.ap-south-1.amazonaws.com/
```

---

## 🔥 Demonstrating Auto Scaling

1. Open the dashboard
2. Click **"Start CPU Stress Test"**
3. Wait 2–3 minutes
4. Go to AWS Console → EC2 → Auto Scaling Groups → Activity tab
5. Watch a new instance launch automatically!

---

## 💰 Cost Control

**To pause (stop EC2 billing, keep setup):**
> Auto Scaling Group → Edit → Set Desired: 0, Min: 0

**To resume:**
> Auto Scaling Group → Edit → Set Desired: 1, Min: 1

**To delete completely:**
> Delete ASG → Delete NLB → Delete Target Group → Delete Launch Template

---

## 🔑 Key Concepts

**Network Load Balancer (NLB)**
Operates at Layer 4 (TCP/UDP). Does not inspect HTTP headers. Preserves original client IP. Handles millions of requests/second with sub-millisecond latency. Ideal for high-performance, low-latency workloads.

**Auto Scaling Group**
Maintains a fleet of EC2 instances. Uses Launch Templates to spin up identical instances. Target tracking policy keeps CPU at the desired percentage by adding or removing instances automatically.

**EC2 Instance Metadata Service (IMDS)**
A special endpoint (`169.254.169.254`) accessible only from inside an EC2 instance. Returns the instance's own ID, availability zone, IP, and more — without any AWS credentials.

**User Data Bootstrap**
A shell script that runs once on first boot. Installs Flask, downloads the app code, and starts a systemd service — so every new Auto Scaling instance is self-configuring.

---


## 👨‍💻 Tech Stack

- **Python 3 / Flask** — Web framework
- **Amazon EC2 (t2.micro)** — Compute
- **Network Load Balancer** — Layer 4 traffic distribution
- **Auto Scaling Group** — Elastic capacity management
- **CloudWatch** — Metrics and alarms
- **Amazon Linux 2023** — OS
- **HTML / CSS / JavaScript** — Frontend dashboard
