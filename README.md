# Arra Finance – AWS Cloud Migration MVP

This is a minimal **Infrastructure as Code (IaC)** demo built with **Terraform** and **AWS** to show how Arra Finance can migrate core functionality to a secure, fully serverless cloud architecture.

---

## 🧱 Architecture

| Component | Description |
|------------|--------------|
| **S3 Bucket** | Encrypted storage for financial data (AES-256, versioned). |
| **Lambda Function** | Handles POST requests and stores records in S3. |
| **API Gateway (HTTP API)** | Public endpoint exposing the Lambda as a REST API. |
| **IAM Role/Policies** | Grants least-privilege S3 write access to the Lambda. |

---

## 🚀 Live Demo

**API Endpoint:**  
`https://an0hjxrayc.execute-api.us-east-1.amazonaws.com`

**Example Request:**
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"user":"Brian","amount":4200,"status":"approved"}' \
https://an0hjxrayc.execute-api.us-east-1.amazonaws.com/save

