# Wanderlust — Your Ultimate Travel Blog 🌍✈️

Wanderlust is a full-stack MERN travel blog application. This repo is a **DevSecOps + GitOps** end-to-end implementation that deploys the app on **AWS EKS** using Jenkins CI/CD, ArgoCD, SonarQube, Trivy, OWASP, and Prometheus/Grafana monitoring.

![Deployment Flow](./Assets/DevSecOps+GitOps.gif)

---

## 📁 Project Structure

```
Wanderlust-Mega-Project2/
├── frontend/               # React + TypeScript + Vite frontend
├── backend/                # Node.js + Express API
├── database/               # MongoDB Dockerfile
├── kubernetes/             # K8s manifests (frontend, backend, mongodb, redis, PV/PVC)
├── GitOps/
│   └── application.yml     # ArgoCD Application manifest (points to this repo)
├── terraform/              # Terraform EC2 infra for Jenkins master/worker
├── Automations/
│   ├── updatefrontendnew.sh  # CD script — updates frontend image tag in manifests
│   └── updatebackendnew.sh   # CD script — updates backend image tag in manifests
├── argocd/                 # ArgoCD configs
└── docker-compose.yml      # Local dev: mongo + backend + frontend + redis
```

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Source Control | GitHub |
| Containerization | Docker |
| CI Pipeline | Jenkins |
| Dependency Scan | OWASP |
| Code Quality | SonarQube |
| Image Scan | Trivy |
| CD / GitOps | ArgoCD |
| Caching | Redis |
| Orchestration | AWS EKS (Kubernetes) |
| Monitoring | Prometheus + Grafana (Helm) |
| IaC | Terraform |

---

## 📸 Screenshots

### Application — Home Page
![Wanderlust home page](./Assets/screenshots/app-homepage.png)

### CI Pipeline — `Wanderlust-CI` (Jenkins)
Stages shown: SCM checkout, workspace cleanup, Git checkout, Trivy filesystem scan, OWASP dependency check, SonarQube analysis + quality gate, env setup (backend/frontend), Docker image build, and push to DockerHub. The SonarQube quality gate for the `wanderlust` project shows **Passed**.

![Jenkins CI pipeline](./Assets/screenshots/jenkins-ci-pipeline.png)

### CD Pipeline — `Wanderlust-CD` (Jenkins)
Stages shown: SCM checkout, workspace cleanup, Git checkout, Docker image tag verification, Kubernetes manifest update, and push of the updated manifests back to GitHub (which ArgoCD watches).

![Jenkins CD pipeline](./Assets/screenshots/jenkins-cd-pipeline.png)

### Monitoring — Grafana
Kubernetes / Compute Resources / Namespace (Pods) dashboard showing live network usage and receive/transmit bandwidth for the `frontend`, `backend`, `mongo` and `redis` pods.

![Grafana pod network dashboard](./Assets/screenshots/grafana-namespace-pods.png)

---

## ⚡ Quick Start — Local Development (Docker Compose)

```bash
git clone https://github.com/harshXprojects/Wanderlust-Mega-Project2.git
cd Wanderlust-Mega-Project2

# Set up environment files
cp backend/.env.sample backend/.env.docker
cp frontend/.env.sample frontend/.env.docker

# Start all services
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:31100 |
| MongoDB | localhost:27017 |
| Redis | localhost:6379 (internal) |

---

## 🚀 Full Production Deployment

> **Note:** This project deploys to AWS `us-west-1` (N. California) by default.

### Navigation

| Section | Link |
|---|---|
| Jenkins Master Setup | [Install Jenkins](#jenkins-setup) |
| EKS Cluster | [Create EKS Cluster](#eks-cluster) |
| Jenkins Worker | [Worker Node Setup](#jenkins-worker) |
| SonarQube | [Install SonarQube](#sonarqube) |
| Trivy | [Install Trivy](#trivy) |
| ArgoCD | [Install ArgoCD](#argocd) |
| OWASP | [Configure OWASP](#owasp) |
| Email Notifications | [Email Setup](#email-notifications) |
| Monitoring | [Prometheus + Grafana](#monitoring) |
| Clean Up | [Tear Down](#clean-up) |

---

### Pre-requisites

- AWS account with IAM user (access key + secret key)
- SSH key pair available in your AWS account (`eks-nodegroup-key`)
- Two EC2 instances: **Master** (`t2.large`, 2 CPU, 8 GB RAM, 29 GB storage) and **Worker** (same spec)
- Open the following ports on both security groups:

| Port | Purpose |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Jenkins |
| 9000 | SonarQube |
| 465 | SMTPS (email notifications) |
| 31000 | Frontend NodePort |
| 31100 | Backend NodePort |

---

### Install Docker (Both Machines)

```bash
sudo apt-get update
sudo apt-get install docker.io -y
sudo usermod -aG docker ubuntu && newgrp docker
```

---

### <a id="jenkins-setup"></a>Install and Configure Jenkins (Master)

```bash
sudo apt update -y
sudo apt install fontconfig openjdk-17-jre -y

sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update -y
sudo apt-get install jenkins -y
```

Access Jenkins at `http://<master-public-ip>:8080` and complete the initial setup.

**Required plugins** (Manage Jenkins → Plugins → Available):
- OWASP Dependency-Check
- SonarQube Scanner
- Docker
- Pipeline: Stage View

---

### <a id="eks-cluster"></a>Create EKS Cluster (Master)

**Install AWS CLI:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
aws configure
```

**Install kubectl:**
```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short --client
```

**Install eksctl:**
```bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

**Create the cluster:**
```bash
eksctl create cluster --name=wanderlust \
                      --region=us-west-1 \
                      --version=1.30 \
                      --without-nodegroup

eksctl utils associate-iam-oidc-provider \
  --region us-west-1 \
  --cluster wanderlust \
  --approve

eksctl create nodegroup --cluster=wanderlust \
                        --region=us-west-1 \
                        --name=wanderlust \
                        --node-type=t2.large \
                        --nodes=2 \
                        --nodes-min=2 \
                        --nodes-max=2 \
                        --node-volume-size=29 \
                        --ssh-access \
                        --ssh-public-key=eks-nodegroup-key
```

> **Note:** Make sure the SSH key `eks-nodegroup-key` exists in your AWS account in `us-west-1`.

---

### <a id="jenkins-worker"></a>Jenkins Worker Node Setup

**On the Worker machine:**
```bash
sudo apt update -y
sudo apt install fontconfig openjdk-17-jre -y
```

- Attach an IAM role with **Administrator Access** to the Worker EC2 instance (`Actions → Security → Modify IAM role`).
- Configure AWS CLI on the worker (same steps as master).

**On the Master — generate SSH keys for master-slave:**
```bash
ssh-keygen
```

Copy the public key content and paste it into `~/.ssh/authorized_keys` on the Worker node.

**In Jenkins UI** (Manage Jenkins → Nodes → Add Node):

| Field | Value |
|---|---|
| Name | Node |
| Type | Permanent Agent |
| Executors | 2 |
| Labels | Node |
| Launch method | Via SSH |
| Host | `<worker-public-ip>` |
| Credentials | SSH username with private key (Username: `root`) |
| Host Key Verification | Non-verifying Verification Strategy |
| Availability | Keep this agent online as much as possible |

---

### <a id="sonarqube"></a>Install and Configure SonarQube (Master)

```bash
docker run -itd --name SonarQube-Server -p 9000:9000 sonarqube:lts-community
```

Access at `http://<master-ip>:9000` (default: `admin` / `admin`).

**Generate a token** (Administration → Security → Users → Token) and add it as a Jenkins credential.

In Jenkins:
- **Manage Jenkins → Tools** — add SonarQube Scanner installation
- **Manage Jenkins → System** — add SonarQube server with the token credential
- **Manage Jenkins → System** — configure Global Trusted Pipeline Libraries

In SonarQube:
- **Administration → Webhooks → Create** — URL: `http://<jenkins-master-ip>:8080/sonarqube-webhook/`

---

### <a id="trivy"></a>Install Trivy (Worker)

```bash
sudo apt-get install wget apt-transport-https gnupg lsb-release -y
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update -y
sudo apt-get install trivy -y
```

---

### <a id="owasp"></a>Configure OWASP (Worker)

In Jenkins: **Manage Jenkins → Plugins** → install **OWASP Dependency-Check**, then **Manage Jenkins → Tools** → configure the OWASP installation.

---

### <a id="argocd"></a>Install and Configure ArgoCD (Master)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for all pods to be ready
watch kubectl get pods -n argocd

# Install ArgoCD CLI
sudo curl --silent --location -o /usr/local/bin/argocd \
  https://github.com/argoproj/argo-cd/releases/download/v2.4.7/argocd-linux-amd64
sudo chmod +x /usr/local/bin/argocd

# Expose via NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
kubectl get svc -n argocd   # note the NodePort
```

Access at `http://<worker-public-ip>:<nodeport>` and retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

**Add EKS cluster to ArgoCD:**
```bash
argocd login <argocd-url> --username admin
kubectl config get-contexts
argocd cluster add Wanderlust@wanderlust.us-west-1.eksctl.io --name wanderlust-eks-cluster
```

**Deploy the ArgoCD Application** using the manifest already in this repo:
```bash
kubectl apply -f GitOps/application.yml
```

> **Important:** Enable **Auto-Create Namespace** if creating the app via the ArgoCD UI instead.

---

### Configure Jenkins Pipelines

Add the following in **Manage Jenkins → Credentials**:
- DockerHub username + password (image push)
- GitHub Personal Access Token (CD script pushes updated image tags)
- SonarQube token

**Update the Automations scripts** — set the correct EC2 instance ID of your K8s worker node:

```bash
# In Automations/updatebackendnew.sh and Automations/updatefrontendnew.sh
INSTANCE_ID="<your-worker-ec2-instance-id>"
```

**Create two pipelines:**
- `Wanderlust-CI` — builds, tests (unit tests run inside Docker), scans with OWASP + Trivy + SonarQube, pushes images to DockerHub
- `Wanderlust-CD` — updates image tags in Kubernetes manifests and triggers ArgoCD sync

**Fix Docker socket permissions on Worker:**
```bash
chmod 777 /var/run/docker.sock
```

Once deployed, open ports **31000** and **31100** on the worker security group and access the app:

```
http://<worker-public-ip>:31000
```

---

### <a id="email-notifications"></a>Email Notifications

1. Open port **465** on the Jenkins Master security group.
2. In Gmail: **Manage Google Account → Security → App Passwords** (requires 2-Step Verification enabled) → create a password for Jenkins.
3. In Jenkins: **Manage Jenkins → Credentials** → add Gmail username + app password.
4. **Manage Jenkins → System** → configure **Extended E-mail Notification** and **E-mail Notification**:
   - SMTP server: `smtp.gmail.com`
   - Port: `465`
   - Enable SSL

---

### <a id="monitoring"></a>Monitoring with Prometheus and Grafana (Master)

```bash
# Install Helm
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh

# Add Helm repos
helm repo add stable https://charts.helm.sh/stable
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Deploy kube-prometheus-stack
kubectl create namespace prometheus
helm install stable prometheus-community/kube-prometheus-stack -n prometheus

# Verify
kubectl get pods -n prometheus
kubectl get svc -n prometheus
```

**Expose Prometheus and Grafana as NodePort:**
```bash
kubectl edit svc stable-kube-prometheus-sta-prometheus -n prometheus
# Change type: ClusterIP → NodePort, save and exit

kubectl edit svc stable-grafana -n prometheus
# Change type: ClusterIP → NodePort, save and exit
```

**Get Grafana password:**
```bash
kubectl get secret --namespace prometheus stable-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode; echo
# Username: admin
```

Access Grafana at `http://<worker-public-ip>:<grafana-nodeport>` and import dashboards to monitor the EKS cluster, nodes, and workloads.

---

### <a id="clean-up"></a>Clean Up

```bash
eksctl delete cluster --name=wanderlust --region=us-west-1
```

Also terminate the Master and Worker EC2 instances and delete any IAM roles, security groups, or S3 buckets created for this project.

---

## 📝 Notes

- The `GitOps/application.yml` ArgoCD manifest is already configured to watch **this repo** (`harshXprojects/Wanderlust-Mega-Project2`, branch `main`, path `kubernetes/`). Update it if you fork.
- Both frontend and backend use **multi-stage Docker builds** — tests run in the builder stage, keeping production images slim.
- The `Automations/` scripts dynamically resolve the worker node's current public IP via the AWS CLI and patch `.env.docker` files before each deployment.
