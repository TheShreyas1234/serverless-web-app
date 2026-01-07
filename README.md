# Serverless Web Application using AWS

## 📌 Project Overview
This project is a serverless web application built using AWS cloud services. It demonstrates how to design and deploy a scalable, cost-efficient backend without managing servers. The application processes user input through a REST API and stores data securely in Amazon DynamoDB.

---

## 🛠️ Technologies Used
- AWS Lambda (Python)
- Amazon API Gateway (REST API)
- Amazon DynamoDB
- AWS IAM
- Amazon CloudWatch
- HTML, JavaScript
- Git & GitHub

---

## 🏗️ Architecture
Client (Browser)  
→ API Gateway (REST API)  
→ AWS Lambda  
→ DynamoDB  
→ CloudWatch Logs  

---

## 🔐 Security Features
- TLS 1.3 encryption for data in transit
- IAM role-based access control (least privilege)
- CORS configuration for secure browser access
- CloudWatch logging for monitoring and debugging

---

## ⚙️ Setup & Deployment Steps

### 1️⃣ Create DynamoDB Table
- Table name: `UserData`
- Partition key: `id` (String)

---

### 2️⃣ Configure IAM Role
- Role name: `lambda-dynamodb-role`
- Permissions:
  - DynamoDB read/write access
  - CloudWatch Logs access

---

### 3️⃣ Create Lambda Function
- Runtime: Python 3.10
- Connect DynamoDB using `boto3`
- Deploy function after adding code

---

### 4️⃣ Configure API Gateway
- Create REST API
- Create `POST /submit` method
- Integrate with Lambda
- Enable CORS
- Deploy API to `prod` stage

---

### 5️⃣ Frontend
- Simple HTML + JavaScript form
- Uses Fetch API to send POST request to API Gateway

---

## 🧪 Testing
- Submit data from the frontend
- Verify items in DynamoDB
- Check CloudWatch logs for successful execution

---

## 📂 Project Structure
serverless-web-app/
│
├── lambda/
│ └── lambda_function.py
│
├── frontend/
│ └── index.html
│
├── README.md