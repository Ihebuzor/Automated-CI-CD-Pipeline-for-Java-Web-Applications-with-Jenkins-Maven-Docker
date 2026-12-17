# Automated CI/CD Pipeline for Java Web Application with Jenkins, Maven & Docker

[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Apache Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Apache Tomcat](https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=for-the-badge&logo=apache-tomcat&logoColor=black)](https://tomcat.apache.org/)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)

An end-to-end continuous integration and containerized deployment project demonstrating automated source code retrieval, project validation, compilation, automated testing, WAR packaging via a declarative Jenkins Pipeline, and container runtime delivery on Apache Tomcat.

---

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Architecture & Pipeline Flow](#-architecture--pipeline-flow)
- [Technologies & Tools](#-technologies--tools)
- [Repository Structure](#-repository-structure)
- [CI/CD Pipeline Stages](#-cicd-pipeline-stages)
- [Containerization & Docker Setup](#-containerization--docker-setup)
- [Setup & Deployment Guide](#-setup--deployment-guide)
- [DevOps Competencies Demonstrated](#-devops-competencies-demonstrated)
- [Troubleshooting & Common Issues](#-troubleshooting--common-issues)
- [Future Enhancements](#-future-enhancements)

---

## 📌 Project Overview

This repository demonstrates modern DevOps automation for a Java web application packaged as a Web Application Archive (`mavenproject.war`). 

The core goal of this project is to eliminate manual build errors, validate project dependencies, enforce automated JUnit test coverage, produce a production-ready artifact, and containerize the application for deployment into an Apache Tomcat runtime.

Key milestones implemented:
- Automated Declarative Jenkins Pipeline (`Jenkinsfile`) managing the entire CI lifecycle.
- Apache Maven multi-phase execution: `validate`, `compile`, `test`, and `package`.
- Automated testing via JUnit 4 with pipeline failure gates on broken builds.
- Dockerized deployment targeting `tomcat:10.0-jdk17-openjdk`.

---

## 🏗 Architecture & Pipeline Flow

```text
+-----------------------+
|  Developer Push to    |
|   GitHub Repository   |
+-----------------------+
           |
           v [Webhook / Poll SCM]
+-------------------------------------------------------------------------+
| Jenkins CI Pipeline Server (Declarative Pipeline)                       |
|                                                                         |
|  [Stage 1: Clone]   --> Clones 'master' branch from GitHub              |
|          |                                                              |
|  [Stage 2: Validate]--> Runs 'mvn validate' (Checks POM & dependencies) |
|          |                                                              |
|  [Stage 3: Compile] --> Runs 'mvn compile' (Builds Java bytecode)       |
|          |                                                              |
|  [Stage 4: Test]    --> Runs 'mvn test' (Executes JUnit test suites)    |
|          |                                                              |
|  [Stage 5: Package] --> Runs 'mvn package' (Produces mavenproject.war)  |
|          |                                                              |
|  [Post-Action]      --> Emits build status notifications                |
+-------------------------------------------------------------------------+
           |
           | Artifact: target/mavenproject.war
           v
+-------------------------------------------------------------------------+
| Docker Containerization (Apache Tomcat Runtime)                         |
|                                                                         |
|  Docker Build       --> Injects WAR into /usr/local/tomcat/webapps/     |
|  Docker Run         --> Exposes Tomcat container on Port 8080           |
|                                                                         |
|  Live Application   --> http://<SERVER_IP>:8080/mavenproject/           |
+-------------------------------------------------------------------------+
```

---

## 🛠 Technologies & Tools

| Component | Technology | Version / Spec | Purpose |
| :--- | :--- | :--- | :--- |
| **CI Automation** | Jenkins | Declarative Pipeline | End-to-end automation of build, test, and packaging |
| **Build Tool** | Apache Maven | 3.9+ | Dependency management, lifecycle phases, compilation |
| **Language Runtime**| Java (OpenJDK) | JDK 17 / JDK 21 target | Core application programming runtime |
| **Unit Testing** | JUnit | 4.13.2 | Automated regression testing during pipeline execution |
| **Web Server / App** | Apache Tomcat | 10.0 (JDK 17) | Servlet container running the packaged `.war` file |
| **Containerization** | Docker Engine | 24.0+ | Encapsulation of Tomcat server and compiled artifacts |
| **Version Control** | Git & GitHub | `master` branch | Source code management and CI trigger integration |

---

## 📂 Repository Structure

```text
Maven-Pipeline-Project/
├── Dockerfile                  # Container definition for Tomcat runtime
├── Jenkinsfile                 # Jenkins declarative CI/CD pipeline definition
├── pom.xml                     # Maven project configuration, dependencies & plugins
├── src/
│   └── main/
│       └── webapp/             # Web application assets
│           ├── index.jsp       # Application landing page
│           └── WEB-INF/
│               └── web.xml     # Deployment descriptor
└── target/                     # Build outputs (generated by Maven)
    └── mavenproject.war        # Compiled web application archive
```

---

## 🔄 CI/CD Pipeline Stages

The automated workflow is declared in the root `Jenkinsfile`:

```groovy
pipeline {
    agent any
    tools {
        maven 'Maven'
    }
    stages {
        stage('Clone Repository'){
            steps {
                git url: 'https://github.com/Ihebuzor/Maven-Pipeline-Project.git', branch: 'master'
            }
        }
        stage('Validate') {
            steps {
                sh 'mvn validate'
            }
        }
        stage('Compile') {
            steps {
                sh 'mvn compile'
            }
        }
        stage('Test'){
            steps {
                sh 'mvn test'
            }
        }
        stage('Package'){
            steps {
                sh 'mvn package'
            }
        }
    }
    post {
        success {
            echo 'Build successful!'
        }
        failure {
            echo 'Build failed! Check logs for details.'
        }
    }
}
```

### Stage Breakdown:
1. **Clone Repository:** Pulls clean source code from GitHub master branch onto the Jenkins workspace executor.
2. **Validate:** Checks that the project configuration (`pom.xml`) is correct and all required plugin dependencies are resolvable.
3. **Compile:** Compiles application source classes using `maven-compiler-plugin`.
4. **Test:** Executes unit tests using `mvn test`. If any test case fails, the pipeline terminates immediately, protecting downstream targets.
5. **Package:** Bundles compiled classes and web assets into `target/mavenproject.war` via `maven-war-plugin`.
6. **Post Execution:** Prints real-time status feedback for success or pipeline inspection logs.

---

## 🐳 Containerization & Docker Setup

The application is deployed using the `Dockerfile` located at the root of the repository:

```dockerfile
FROM tomcat:10.0-jdk17-openjdk
COPY ./target/mavenproject.war /usr/local/tomcat/webapps
EXPOSE 8080
CMD ["catalina.sh","run"]
```

### Container Mechanics:
- **Base Image:** `tomcat:10.0-jdk17-openjdk` provides a lightweight, secure Java 17 runtime environment with Apache Tomcat 10 pre-configured.
- **Artifact Copy:** The compiled `mavenproject.war` produced in the Jenkins package stage is copied directly into Tomcat's autodeploy directory (`/usr/local/tomcat/webapps`).
- **Port Binding:** Exposes port `8080` for web traffic.
- **Execution:** Runs `catalina.sh run` as foreground PID 1 to ensure standard out logging to Docker daemon.

---

## 🚀 Setup & Deployment Guide

### Prerequisites
- Java Development Kit (`JDK 17` or `JDK 21`)
- Apache Maven (`>= 3.8.x`)
- Jenkins Server with Maven Tool configured as `'Maven'`
- Docker Engine installed (`>= 20.10.x`)

---

### Step 1: Local Maven Build & Test
Verify the project compiles and passes tests locally before triggering pipeline jobs:

```bash
# Clone the repository
git clone https://github.com/Ihebuzor/Maven-Pipeline-Project.git
cd Maven-Pipeline-Project

# Validate, compile, test and package
mvn clean validate compile test package

# Check that the WAR file was generated
ls -lh target/mavenproject.war
```

---

### Step 2: Configure Jenkins Pipeline
1. Open Jenkins Dashboard -> Click **New Item**.
2. Enter item name: `Maven-Webapp-Pipeline` -> Select **Pipeline** -> Click **OK**.
3. Under **Pipeline Definition**, select **Pipeline script from SCM**.
4. Set SCM to **Git**:
   - Repository URL: `https://github.com/Ihebuzor/Maven-Pipeline-Project.git`
   - Branch Specifier: `*/master`
   - Script Path: `Jenkinsfile`
5. Ensure your global tool configuration has Maven configured with name `Maven` (matching `tools { maven 'Maven' }`).
6. Click **Save** and click **Build Now**.

---

### Step 3: Containerize and Run Application
Once the Jenkins pipeline builds `target/mavenproject.war`, build and start the Docker container:

```bash
# Build the Docker image
docker build -t maven-pipeline-app:1.0 .

# Run the container mapping host port 8080 to container port 8080
docker run -d -p 8080:8080 --name maven_app maven-pipeline-app:1.0

# Verify container is running
docker ps
```

Access the live application in your browser:
```text
http://localhost:8080/mavenproject/
```

---

## 💼 DevOps Competencies Demonstrated

- **Continuous Integration (CI):** Implementing declarative Jenkins pipelines with granular stage segmentation and automated post-build notifications.
- **Build Lifecycle Mastery:** Utilizing Maven build phases (`validate`, `compile`, `test`, `package`) to maintain clean, deterministic, and repeatable artifact generation.
- **Quality Gates:** Integrating unit testing with JUnit into the CI lifecycle to block regression bugs before artifact packaging.
- **Containerization:** Developing custom Dockerfiles, deploying WAR archives to Tomcat web server environments, and managing port bindings.
- **Infrastructure Troubleshooting:** Diagnosing build log outputs, resolving JVM version mismatches, and handling Docker container runtime bindings.

---

## 🔍 Troubleshooting & Common Issues

| Issue | Cause | Fix |
| :--- | :--- | :--- |
| **Tool 'Maven' not found in Jenkins** | Maven tool name mismatch in Jenkins Global Tool Configuration | Go to `Manage Jenkins` -> `Global Tool Configuration` -> `Maven installations`, ensure name is set to `Maven`. |
| **Java Release Error during `mvn compile`** | Compiler release set to 21 (`<maven.compiler.release>21</maven.compiler.release>`) on an older JDK | Ensure Jenkins agent runs JDK 21 or downgrade `<maven.compiler.release>` to `17` in `pom.xml` if using JDK 17. |
| **Tomcat 404 on Root URL** | Tomcat requires the context path corresponding to the WAR file name | Access via `http://<IP>:8080/mavenproject/` rather than `http://<IP>:8080/`. |
| **Artifact Missing During Docker Build** | Docker build run prior to `mvn package` | Ensure the Jenkins pipeline runs `mvn package` before calling `docker build`. |

---

## 📈 Future Enhancements

- [ ] **Docker Multi-Stage Build:** Implement containerized multi-stage building inside the Dockerfile to eliminate external Maven dependency on host agents.
- [ ] **Automated Docker Hub Push:** Add a Jenkins stage to tag and push artifacts to Docker Hub (`docker.io/<username>/maven-app:<build-id>`).
- [ ] **Static Code Analysis:** Integrate SonarQube in the pipeline to analyze code smells, vulnerabilities, and test coverage before packaging.
- [ ] **Continuous Delivery (CD):** Deploy the running container automatically to a remote AWS EC2 instance or Kubernetes cluster via SSH or Webhooks.
