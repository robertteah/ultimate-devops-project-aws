# **AWS EC2 Instance Setup Guide for Beginners**

## **Introduction**
Amazon EC2 (Elastic Compute Cloud) provides resizable compute capacity in the cloud. This guide will help beginners launch an EC2 instance and tackle common challenges they might face.

---

## **Step-by-Step EC2 Instance Setup**

### **Step 1: Log in to AWS Console**
- Go to [AWS Management Console](https://aws.amazon.com/console/)
- Sign in with your AWS account credentials
- Navigate to **EC2 Dashboard**

### **Step 2: Launch a New EC2 Instance**
- Click **Launch Instance**
- Enter an instance name

### **Step 3: Choose an Amazon Machine Image (AMI)**
- Select an OS
- Click **Select**

### **Step 4: Choose an Instance Type**
- Select a suitable instance type:
  - **t3.xlarge+** (For heavier workloads)
- Click **Next**

### **Step 5: Configure Instance Details**
- Keep the default **VPC & Subnet** (unless customizing networking)
- Enable **Auto-assign Public IP** (for internet access)
- Click **Next**

### **Step 6: Add Storage**
- Default storage: 8GB but you can change that to 30 GB as we will download a lot of container images related to the project.
- Click **Next**

### **Step 7: Configure Security Group**
- Create a new security group or use an existing one
- Allow **SSH (port 22)** for Linux instances

### **Step 8: Generate or Select a Key Pair**
- Select **Create a new key pair**
- Choose **RSA** format and download the `.pem` file
- **Store the key securely** (You will need it to access your instance)
- Click **Launch Instance**

### **Step 9: Connect to Your EC2 Instance**
- Navigate to **EC2 Dashboard** → **Instances**
- Select the instance and click **Connect**

#### **For Linux Instances:**
- Use SSH from terminal:
  ```bash
  ssh -i /path/to/your-key.pem ec2-user@your-instance-public-ip
  ```

---

## **Common Challenges & How to Overcome Them**

### **1. Key Pair Issues**
- If you lose your `.pem` file, you **cannot recover it**
- Create a new key pair and manually update the instance’s key (requires console access)

### **2. SSH Connection Problems**
- Ensure **Port 22** is open in the security group
- Use `chmod 400 your-key.pem` to set the correct permissions for the key file
- Verify the correct **public IP address** is used

### **3. EC2 Instance Not Accessible via Internet**
- Ensure **Auto-assign Public IP** was enabled
- Check **Security Group & NACL rules**
- Consider using **Elastic IP** for a static IP address

### **4. High Costs Due to Running Instances**
- Stop or terminate unused instances
- Use **AWS Billing Dashboard** to monitor usage
- Set up **AWS Budgets & Alerts**
- 
###########################################################################
###########################################################################

To transition from the IAM setup to launching the compute infrastructure via the AWS CLI (matching the steps in your [03-create-ec2-instance.md](https://github.com/robertteah/ultimate-devops-project-aws/blob/main/section-3/03-create-ec2-instance.md) documentation), follow this sequence.

This workflow handles your networking prerequisites, key pair generation, and provisions a `t3.xlarge` instance with the required **30 GB** of storage for heavy container workloads.

---

## 1. Environment Discovery (Targeting Defaults)

Before launching the instance, you need the IDs of your default VPC and its subnets.

### Get Default VPC ID

```bash
aws ec2 describe-vpcs \
    --filters "Name=is-default,Values=true" \
    --query "Vpcs[0].VpcId" \
    --output text \
    --profile devops-project

```

### Get Subnet ID

Choose one Subnet ID from the output of this command:

```bash
aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=YOUR_VPC_ID" \
    --query "Subnets[0].SubnetId" \
    --output text \
    --profile devops-project

```

---

## 2. Network Security Configurations

Create a dedicated Security Group and open port 22 for SSH access.

### Create Security Group

```bash
aws ec2 create-security-group \
    --group-name devops-project-sg \
    --description "Security group for DevOps EC2 Instance" \
    --vpc-id YOUR_VPC_ID \
    --query "GroupId" \
    --output text \
    --profile devops-project

```

### Authorize Inbound SSH (Port 22)

*Optimization Note: Replace `0.0.0.0/0` with your actual public IP (`YOUR_IP/32`) to prevent brute-force vectors.*

```bash
aws ec2 authorize-security-group-ingress \
    --group-id YOUR_SECURITY_GROUP_ID \
    --protocol tcp \
    --port 22 \
    --cidr 0.0.0.0/0 \
    --profile devops-project

```

---

## 3. Generate Key Pair

Generate an RSA key pair, output the private key directly to a local `.pem` file, and restrict its permissions immediately to avoid SSH execution errors (`chmod 400`).

```bash
aws ec2 create-key-pair \
    --key-name devops-project-key \
    --query "KeyMaterial" \
    --output text \
    --profile devops-project > devops-project-key.pem

chmod 400 devops-project-key.pem

```

---

## 4. Provision the EC2 Instance

This command targets an **Ubuntu 24.04 LTS (Ami ID: `ami-04a81a99f5ec58529` for us-east-1)**, configures a `t3.xlarge` instance, overrides the base block storage mapping to **30 GB** (`gp3`), and forces public IP assignment.

> **Warning:** Confirm your target region's Ubuntu AMI ID if you are not deploying in `us-east-1`.

```bash
aws ec2 run-instances \
    --image-id ami-04a81a99f5ec58529 \
    --instance-type t3.xlarge \
    --key-name devops-project-key \
    --security-group-ids YOUR_SECURITY_GROUP_ID \
    --subnet-id YOUR_SUBNET_ID \
    --associate-public-ip-address \
    --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":30,"VolumeType":"gp3"}}]' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=DevOps-Workstation}]' \
    --query "Instances[0].InstanceId" \
    --output text \
    --profile devops-project

```

---

## 5. Verification & Connection

Track the initialization status of the instance and capture its public IP address for deployment connectivity.

### Fetch Public IP Address

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID \
    --query "Reservations[0].Instances[0].PublicIpAddress" \
    --output text \
    --profile devops-project

```

### SSH Remote Access

Once the instance status shifts to `running`, establish the connection using the generated key pair:

```bash
ssh -i devops-project-key.pem ubuntu@YOUR_PUBLIC_IP

```
