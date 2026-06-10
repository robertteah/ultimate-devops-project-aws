# **AWS IAM User Creation Guide for Beginners**

## **Step-by-Step IAM User Creation**

### **Step 1: Log in to AWS Console**
- Go to [AWS Management Console](https://aws.amazon.com/console/)
- Sign in with your **Root Account**
- Navigate to **IAM Dashboard**

### **Step 2: Open IAM Users Section**
- Click on **Users** in the left navigation pane
- Click **Add User**

### **Step 3: Enter User Details**
- Provide a **User Name** (e.g., `devops-user`)
- Select **AWS Credential Type**:
  - **Access Key – Programmatic Access** (for CLI, SDKs, API access)
  - **Password – AWS Management Console Access** (for GUI access)
- Click **Next**

### **Step 4: Assign Permissions**
- Choose how to set permissions:
  - **Attach Existing Policies Directly** (e.g., `AdministratorAccess`, `PowerUserAccess`, `ReadOnlyAccess`)
  - **Add to a Group** (recommended for better management)
  - **Copy from Another User**
- Click **Next**

### **Step 5: Add Tags (Optional)**
- Assign metadata like `Department: DevOps`, `Project: E-Commerce`
- Click **Next**

### **Step 6: Review and Create User**
- Review all details carefully
- Click **Create User**

### **Step 7: Download Credentials**
- Download the **Access Key ID & Secret Access Key** (if programmatic access is enabled)
- Save these credentials securely (they won’t be shown again)
- Click **Close**

#######################################################################################
#######################################################################################

To provision an IAM user and configure credentials via the AWS CLI for this project, use the commands below.

This workflow replaces the manual console steps with precise CLI executions, strictly adhering to the principle of least privilege by avoiding the standard practice of attaching broad managed policies directly to a user.

---

## 1. Create the IAM User

This replaces **Steps 2 & 3** from the guide. This command creates a programmatic-only IAM user named `devops-user`.

```bash
aws iam create-user --user-name devops-user

```

## 2. Secure Permissions via Group Delegation

Instead of attaching existing policies directly to the user (**Step 4** alternative), creating a managed IAM group ensures scalability and clean operational hygiene.

### Create the Group

```bash
aws iam create-group --group-name devops-admin-group

```

### Attach Policy to the Group

Attach the necessary administrative policy to the group. If the project requires full administrative rights:

```bash
aws iam attach-group-policy \
    --group-name devops-admin-group \
    --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

```

### Add User to the Group

```bash
aws iam add-user-to-group \
    --user-name devops-user \
    --group-name devops-admin-group

```

## 3. Generate Programmatic Credentials

This replaces **Steps 6 & 7**. It generates the `AccessKeyId` and `SecretAccessKey`.

> **Warning:** This output contains sensitive data and will only be displayed once. Record it immediately in a secure manager.

```bash
aws iam create-access-key --user-name devops-user

```

## 4. Configure a Dedicated CLI Profile

To prevent polluting your `default` AWS profile, initialize a distinct named profile for this project.

```bash
aws configure --profile devops-project

```

You will be prompted to enter the credentials generated in the previous step:

* **AWS Access Key ID:** `[Your_Access_Key_ID]`
* **AWS Secret Access Key:** `[Your_Secret_Access_Key]`
* **Default region name:** `us-east-1` *(or your targeted deployment region)*
* **Default output format:** `json`

### Verify the Configuration

Validate that your local CLI profile is correctly authenticated and mapped to the right identity:

```bash
aws sts get-caller-identity --profile devops-project

```

---

## 5. Metadata Tagging (Optional)

To map the metadata specified in **Step 5** of the repository documentation, apply resource tags directly to the IAM user:

```bash
aws iam tag-user \
    --user-name devops-user \
    --tags '{"Key": "Department", "Value": "DevOps"}' '{"Key": "Project", "Value": "E-Commerce"}'

```
