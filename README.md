# 🧑‍💻 IAM User with EC2 via Policy & IAM via Group | AWS Hands-On | CI/CD Assignment

This project demonstrates how to **create an IAM User**, assign **EC2 access using a policy**, and manage permissions through an **IAM Group** in **AWS**.  
It’s part of a **CI/CD Assignment** designed to provide practical hands-on experience with AWS Identity and Access Management (IAM) concepts.

---

## 📘 Experiment Overview

**Aim:**  
To create an IAM user, assign EC2 access through a policy, and manage the user via an IAM group.

**Objective:**  
Gain hands-on experience in managing permissions and access control in AWS using IAM and EC2.

---

## ⚙️ Steps Performed

### 1. Create an IAM Group
- Navigate to **IAM → User groups → Create group**
- Name it something like `EC2Admins`
- Attach an AWS managed policy such as `AmazonEC2FullAccess`

### 2. Create an IAM User
- Go to **IAM → Users → Add user**
- Enter a username (e.g., `ec2-user`)
- Choose **AWS Management Console access** or **Programmatic access**

### 3. Add the User to the Group
- Assign the newly created user to the `EC2Admins` group  
- The user now inherits EC2 permissions via the group policy

### 4. Verify Access
- Log in as the IAM user
- Navigate to **EC2 Dashboard**
- Confirm that instances can be viewed or launched

---

## 🧩 Architecture Diagram


