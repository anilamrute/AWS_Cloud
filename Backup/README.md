

```markdown
# 🧩 Smart Backup System using AWS S3, EC2, and Lambda

A simple cloud-based backup automation project that uses **AWS S3**, **EC2**, and **Lambda** to automatically upload, process, and manage backup files efficiently.

---

## 🚀 Project Overview

This project demonstrates how to:
- Automatically upload backup files from an **EC2 instance** to **S3**
- Trigger a **Lambda function** when a new file is uploaded
- Apply **Lifecycle rules** to move old backups to **Glacier** (low-cost storage)

---

## 🏗️ Architecture

```

EC2 instance  ---> uploads file --->  S3 Bucket
|
↓
Lambda Function
|
↓
Logs or notifications on upload

````

---

## ⚙️ AWS Services Used

| Service | Purpose |
|----------|----------|
| **S3 (Simple Storage Service)** | Store backup files |
| **EC2 (Elastic Compute Cloud)** | Generate and upload backups |
| **Lambda** | Triggered on file upload |
| **CloudWatch** | Logs Lambda events |
| **IAM** | Access permissions and security |
| **Glacier** | Low-cost storage for older backups |

---

## 🧱 Step-by-Step Setup

### 1. Create an S3 Bucket
- Go to **AWS Console → S3 → Create bucket**
- Name: `anil-smart-backup-bucket`
- Region: `ap-south-1` (Mumbai)
- Keep defaults → Create

---

### 2. Launch an EC2 Instance
- Choose **Ubuntu t2.micro**
- Attach IAM Role with `AmazonS3FullAccess`
- Connect via SSH

---

### 3. Install AWS CLI
```bash
sudo apt update
sudo apt install awscli -y
aws configure
````

> Leave Access Key blank if using IAM Role.
> Region: `ap-south-1`

---

### 4. Create and Upload Backup Script

```bash
#!/bin/bash
# backup.sh
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")
echo "System backup at $TIMESTAMP" > /home/ubuntu/backup_$TIMESTAMP.txt
aws s3 cp /home/ubuntu/backup_$TIMESTAMP.txt s3://anil-smart-backup-bucket/backups/
```

Run:

```bash
chmod +x backup.sh
./backup.sh
```

✅ File uploaded to S3.

---

### 5. Create Lambda Function

* Name: `anil-s3-backup-trigger`
* Runtime: Python 3.12
* Role: S3 read permissions

**Code:**

```python
import json

def lambda_handler(event, context):
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = record['s3']['object']['key']
        print(f"✅ New backup uploaded: {key} in bucket: {bucket}")
    return {'statusCode': 200, 'body': json.dumps('Backup processed')}
```

Deploy function ✅

---

### 6. Add S3 Event Notification

* Go to **S3 → Bucket → Properties → Event notifications**
* Event type: `All object create events`
* Destination: `Lambda function → anil-s3-backup-trigger`

✅ Lambda will trigger when a new backup is uploaded.

---

### 7. Add Lifecycle Rule

Move old backups to Glacier after 30 days:

* Go to **S3 → Management → Lifecycle Rules**
* Create rule `move-to-glacier`
* Action: “Move current versions to Glacier Deep Archive after 30 days”

✅ Cost-efficient backup management.

---

### 8. Test Everything

1. Run:

   ```bash
   ./backup.sh
   ```
2. Check S3 bucket for uploaded file
3. View logs in **CloudWatch → Logs → Lambda function**

You should see:
`✅ New backup uploaded: backups/backup_<timestamp>.txt`

---

## 🧠 Key Learnings

* How to automate S3 uploads using EC2
* How to trigger Lambda on S3 events
* How to manage costs using lifecycle policies
* How AWS services integrate for DevOps automation

---

## 🪣 Future Improvements

* Add SNS email alert when backup uploaded
* Add CloudWatch alarm for failed Lambda executions
* Encrypt files at rest using SSE-KMS
* Add S3 replication to another region for disaster recovery

---

## 👨‍💻 Author

**Anil Balu Amrute**
Cloud & DevOps Engineer | AWS Enthusiast
📧 [anilamrute1@gmail.com](mailto:anilamrute1@gmail.com)

---

## 📜 License

This project is open-source and available under the **MIT License**.

```

---

