# 💰 Automated Cost Governance on AWS (Cost Optimization Pillar)

Cloud resources can slowly accumulate — idle EC2 instances, unattached EBS volumes, unused snapshots, static websites without cost controls — resulting in unexpected monthly AWS bills.  
This project demonstrates how to identify, analyze, and automate cleanup for these hidden cost leaks using AWS-native tooling.

This implementation follows the **Cost Optimization Pillar** of the AWS Well‑Architected Framework.

---

## ☁️ Project Overview

### 📘 Scenario  
In this project, you intentionally deploy a **wasteful AWS environment** using CloudFormation to simulate real-world overspending.  
Then you step into the role of a Solutions Architect tasked with:

- Detecting unused or inefficient resources  
- Implementing workflows to analyze AWS cost waste  
- Automating cleanup while maintaining governance and approvals  
- Applying lifecycle policies and tagging standards  
- Validating that real savings have been achieved  

This is a real-world cloud cost control simulation used in enterprise FinOps and Cloud Governance teams.

---

## 👨‍💻 Your Role  
As a Solutions Architect focused on **Cost Optimization**, your responsibilities were to:

- Deploy resources with traceable tagging  
- Build detection and cleanup workflows  
- Add approval gates using SSM Automation  
- Secure automation using IAM role separation  
- Notify stakeholders using SNS  
- Enforce storage lifecycle policies  
- Validate savings with Cost Explorer and Trusted Advisor  

---

## 📚 What You’ll Learn

- Deploying infrastructure via **CloudFormation**  
- Detecting idle or under‑utilized resources  
- Creating **SSM Automation Documents** with Python code  
- Adding **approval workflows** before deletions  
- Setting up IAM governance for safe automation  
- Using **SNS** for approval notifications  
- Applying **S3 lifecycle rules** to reduce long-term storage costs  
- Using **Cost Explorer** & **Trusted Advisor** for financial insights  

---

## 👩‍💻 Steps Performed

### 1️⃣ Deploy Wasteful Infrastructure  
- Over-provisioned EC2 instances  
- Unattached EBS volumes  
- Expensive or unnecessary snapshots  
- Load balancer + S3 static site without lifecycle policies  

### 2️⃣ Detect Inefficient Resources  
- Manual audits  
- CloudWatch metrics  
- Trusted Advisor & Cost Explorer  

### 3️⃣ Build Cleanup Automation  
- Use SSM Automation Documents  
- Embedded Python logic (e.g., stop EC2, delete volumes)  
- Email approvals before performing destructive actions  

### 4️⃣ Set Up Governance & Notifications  
- IAM roles for execution vs. approval  
- SNS topics for workflow notifications  

### 5️⃣ Execute Cleanup  
- Run automated cleanup  
- Confirm deleted resources  
- Apply lifecycle policies to S3  

---

## 🛠 AWS Services Used

- **Amazon EC2** – Idle instances, EBS volumes  
- **Amazon S3** – Cost‑inefficient storage scenarios  
- **AWS CloudFormation** – IaC for waste deployment  
- **AWS Systems Manager (SSM)** – Automation workflows  
- **AWS IAM** – Access control for automation + approvals  
- **Amazon SNS** – Notifications  
- **AWS Cost Explorer** – Spend analysis  
- **AWS Trusted Advisor** – Cost optimization recommendations  

---

## ⏳ Estimated Time & Cost

- Time required: **3–4 hours**  
- Cost: **$1–$3** (depends on simulation duration)

---

## 🏗 Architectural Diagram

*(Insert your architecture diagram or GIF here)*  
```html
<img src="./Architecture.png" alt="Cost Governance Architecture" width="800"/>