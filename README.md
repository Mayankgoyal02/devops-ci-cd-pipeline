# End-to-End DevOps CI/CD Pipeline

This repository demonstrates a production-style end-to-end CI/CD pipeline implemented using commonly used DevOps tools. The pipeline automates application build, static code analysis, artifact publishing, and Docker image creation using secure and industry-standard practices.

## Architecture

```
GitHub
  ↓
Jenkins (Pipeline as Code)
  ↓
Maven Build
  ↓
SonarQube (Code Quality Analysis)
  ↓
Nexus Repository OSS (Artifact Storage)
  ↓
Docker Image Build
```

## Tools and Technologies

- **Jenkins** – CI/CD orchestration (Pipeline as Code)
- **Maven** – Build and dependency management
- **SonarQube** – Static code analysis
- **Nexus Repository OSS** – Artifact repository
- **Docker** – Container image build
- **GitHub** – Source code management

## Pipeline Stages

### 1. Build
Builds the Java application using Maven and generates a versioned JAR artifact.

### 2. SonarQube Analysis
Performs static code analysis using token-based authentication and publishes metrics to the SonarQube dashboard.

### 3. Publish to Nexus
Deploys artifacts to Nexus Repository OSS using Maven `settings.xml` for authenticated deployment. Credentials are securely managed via Jenkins.

### 4. Docker Build
Builds a Docker image using the generated JAR. Jenkins accesses host Docker via socket mounting, avoiding the Docker-in-Docker pattern.

## Project Structure

```
devops-ci-cd-pipeline/
├── docker-compose.yml
├── Jenkinsfile
└── app/
    ├── pom.xml
    ├── Dockerfile
    └── src/
```

## Key Highlights

- Jenkins Pipeline as Code using Jenkinsfile
- Secure credential handling with Jenkins Credentials Store
- Proper Maven deploy authentication using `settings.xml`
- Host Docker integration from Jenkins container
- Real-world troubleshooting of CI/CD issues

## How to Run the Project

### Prerequisites

- Docker
- Docker Compose
- Git

## Author

Mayank Goyal
