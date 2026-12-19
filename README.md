# Build Serverless Feedback Web Application on AWS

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

- This architecture represents a serverless feedback management application built on AWS. It allows users to access a web application, submit feedback through a form, upload supporting PDF documents, and receive email notifications. The architecture has three main components: deployment automation, frontend, and backend.
- For deployment automation, I use GitHub Actions to automate the frontend build and deployment process. The generated static files are uploaded to a private S3 bucket. On the frontend, Amazon CloudFront acts as the content delivery network. It retrieves the static files from S3 and delivers the feedback web application to users with low latency.
- When a user completes the feedback form and attaches a PDF document, the application submits the information to Amazon API Gateway. API Gateway invokes an AWS Lambda function, which handles the backend processing.
- Lambda validates the submission, stores the feedback information in DynamoDB, uploads the PDF document to a separate S3 bucket, and sends an email notification through Amazon SES.
- I chose this serverless architecture because it reduces infrastructure management, supports automatic scaling, and uses managed AWS services. It also allows the frontend and backend to scale independently while keeping the solution modular and cost-efficient.

## Deployment automation – GitHub Actions
- GitHub Actions is responsible for automating the deployment of the frontend application.
- The deployment workflow typically performs these operations:
  1. A developer pushes updated frontend code to GitHub.
  2. GitHub Actions detects the code changes.
  3. The workflow installs dependencies and builds the frontend application.
  4. The generated build files are uploaded to the private Amazon S3 bucket.
  5. CloudFront delivers the updated application to users.
- Benefit: Reduces manual deployment activities and makes frontend releases more consistent.

## Frontend architecture
- The frontend contains three main components.

<img width="667" height="354" alt="Screenshot 2026-11-27 at 6 25 18 PM" src="https://github.com/user-attachments/assets/5b3e030e-678d-450e-a8f7-78d40a891160" />

### Amazon CloudFront
- Amazon CloudFront acts as the entry point for users accessing the feedback application.
- Its responsibilities include:
• Delivering frontend content to users.
• Caching static resources such as HTML, CSS, JavaScript, and images.
• Reducing latency by serving cached content from edge locations.
• Providing HTTPS support and integration with AWS security services.

### Feedback Web Application
- This is the frontend interface users interact with.
- It provides functionality for:
  • Opening the feedback application.
  • Completing feedback forms.
  • Attaching PDF documents.
  • Submitting feedback to the backend API.
- The application communicates with the backend through API Gateway.

### Amazon S3 – Private Frontend Storage
- Amazon S3 stores the frontend build artifacts.
- CloudFront retrieves the static content from this private bucket and delivers it to users.
- The bucket should remain private, with CloudFront granted access through Origin Access Control (OAC), rather than making the bucket publicly accessible.

## Backend architecture
- The backend processes feedback submissions and distributes the information to the appropriate AWS services.

<img width="1149" height="350" alt="Screenshot 2026-11-27 at 6 28 02 PM" src="https://github.com/user-attachments/assets/fcbe07c7-497c-4ef4-9daf-bc1c5b118c1d" />

### Amazon API Gateway
- API Gateway provides the API endpoint for receiving feedback submissions. When users submit feedback through the frontend, API Gateway receives the request. API gateway will be used to integrate our Frontend and Backend.
- Its responsibilities include:
  • Exposing HTTP API endpoints.
  • Receiving feedback form data.
  • Forwarding requests to AWS Lambda.
  • Supporting API request validation and authorization configurations.

### AWS Lambda
- AWS Lambda executes the backend business logic. Lambda processes the incoming feedback request.
- Its responsibilities include:
  1. Receiving the request from API Gateway.
  2. Validating the submitted feedback.
  3. Processing the associated PDF document.
  4. Saving feedback information in DynamoDB.
  5. Uploading the PDF document to S3.
  6. Triggering email notifications through SES.
- Lambda is serverless, meaning there is no need to provision or manage EC2 instances for this backend processing.

### Amazon DynamoDB
- Amazon DynamoDB stores submitted feedback records. Lambda sends feedback information to DynamoDB.
- Example information stored includes:
  • Feedback ID.
  • User-submitted feedback.
  • Submission timestamp.
  • PDF document reference.
  • Processing status.
- DynamoDB provides a managed NoSQL database that can scale based on application demand.

### Amazon S3 – PDF Storage
- Amazon S3 stores uploaded PDF documents.
T- he backend uses a separate S3 bucket or storage location for uploaded PDF documents. When Lambda processes a submission, it uploads the PDF to S3.
- DynamoDB stores the associated document reference, allowing the application to associate feedback records with their uploaded documents.

### Amazon SES
- Amazon Simple Email Service (SES) sends email notifications. After processing a feedback submission, Lambda uses Amazon SES to send an email notification.
- For example, the notification can inform an administrator that new feedback has been submitted.
- The email may contain the feedback reference number and submission details.

## Implementation
- Let us now implement our architecture on AWS Management console. Amazon CloudFront is a Content delivery network (CDN). AWS CloudFront allows you to improve your latency that reduce or gives you a low latency and then people can access your application globally without any latency.
- Lambda will do all the major processing, that is from storing our feedback into a DynamoDB table, uploading the Pdf file to the S3 bucket and using the same Lambda, we will send an email through SES.
- We will integrate our Frontend and Backend using REST API, that will be created using API Gateway. And at the end if it all, we will integrate our solution through CI/CD process whereby we will be using GitHub Actions, so that we can easily make changes to our Frontend code and deploy them into our S3 bucket.

## Create Identity on Amazon Simple Email Service
- Let us create an Identity on Amazon Simple Email Service with the email address we will be using to get notifications.
- Go to Amazon Management Console

<img width="779" height="557" alt="Screenshot 2026-12-04 at 12 44 56 PM" src="https://github.com/user-attachments/assets/2703fb4b-c269-4f4f-87a2-c6dd9866ff36" />

- Search for “SES”

<img width="869" height="374" alt="Screenshot 2026-12-04 at 12 46 31 PM" src="https://github.com/user-attachments/assets/5d28ec90-cbe8-4af4-bbec-e69c1e006b90" />

- Click on “Amazon Simple Email Service”
- Click on “Identities”

<img width="1865" height="515" alt="Screenshot 2026-12-04 at 12 48 05 PM" src="https://github.com/user-attachments/assets/51ac2775-1f62-4e60-b1f6-3a4ac1861dd2" />

- Click on “Create Identity”
- On “Identity Type”, select “Email address”
- Enter the email address

<img width="1862" height="389" alt="Screenshot 2026-12-04 at 12 50 18 PM" src="https://github.com/user-attachments/assets/1bc26d6f-20b3-4bb7-a29b-46ee60fc06c1" />

- Click on “Create Identity”

<img width="1540" height="311" alt="Screenshot 2026-12-04 at 12 51 23 PM" src="https://github.com/user-attachments/assets/c9c75e8c-bbd2-4569-9a8f-161a689902fe" />

- Go to your email address and confirm ownership of this identity.
- Click on the link

<img width="897" height="331" alt="Screenshot 2026-12-04 at 12 52 08 PM" src="https://github.com/user-attachments/assets/4cebe8d7-4627-4f57-847c-69ddc5255844" />

- The email address has been verified. Go back to Amazon SES

<img width="1235" height="325" alt="Screenshot 2026-12-04 at 12 52 35 PM" src="https://github.com/user-attachments/assets/7092cbee-d5cf-43ad-859a-50fde9e46c9e" />

- Click on “Identities”
- You can see that the email address has been verified.

<img width="1541" height="289" alt="Screenshot 2026-12-04 at 12 53 31 PM" src="https://github.com/user-attachments/assets/ee945571-ba9b-434f-bddd-82a2958bfd83" />

## Create S3 Bucket for PDF Storage
- Let us create the S3 bucket for storage of PDF file. This bucket will be created in the Backend. We will call this S3 bucket “backend-s3-bucket77”.

<img width="1191" height="454" alt="Screenshot 2026-12-05 at 12 28 29 PM" src="https://github.com/user-attachments/assets/dcb5e8aa-c387-4e79-af10-b1f76c4be9bf" />

- Go to AWS Management Console
- Search for “S3”
- Click on “S3

<img width="1830" height="528" alt="Screenshot 2026-12-05 at 12 29 59 PM" src="https://github.com/user-attachments/assets/2cc470e5-8f85-4401-86e0-7d5b891c7387" />

- Click on “Create Bucket”
- On “Bucket Type”, we will use “General Purpose”
- On “Bucket Namespace”, select “Global Namespace”
- Let us give the bucket a name. We will call it “backend-s3-bucket7777”

<img width="1844" height="766" alt="Screenshot 2026-12-05 at 12 31 25 PM" src="https://github.com/user-attachments/assets/7aa74639-29e5-40a0-9576-8a3dcbb9c880" />

- Scroll down to “Object Ownership”
- On “Object Ownership”, select “ACLs disabled (recommended)”
- On “Block Public Access Settings for this bucket”, check the box “Block All Public Access”

<img width="1875" height="249" alt="Screenshot 2026-12-05 at 12 33 33 PM" src="https://github.com/user-attachments/assets/19e4630f-a3eb-4e51-99eb-139653b6ef23" />

- For “Bucket Versioning”, select “Disable”

<img width="1881" height="413" alt="Screenshot 2026-12-05 at 12 34 30 PM" src="https://github.com/user-attachments/assets/d2202ac6-d4e3-47c3-9254-aaf3501a0d09" />

- On “Encryption Type”, select “Server-side encryption with Amazon S3 managed keys (SSE-S3)”
- On “Bucket Key”, select “Enable”

<img width="1868" height="608" alt="Screenshot 2026-12-05 at 12 35 26 PM" src="https://github.com/user-attachments/assets/b5507889-528f-42e3-afcf-08e991d6e20e" />

- Click on “Create Bucket”
- The bucket has been created.

## Create DynamoDB Table
- Let us create the DynamoDB table. Go to AWS Management Console

<img width="1776" height="382" alt="Screenshot 2026-12-11 at 10 47 47 AM" src="https://github.com/user-attachments/assets/59e9fac5-ab68-4f5f-aae9-732aea9ec36f" />

- Search for “DynamoDB”
- Click on “DynamoDB”

<img width="1847" height="723" alt="Screenshot 2026-12-11 at 10 51 11 AM" src="https://github.com/user-attachments/assets/9adbc55a-2dec-4052-ae44-31185803089d" />

- Let us give the table a name. We will call it “backend-dynamodb-table”
- For “Partition Key”, I will call it “backend_id”

<img width="1828" height="731" alt="Screenshot 2026-12-11 at 10 52 50 AM" src="https://github.com/user-attachments/assets/1e61b5e4-89ea-4d17-b087-03686c9f107f" />

- On “Table Settings”, we will use “Customize Settings”
- On “Table Class”, we will use “DynamoDB Standard”
- On “Capacity Mode”, we will use “On-Demand”

<img width="1836" height="475" alt="Screenshot 2026-12-11 at 10 53 54 AM" src="https://github.com/user-attachments/assets/56175999-c0bb-46bf-9f66-bc498582d21d" />

- For “Warm Throughput”, on “Read units per second”, select “Keep default values”
- For “Warm Throughput”, on “Write units per second”, select “Keep default values”

<img width="1887" height="313" alt="Screenshot 2026-12-11 at 10 55 42 AM" src="https://github.com/user-attachments/assets/8f141026-8cff-4fb2-bd45-1e4cf7544bee" />

- Scroll down to the end
- Click on “Create Table”
- The DynamoDB table is being created. A DynamoDB table is a NoSQL database.
- The DynamoDB table has been created.

## Create Lambda Function

<img width="1692" height="338" alt="Screenshot 2026-12-19 at 10 33 38 AM" src="https://github.com/user-attachments/assets/831a24d7-7c89-48db-b27a-99047770ebbf" />

- Let us create the Lambda function. Go to the AWS Management Console
- Search for “Lambda”
- Click on “Lambda”
- Click on “Create an Event Function”

<img width="1872" height="748" alt="Screenshot 2026-12-19 at 10 37 35 AM" src="https://github.com/user-attachments/assets/8a1f5f85-f812-4e20-ac91-dd7e0050dc83" />

- On “Option”, we will select “Author from Scratch”
- On “Function Name”, we will call it “backendFunction”
- On “Runtime”, click on the drop down
- Select the latest version of Python
- Click on “Create Even Function”

<img width="1874" height="809" alt="Screenshot 2026-12-19 at 10 40 04 AM" src="https://github.com/user-attachments/assets/3441c435-a5f4-4bef-afc6-20272023579b" />

- Replace this code with the code in the “backendFunction.py” file in our “Lambda” folder in the GitHub repository.

<img width="1860" height="412" alt="Screenshot 2026-12-19 at 10 42 00 AM" src="https://github.com/user-attachments/assets/c95f3c3f-5292-465e-9941-1de8c0b739d4" />

- Scroll down to the variables.
- In the code, we have some variables we have to configure.
- Let us configure the variables. Click on the “Configuration” tab
- Click on “Environment Variables”

<img width="1888" height="608" alt="Screenshot 2026-12-19 at 10 48 41 AM" src="https://github.com/user-attachments/assets/fe7799f8-e5db-4cbd-a0a7-7c25558136b2" />

- Click on “Edit”
- Click on “Add Environment Variables”
- Enter the keys
- Now, let us enter the “Values”. Make sure the email you are using has been verified on Amazon SES.
- Click on “Save”

<img width="1885" height="848" alt="Screenshot 2026-12-19 at 10 49 20 AM" src="https://github.com/user-attachments/assets/85a70cc2-2671-474d-98c3-de080ac3287a" />

- We are done with the Lambda function.
