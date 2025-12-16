# AWS Serverless Feedback Application

A simple serverless web application built on AWS that allows users to submit feedback through a web form.  
The application uses managed AWS services and runs entirely without servers.

## Architecture
Browser → S3 (Static Website) → API Gateway → AWS Lambda → DynamoDB

## AWS Services Used
- Amazon S3 – Hosts static frontend
- Amazon API Gateway (HTTP API) – Exposes backend endpoint
- AWS Lambda (Python) – Processes requests
- Amazon DynamoDB – Stores feedback data
- AWS IAM – Secure access control
- Amazon CloudWatch – Logging

## Features
- Serverless backend (no EC2)
- Auto-scaling and pay-per-use
- CORS-enabled API for browser access
- Free-tier friendly design

## Live Demo
Frontend:  
http://feedback-form-demo-pranathi.s3-website.ap-south-1.amazonaws.com/

## API Endpoint
POST /feedback  
Content-Type: application/json

```json
{
  "name": "User Name",
  "email": "user@example.com",
  "message": "Feedback text",
  "source": "frontend"
}
