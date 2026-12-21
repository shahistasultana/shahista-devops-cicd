# Shahista DevOps CI/CD Project

## Project Objective
Build and deploy a Python Flask web application
using an automated CI/CD pipeline.

## Technologies
- Linux
- Python
- Flask
- Git and GitHub
- Docker
- Jenkins
- AWS ECR
- AWS EC2

## Project Goals
1. Develop a Python web application.
2. Manage code using Git and GitHub.
3. Write automated tests.
4. Build a Docker image.
5. Automate CI/CD using Jenkins.
6. Deploy the application on AWS EC2.


Deployment and Architecture
​Pipeline Flow: GitHub Webhook -> Jenkins CI/CD -> Docker Build & Push -> EC2 Deploy
​AWS Region: ap-southeast-2
​ECR Repository URI: 491960540448.dkr.ecr.ap-southeast-2.amazonaws.com/shahista-flask-app
​Port Mapping: 80:5000
​Health Check Endpoint: /health
