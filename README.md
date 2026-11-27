# OpenTelemetry Astronomy Shop – End-to-End Cloud DevOps Deployment

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## Project Overview

This hands-on Cloud and DevOps project demonstrates the end-to-end deployment of the OpenTelemetry Astronomy Shop, a distributed microservices-based e-commerce application, on Amazon Elastic Kubernetes Service (EKS).

The project focuses on infrastructure automation using Terraform, containerization using Docker, container orchestration using Kubernetes, CI/CD automation using  GitHub Actions, GitOps-based continuous delivery using Argo CD, and monitoring using Prometheus and Grafana.

### Key Implementations

- Automated AWS infrastructure provisioning using Terraform.
- Configured remote state management using Amazon S3 and DynamoDB state locking.
- Deployed containerized microservices on Amazon EKS.
- Configured Kubernetes Deployments, Services, and Ingress.
- Implemented CI/CD workflows using GitHub Actions.
- Configured GitOps-based deployments using Argo CD.
- Configured application access using AWS Load Balancer Controller and Route 53.
- Implemented monitoring using Prometheus and Grafana.

This project is based on the open-source OpenTelemetry Demo application and a guided DevOps implementation, with a focus on practical cloud infrastructure, deployment automation, monitoring, and troubleshooting.

--- 
## Application Architecture

The OpenTelemetry Astronomy Shop is a distributed microservices-based application consisting of services written in multiple programming languages. These services communicate using HTTP and gRPC to perform various e-commerce operations.

The following diagram illustrates the application architecture and inter-service communication.

<img width="1182" height="742" alt="Screenshot 2026-11-27 173115" src="https://github.com/user-attachments/assets/18b195bc-d504-4246-b131-ff988f96aebd" />


*Source: [Official OpenTelemetry Demo Architecture](https://opentelemetry.io/docs/demo/architecture/)*

---


