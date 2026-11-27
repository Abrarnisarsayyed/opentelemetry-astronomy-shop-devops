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

## Application Preview

The Astronomy Shop is a microservices-based e-commerce application designed for browsing and purchasing astronomy-related products.

### Home Page

<img width="1597" height="781" alt="Screenshot 2026-11-27 183605" src="https://github.com/user-attachments/assets/4b2ee2b5-d6d0-46d3-b938-e66a0a4a8531" />

### Shopping Cart

The shopping cart allows users to review selected products, quantities, prices, and shipping costs before proceeding to checkout.

<img width="1598" height="781" alt="Screenshot 2026-11-27 183704" src="https://github.com/user-attachments/assets/d8dcb92b-2408-4d37-800e-abee8ebfe9c1" />

---

## Application Architecture

The OpenTelemetry Astronomy Shop is a distributed microservices-based application consisting of services written in multiple programming languages. These services communicate using HTTP and gRPC to perform various e-commerce operations.

The following diagram illustrates the application architecture and inter-service communication.

<img width="1182" height="742" alt="Screenshot 2026-11-27 173115" src="https://github.com/user-attachments/assets/18b195bc-d504-4246-b131-ff988f96aebd" />


*Source: [Official OpenTelemetry Demo Architecture](https://opentelemetry.io/docs/demo/architecture/)*

---

## DevOps Deployment Architecture

The deployment architecture integrates AWS cloud infrastructure, Infrastructure as Code, containerization, CI/CD, GitOps, and monitoring into an end-to-end DevOps workflow.

### Infrastructure and Deployment Workflow

- Terraform provisions the AWS VPC, EKS cluster, and associated infrastructure.
- Amazon S3 and DynamoDB provide remote state management and state locking.
- GitHub Actions automates container image builds and pushes images to Docker Hub.
- Argo CD monitors Kubernetes manifests in GitHub and synchronizes deployments with Amazon EKS.
- Kubernetes workloads pull container images from Docker Hub.
- AWS Load Balancer Controller manages application load balancing based on Kubernetes Ingress configuration.
- Amazon Route 53 provides DNS-based application access.
- Prometheus collects metrics, while Grafana provides monitoring dashboards.

---

## Technology Stack

| Category | Technologies |
| --- | --- |
| Cloud Platform | Amazon Web Services (AWS) |
| Infrastructure as Code | Terraform |
| Cloud Infrastructure | VPC, EC2, IAM, Amazon EKS |
| Remote State Management | Amazon S3, DynamoDB |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes, Amazon EKS |
| Version Control | Git, GitHub |
| CI/CD Automation | GitHub Actions |
| GitOps | Argo CD |
| Networking and DNS | Kubernetes Ingress, AWS Load Balancer Controller, Route 53 |
| Monitoring and Visualization | Prometheus, Grafana |
| Operating System | Linux |

---

## AWS Infrastructure

The cloud infrastructure was provisioned on AWS using Terraform to provide a scalable environment for deploying and managing containerized microservices.

### AWS Resources and Their Purpose

| AWS Service | Purpose |
| --- | --- |
| Amazon VPC | Isolated networking environment for the application infrastructure |
| Public and Private Subnets | Network segmentation and resource placement |
| Amazon EKS | Managed Kubernetes cluster for microservices deployment |
| Amazon EC2 | Worker nodes for running Kubernetes workloads |
| AWS IAM | Roles and permissions for infrastructure and service access |
| Amazon S3 | Remote storage for Terraform state files |
| Amazon DynamoDB | Terraform state locking to prevent concurrent modifications |
| Application Load Balancer | External application traffic distribution |
| Amazon Route 53 | DNS management and domain-based application access |

### Infrastructure Highlights

- Automated infrastructure provisioning using reusable Terraform modules.
- Configured networking and security permissions for Amazon EKS.
- Managed Terraform state remotely using Amazon S3 and DynamoDB.
- Configured external application access through AWS load balancing and DNS services.

---

## Terraform – Infrastructure as Code (IaC)

Terraform was used to automate AWS infrastructure provisioning, ensuring consistent, repeatable, and version-controlled infrastructure management.

### Infrastructure Provisioning

- Provisioned Amazon VPC and associated networking resources.
- Created public and private subnets.
- Provisioned Amazon EKS cluster and worker node groups.
- Configured IAM roles and permissions.
- Utilized reusable Terraform modules to manage infrastructure components.

### Remote State Management

- Amazon S3 was used to store Terraform state remotely.
- Amazon DynamoDB was used for state locking to prevent concurrent infrastructure modifications.

### Terraform Execution Workflow

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

| Command | Purpose |
| --- | --- |
| terraform init | Initialize providers, modules, and backend |
| terraform validate | Validate Terraform configuration |
| terraform plan | Preview infrastructure changes |
| terraform apply | Provision or update AWS infrastructure |
| terraform destroy | Remove provisioned infrastructure |

### Key Benefits

- Automated infrastructure provisioning.
- Reusable and modular configurations.
- Consistent infrastructure deployments.
- Reduced manual configuration effort.
- Centralized state management.

---

## Docker & Kubernetes Deployment

The OpenTelemetry Astronomy Shop microservices were deployed as containerized workloads on Amazon EKS using Docker and Kubernetes.

### Docker – Containerization

- Utilized Dockerfiles for containerizing application microservices.
- Built and managed Docker container images.
- Used Docker Hub as the container image registry.
- Enabled consistent application deployment across environments.

### Kubernetes – Container Orchestration

- Deployed microservices using Kubernetes Deployments.
- Configured Kubernetes Services for inter-service communication.
- Managed application pods and replicas.
- Configured Ingress for external application access.
- Integrated AWS Load Balancer Controller with Amazon EKS.
- Configured Amazon Route 53 for domain-based application access.

### Kubernetes Resources

| Resource | Purpose |
| --- | --- |
| Pods | Run containerized microservices |
| Deployments | Manage application replicas and rolling updates |
| Services | Provide stable network access to workloads |
| ConfigMaps | Manage non-sensitive application configuration |
| Ingress | Define external HTTP/HTTPS routing rules |

### Deployment Verification

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
kubectl get ingress -A
```

### Key Benefits

- Consistent containerized deployments.
- Declarative application management.
- Service discovery and internal communication.
- Application scalability and self-healing capabilities.
- Simplified external application access.

---

## CI/CD Automation with GitHub Actions

GitHub Actions was used to automate the continuous integration workflow for the OpenTelemetry Astronomy Shop microservices, reducing manual build and image publishing efforts.

### CI Pipeline Workflow

1. Source code changes are pushed to the GitHub repository.
2. GitHub Actions triggers the configured CI workflow.
3. Docker images are built using the application Dockerfiles.
4. Container images are tagged and pushed to Docker Hub.
5. Updated Kubernetes manifests enable GitOps-based deployment through Argo CD.

### CI/CD Components

| Component | Purpose |
| --- | --- |
| GitHub Repository | Source code and configuration management |
| GitHub Actions | Automated CI workflow execution |
| Workflow YAML | Pipeline configuration and execution steps |
| Docker | Container image building |
| Docker Hub | Container image storage and distribution |
| GitHub Secrets | Secure storage of pipeline credentials |
| Argo CD | GitOps-based continuous delivery |

### Key Benefits

- Automated container image builds.
- Reduced manual build and publishing efforts.
- Consistent and repeatable CI workflows.
- Secure credential management.
- Integration with GitOps-based continuous delivery.

---

## GitOps with Argo CD

Argo CD was used to implement GitOps-based continuous delivery for managing Kubernetes application deployments on Amazon EKS.

### GitOps Implementation

- Configured Argo CD on the Kubernetes cluster.
- Connected Argo CD to the GitHub repository containing Kubernetes manifests.
- Configured application deployment through Argo CD.
- Synchronized the desired application state defined in Git with the Kubernetes cluster.
- Monitored application synchronization and health status.

### GitOps Workflow

1. Kubernetes manifests are maintained in the GitHub repository.
2. Argo CD monitors the repository for configuration changes.
3. Argo CD compares the desired state in Git with the live cluster state.
4. Application changes are synchronized with Amazon EKS.
5. Kubernetes workloads pull the required container images from Docker Hub.
6. Application health and synchronization status are monitored through the Argo CD dashboard.

### Argo CD Components

| Component | Purpose |
| --- | --- |
| Git Repository | Single source of truth for application configuration |
| Argo CD Application | Defines the source repository and deployment destination |
| Sync Status | Indicates whether the live state matches the desired state |
| Health Status | Indicates the health of deployed application resources |
| Amazon EKS | Target Kubernetes environment |

### Key Benefits

- Declarative application deployment.
- Version-controlled deployment configurations.
- Continuous delivery through GitOps.
- Improved deployment visibility and consistency.
- Simplified rollback through Git version history.

---

## Monitoring with Prometheus & Grafana

Prometheus and Grafana were used to provide observability into the Kubernetes environment and monitor application and infrastructure metrics.

### Prometheus – Metrics Collection

- Configured Prometheus for metrics collection.
- Monitored Kubernetes workloads and infrastructure metrics.
- Utilized Prometheus targets for collecting exposed metrics.
- Used PromQL for querying collected metrics.

### Grafana – Metrics Visualization

- Integrated Prometheus as a Grafana data source.
- Utilized dashboards for visualizing Kubernetes metrics.
- Monitored CPU and memory utilization.
- Visualized application and infrastructure performance.

### Monitoring Workflow

1. Kubernetes workloads and configured exporters expose metrics.
2. Prometheus scrapes and stores metrics.
3. Grafana queries Prometheus as a data source.
4. Monitoring dashboards visualize collected metrics.

### Monitoring Components

| Component | Purpose |
| --- | --- |
| Prometheus | Metrics collection and storage |
| PromQL | Querying and analyzing metrics |
| Grafana | Metrics visualization and dashboards |
| Kubernetes Metrics | Monitoring workload and infrastructure performance |

### Key Benefits

- Improved infrastructure visibility.
- Centralized metrics collection.
- Resource utilization monitoring.
- Simplified performance analysis and troubleshooting.

---

## Step-by-Step Deployment Guide

### 1. Prerequisites

- AWS Account with appropriate IAM permissions
- AWS CLI
- Terraform
- Docker
- kubectl
- Helm
- Git and GitHub account
- Docker Hub account

### 2. Clone the Repository

```bash
git clone https://github.com/Abrarnisarsayyed/opentelemetry-astronomy-shop-devops.git
cd opentelemetry-astronomy-shop-devops
```

### 3. Configure AWS Credentials

```bash
aws configure
aws sts get-caller-identity
```

### 4. Provision AWS Infrastructure

Navigate to the Terraform configuration directory, configure the required variables and remote backend, and execute:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

### 5. Connect to Amazon EKS

```bash
aws eks update-kubeconfig --region <aws-region> --name <cluster-name>
kubectl get nodes
```

### 6. Configure CI Pipeline

- Configure GitHub Actions workflows.
- Configure Docker Hub credentials using GitHub Secrets.
- Build, tag, and publish container images to Docker Hub.

### 7. Configure Argo CD

- Install and configure Argo CD on the Kubernetes cluster.
- Connect the GitHub repository containing Kubernetes manifests.
- Configure the Argo CD application.
- Synchronize application workloads with Amazon EKS.

### 8. Configure Application Access

- Configure AWS Load Balancer Controller.
- Configure Kubernetes Ingress.
- Configure Route 53 DNS records for application access.

### 9. Configure Monitoring

- Set up Prometheus and Grafana.
- Configure metrics collection and visualization.
- Verify monitoring targets and dashboards.

### 10. Verify Application Deployment

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get svc -A
kubectl get ingress -A
```

Verify application accessibility, Kubernetes workload health, Argo CD synchronization status, and monitoring dashboards.

---

## Challenges & Troubleshooting

During the project implementation, several infrastructure, deployment, and configuration challenges were investigated to develop practical troubleshooting and problem-solving skills.

| Challenge | Troubleshooting Approach |
| --- | --- |
| AWS Authentication | Verified AWS CLI credentials and account identity using AWS STS. |
| Terraform State Locking | Investigated state lock errors and reviewed remote backend configurations. |
| EKS Cluster Connectivity | Verified cluster status, AWS credentials, and kubeconfig configuration. |
| Kubernetes Deployment Issues | Examined pod status, deployment configurations, and container logs. |
| Application Connectivity | Reviewed Kubernetes Services, Ingress, and load balancer configurations. |
| AWS Resource Cleanup | Verified Terraform state and checked AWS resources after infrastructure destruction. |

### Troubleshooting Commands

```bash
aws sts get-caller-identity
terraform state list
kubectl get nodes
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get svc -A
kubectl get ingress -A
```

### Key Learnings

- Systematic investigation of infrastructure and deployment errors.
- Kubernetes troubleshooting using resource status and logs.
- Understanding Terraform state management and locking.
- Diagnosing cloud networking and application connectivity issues.
- Identifying remaining AWS resources to avoid unnecessary cloud charges.

---

## AWS Resource Cleanup & Cost Management

After completing the deployment and testing activities, AWS resource cleanup was performed to avoid unnecessary infrastructure costs.

### Resource Cleanup Process

- Reviewed Kubernetes Services and Ingress resources associated with AWS load balancers.
- Removed application workloads and associated networking resources before infrastructure destruction.
- Used Terraform to destroy provisioned AWS infrastructure.
- Verified Terraform state to identify remaining managed resources.
- Reviewed AWS resources through the AWS Management Console to identify any remaining infrastructure.

### Cleanup Commands

```bash
kubectl get svc -A
kubectl get ingress -A
terraform destroy
terraform state list
```

### Post-Cleanup Verification

- Amazon EKS clusters
- EC2 instances and EBS volumes
- Application and Network Load Balancers
- NAT Gateways
- VPC and associated networking resources
- Terraform remote backend resources

### Key Learnings

- Understanding the AWS resource lifecycle.
- Identifying resources created indirectly by Kubernetes.
- Managing infrastructure dependencies during resource destruction.
- Developing cost-conscious cloud infrastructure management practices.

---

## Key Learnings & Project Outcomes

This project provided practical experience in implementing an end-to-end Cloud and DevOps workflow, from infrastructure provisioning to application deployment, automation, monitoring, and resource cleanup.

### Technical Learnings

- AWS cloud infrastructure provisioning and management.
- Infrastructure automation using reusable Terraform modules.
- Remote state management and state locking using Amazon S3 and DynamoDB.
- Containerization and container image management using Docker and Docker Hub.
- Microservices deployment and orchestration using Kubernetes and Amazon EKS.
- CI/CD automation using GitHub Actions.
- GitOps-based continuous delivery using Argo CD.
- Cloud networking, load balancing, and DNS management.
- Infrastructure monitoring and visualization using Prometheus and Grafana.
- Infrastructure and application troubleshooting.
- AWS resource lifecycle and cost management.

### Project Outcomes

- Gained hands-on experience with an integrated Cloud and DevOps toolchain.
- Developed a repeatable infrastructure provisioning workflow.
- Implemented containerized microservices deployment on AWS.
- Integrated CI/CD and GitOps-based application delivery.
- Developed practical troubleshooting and infrastructure management skills.
- Gained an understanding of end-to-end application delivery and cloud operations.

---

## References & Credits

### Original Application

- [OpenTelemetry Demo – Official Documentation](https://opentelemetry.io/docs/demo/)
- [OpenTelemetry Demo – GitHub Repository](https://github.com/open-telemetry/opentelemetry-demo)

### Project Reference

- [Ultimate DevOps Project – Abhishek Veeramalla](https://github.com/iam-veeramalla/ultimate-devops-project-demo)

### Technical Documentation

- [Amazon EKS](https://docs.aws.amazon.com/eks/)
- [Terraform](https://developer.hashicorp.com/terraform/docs)
- [Docker](https://docs.docker.com/)
- [Kubernetes](https://kubernetes.io/docs/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Argo CD](https://argo-cd.readthedocs.io/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)

### Acknowledgements

This project builds upon the open-source OpenTelemetry Astronomy Shop application and a guided DevOps implementation. The focus of this project is hands-on AWS infrastructure provisioning, deployment automation, container orchestration, GitOps, monitoring, and troubleshooting.
