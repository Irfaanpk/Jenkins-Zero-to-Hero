<div align="center">

```
   ██╗███████╗███╗   ██╗██╗  ██╗██╗███╗   ██╗███████╗
   ██║██╔════╝████╗  ██║██║ ██╔╝██║████╗  ██║██╔════╝
   ██║█████╗  ██╔██╗ ██║█████╔╝ ██║██╔██╗ ██║███████╗
██ ██║██╔══╝  ██║╚██╗██║██╔═██╗ ██║██║╚██╗██║╚════██║
╚████╔╝███████╗██║ ╚████║██║  ██╗██║██║ ╚████║███████║
 ╚═══╝ ╚══════╝╚═╝  ╚═══╝╚═╝  ╚═╝╚═╝╚═╝  ╚═══╝╚══════╝
          ZERO  TO  HERO
```

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=Jenkins&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Pipeline-blue?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-black?style=for-the-badge&logo=sonarqube&logoColor=4E9BCD)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)

---

### 🚀 A complete, hands-on Jenkins course — from absolute beginner to production-ready CI/CD pipelines

</div>

---

## 📖 About This Repository

**Jenkins Zero to Hero** is a comprehensive, project-based learning repository designed to take you from knowing nothing about Jenkins to confidently building, deploying, and managing robust CI/CD pipelines in real-world environments.

Whether you're a developer, DevOps engineer, or just someone curious about automation, this repo walks you through every concept with **practical examples**, **working Jenkinsfiles**, and **real integrations** with industry-standard tools like Docker, Maven, SonarQube, and AWS EC2.

By the end of this course, you'll be able to:
- ✅ Set up and configure Jenkins from scratch
- ✅ Build and deploy applications using Maven pipelines
- ✅ Containerize and scan Docker images
- ✅ Integrate code quality checks with SonarQube
- ✅ Trigger pipelines automatically with GitHub Webhooks
- ✅ Deploy applications to AWS EC2
- ✅ Send email notifications and manage multi-branch, multi-config pipelines

---

## 📚 Table of Contents

| # | Topic | Description |
|---|-------|-------------|
| 01 | [Introduction to CI/CD](./Introduction-to-CICD/) | Core concepts of Continuous Integration & Continuous Deployment |
| 02 | [Build-in-CI](./Build-in-CI/) | Running builds as part of a full CI workflow |
| 03 | [Tests in CI](./Tests-in-CI/) | Integrating unit and integration tests in pipelines |
| 04 | [Introduction to Jenkins Architecture](./Introduction%20to%20JENKINS-%20Architecture/) | How Jenkins works under the hood — master, agents, executors |
| 05 | [Job Types in Jenkins](./Job%20types%20in%20Jenkins/) | Freestyle, Pipeline, Multi-branch and more |
| 06 | [Jenkins Freestyle Project](./Freestyle-Project/) | Creating and configuring freestyle jobs |
---

> ### 🟠 Before continuing — Learn Apache Maven First!
>
> The upcoming modules (09 and 11) involve building and deploying Java applications using **Apache Maven**. If you are new to Maven or need a refresher on concepts like the POM, lifecycle phases, dependencies, and plugins, it is strongly recommended that you visit the dedicated Maven repository before proceeding.
>
> 📦 **[Apache-Maven-Zero-to-Hero →](https://github.com/Irfaanpk/Apache-Maven-Zero-to-Hero)**
>
> This repo covers everything you need — from Maven installation and project structure to build lifecycles and artifact management — so you can follow the Jenkins Maven modules with full confidence.

---


| # | Topic | Description |
|---|-------|-------------|
| 07 | [Build using Maven](./Build%20using%20Maven/) | Compiling and packaging Java apps with Maven |
| 08 | [Jenkins Pipeline](./Jenkins%20Pipeline/) | Writing declarative and scripted pipelines |
| 09 | [Agents in Jenkins & Setup](./Agents%20in%20Jenkins%20%26%20Setup/) | Configuring Jenkins agents and distributed builds |
| 10 | [Configuring Webhooks](./Configuring%20Webhooks/) | Auto-triggering Jenkins jobs via GitHub Webhooks |
| 11 | [Build and Deploy using Maven - Pipeline](./Build%20and%20Deploy%20using%20maven-%20Pipeline/) | End-to-end Maven build and deploy pipeline |
| 12 | [Build and Deploy to EC2](./Build%20and%20deploy%20to%20Ec2/) | Deploying your application directly to AWS EC2 |
| 13 | [Docker Build and Push](./Docker%20Build%20and%20Push/) | Building Docker images and pushing to a registry |
| 14 | [Docker Build and Trivy Scan](./Docker%20Build%20and%20Trivy%20Scan/) | Scanning Docker images for vulnerabilities with Trivy |
| 15 | [Docker Build Pipeline](./Docker-Build-Pipeline/) | Full Docker pipeline from code to container |
| 16 | [Integration with SonarQube](./Integration%20with%20SonarQube/) | Static code analysis and quality gates |
| 17 | [Email Integration](./Email%20Integretion/) | Sending build notifications via email |
| 18 | [Multi-Branch Pipeline](./Multi-Branch%20Pipeline/) | Managing pipelines across multiple Git branches |
| 19 | [Multi-Configuration Project](./Multi-Configuration-Project/) | Running builds across multiple environments/configurations |
| 20 | [RBAC](./RBAC/) | Role Based Access Control in jenkins. overview and lab |

---

## 🛠️ Prerequisites

Before diving in, make sure you have:

- Basic understanding of Linux command line
- A machine with at least **4GB RAM** (8GB recommended)
- **Java 11+** installed
- **Git** installed
- A **Docker Hub** account (for Docker modules)
- An **AWS account** (for EC2 deployment modules)

---

## 🚦 Getting Started

```bash
# Clone this repository
git clone https://github.com/your-username/jenkins-zero-to-hero.git

# Navigate into the project
cd jenkins-zero-to-hero

# Start with the Introduction
cd Introduction-to-CICD
```

Each folder contains its own `README.md` with step-by-step instructions, code samples, and Jenkinsfile configurations.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.

---

<div align="center">

**Happy Building! 🏗️**

*If this repo helped you, please consider giving it a ⭐*

</div>
