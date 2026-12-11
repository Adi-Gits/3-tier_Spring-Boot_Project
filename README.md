# 3-Tier Spring Boot CI/CD Project — AWS, Jenkins & Kubernetes

Repository: https://github.com/Adi-Gits/3-tier_Spring-Boot_Project

This project demonstrates an end-to-end CI/CD workflow for a containerized Spring Boot application deployed to Kubernetes on AWS, with Prometheus and Grafana monitoring.

## Architecture

```text
Developer
   |
 GitHub
   |  Webhook
   v
Jenkins on EC2
   |
   +--> Maven build/test
   |
   +--> Docker build
   |
   +--> Docker Hub push
   |
   v
Kubernetes / EKS
   |
   +--> Spring Boot Deployment
   |       |
   |       +--> Service
   |       +--> AWS LoadBalancer
   |
   +--> MongoDB StatefulSet
   |       |
   |       +--> PersistentVolumeClaim
   |
   +--> Prometheus
   |
   +--> Grafana
```

## Technology Stack

| Area | Technology |
|---|---|
| Cloud | AWS |
| Infrastructure | Terraform |
| Configuration | Ansible |
| Source Control | GitHub |
| CI/CD | Jenkins |
| Application | Java / Spring Boot |
| Build | Maven |
| Containerization | Docker |
| Registry | Docker Hub |
| Orchestration | Kubernetes / Amazon EKS |
| Database | MongoDB |
| Monitoring | Prometheus |
| Visualization | Grafana |

## What this project demonstrates

- AWS infrastructure provisioning with Terraform
- EC2-based Jenkins setup
- Ansible configuration management
- Jenkins Declarative Pipeline
- GitHub webhook-triggered CI/CD
- Maven build/test
- Docker image creation and publishing
- Kubernetes deployment
- MongoDB StatefulSet and persistent storage
- AWS LoadBalancer service
- Prometheus metrics
- Grafana dashboards
- Secure Grafana access using SSH and Kubernetes port forwarding
- Ansible Vault for protected configuration

## CI/CD Flow

```text
Git push
   ↓
GitHub webhook
   ↓
Jenkins
   ↓
Checkout
   ↓
Maven build/test
   ↓
Docker image build
   ↓
Docker Hub push
   ↓
kubectl deployment
   ↓
Kubernetes
   ↓
Application available through AWS LoadBalancer
```

The project documentation also verifies the deployed pods/services after the Jenkins job completes.

## Repository Structure

Use the actual repository structure as the source of truth. A typical presentation structure is:

```text
3-tier_Spring-Boot_Project/
├── src/
├── pom.xml
├── Dockerfile
├── Jenkinsfile
├── Manifest.yml
├── terraform/
├── ansible/
└── README.md
```

## 1. Provision AWS Infrastructure

The project starts by provisioning the required AWS infrastructure with Terraform.

Run:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

The original project documentation follows this exact Terraform workflow and then verifies the created resources.

> Never commit AWS access keys or secret keys to GitHub. For a production implementation, prefer IAM roles/short-lived credentials.

## 2. Configure the Jenkins Environment with Ansible

Install Ansible on the Jenkins EC2 host:

```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

The project uses an Ansible inventory and playbook and demonstrates Ansible Vault for protected values.

Validate the playbook:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass --syntax-check
```

Execute:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
```

## 3. Configure Jenkins

Configure Java and Maven under:

```text
Manage Jenkins → Tools
```

Add Docker Hub credentials under:

```text
Manage Jenkins → Credentials
```

Use the Jenkins credential ID in the Jenkinsfile rather than hard-coding the token/password.

Create the pipeline:

```text
Jenkins → New Item → Pipeline
```

Configure the GitHub repository and use the repository's `Jenkinsfile`.

## 4. Configure EKS/Kubernetes Access

The documented setup configures AWS/EKS access from the Jenkins server.

Verify AWS identity:

```bash
aws sts get-caller-identity
```

Update kubeconfig:

```bash
aws eks update-kubeconfig   --region eu-north-1   --name devops-eks
```

Verify:

```bash
kubectl get nodes
```

The Jenkins user/process must be able to execute `kubectl` successfully before the deployment stage can work.

## 5. Kubernetes Deployment

Verify the application:

```bash
kubectl get pods
kubectl get svc
kubectl get statefulsets
kubectl get pvc
```

The application is exposed using a Kubernetes LoadBalancer service.

Check the actual external port with:

```bash
kubectl get svc
```

Then use the AWS LoadBalancer hostname/address.

> Check the Service manifest for the actual external port. Do not assume the external port is always 8080.

## 6. Monitoring

The project uses Prometheus for metrics and Grafana for dashboards.

Grafana is intentionally kept private in the documented setup.

On the Jenkins server:

```bash
kubectl port-forward svc/grafana 3000:3000
```

From your local machine, create the SSH tunnel:

```bash
ssh -i <key.pem>   -L 3000:localhost:3000   ubuntu@<JENKINS_PUBLIC_IP>
```

Open:

```text
http://localhost:3000
```

Configure Prometheus as the Grafana data source.

Example PromQL queries used in the project:

```promql
jvm_memory_used_bytes
```

```promql
up
```

```promql
system_cpu_usage
```

```promql
rate(http_server_requests_seconds_count[5m])
```

These can be used for JVM memory, availability, CPU and HTTP request-rate panels.

## 7. GitHub Webhook

In GitHub:

```text
Repository → Settings → Webhooks → Add webhook
```

Payload URL:

```text
https://<JENKINS_HOST>/github-webhook/
```

In Jenkins, enable:

```text
GitHub hook trigger for GITScm polling
```

After this, a push to GitHub triggers the pipeline automatically.

## Security Notes

This is a practice/portfolio project. For production, improve it by:

- using IAM roles instead of static AWS keys
- storing Docker credentials in Jenkins Credentials
- keeping Ansible secrets in Ansible Vault
- using Kubernetes Secrets/AWS Secrets Manager for application secrets
- avoiding public SSH access where possible
- keeping Grafana private
- using least-privilege IAM
- adding image scanning with Trivy
- adding SonarQube quality gates
- adding readiness/liveness probes and resource limits

## Future Improvements

1. Amazon ECR instead of Docker Hub
2. IAM roles/IRSA instead of static credentials
3. Trivy image scanning
4. SonarQube quality gates
5. JaCoCo coverage thresholds
6. AWS Secrets Manager integration
7. Kubernetes readiness/liveness probes
8. CPU/memory requests and limits
9. HPA
10. Helm/Kustomize
11. GitOps with Argo CD
12. Remote Terraform state in S3 with locking
13. Centralized logging
14. Separate dev/stage/prod environments
