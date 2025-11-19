# 🤖 Smart Object Detection Web App  
### Serverless AI-powered Image Recognition using AWS Rekognition  

This project is a **fully serverless Object Detection Web Application** built using AWS services.  
Users can upload an image through the web interface, and the app detects objects using **AWS Rekognition** and returns labels with confidence scores.

---

## 🚀 Live Demo  
🔗 **Hosted Link (Frontend):** *Add your Amplify or S3 link here*  
🔗 **Backend API:** AWS API Gateway → Lambda → Rekognition

---

## 🧠 Features

- 📸 Upload any image  
- 🤖 Detect objects using **AWS Rekognition**  
- 🔐 Secured with **AWS Cognito Authentication**  
- ☁ Serverless backend using **AWS Lambda**  
- 📦 Image uploaded directly to **Amazon S3**  
- ⚡ Real-time results  
- 🌐 Fully deployed using **AWS Amplify Hosting**  

---

## 🛠️ Tech Stack

### **Frontend**
- HTML5  
- CSS3  
- JavaScript  
- AWS Amplify Hosting  

### **Backend**
- AWS Lambda (Python)  
- AWS Rekognition  
- AWS API Gateway  
- Amazon S3  
- AWS Cognito (User Login)  

### **Architecture**
User → Cognito Login → Upload Image → S3 Bucket
→ API Gateway → Lambda Function → Rekognition
→ Response to Frontend with Detected Labels# object_detection
