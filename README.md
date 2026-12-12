# Advanced DevSecOps – Scaling Security in Agile and CI/CD

## Project Overview

This project demonstrates the practical implementation of DevSecOps principles by integrating security practices into Agile development workflows and CI/CD pipelines.

The lab focuses on creating secure user stories, deploying a centralized documentation platform, building automated CI/CD pipelines, and implementing a monitoring and observability stack using open-source tools.

The objective is to understand how development, security, and operations teams can work together to deliver secure, reliable, and continuously monitored applications.

## Objectives

- Understand DevSecOps principles and their integration with Agile methodologies.
- Create secure user stories for application authentication.
- Develop security requirements and checklists.
- Deploy Wiki.js for centralized technical documentation.
- Configure Jenkins for CI/CD automation.
- Create a sample Node.js application and Docker image.
- Integrate Prometheus for metrics collection.
- Configure Grafana dashboards for visualization.
- Monitor Jenkins pipeline performance and Linux system resources.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Ubuntu 20.04 | Linux lab environment |
| Docker | Application containerization |
| Docker Compose | Multi-container deployment |
| Wiki.js | Technical documentation |
| PostgreSQL | Wiki.js database |
| Jenkins | CI/CD automation |
| Git | Version control |
| GitHub | Source code management |
| Node.js | Sample application |
| Express.js | Web application framework |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |
| Node Exporter | Linux system monitoring |

## Project Architecture

The lab consists of three main components:

### 1. Secure Development and Documentation

- Created secure user stories for the login feature.
- Defined authentication security requirements.
- Documented account lockout protection.
- Included Multi-Factor Authentication (MFA) requirements.
- Defined secure password reset procedures.
- Created a security checklist for developers.
- Deployed Wiki.js with PostgreSQL for centralized documentation.

### 2. CI/CD Pipeline with Jenkins

- Deployed Jenkins using Docker Compose.
- Configured Jenkins administration and plugins.
- Created a sample Node.js application using Express.js.
- Created a Dockerfile for containerizing the application.
- Developed a Jenkins pipeline with the following stages:

  1. Source Code Checkout
  2. Dependency Security Scan
  3. Application Build
  4. Application Testing
  5. Static Application Security Testing (SAST)
  6. Docker Image Build
  7. Container Security Scan
  8. Deployment to Staging
  9. Dynamic Application Security Testing (DAST)

**Note:** The supplied lab Jenkinsfile uses simulated commands for several security scanning and deployment stages. These stages demonstrate pipeline structure and should not be considered actual security scans unless real scanning tools are integrated.

### 3. Monitoring and Observability

- Deployed Prometheus for metrics collection.
- Configured Node Exporter to monitor Linux system resources.
- Integrated Jenkins with Prometheus using the Jenkins Prometheus plugin.
- Configured Grafana as a visualization platform.
- Created dashboards for Jenkins pipeline and system monitoring.

Monitoring metrics include:

**Jenkins Metrics**
- Build duration
- Build success and failure counts
- Active builds
- Build queue length

**System Metrics**
- CPU utilization
- Memory utilization
- Disk utilization

## Repository Structure

```text
devsecops-lab/
│
├── user-stories/
│   └── login-user-stories.md
│
├── security-checklist.md
│
├── wikijs/
│   └── docker-compose.yml
│
├── jenkins/
│   └── docker-compose.yml
│
├── sample-app/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── Jenkinsfile
│
├── monitoring/
│   ├── prometheus.yml
│   ├── alert_rules.yml
│   └── docker-compose.yml
│
└── README.md
```

*The directory structure represents the intended organization of the lab files.*

## Implementation Steps

### Lab 1: Secure User Stories

Created documentation covering:

- Basic user authentication
- Account lockout protection
- Multi-Factor Authentication
- Secure password reset

Created a security checklist covering input validation, authentication security, communication security, monitoring, testing, and deployment security.

### Lab 2: DevSecOps Monitoring Stack

**Step 1 – Wiki.js Deployment**

- Configured Wiki.js and PostgreSQL using Docker Compose.
- Deployed the documentation platform.
- Created documentation pages for DevSecOps best practices, security policies, and incident response procedures.

**Step 2 – Jenkins Deployment**

- Deployed Jenkins in a Docker container.
- Configured Jenkins administration.
- Installed the required CI/CD and monitoring plugins.

**Step 3 – Sample Application**

- Developed a basic Node.js application.
- Created application health-check endpoints.
- Built a Dockerfile for containerization.
- Created a Jenkinsfile to define pipeline stages.

**Step 4 – Prometheus Deployment**

- Configured Prometheus scraping intervals.
- Added Jenkins as a metrics target.
- Configured Node Exporter for system metrics.

**Step 5 – Grafana Configuration**

- Connected Grafana to Prometheus.
- Created Jenkins monitoring dashboards.
- Created system monitoring dashboards.

**Step 6 – Pipeline Verification**

- Executed Jenkins pipeline builds.
- Verified Prometheus target availability.
- Checked Jenkins metrics collection.
- Visualized pipeline and system metrics in Grafana.

## Accessing the Services

The following ports are used in the lab configuration:

| Service | Port | URL |
|---|---:|---|
| Wiki.js | 3000 | http://YOUR_SERVER_IP:3000 |
| Jenkins | 8080 | http://YOUR_SERVER_IP:8080 |
| Prometheus | 9090 | http://YOUR_SERVER_IP:9090 |
| Grafana | 3001 | http://YOUR_SERVER_IP:3001 |
| Node Exporter | 9100 | http://YOUR_SERVER_IP:9100 |
| Sample Node.js App | 3001 | http://YOUR_SERVER_IP:3001 |

**Important:** The sample application and Grafana both use port 3001 in the supplied instructions. Configure different host ports before running both services simultaneously.

## Verification Checklist

- [ ] Secure login user stories created.
- [ ] Security requirements checklist completed.
- [ ] Wiki.js deployed successfully.
- [ ] PostgreSQL connected to Wiki.js.
- [ ] Jenkins deployed successfully.
- [ ] Jenkins pipeline created and executed.
- [ ] Sample Node.js application containerized.
- [ ] Prometheus deployed successfully.
- [ ] Jenkins metrics integration configured.
- [ ] Node Exporter collecting system metrics.
- [ ] Grafana connected to Prometheus.
- [ ] Jenkins monitoring dashboard created.
- [ ] System monitoring dashboard created.
- [ ] Pipeline metrics verified.

## Skills Demonstrated

Through this project, I gained practical exposure to:

- DevSecOps fundamentals
- Agile security practices
- Secure user story development
- Linux system administration
- Docker and Docker Compose
- Containerized application deployment
- Jenkins CI/CD pipelines
- Git and GitHub
- Prometheus monitoring
- Grafana dashboard configuration
- Infrastructure and application observability
- Security requirements documentation

## Future Improvements

The project can be extended by integrating:

- Trivy for Docker image vulnerability scanning.
- SonarQube for static code analysis.
- OWASP ZAP for dynamic application security testing.
- SonarQube quality gates in Jenkins.
- Automated Docker image deployment.
- Jenkins build failure notifications.
- Centralized logging using the ELK stack.
- Secure credential management using Jenkins Credentials.

## Conclusion

This project demonstrates how DevSecOps practices can be incorporated into the software development lifecycle through secure planning, automated CI/CD workflows, containerization, and continuous monitoring.

By combining Wiki.js, Jenkins, Prometheus, and Grafana, the lab provides practical experience in building and monitoring a DevSecOps environment using open-source technologies.

**Project Category:** DevSecOps / CI/CD / Cloud & Infrastructure Monitoring

**Environment:** Al Nafi Cloud Lab – Ubuntu 20.04 LTS

**Author:** Khadija Irshad
