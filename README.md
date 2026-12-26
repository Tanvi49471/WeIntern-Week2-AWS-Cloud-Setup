# Week 2 – Task 1: AWS Cloud Setup

**Internship:** WeIntern  
**Domain:** Cloud Computing  
**Cloud Provider:** Amazon Web Services (AWS)

## 1. Introduction

As part of my Week 2 internship assignment, I worked on AWS Cloud Setup using Amazon EC2.

I launched an Ubuntu server, configured security groups, connected to the server using SSH, installed the Nginx web server, accessed the website using its public IP address, and created an Amazon Machine Image (AMI).

## 2. Objectives

- Launch an EC2 instance on AWS.
- Configure security group rules.
- Connect to Ubuntu using SSH.
- Install and run the Nginx web server.
- Access the website using a public IP address.
- Create an AMI backup of the EC2 instance.

## 3. Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu 22.04 LTS
- Security Groups
- SSH
- Nginx Web Server

## 4. Implementation

### Step 1: Login to AWS Console

Logged in to the AWS Management Console and opened the EC2 service.

### Step 2: Launch EC2 Instance

Launched an Ubuntu EC2 instance with the following configuration:

- Instance Name: WeIntern-Week2-Cloud-Setup
- Operating System: Ubuntu 22.04 LTS
- Instance Type: t2.micro
- Storage: 8 GiB
- Key Pair: project.pem

### Step 3: Configure Security Group

Configured the following inbound rules:

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Server connection |
| HTTP | 80 | Website access |

Restricted SSH access to my IP address.

### Step 4: Connect to EC2 Using SSH

Connected to the Ubuntu server using PowerShell.

```bash
ssh -i "weintern-week2-key.pem" ubuntu@YOUR_PUBLIC_IP
```

### Step 5: Update Ubuntu Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 6: Install Nginx

```bash
sudo apt install nginx -y
```

### Step 7: Start and Enable Nginx

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Verified that the Nginx service was active and running.

### Step 8: Verify Website

Opened the EC2 public IP address in the browser.

```text
http://YOUR_PUBLIC_IP
```

The default Nginx welcome page appeared successfully.

### Step 9: Create AMI

Created an Amazon Machine Image (AMI) of the configured EC2 instance.

AMI Name: `WeIntern-Week2-Ubuntu-AMI`

Verified the AMI creation status in the AWS EC2 console.

## 5. Screenshots

### 1. AWS EC2 Dashboard
![EC2 Dashboard](Screenshot1.png)

### 2. Running EC2 Instance
![Running EC2 Instance](Screenshot2.png)

### 3. Security Group Inbound Rules
![Security Group](Screenshot3.png)

### 4. Successful SSH Connection
![SSH Connection](Screenshot4.png)

### 5. Nginx Service Running
![Nginx Service](Screenshot5.png)

### 6. Nginx Welcome Page
![Nginx Welcome Page](Screenshot6.png)

### 7. AMI Creation Confirmation
![AMI Creation](Screenshot7.png)

## 6. Result

Successfully launched and configured an Ubuntu EC2 instance on AWS, connected using SSH, installed Nginx, accessed the website through its public IP address, and created an AMI backup.

## 7. Conclusion

Through this task, I gained practical knowledge of AWS EC2 and basic cloud infrastructure management.

I learned how to launch a virtual machine, configure security groups, connect using SSH, install a web server, and create an AMI backup.

This assignment helped me understand the basics of deploying and managing a web server on AWS.

---

**Completed as part of WeIntern Week 2 Internship Assignment.**