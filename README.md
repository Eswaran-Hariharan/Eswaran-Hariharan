<div align="center">

<!-- Typing Animation -->
[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=4000&pause=1000&color=F7A41D&center=true&vCenter=true&multiline=true&repeat=true&width=800&height=100&lines=Technical+Architect+%7C+19%2B+Years+of+Experience;Cloud+Native+%7C+AI+Agents+%7C+Event-Driven+Systems)](https://git.io/typing-svg)

<!-- Profile Views -->
![Profile Views](https://komarev.com/ghpvc/?username=YOUR_GITHUB_USERNAME&color=00d9ff&style=for-the-badge&label=PROFILE+VIEWS)

</div>

---

## 👋 Introduction

```yaml
name: Hariharan Eswaran
role: Technical Architect & Cloud Native Engineer
experience: 19+ Years
focus: Building resilient, observable, and intelligent distributed systems
location: India
```

---

## 🚀 About Me

- 🏗️ Designing and building **enterprise-grade distributed systems** at scale
- ☁️ Deep expertise in **Cloud Native Architecture** on AWS
- 🤖 Exploring **AI Agents & Generative AI** for intelligent automation
- 📡 Passionate about **Observability, OpenTelemetry**, and production excellence
- ⚡ Advocate for **Event-Driven Architecture** and **Domain-Driven Design**
- 🎯 Certified across **AWS (6x), CKAD, TOGAF 9.1, Inava Enterprise Architecture**

---

## 🛠️ Tech Stack

<div align="center">

### Languages & Frameworks
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

### Cloud & Infrastructure
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)

### Messaging & Event Streaming
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)

### Workflow & Orchestration
![Camunda](https://img.shields.io/badge/Camunda-FC5D0D?style=for-the-badge&logo=camunda&logoColor=white)

### Observability & Monitoring
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

### AI & GenAI
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

### Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### DevOps & CI/CD
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

</div>

---

## 🏗️ Architecture Expertise

```mermaid
graph TB
    subgraph "Cloud Native Architecture"
        direction TB
        A[👤 Clients] --> B[API Gateway]
        B --> C[Service Mesh]
        
        subgraph "Microservices Layer"
            D[Order Service<br/>Spring Boot]
            E[Payment Service<br/>Spring Boot]
            F[Notification Service<br/>Spring Boot]
            G[AI Agent Service<br/>Python/LangChain]
        end
        
        C --> D
        C --> E
        C --> F
        C --> G
        
        subgraph "Event Backbone"
            H[Apache Kafka]
        end
        
        D -->|Events| H
        E -->|Events| H
        H -->|Consume| F
        H -->|Consume| G
        
        subgraph "Workflow Engine"
            I[Camunda BPMN]
        end
        
        D --> I
        I --> E
        
        subgraph "Observability"
            J[OpenTelemetry Collector]
            K[Traces - Jaeger]
            L[Metrics - Prometheus]
            M[Logs - Loki]
            N[Grafana Dashboards]
        end
        
        D -.->|Instrumentation| J
        E -.->|Instrumentation| J
        F -.->|Instrumentation| J
        G -.->|Instrumentation| J
        J --> K
        J --> L
        J --> M
        K --> N
        L --> N
        M --> N
        
        subgraph "Infrastructure - AWS & Kubernetes"
            O[EKS Cluster]
            P[RDS / DynamoDB]
            Q[S3 / ElastiCache]
            R[CloudWatch]
        end
        
        D --> P
        E --> P
        F --> Q
    end

    style A fill:#00d9ff,stroke:#00d9ff,color:#000
    style H fill:#231f20,stroke:#fff,color:#fff
    style I fill:#fc5d0d,stroke:#fc5d0d,color:#fff
    style J fill:#f5a800,stroke:#f5a800,color:#000
    style N fill:#f46800,stroke:#f46800,color:#fff
    style O fill:#326ce5,stroke:#326ce5,color:#fff
```

---

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&icon_color=00D9FF&text_color=FFFFFF&count_private=true" width="49%" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=FFFFFF&langs_count=8" width="49%" />

</div>

---

## 🔥 Contribution Streak

<div align="center">

[![GitHub Streak](https://github-readme-streak-stats.herokuapp.com?user=YOUR_GITHUB_USERNAME&theme=tokyonight&hide_border=true&background=0D1117&ring=00D9FF&fire=FF6B6B&currStreakLabel=00D9FF)](https://git.io/streak-stats)

</div>

---

## 🏆 GitHub Trophies

<div align="center">

[![trophy](https://github-profile-trophy.vercel.app/?username=YOUR_GITHUB_USERNAME&theme=tokyonight&no-frame=true&no-bg=true&column=7&margin-w=15)](https://github.com/ryo-ma/github-profile-trophy)

</div>

---

## 📂 Featured Projects

<div align="center">

| Project | Description | Tech Stack |
|---------|-------------|------------|
| 🤖 **AI RCA Agent** | Intelligent Root Cause Analysis agent using GenAI for automated incident investigation | Python, LangChain, OpenAI, OpenTelemetry |
| 📡 **OpenTelemetry Demo** | End-to-end observability implementation with traces, metrics, and logs correlation | Java, Spring Boot, OTel, Grafana, Jaeger |
| ⚙️ **Camunda Workflow Engine** | BPMN-based workflow orchestration for complex business processes | Java, Camunda, Spring Boot, Kafka |
| ☁️ **AWS Cloud Platform** | Infrastructure-as-Code templates for production-grade cloud environments | Terraform, AWS, EKS, CloudFormation |
| 🔄 **Event-Driven Microservices** | Reference architecture for event-sourced microservices with CQRS | Java, Spring Boot, Kafka, PostgreSQL, MongoDB |

</div>

---

## 📜 Certifications

<div align="center">

| Certification | Badge |
|--------------|-------|
| ☕ **Java Enterprise Architecture** | ![Java](https://img.shields.io/badge/Java_EE_Architect-ED8B00?style=flat-square&logo=openjdk&logoColor=white) |
| 🏛️ **TOGAF 9.1 Certified** | ![TOGAF](https://img.shields.io/badge/TOGAF_9.1-003366?style=flat-square&logo=opengroup&logoColor=white) |
| ☁️ **AWS Solutions Architect Professional** | ![AWS SA Pro](https://img.shields.io/badge/AWS_SA_Professional-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white) |
| 🔐 **AWS Security Professional** | ![AWS Security](https://img.shields.io/badge/AWS_Security_Professional-DD344C?style=flat-square&logo=amazonwebservices&logoColor=white) |
| 🤖 **AWS Generative AI Professional** | ![AWS GenAI](https://img.shields.io/badge/AWS_GenAI_Professional-7B42BC?style=flat-square&logo=amazonwebservices&logoColor=white) |
| ☁️ **AWS Certified (6x)** | ![AWS 6x](https://img.shields.io/badge/AWS_6x_Certified-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) |
| ☸️ **CKAD - Certified Kubernetes Application Developer** | ![CKAD](https://img.shields.io/badge/CKAD-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |

</div>

---

## 📝 Latest Blog Posts

<!-- BLOG-POST-LIST:START -->
- 🔗 [Read my articles on Medium](https://medium.com/@hariharan.eswaran)
<!-- BLOG-POST-LIST:END -->

---

## 📫 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_LINKEDIN)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@hariharan.eswaran)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR_EMAIL)
[![Phone](https://img.shields.io/badge/📞_7811881620-25D366?style=for-the-badge&logoColor=white)](tel:+917811881620)

</div>

---

<div align="center">

### 💡 "Architecture is about the important stuff. Whatever that is." — Ralph Johnson

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
