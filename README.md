# AWS Static Website Hosting using S3 and CloudFront

## 📌 Overview
This project demonstrates how to host a static website using AWS S3 and improve its performance and security using CloudFront CDN.

## 🚀 Features
- Static website hosting using AWS S3
- Content delivery using CloudFront (CDN)
- Reduced latency with edge caching
- Secure access using private S3 bucket (OAC/OAI)

## 🏗️ Architecture
User → CloudFront → S3 Bucket

CloudFront caches content and delivers it from the nearest edge location, improving speed and performance.

## 🛠️ Technologies Used
- AWS S3
- AWS CloudFront
- HTML, CSS, JavaScript

## ⚙️ Implementation Steps
1. Created an S3 bucket and uploaded static website files  
2. Configured bucket permissions and access settings  
3. Set up CloudFront distribution with S3 as origin  
4. Enabled caching for faster content delivery  
5. Accessed website using CloudFront URL  

## 🔐 Security
- Used CloudFront with Origin Access Control (OAC)
- Kept S3 bucket private
- Enabled HTTPS for secure delivery

## 📈 Learning Outcomes
- Understanding of S3 static website hosting  
- Hands-on experience with CloudFront CDN  
- Knowledge of secure and scalable web deployment  

## 🙌 Acknowledgement
This project is based on concepts learned from the AWS course by Accenture (Udacity).
