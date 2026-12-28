# Devops-project
This is my Devops project
# Automated CI/CD Pipeline Using Jenkins and Docker

## Project Overview
This project demonstrates the automation of application deployment using a CI/CD pipeline. Jenkins integrates with GitHub to automatically build Docker images, push them to Docker Hub, and deploy the application on an AWS EC2 Ubuntu server.

## Technologies Used
- AWS EC2 – Cloud server hosting
- Ubuntu Linux – Operating system
- Git & GitHub – Source code management
- Jenkins – CI/CD automation
- Docker – Containerization
- Docker Hub – Docker image repository
- Nginx – Web server

## CI/CD Pipeline Workflow
1. Developer pushes code changes to GitHub.
2. GitHub Webhook triggers the Jenkins pipeline.
3. Jenkins fetches the latest source code.
4. Docker image is built using the Dockerfile.
5. Docker image is pushed to Docker Hub.
6. Old application container is stopped and removed.
7. New Docker container is deployed on AWS EC2.
8. Deployment is verified using Docker and curl.

## Docker Configuration
The application uses the `nginx:alpine` base image to serve static website files.

## Deployment Details
- Server: AWS EC2 Ubuntu
- Application Port: 8081
- Container Port: 80
- Docker Hub Repository: `priyankacloud/devops-project`

## Application URL
http://15.207.222.235:8081

## Pipeline Features
- Automated CI/CD workflow
- GitHub Webhook integration
- Docker image build and push
- Container-based application deployment
- Deployment verification

## Project Outcome
Successfully implemented an automated CI/CD pipeline using Jenkins and Docker, enabling code changes pushed to GitHub to be built, containerized, and deployed on AWS EC2.

## Author
Priyanka Shelke
