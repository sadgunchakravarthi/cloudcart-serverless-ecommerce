# CloudCart - Serverless E-Commerce Order Processing Platform on AWS

## Project Overview

CloudCart is a production-style serverless e-commerce backend built on AWS.

The goal of this project is to understand how real cloud-native applications are designed, built, deployed, secured, and monitored using AWS services.

## Initial Architecture

User -> API Gateway -> Lambda -> DynamoDB

## Final Target Architecture

User -> API Gateway -> Lambda -> DynamoDB -> EventBridge -> SQS -> Lambda Workers -> Step Functions -> S3

## AWS Services Planned

- IAM
- API Gateway
- Lambda
- DynamoDB
- Cognito
- EventBridge
- SQS
- Step Functions
- S3
- CloudWatch
- X-Ray
- AWS CDK
- GitHub Actions

## Learning Goals

- Understand backend APIs
- Learn Lambda application logic
- Learn DynamoDB data modeling
- Understand authentication with Cognito
- Build event-driven architecture
- Implement async processing using SQS
- Add workflow orchestration using Step Functions
- Add observability using CloudWatch and X-Ray
- Deploy infrastructure using AWS CDK
- Build a portfolio-ready AWS project

## Current Progress

- Day 1: Local setup completed
- Day 2: Git repository and project structure setup in progress