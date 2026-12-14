CI/CD Demo Application

Project Overview

This project demonstrates a basic CI/CD application setup using Java, Maven, Docker, Jenkins, and Kubernetes.

The project contains a Java application, Docker configuration, Jenkins pipeline configuration, and Kubernetes deployment manifests.

Technologies Used

* Java 17
* Maven
* Docker
* Jenkins
* Kubernetes
* Git
* GitHub

Project Structure

cicd-demo-app/
│
├── src/
│   └── main/
│       └── java/
│           └── com/example/
│               └── App.java
│
├── k8s/
│   └── deploy.yaml
│
├── Dockerfile
├── Jenkinsfile
├── pom.xml
├── README.md
└── screenshots/

Project Components

1. Java Application

Contains the main Java application source code.

2. Maven

Uses pom.xml to manage project configuration and dependencies and build the Java application.

3. Docker

The Dockerfile defines how to package the Java application into a Docker image.

4. Jenkins

The Jenkinsfile contains the pipeline configuration for automating CI/CD activities.

5. Kubernetes

The k8s/deploy.yaml file contains the Kubernetes deployment configuration.

Project Screenshots

Screenshots of the project structure, configurations, and implementation are available in the screenshots/ folder.

Objective

To understand and demonstrate the integration of Java application development, Maven build configuration, Docker containerization, Jenkins pipeline configuration, and Kubernetes deployment manifests in a CI/CD project.

Author

Vyshnavi

`Testing automatic Jenkins build trigger.
Automatic Jenkins build test
