# Build-Serverless-Feedback-Web-Application-on-AWS

<img width="2139" height="735" alt="Frontend and Backend Architecture Diagram" src="https://github.com/user-attachments/assets/f4242289-75ff-4595-81b9-43c0b95fd3d0" />

## Introduction
- We will create a fully serverless web app using core AWS services — including Lambda, S3, DynamoDB, SES, API Gateway, and CloudFront — with automatic deployment powered by GitHub Actions.
- The objective of this tutorial is to design and implement a serverless web application using AWS managed services. I want to demonstrate how CloudFront, S3, API Gateway, Lambda, and SES can work together to deliver a scalable, cost-effective application without managing EC2 servers. I will also incorporate GitHub Actions to automate frontend deployments. This project demonstrates a practical understanding of AWS serverless architecture, CI/CD automation, API integration, and cloud application deployment.

## Demo
- The goal of this demo is to build and demonstrate a serverless feedback web application on AWS, allowing users to access a website, submit feedback, and receive email notifications without managing traditional servers.

## Architecture
- The solution is divided into three main sections:
1. Deployment Automation – GitHub Actions automates frontend deployment.
2. Frontend – Amazon CloudFront and Amazon S3 deliver the web application to users.
3. Backend – Amazon API Gateway, AWS Lambda, DynamoDB, S3, and Amazon SES process and manage submitted feedback.
