# AWS Serverless CRUD App

This project demonstrates a serverless architecture using AWS. A simple Notes application was created where users can Create, Read, Update, and Delete notes.

## Architecture Overview

User → S3 (Frontend) → API Gateway → Lambda → DynamoDB

## AWS Services Used
- S3 – Hosting static frontend
- Lambda – Serverless backend functions
- API Gateway – HTTP API endpoints
- DynamoDB – NoSQL database
- IAM – Permissions and roles

## Features
- Fully serverless CRUD application
- Publicly accessible frontend
- DynamoDB stores all data
- Hands-on experience with AWS serverless architecture

## Steps to Recreate
1. Create DynamoDB table (NotesTable)  
2. Create Lambda function (NotesLambda) and attach DynamoDB permissions  
3. Add CRUD code to Lambda  
4. Create API Gateway and connect to Lambda  
5. Host frontend on S3 static website  
6. Test end-to-end functionality  

## Live Demo

- Frontend URL: [http://serverless-crud-frontend-3.s3-website.eu-west-2.amazonaws.com/](http://serverless-crud-frontend-3.s3-website.eu-west-2.amazonaws.com/)  

- API URL: [https://i2bfozhh0b.execute-api.eu-west-2.amazonaws.com/dev](https://i2bfozhh0b.execute-api.eu-west-2.amazonaws.com/dev)

## Author
Ayub Bashir – AWS Certified Solutions Architect
