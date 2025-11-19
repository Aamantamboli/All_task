---

# **📘 6-Month DevOps Internship – Step-by-Step Practical Guide**

## **CHAPTER 1 – GIT & VERSION CONTROL (Highly Detailed Training Manual)**

---

# **1.0 Introduction to Git**

Git is a distributed version control system used to track changes in source code, collaborate with teams, manage branches, and automate CI/CD workflows.

In your training, you worked with:

* GitHub
* GitLab
* Gitea
* SSH keys
* PAT (Personal Access Token)
* Project Access Token
* Group Repository (Team Workflow)

This chapter covers every step you performed with clear explanations and commands.

---

# **1.1 Installing Git (Linux)**

### **Step 1: Update your system**

```bash
sudo apt update -y
sudo apt upgrade -y
```

### **Step 2: Install Git**

```bash
sudo apt install git -y
```

### **Step 3: Verify installation**

```bash
git --version
```

---

# **1.2 Configure Git (Identity & Defaults)**

### **Step 1: Configure username**

```bash
git config --global user.name "Your Name"
```

### **Step 2: Configure email**

```bash
git config --global user.email "your@email.com"
```

### **Step 3: Verify configuration**

```bash
git config --list
```

---

# **1.3 Generating SSH Key for GitHub/GitLab/Gitea**

SSH keys allow password-less secure repository access.

### **Step-by-Step: Generate SSH Key**

```bash
ssh-keygen -t rsa -b 4096 -C "your@email.com"
```

Press ENTER for each prompt to use default path.

### **Check key files**

```bash
ls ~/.ssh/
```

Expected:

* `id_rsa`
* `id_rsa.pub`

### **Copy SSH key**

```bash
cat ~/.ssh/id_rsa.pub
```

Copy output → Paste in GitHub/GitLab/Gitea.

---

# **1.4 Add SSH Key in GitHub**

### Steps:

1. Login to **GitHub**
2. Go to **Settings**
3. Go to **SSH and GPG keys**
4. Click **New SSH Key**
5. Paste content of `id_rsa.pub`
6. Save

---

# **1.5 Add SSH Key in GitLab**

### Steps:

1. Login to **GitLab**
2. Click your profile → **Preferences**
3. Select **SSH Keys**
4. Paste your key
5. Save

---

# **1.6 Add SSH Key in Gitea**

### Steps:

1. Login to Gitea
2. Go to **Settings**
3. Select **SSH Keys**
4. Paste your `id_rsa.pub`
5. Save

---

# **1.7 Push Local Repo to Remote via SSH (GitHub/GitLab/Gitea)**

### **Step 1: Create a local project**

```bash
mkdir myproject
cd myproject
git init
```

### **Step 2: Add files**

```bash
touch app.py
git add .
git commit -m "Initial commit"
```

### **Step 3: Add remote SSH URL**

**GitHub example:**

```bash
git remote add origin git@github.com:username/repo.git
```

**GitLab example:**

```bash
git remote add origin git@gitlab.com:username/repo.git
```

**Gitea example:**

```bash
git remote add origin git@your-ec2-public-ip:username/repo.git
```

### **Step 4: Push the repo**

```bash
git push -u origin main
```

---

# **1.8 Pull From Remote Repo Through SSH**

```bash
git clone git@github.com:username/repo.git
```

### **or for GitLab**

```bash
git clone git@gitlab.com:username/repo.git
```

### **or for Gitea**

```bash
git clone git@<EC2-IP>:username/repo.git
```

---

# **1.9 Push & Pull Using PAT (Personal Access Token)**

PAT replaces password authentication.

### **Generate PAT: GitHub**

1. Settings
2. Developer Settings
3. Personal Access Tokens
4. Generate New Token
5. Enable `repo` permissions
6. Copy token

### **Clone using PAT**

```bash
git clone https://<TOKEN>@github.com/username/repo.git
```

### **Push using PAT**

```bash
git push https://<TOKEN>@github.com/username/repo.git
```

---

# **1.10 Push & Pull Using Project Access Token (GitLab)**

### Steps:

1. Go to GitLab Project
2. Settings → Access Tokens
3. Select scopes: `read_repository`, `write_repository`
4. Generate token

### Clone:

```bash
git clone https://<project-token>@gitlab.com/group/project.git
```

### Push:

```bash
git push https://<project-token>@gitlab.com/group/project.git
```

---

# **1.11 Gitea Setup on EC2 (FULL STEPS)**

You created a self-hosted Git server.

### **Step 1: Launch EC2**

* Ubuntu
* Allow ports: 22, 3000, 22

### **Step 2: Install Git**

```bash
sudo apt install git -y
```

### **Step 3: Install Gitea**

```bash
wget -O gitea https://dl.gitea.io/gitea/1.22.0/gitea-1.22.0-linux-amd64
chmod +x gitea
sudo mv gitea /usr/local/bin/
```

### **Step 4: Start Gitea**

```bash
gitea web
```

### **Step 5: Access Gitea**

Open browser:

```
http://<EC2-PUBLIC-IP>:3000
```

### **Step 6: Create a Repository**

* Login → New Repository
* Add SSH URL

---

# **1.12 Group Workflow (Push/Pull/Merge/Branch)**

### **Clone shared repo**

```bash
git clone git@<EC2-IP>:devteam/project.git
```

---

## **Branching Workflow**

### **Create new branch**

```bash
git checkout -b feature-login
```

### **Work on file**

```bash
vim login.py
```

### **Commit**

```bash
git add .
git commit -m "Login module added"
```

### **Push branch**

```bash
git push origin feature-login
```

---

## **Merging Workflow**

### **Switch to main**

```bash
git checkout main
git pull origin main
```

### **Merge feature branch**

```bash
git merge feature-login
```

### **Push updated main**

```bash
git push origin main
```

---

## **Resolve Merge Conflicts**

When two people edit the same line:

Open file:

```
<<<<<<< HEAD
Your version
=======
Other member’s version
>>>>>>> feature-login
```

Fix manually → Save → Commit:

```bash
git add .
git commit -m "Resolved conflicts"
```

---

# ✔️ **End of Chapter 1**

---
## **CHAPTER 2 – DOCKER (Highly Detailed Training Manual)**

*(Part 1 — Installation, Basics, Tomcat & Nginx Containers)*

---

# **2.0 Introduction to Docker**

Docker is a containerization platform that packages applications with all dependencies in lightweight, isolated environments called **containers**.
During your internship, you performed:

✔ Installed Docker
✔ Ran Tomcat and Nginx containers
✔ Accessed containers through exposed ports
✔ Stopped & removed containers
✔ Built multi-container apps
✔ Hosted apps (Todo, Student, Employee) with backend DB
✔ Mapped multiple ports (3306, 3307)
✔ Pushed images to DockerHub
✔ Hosted Nginx on ECS with EC2
✔ Deployed KubernetesAutoClusterAPI using Docker

This chapter covers each task **step-by-step**.

---

# **2.1 Install Docker on Ubuntu (Highly Detailed)**

## **Step 1: Update system**

```bash
sudo apt update -y
sudo apt upgrade -y
```

## **Step 2: Install prerequisite packages**

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
```

## **Step 3: Add Docker GPG Key**

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

## **Step 4: Add Docker repository**

```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```

## **Step 5: Install Docker Engine**

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y
```

## **Step 6: Verify Docker installation**

```bash
docker --version
```

---

# **2.2 Start & Enable Docker Service**

### **Start Docker**

```bash
sudo systemctl start docker
```

### **Enable Docker at boot**

```bash
sudo systemctl enable docker
```

### **Check status**

```bash
sudo systemctl status docker
```

---

# **2.3 Allow Docker Without Sudo**

```bash
sudo usermod -aG docker $USER
```

Logout → Login again.

---

# **2.4 Run First Docker Container**

Test Docker with hello-world:

```bash
docker run hello-world
```

---

# **2.5 Running Tomcat Container**

## **Step 1: Pull Tomcat image**

```bash
docker pull tomcat
```

## **Step 2: Run Tomcat container**

```bash
docker run -d --name tomcat-container -p 8080:8080 tomcat
```

### Explanation:

* `-d` = Detached mode
* `--name` = Container name
* `-p 8080:8080` = Expose Tomcat's port 8080

## **Step 3: Access Tomcat**

Open browser:

```
http://<EC2-PUBLIC-IP>:8080
```

## **Step 4: Container logs**

```bash
docker logs tomcat-container
```

---

# **2.6 Running Nginx Container**

## **Step 1: Pull image**

```bash
docker pull nginx
```

## **Step 2: Run container**

```bash
docker run -d --name nginx-container -p 80:80 nginx
```

## **Access Nginx**

```
http://<PUBLIC-IP>
```

---

# **2.7 Stop & Remove Containers**

## **Stop**

```bash
docker stop tomcat-container
docker stop nginx-container
```

## **Remove**

```bash
docker rm tomcat-container
docker rm nginx-container
```

## **Remove Images**

```bash
docker rmi tomcat nginx
```

---

# **2.8 Create Two Containers (Nginx & Apache) With Port Mapping 3306 & 3307**

This was part of your multi-app hosting task.

### **Run Apache at port 3306**

```bash
docker run -d --name apache-app -p 3306:80 httpd
```

### **Run Nginx at port 3307**

```bash
docker run -d --name nginx-app -p 3307:80 nginx
```

### Access:

* Apache → `http://<IP>:3306`
* Nginx → `http://<IP>:3307`

---

# **2.9 Host Todo App & Student App on Docker**

Todo App (Node.js example):

## **Step 1: Clone repo**

```bash
git clone https://github.com/sample/todo-app.git
cd todo-app
```

## **Step 2: Build image**

```bash
docker build -t todo-app:v1 .
```

## **Step 3: Run container**

```bash
docker run -d --name todo-container -p 5000:5000 todo-app:v1
```

---

Student App (Java example):

## **Build**

```bash
docker build -t student-app:v1 .
```

## **Run**

```bash
docker run -d --name student-container -p 8081:8080 student-app:v1
```

---

# **2.10 Deploy 3-Tier Architecture using Docker**

You hosted:

✔ Frontend
✔ Backend
✔ Database

A typical 3-tier Employee Application:

---

## **Step 1: Run MySQL Container**

```bash
docker run -d --name employee-db \
-e MYSQL_ROOT_PASSWORD=root \
-e MYSQL_DATABASE=employee \
-p 3306:3306 \
mysql:5.7
```

---

## **Step 2: Run Backend (Spring Boot Example)**

Dockerfile example:

```dockerfile
FROM openjdk:17
COPY target/employee.jar employee.jar
ENTRYPOINT ["java","-jar","employee.jar"]
```

### Build:

```bash
docker build -t employee-backend:v1 .
```

### Run:

```bash
docker run -d --name employee-backend \
--link employee-db:mysql \
-p 8080:8080 employee-backend:v1
```

---

## **Step 3: Run Frontend (Nginx)**

```bash
docker run -d \
--name employee-frontend \
-p 80:80 \
-v /path/to/frontend:/usr/share/nginx/html \
nginx
```

---

# **2.11 Pushing Docker Image to DockerHub**

## **Step 1: Login**

```bash
docker login
```

## **Step 2: Tag image**

```bash
docker tag employee-backend:v1 yourdockerhub/employee-backend:v1
```

## **Step 3: Push**

```bash
docker push yourdockerhub/employee-backend:v1
```

---

# **2.12 Host Nginx Container on ECS with EC2**

This requires 3 main steps:

---

## **Step 1: Create ECS Cluster (EC2 Launch Type)**

AWS Console → ECS
→ Create Cluster
→ **EC2 Linux + Networking**
→ Choose instance type (t2.micro)
→ Create Cluster

---

## **Step 2: Create Task Definition**

Container:

* Image: `nginx`
* Port Mapping: 80 → 80

---

## **Step 3: Run Service**

* Create Service
* Attach Load Balancer
* Deploy

Your Nginx website will be available through the LB DNS name.

---

# **2.13 Deploy KubernetesAutoClusterAPI using Docker (Ubuntu)**

## **Step 1: Clone Source**

```bash
git clone https://github.com/xyz/KubernetesAutoClusterAPI.git
cd KubernetesAutoClusterAPI
```

## **Step 2: Build Docker image**

```bash
docker build -t k8s-auto-api:v1 .
```

## **Step 3: Run Container**

```bash
docker run -d --name auto-api -p 9000:9000 k8s-auto-api:v1
```

---

# ✔️ **End of Chapter 2 (Part 1)**

Chapter 2 is long — you still have:

**Part 2:**

* Multi-container apps
* Docker networks
* Docker volumes
* Docker Compose
* 3-tier Employee app
* More advanced topics

---
## **CHAPTER 2 – DOCKER (Highly Detailed Training Manual)**

### **Part 2 — Networks, Volumes, Multi-Container, Docker Compose, 3-Tier Employee App**

---

# **2.14 Docker Networking (Highly Detailed Explanation)**

Docker networks allow containers to communicate securely.

Docker provides 3 main network types:

| Network    | Description                                      |
| ---------- | ------------------------------------------------ |
| **bridge** | Default; containers communicate on the same host |
| **host**   | Shares host network stack                        |
| **none**   | No network                                       |

---

## **2.14.1 List all docker networks**

```bash
docker network ls
```

---

## **2.14.2 Create a custom bridge network**

Custom networks allow easy container communication without using `--link`.

```bash
docker network create dev-network
```

---

## **2.14.3 Connect containers to network**

Example for backend:

```bash
docker run -d --name backend --network dev-network backend:v1
```

Database:

```bash
docker run -d --name db --network dev-network mysql:5.7
```

Now backend can reach DB using container name:

```
mysql://db:3306
```

---

# **2.15 Docker Volumes (Persistent Storage)**

Volumes store data outside of container so data is not lost when container restarts.

---

## **2.15.1 List volumes**

```bash
docker volume ls
```

---

## **2.15.2 Create a volume**

```bash
docker volume create mydata
```

---

## **2.15.3 Use volume with MySQL**

```bash
docker run -d --name mysqldb \
-e MYSQL_ROOT_PASSWORD=root \
-e MYSQL_DATABASE=employee \
-v mydata:/var/lib/mysql \
mysql:5.7
```

This ensures database persists even if container is removed.

---

# **2.16 Docker Inspect (Inspect Container Details)**

Inspect container metadata:

```bash
docker inspect mysqldb
```

You can use it to check:
✔ IP Address
✔ Mounted volumes
✔ Ports
✔ Environment variables

---

# **2.17 Creating Multi-Container App with Custom Network**

Here you built two microservices + DB using a shared network.

---

## **Step 1: Create network**

```bash
docker network create app-network
```

---

## **Step 2: Run Database**

```bash
docker run -d --name empdb \
--network app-network \
-e MYSQL_ROOT_PASSWORD=root \
-e MYSQL_DATABASE=employee \
mysql:5.7
```

---

## **Step 3: Run Backend**

```bash
docker run -d --name empbackend \
--network app-network \
-e SPRING_DATASOURCE_URL=jdbc:mysql://empdb:3306/employee \
-p 8080:8080 \
employee-backend:v1
```

---

## **Step 4: Run Frontend**

```bash
docker run -d --name empfrontend \
--network app-network \
-p 80:80 \
-v /myfrontend:/usr/share/nginx/html \
nginx
```

---

# **2.18 Docker Compose (Very Important for Interviews)**

Instead of running 3 containers manually, you used **docker-compose**.

---

## **2.18.1 Install Docker Compose**

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/v2.2.3/docker-compose-$(uname -s)-$(uname -m)" \
-o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

---

# **2.19 Create docker-compose.yml (3-Tier Employee App)**

This is a core project from your internship.

---

### **docker-compose.yml**

```yaml
version: "3.8"

services:
  db:
    image: mysql:5.7
    container_name: empdb
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: employee
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - emp-network

  backend:
    image: employee-backend:v1
    container_name: empbackend
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://empdb:3306/employee
    ports:
      - "8080:8080"
    depends_on:
      - db
    networks:
      - emp-network

  frontend:
    image: nginx
    container_name: empfrontend
    volumes:
      - ./frontend:/usr/share/nginx/html
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - emp-network

networks:
  emp-network:

volumes:
  db_data:
```

---

## **2.19.1 Run the full stack**

```bash
docker-compose up -d
```

---

## **2.19.2 Check running containers**

```bash
docker-compose ps
```

---

## **2.19.3 Stop the application**

```bash
docker-compose down
```

---

# **2.20 Hosting a 3-Tier Employee Application on Docker (as done in training)**

### In this task you:

✔ Built backend JAR
✔ Built Docker image
✔ Created Docker network
✔ Deployed MySQL
✔ Deployed backend
✔ Deployed Nginx frontend
✔ Linked all 3 tiers

This corresponds to the classic interview question:

> “Explain how you deployed a 3-tier web application using Docker.”

You can now answer this perfectly.

---

# **2.21 Push Custom Images to DockerHub (Detailed)**

You pushed:

* Backend Image
* Frontend Image
* Student app
* TODO app
* KubernetesAutoClusterAPI

---

## **Step 1: Login to DockerHub**

```bash
docker login
```

---

## **Step 2: Tag image**

```bash
docker tag employee-backend:v1 yourhub/employee-backend:v1
```

---

## **Step 3: Push**

```bash
docker push yourhub/employee-backend:v1
```

---

# **2.22 Verify Image Pull Anywhere**

Test on another server:

```bash
docker pull yourhub/employee-backend:v1
```

---

# **2.23 Deploying Nginx on ECS with EC2 (Expanded)**

---

## **Step 1: Create ECS Cluster**

* ECS → Clusters → Create
* EC2 Launch Type
* Instance type: t2.micro
* Number of instances: 1
* Key pair for SSH

---

## **Step 2: Create Task Definition**

Container Definition:

| Field  | Value |
| ------ | ----- |
| Image  | nginx |
| Port   | 80:80 |
| Memory | 256   |
| CPU    | 256   |

---

## **Step 3: Create Service**

* Minimum tasks: 1
* Desired tasks: 1
* Attach Load Balancer

---

## **Step 4: Access Service**

Use ALB DNS name.

---

# **2.24 Deploy KubernetesAutoClusterAPI using Docker (Detailed)**

---

## **Step 1: Clone project**

```bash
git clone https://github.com/someuser/KubernetesAutoClusterAPI.git
cd KubernetesAutoClusterAPI
```

---

## **Step 2: Build image**

```bash
docker build -t autoclust-api:v1 .
```

---

## **Step 3: Run**

```bash
docker run -d --name api -p 9000:9000 autoclust-api:v1
```

---

# ✔️ **End of Chapter 2 (Complete)**

You now have the **full Docker chapter**, fully detailed, training manual style.

---
## **CHAPTER 3 – KUBERNETES (Highly Detailed Training Manual)**

### **Part 1 — Minikube, KIND, Kubeadm, Basic Concepts, Pods, Deployments, Services**

---

Kubernetes (K8s) is the **core skill** in Platform Engineering and DevOps.
This chapter is the **longest and most detailed** in your manual.

---

# **3.0 Kubernetes Overview**

Kubernetes automates:

✔ Deployment
✔ Scaling
✔ Load balancing
✔ Self-healing (restart on failure)
✔ Rolling updates
✔ Multi-container microservices

You worked with:

* Minikube
* KIND (Kubernetes in Docker)
* Kubeadm
* EKS (AWS Kubernetes Service)
* Pods
* Deployments
* ReplicaSets
* DaemonSets
* StatefulSets
* ConfigMaps
* Secrets
* HPA
* Ingress
* Blue-Green
* Canary
* A/B Deployments

---

# **3.1 Install kubectl**

Always install kubectl before any local cluster.

```bash
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

---

# **3.2 Install Minikube (Local Kubernetes)**

Minikube simulates a full K8s cluster on your laptop or VM.

---

## **Step 1: Install Minikube**

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

---

## **Step 2: Start Minikube**

```bash
minikube start --driver=docker
```

---

## **Step 3: Check cluster**

```bash
kubectl get nodes
```

---

# **3.3 Install KIND (Kubernetes in Docker)**

---

## **Step 1: Install KIND**

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x kind
sudo mv kind /usr/local/bin/
```

---

## **Step 2: Create Cluster**

```bash
kind create cluster --name devcluster
```

---

## **Step 3: Test**

```bash
kubectl get nodes
```

---

# **3.4 Install Kubernetes Using kubeadm (Production Style Cluster)**

You created a cluster using kubeadm (master + worker).

---

## **Step 1: Disable Swap**

```bash
sudo swapoff -a
```

---

## **Step 2: Install Docker**

(Already covered in Chapter 2)

---

## **Step 3: Install kubeadm, kubelet, kubectl**

```bash
sudo apt update && sudo apt install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

---

## **Step 4: Initialize Cluster (MASTER NODE)**

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

---

## **Step 5: Configure kubeconfig**

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## **Step 6: Install CNI (Calico)**

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

---

## **Step 7: JOIN WORKER NODE**

Run the command shown in init output:

```bash
kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

---

# **3.5 Creating a Cluster in AWS EKS (Highly Detailed)**

This was one of your major tasks.

---

## **Step 1: Install AWS CLI**

```bash
sudo apt install awscli -y
aws configure
```

---

## **Step 2: Install eksctl**

```bash
curl -s "https://api.github.com/repos/weaveworks/eksctl/releases/latest" \
| grep browser_download_url | grep linux | cut -d '"' -f 4 | wget -qi -
tar -xzf eksctl_*.tar.gz
sudo mv eksctl /usr/local/bin
```

---

## **Step 3: Create Cluster**

```bash
eksctl create cluster \
--name dev-eks \
--region ap-south-1 \
--nodes 2 \
--node-type t2.medium
```

---

## **Step 4: Test EKS**

```bash
kubectl get nodes
```

---

# **3.6 Kubernetes Core Concepts (Pods, ReplicaSets, Deployments)**

---

# **3.6.1 Create First Pod**

### pod.yml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```

### Apply:

```bash
kubectl apply -f pod.yml
kubectl get pods
```

---

# **3.6.2 Create a Deployment (Todo / Student / Employee)**

### deployment.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: todo
  template:
    metadata:
      labels:
        app: todo
    spec:
      containers:
        - name: todo-app
          image: yourdockerhub/todo:v1
          ports:
            - containerPort: 3000
```

### Apply:

```bash
kubectl apply -f deployment.yml
```

---

# **3.7 Kubernetes Services (ClusterIP, NodePort, LoadBalancer)**

---

## **3.7.1 ClusterIP (Internal Only)**

### service.yml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-service
spec:
  type: ClusterIP
  selector:
    app: todo
  ports:
    - port: 3000
      targetPort: 3000
```

### Apply:

```bash
kubectl apply -f service.yml
```

---

## **3.7.2 NodePort (Access from outside Node)**

```yaml
type: NodePort
ports:
  - port: 3000
    targetPort: 3000
    nodePort: 32000
```

---

## **3.7.3 LoadBalancer (EKS)**

```yaml
type: LoadBalancer
```

This automatically gives a public AWS ELB.

---

# **3.8 Namespaces**

You created separate namespaces for microservices.

---

### Create namespace

```bash
kubectl create namespace dev
```

### Apply app to namespace

```bash
kubectl apply -f deployment.yml -n dev
```

---

# **3.9 matchLabels vs matchExpressions (ReplicaSets)**

---

## **matchLabels**

```yaml
selector:
  matchLabels:
    app: todo
```

---

## **matchExpressions**

```yaml
selector:
  matchExpressions:
    - key: app
      operator: In
      values:
        - todo
        - student
```

---

# **3.10 ReplicaSet**

### replica.yml

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: todo-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: todo
  template:
    metadata:
      labels:
        app: todo
    spec:
      containers:
      - name: todo-app
        image: yourhub/todo:v1
```

---

# **3.11 DaemonSet**

Runs one pod per node (like monitoring agents).

### daemonset.yml

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      containers:
        - name: agent
          image: cadvisor/cadvisor
```

---

# **3.12 StatefulSet**

Used for DBs (MySQL, Mongo, Cassandra).

---

### stateful.yml

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: "mysql"
  replicas: 2
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:5.7
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: root
```

---

# ✔️ **End of Chapter 3 – Part 1**

---

## **CHAPTER 3 – KUBERNETES (Part 2)**

### **Advanced Kubernetes: ConfigMaps, Secrets, HPA, Deployments & Ingress**

---

# **3.13 ConfigMaps**

ConfigMaps allow you to **inject configuration data** into pods without rebuilding Docker images.

---

## **Step 1: Create ConfigMap from YAML**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: todo-config
data:
  APP_MODE: production
  DB_HOST: mysql-service
```

### Apply:

```bash
kubectl apply -f configmap.yml
```

---

## **Step 2: Use ConfigMap in Deployment**

```yaml
spec:
  containers:
    - name: todo-app
      image: yourhub/todo:v1
      envFrom:
        - configMapRef:
            name: todo-config
```

---

# **3.14 Secrets**

Secrets store **sensitive data** (passwords, API keys).

---

## **Step 1: Create Secret**

```bash
kubectl create secret generic db-secret --from-literal=password=root123
```

---

## **Step 2: Use Secret in Pod**

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

---

# **3.15 Horizontal Pod Autoscaler (HPA)**

Automatically scales pods based on CPU usage.

---

## **Step 1: Deploy an App**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stress-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: stress-app
  template:
    metadata:
      labels:
        app: stress-app
    spec:
      containers:
      - name: stress-container
        image: yourhub/stress-app
        resources:
          requests:
            cpu: 200m
          limits:
            cpu: 500m
```

---

## **Step 2: Create HPA**

```bash
kubectl autoscale deployment stress-app --cpu-percent=50 --min=1 --max=5
```

---

## **Step 3: Stress Test**

```bash
kubectl run -i --tty load-generator --image=busybox /bin/sh
# Inside shell:
while true; do wget -q -O- http://stress-app; done
```

Check scaling:

```bash
kubectl get hpa
kubectl get pods
```

---

# **3.16 Blue-Green Deployment**

Two identical environments, switch traffic between them.

---

## **Step 1: Create v1 Deployment (Blue)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: todo
      version: blue
  template:
    metadata:
      labels:
        app: todo
        version: blue
    spec:
      containers:
        - name: todo-app
          image: yourhub/todo:v1
```

---

## **Step 2: Create v2 Deployment (Green)**

```yaml
metadata:
  name: todo-green
labels:
  version: green
```

Switch traffic by updating **Ingress / Service selector** to green version.

---

# **3.17 Canary Deployment**

Release new version gradually.

---

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: todo
      version: canary
  template:
    metadata:
      labels:
        app: todo
        version: canary
    spec:
      containers:
        - name: todo-app
          image: yourhub/todo:v2
```

Update service to split traffic 80% blue, 20% canary.

---

# **3.18 A/B Deployment**

Test two different versions (A & B) for users.

* **Version A**: todo-v1
* **Version B**: todo-v2
* Traffic routing via **Ingress / Nginx** or **Istio** for advanced setups.

---

# **3.19 Ingress for Microservices**

Ingress exposes multiple services under **one IP** using host/path rules.

---

## **Step 1: Install NGINX Ingress Controller**

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/cloud/deploy.yaml
```

---

## **Step 2: Create Ingress YAML**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: microservices-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: mydevops.local
    http:
      paths:
      - path: /todo
        pathType: Prefix
        backend:
          service:
            name: todo-service
            port:
              number: 3000
      - path: /student
        pathType: Prefix
        backend:
          service:
            name: student-service
            port:
              number: 3001
      - path: /employee
        pathType: Prefix
        backend:
          service:
            name: employee-service
            port:
              number: 3002
```

---

## **Step 3: Test Access**

```bash
kubectl get ingress
curl http://<INGRESS-IP>/todo
curl http://<INGRESS-IP>/student
curl http://<INGRESS-IP>/employee
```

---

# **3.20 Wrap-Up – Kubernetes Mastery**

By now, you have:

✔ Deployed apps with **pods & deployments**
✔ Scaled apps automatically with **HPA**
✔ Configured **ConfigMaps & Secrets**
✔ Managed **stateful apps**
✔ Implemented **Blue-Green / Canary / A-B deployments**
✔ Exposed microservices using **Ingress**
✔ Deployed in **Minikube, KIND, kubeadm, EKS**

You are now ready to integrate **Jenkins pipelines, Docker images, and ArgoCD** from Chapter 4.

---
## **CHAPTER 4 – JENKINS & CI/CD PIPELINES (WITH DOCKER + KUBERNETES)**

---

# **4.1 Introduction to Jenkins**

Jenkins is an **open-source automation server** used for **continuous integration (CI) and continuous delivery/deployment (CD)**.

**Key Concepts:**

* **Job/Pipeline**: Automates building, testing, deploying code.
* **Agent/Node**: Machine that runs jobs.
* **Webhook**: Trigger builds automatically from GitHub/GitLab/Gitea.
* **Plugins**: Extend Jenkins features (Docker, Maven, Kubernetes, Git).

---

# **4.2 Installing Jenkins on Ubuntu**

```bash
# Update system
sudo apt update
sudo apt install openjdk-11-jdk -y

# Add Jenkins repo
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian binary/ > /etc/apt/sources.list.d/jenkins.list'

# Install Jenkins
sudo apt update
sudo apt install jenkins -y

# Start and enable Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Check status
sudo systemctl status jenkins
```

Access Jenkins via: `http://<server-ip>:8080`

---

# **4.3 Configuring Jenkins**

1. Unlock Jenkins using password from:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

2. Install suggested plugins.
3. Create **admin user**.
4. Configure global tools:

   * JDK
   * Maven
   * Git
   * Docker (if required)

---

# **4.4 Jenkins Pipeline Concepts**

* **Pipeline**: Script defining **build, test, deploy**.
* **Declarative Pipeline Syntax**:

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Deploy') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yml'
            }
        }
    }
}
```

---

# **4.5 Connecting Jenkins to Git Repositories**

* **Using SSH Key**

  1. Generate SSH key:

     ```bash
     ssh-keygen -t rsa -b 4096 -C "jenkins@server"
     ```
  2. Add public key to GitHub/GitLab/Gitea.
  3. Configure Jenkins credentials.

* **Using Personal Access Token (PAT)**

  1. Generate PAT in GitHub/GitLab.
  2. Add it in Jenkins → Credentials → Username/Token.

---

# **4.6 Building Docker Images in Jenkins**

1. **Dockerfile Example:**

```dockerfile
FROM openjdk:11
WORKDIR /app
COPY target/student.jar student.jar
CMD ["java", "-jar", "student.jar"]
```

2. **Pipeline to Build Docker Image & Push**

```groovy
pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t yourhub/student:latest .'
            }
        }
        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh 'docker push yourhub/student:latest'
                }
            }
        }
    }
}
```

---

# **4.7 Deploying Docker Containers via Jenkins**

```groovy
stage('Deploy to Kubernetes') {
    steps {
        sh 'kubectl apply -f k8s/student-deployment.yml'
    }
}
```

---

# **4.8 Triggering Jenkins Build via Webhook**

1. Go to **GitHub/GitLab/Gitea Repository → Webhook**.
2. Set **Jenkins URL**:

```
http://<jenkins-ip>:8080/github-webhook/
```

3. Select events (Push/PR merge).
4. Jenkins will automatically trigger pipeline on every commit.

---

# **4.9 Multi-Service CI/CD Pipeline**

* **Student Microservice (Maven)**
* **Kubernetes ClusterAPI (.NET)**
* **Employee App (Node.js/NPM)**

**Pipeline Structure:**

1. Pull source code.
2. Build artifact (Maven / NPM / .NET).
3. Build Docker image.
4. Push image to DockerHub.
5. Deploy on Kubernetes.

---

# **4.10 Jenkins + AWS ECS Fargate Deployment**

1. Install **AWS CLI** on Jenkins server.
2. Configure AWS credentials.
3. Jenkins pipeline steps:

```groovy
stage('Deploy to ECS') {
    steps {
        sh 'aws ecs update-service --cluster devops-cluster --service student-service --force-new-deployment'
    }
}
```

---

# **4.11 Integrating Jenkins with ArgoCD**

* ArgoCD deploys apps from Git repositories to Kubernetes.
* Jenkins triggers commit → ArgoCD deploys automatically.

---

# **4.12 Maintaining Artifacts in S3**

1. Store build artifacts in **AWS S3**.

```groovy
sh 'aws s3 cp target/student.jar s3://devops-artifacts/student.jar'
```

2. Later download and deploy on webserver:

```groovy
sh 'aws s3 cp s3://devops-artifacts/student.jar ./student.jar'
sh 'java -jar student.jar'
```

---

# ✅ **Chapter 4 Summary**

By completing this chapter, you have learned:

* Jenkins installation and setup
* Git integration (SSH & PAT)
* CI/CD pipeline for Maven, NPM, .NET apps
* Docker image build & push to DockerHub
* Kubernetes deployment via Jenkins
* Webhook triggering & ArgoCD integration
* Artifact management using S3
* AWS ECS Fargate deployment

---
## **CHAPTER 5 – MONITORING & LOGGING (PROMETHEUS, GRAFANA, ZABBIX, ALERT MANAGER)**

---

# **5.1 Introduction to Monitoring in DevOps**

Monitoring is critical in DevOps to ensure:

* Applications and infrastructure are **healthy**
* **Performance metrics** are tracked
* **Proactive alerts** are generated before downtime
* **Logs** are captured for debugging

**Key Tools Covered:**

| Tool         | Purpose                       |
| ------------ | ----------------------------- |
| Prometheus   | Metrics collection & alerting |
| Grafana      | Visualization of metrics      |
| Alertmanager | Alerts via email/Slack/Teams  |
| Zabbix       | Infrastructure monitoring     |

---

# **5.2 Prometheus**

Prometheus is a **time-series database** used for monitoring and alerting.

---

## **Step 1: Install Prometheus (Ubuntu)**

```bash
# Create prometheus user
sudo useradd --no-create-home --shell /bin/false prometheus

# Download Prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.49.0/prometheus-2.49.0.linux-amd64.tar.gz
tar xvf prometheus-2.49.0.linux-amd64.tar.gz
cd prometheus-2.49.0.linux-amd64

# Move binaries
sudo mv prometheus /usr/local/bin/
sudo mv promtool /usr/local/bin/

# Create directories for config and data
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus

# Copy config file
sudo cp prometheus.yml /etc/prometheus/
```

---

## **Step 2: Prometheus Config Example**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
```

---

## **Step 3: Run Prometheus**

```bash
prometheus --config.file=/etc/prometheus/prometheus.yml
```

Access via: `http://<server-ip>:9090`

---

# **5.3 Node Exporter**

Used to **collect system-level metrics** like CPU, memory, disk.

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xvf node_exporter-1.6.1.linux-amd64.tar.gz
cd node_exporter-1.6.1.linux-amd64
./node_exporter
```

Prometheus will scrape metrics at `localhost:9100`.

---

# **5.4 Grafana**

Grafana is used to **visualize metrics** from Prometheus.

---

## **Step 1: Install Grafana**

```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
sudo apt-get update
sudo apt-get install grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Access via: `http://<server-ip>:3000`
Default login: `admin/admin`

---

## **Step 2: Add Prometheus as Data Source**

1. Login to Grafana → Configuration → Data Sources → Add Prometheus
2. URL: `http://localhost:9090`
3. Save & Test

---

## **Step 3: Create Dashboards**

* CPU Usage
* Memory Usage
* Disk I/O
* Application metrics (Pods, Services, Deployments)

Grafana can visualize **multi-service Kubernetes monitoring**.

---

# **5.5 Alertmanager**

Alertmanager works with Prometheus to **send alerts** via email, Slack, or Teams.

---

## **Step 1: Install Alertmanager**

```bash
wget https://github.com/prometheus/alertmanager/releases/download/v0.27.0/alertmanager-0.27.0.linux-amd64.tar.gz
tar xvf alertmanager-0.27.0.linux-amd64.tar.gz
cd alertmanager-0.27.0.linux-amd64
./alertmanager --config.file=alertmanager.yml
```

---

## **Step 2: Alertmanager Config Example**

```yaml
global:
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'alert@devops.com'
  smtp_auth_username: 'alert@devops.com'
  smtp_auth_password: 'yourpassword'

route:
  receiver: 'email-alert'

receivers:
- name: 'email-alert'
  email_configs:
  - to: 'youremail@example.com'
```

* Prometheus sends alerts based on conditions:

```yaml
groups:
- name: cpu_alerts
  rules:
  - alert: HighCPU
    expr: node_cpu_seconds_total > 80
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "CPU usage is above 80%"
```

---

# **5.6 Zabbix**

Zabbix is **enterprise-grade monitoring** for servers, VMs, and network devices.

---

## **Step 1: Install Zabbix Server**

```bash
sudo apt update
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-agent -y
```

---

## **Step 2: Configure Database**

1. Create MySQL DB:

```sql
create database zabbix character set utf8 collate utf8_bin;
create user 'zabbix'@'localhost' identified by 'password';
grant all privileges on zabbix.* to 'zabbix'@'localhost';
flush privileges;
```

2. Import schema:

```bash
zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix
```

---

## **Step 3: Start Zabbix Server**

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent
```

* Access Zabbix via `http://<server-ip>/zabbix`

---

# **5.7 Alerts and Notifications**

* Prometheus + Alertmanager → Email/Slack alert
* Grafana → Dashboard + Alerts
* Zabbix → Agent/Server monitoring, thresholds, notifications

---

# ✅ **Chapter 5 Summary**

By completing this chapter, you have:

* Configured **Prometheus** for metrics collection
* Set up **Grafana dashboards** for visualization
* Configured **Alertmanager** for automatic alerts
* Installed **Zabbix** for server & network monitoring
* Learned to **monitor Kubernetes clusters and Docker containers**
* Integrated alerts for proactive incident management

---
## **CHAPTER 6 – INFRASTRUCTURE AS CODE (TERRAFORM)**

---

# **6.1 Introduction to Terraform**

Terraform is an **open-source Infrastructure as Code (IaC) tool** that allows you to **provision and manage cloud infrastructure** using declarative configuration files.

**Key Concepts:**

* **Provider**: Cloud platform (AWS, Azure, GCP)
* **Resource**: Single component (EC2, S3, Security Group)
* **Module**: Reusable infrastructure block
* **State file (.tfstate)**: Tracks deployed infrastructure
* **Provisioners**: Run scripts on resources (local or remote)

---

# **6.2 Installing Terraform (Ubuntu)**

```bash
# Download latest Terraform
wget https://releases.hashicorp.com/terraform/1.7.0/terraform_1.7.0_linux_amd64.zip

# Unzip and move binary
unzip terraform_1.7.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify installation
terraform version
```

---

# **6.3 Terraform Workflow**

1. **Write Configuration** – `.tf` files
2. **Initialize Terraform** – `terraform init`
3. **Plan Deployment** – `terraform plan`
4. **Apply Deployment** – `terraform apply`
5. **Destroy Resources** – `terraform destroy`

---

# **6.4 Terraform Configuration Example – AWS EC2**

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "devops_ec2" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "DevOps-EC2"
  }
}
```

**Steps:**

```bash
terraform init        # Initialize Terraform
terraform plan        # Preview changes
terraform apply       # Deploy EC2
terraform destroy     # Delete EC2
```

---

# **6.5 Using Variables in Terraform**

```hcl
variable "instance_type" {
  default = "t2.micro"
}

resource "aws_instance" "devops_ec2" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = var.instance_type
}
```

---

# **6.6 Remote Backend with S3 and State Locking**

**Storing `.tfstate` in S3** ensures **team collaboration and state locking** using DynamoDB.

```hcl
terraform {
  backend "s3" {
    bucket         = "devops-terraform-state"
    key            = "terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```

---

# **6.7 Provisioners**

**1. Local Exec Provisioner**

```hcl
resource "null_resource" "local_exec_example" {
  provisioner "local-exec" {
    command = "echo Hello from Terraform"
  }
}
```

**2. Remote Exec Provisioner**

```hcl
resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx"
    ]

    connection {
      type        = "ssh"
      user        = "ubuntu"
      private_key = file("~/.ssh/id_rsa")
      host        = self.public_ip
    }
  }
}
```

---

# **6.8 Creating S3 Bucket via Terraform**

```hcl
resource "aws_s3_bucket" "terraform_bucket" {
  bucket = "devops-terraform-bucket"
  acl    = "private"

  versioning {
    enabled = true
  }

  tags = {
    Name        = "TerraformBucket"
    Environment = "DevOps"
  }
}
```

---

# **6.9 Creating Security Group and Attaching to EC2**

```hcl
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow HTTP and SSH"
  vpc_id      = "vpc-xxxxxxxx"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

# **6.10 Creating Oracle DB via Terraform**

```hcl
resource "aws_db_instance" "oracle_db" {
  allocated_storage    = 20
  engine               = "oracle-se2"
  engine_version       = "19.0.0.0.ru-2021-07.rur-2021-07.r1"
  instance_class       = "db.t2.micro"
  name                 = "studentdb"
  username             = "admin"
  password             = "password123"
  parameter_group_name = "default.oracle-se2-19"
}
```

---

# **6.11 Deploying a Static Website via Terraform**

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  key_name      = "devops-key"

  user_data = <<-EOF
              #!/bin/bash
              sudo apt update
              sudo apt install -y nginx
              echo "Welcome to DevOps Internship" > /var/www/html/index.html
              EOF

  tags = {
    Name = "WebServer"
  }
}
```

---

# ✅ **Chapter 6 Summary**

By completing this chapter, you can now:

* Write Terraform configuration files for **EC2, S3, Security Groups, and Databases**
* Use **variables** for reusable infrastructure
* Store state files in **remote S3 backend with locking**
* Use **local and remote provisioners** for automation
* Deploy **static websites** and **Oracle DB instances** using Terraform
* Manage infrastructure **as code**, enabling reproducibility and team collaboration

---
## **CHAPTER 7 – ADVANCED KUBERNETES DEPLOYMENT STRATEGIES (BLUE-GREEN, CANARY, A/B TESTING, HPA)**

---

# **7.1 Introduction**

In modern DevOps, Kubernetes is not just for deploying applications but also for **managing deployment strategies** to minimize downtime, ensure zero-risk updates, and optimize resource utilization.

Key concepts covered in this chapter:

| Strategy                        | Purpose                                                             |
| ------------------------------- | ------------------------------------------------------------------- |
| Blue-Green Deployment           | Zero-downtime release by switching traffic between two environments |
| Canary Deployment               | Gradual rollout to a subset of users to test new versions           |
| A/B Deployment                  | Serving two versions of an app to different users for testing       |
| Horizontal Pod Autoscaler (HPA) | Automatically scales pods based on CPU/Memory usage                 |

---

# **7.2 Blue-Green Deployment**

**Concept:** Maintain two environments: **Blue** (current version) and **Green** (new version). Switch traffic from Blue → Green when the new version is stable.

---

## **Step 1: Create Blue Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-blue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: todo
      version: blue
  template:
    metadata:
      labels:
        app: todo
        version: blue
    spec:
      containers:
      - name: todo
        image: myrepo/todo:v1
        ports:
        - containerPort: 8080
```

---

## **Step 2: Create Green Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-green
spec:
  replicas: 2
  selector:
    matchLabels:
      app: todo
      version: green
  template:
    metadata:
      labels:
        app: todo
        version: green
    spec:
      containers:
      - name: todo
        image: myrepo/todo:v2
        ports:
        - containerPort: 8080
```

---

## **Step 3: Switch Traffic via Service**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-service
spec:
  selector:
    app: todo
    version: green   # Switch from blue → green
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: LoadBalancer
```

* Now all traffic goes to **green deployment**.
* Blue can be removed after verifying stability.

---

# **7.3 Canary Deployment**

**Concept:** Release new version to **small subset of users** first to validate stability before full rollout.

---

## **Step 1: Base Deployment (V1)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: student-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: student
      version: v1
  template:
    metadata:
      labels:
        app: student
        version: v1
    spec:
      containers:
      - name: student
        image: myrepo/student:v1
        ports:
        - containerPort: 8080
```

---

## **Step 2: Canary Deployment (V2)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: student-app-canary
spec:
  replicas: 1   # Only 1 pod for testing
  selector:
    matchLabels:
      app: student
      version: v2
  template:
    metadata:
      labels:
        app: student
        version: v2
    spec:
      containers:
      - name: student
        image: myrepo/student:v2
        ports:
        - containerPort: 8080
```

---

## **Step 3: Update Service**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: student-service
spec:
  selector:
    app: student
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

* Kubernetes routes traffic **proportionally**.
* Monitor Canary pod, then scale up gradually.

---

# **7.4 A/B Deployment**

**Concept:** Serve **two versions simultaneously** to different users. Useful for testing features or UI changes.

* Use **Ingress rules** or **header-based routing**:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ab-ingress
spec:
  rules:
  - host: student.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: student-v1-service
            port:
              number: 80
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: student-v2-service
            port:
              number: 80
```

* Users accessing `/v1` see version 1, `/v2` see version 2.

---

# **7.5 Horizontal Pod Autoscaler (HPA)**

HPA **automatically scales pods** based on CPU or custom metrics.

---

## **Step 1: Create Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: employee
  template:
    metadata:
      labels:
        app: employee
    spec:
      containers:
      - name: employee
        image: myrepo/employee:v1
        resources:
          requests:
            cpu: 100m
          limits:
            cpu: 500m
        ports:
        - containerPort: 8080
```

---

## **Step 2: Enable Metrics Server**

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

---

## **Step 3: Create HPA**

```bash
kubectl autoscale deployment employee-app --cpu-percent=50 --min=1 --max=5
```

* HPA automatically **scales pods** when CPU > 50%.

---

# **7.6 Summary of Chapter 7**

After completing this chapter, you are capable of:

* Performing **Blue-Green Deployment** for zero downtime releases
* Implementing **Canary Deployment** to gradually release features
* Conducting **A/B Testing** via Ingress routing
* Configuring **Horizontal Pod Autoscaler (HPA)** to handle dynamic loads
* Scaling **microservices dynamically in Kubernetes clusters**

---
## **CHAPTER 8 – CI/CD WITH JENKINS & ARGOCd**

---

# **8.1 Introduction**

Continuous Integration and Continuous Deployment (CI/CD) are core principles of DevOps. This chapter covers **setting up Jenkins pipelines** for automated build, test, and deployment of microservices, as well as **ArgoCD** for GitOps-style Kubernetes deployments.

**Key Concepts:**

| Tool             | Purpose                                         |
| ---------------- | ----------------------------------------------- |
| Jenkins          | Automates build, test, and deployment pipelines |
| Maven/NPM/Dotnet | Build artifacts for Java, Node.js, .NET         |
| Webhooks         | Trigger pipelines automatically on code changes |
| ArgoCD           | GitOps-based deployment for Kubernetes clusters |
| DockerHub        | Repository to store container images            |
| AWS ECS Fargate  | Run containers serverlessly                     |

---

# **8.2 Installing Jenkins on Ubuntu**

```bash
# Update system
sudo apt update
sudo apt install openjdk-11-jdk -y

# Add Jenkins repository
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

# Install Jenkins
sudo apt update
sudo apt install jenkins -y

# Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Access Jenkins on browser: http://<server-ip>:8080
```

---

# **8.3 Jenkins Pipeline Setup**

**Step 1: Create Jenkins Job**

* Choose **Pipeline**
* Configure **Git Repository URL** (GitHub/GitLab/Gitea)
* Add **credentials** (SSH key or PAT)

**Step 2: Define Pipeline (Declarative)**

```groovy
pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'git@github.com:username/student-app.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'  // For Java
                // sh 'dotnet publish'   // For .NET
                // sh 'npm install && npm run build' // For Node.js
            }
        }
        stage('Docker Build & Push') {
            steps {
                sh 'docker build -t username/student-app:latest .'
                sh 'docker push username/student-app:latest'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yaml'
            }
        }
    }
}
```

---

# **8.4 Triggering Jenkins via Webhook**

1. Go to **GitHub/GitLab/Gitea Repository → Settings → Webhooks**
2. Enter Jenkins URL:

   ```
   http://<jenkins-server>:8080/github-webhook/
   ```
3. Select **Push Events**

Now Jenkins pipeline runs automatically whenever code is pushed.

---

# **8.5 Artifact Management**

* Build artifacts are stored in **target/** (Maven), **publish/** (.NET), **build/** (Node.js)
* Artifacts can be stored in **S3** and deployed later:

```bash
aws s3 cp target/student-app.jar s3://devops-artifacts/student-app.jar
```

* Deploy artifact on webserver:

```bash
aws s3 cp s3://devops-artifacts/student-app.jar .
java -jar student-app.jar
```

---

# **8.6 Deploying to AWS ECS Fargate**

```groovy
stage('Deploy to ECS Fargate') {
    steps {
        sh '''
        aws ecs update-service \
        --cluster devops-cluster \
        --service student-service \
        --force-new-deployment
        '''
    }
}
```

---

# **8.7 Integrating SonarQube**

1. Install SonarQube plugin in Jenkins
2. Add **SonarQube server credentials**
3. Add SonarQube scan stage in Jenkins pipeline:

```groovy
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube') {
            sh 'mvn sonar:sonar'
        }
    }
}
```

* Checks code quality and vulnerabilities automatically.

---

# **8.8 Deploying with ArgoCD (GitOps)**

**Step 1: Install ArgoCD**

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Step 2: Access ArgoCD UI**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

* Login default credentials:

  ```
  username: admin
  password: <initial password from secret>
  ```

**Step 3: Create Application**

```bash
argocd app create student-app \
--repo https://github.com/username/student-app.git \
--path k8s \
--dest-server https://kubernetes.default.svc \
--dest-namespace default
```

**Step 4: Sync Application**

```bash
argocd app sync student-app
```

* ArgoCD will **automatically deploy changes** when new commits are pushed to Git.

---

# **8.9 Summary of Chapter 8**

By completing this chapter, you can:

* Set up **Jenkins CI/CD pipelines** for Java, Node.js, and .NET applications
* Automate **build, test, and deployment processes**
* Trigger pipelines with **webhooks**
* Store artifacts in **S3 and deploy to servers**
* Deploy applications to **Kubernetes and AWS ECS Fargate**
* Integrate **SonarQube for code quality**
* Use **ArgoCD for GitOps-style deployments**

---
## **CHAPTER 9 – MONITORING & LOGGING WITH PROMETHEUS, GRAFANA, AND ZABBIX**

---

# **9.1 Introduction**

Monitoring and alerting are critical in DevOps to ensure **high availability, performance, and reliability** of applications and infrastructure. This chapter covers **Prometheus, Grafana, and Zabbix**, including configuration, dashboards, and alerting.

**Key Concepts:**

| Tool         | Purpose                                                         |
| ------------ | --------------------------------------------------------------- |
| Prometheus   | Time-series database and monitoring tool                        |
| Grafana      | Visualizing metrics from Prometheus and other sources           |
| Alertmanager | Sends notifications based on Prometheus alerts                  |
| Zabbix       | Infrastructure monitoring for servers, VMs, and network devices |

---

# **9.2 Installing Prometheus**

```bash
# Create prometheus user
sudo useradd --no-create-home --shell /bin/false prometheus

# Download Prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.46.0/prometheus-2.46.0.linux-amd64.tar.gz
tar xvfz prometheus-*.tar.gz
cd prometheus-*

# Move binaries
sudo mv prometheus /usr/local/bin/
sudo mv promtool /usr/local/bin/

# Create directories
sudo mkdir /etc/prometheus /var/lib/prometheus
sudo mv prometheus.yml /etc/prometheus/
sudo mv consoles /etc/prometheus/
sudo mv console_libraries /etc/prometheus/
```

**Prometheus Service:**

```bash
sudo nano /etc/systemd/system/prometheus.service

# Paste the following:
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file /etc/prometheus/prometheus.yml \
  --storage.tsdb.path /var/lib/prometheus/ \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

* Access Prometheus UI: `http://<server-ip>:9090`

---

# **9.3 Installing Grafana**

```bash
# Add Grafana repo and install
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
sudo apt-get update
sudo apt-get install grafana -y

# Start Grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

* Access Grafana UI: `http://<server-ip>:3000`
* Default credentials: `admin/admin`

**Connect Grafana to Prometheus:**

1. Go to **Configuration → Data Sources → Add Prometheus**
2. URL: `http://localhost:9090`
3. Click **Save & Test**

---

# **9.4 Creating Grafana Dashboards**

* Pre-built dashboards available from **Grafana.com**
* Example metrics to monitor:

  * CPU, Memory, Disk usage
  * Application response times
  * Kubernetes pods and nodes metrics
* Create **Panels** for visualization like Graph, Gauge, Table, and Heatmap

---

# **9.5 Prometheus Alertmanager**

**Step 1: Install Alertmanager**

```bash
wget https://github.com/prometheus/alertmanager/releases/download/v0.31.2/alertmanager-0.31.2.linux-amd64.tar.gz
tar xvfz alertmanager*.tar.gz
sudo mv alertmanager /usr/local/bin/
sudo mv amtool /usr/local/bin/
```

**Step 2: Configure Alerts**

`alertmanager.yml`:

```yaml
global:
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'alert@example.com'
  smtp_auth_username: 'your_email@gmail.com'
  smtp_auth_password: 'your_password'

route:
  receiver: 'email'

receivers:
- name: 'email'
  email_configs:
  - to: 'devops-team@example.com'
```

**Step 3: Link Prometheus with Alertmanager**

```yaml
# prometheus.yml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - 'localhost:9093'
```

**Step 4: Reload Prometheus**

```bash
sudo systemctl restart prometheus
sudo systemctl start alertmanager
```

* Alerts will now be sent via **email** whenever metrics cross thresholds.

---

# **9.6 Installing Zabbix**

```bash
# Install Zabbix repository
wget https://repo.zabbix.com/zabbix/6.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.4-1+ubuntu20.04_all.deb
sudo dpkg -i zabbix-release_6.4-1+ubuntu20.04_all.deb
sudo apt update

# Install Zabbix server, frontend, and agent
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-agent -y
```

**Start Zabbix Services**

```bash
sudo systemctl start zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

* Access Zabbix UI: `http://<server-ip>/zabbix`
* Configure hosts, templates, and triggers for monitoring servers and applications.

---

# **9.7 Full-Stack Monitoring Example**

1. **Kubernetes Metrics** → Prometheus
2. **Visualization** → Grafana dashboards
3. **Alerts** → Alertmanager (Email/Slack)
4. **Infrastructure & Network** → Zabbix
5. **Microservice Status** → Grafana panels integrated with Prometheus

* With this setup, a **DevOps engineer can detect failures early, analyze metrics, and take corrective actions automatically.**

---

# **9.8 Summary of Chapter 9**

By completing this chapter, you can:

* Install and configure **Prometheus and Grafana**
* Create **custom dashboards** and monitor Kubernetes workloads
* Set up **Alertmanager** to notify DevOps teams proactively
* Deploy **Zabbix** for server and infrastructure monitoring
* Implement **end-to-end monitoring** for microservices and infrastructure

---
## **CHAPTER 10 – INFRASTRUCTURE AS CODE WITH TERRAFORM**

---

# **10.1 Introduction**

Infrastructure as Code (IaC) allows DevOps engineers to **provision and manage infrastructure programmatically**. Terraform is a popular tool for IaC, enabling **version-controlled, reproducible, and automated deployments**.

**Key Concepts:**

| Concept        | Description                                                                     |
| -------------- | ------------------------------------------------------------------------------- |
| Terraform      | Open-source IaC tool for provisioning cloud and on-prem resources               |
| Provider       | The cloud or service you manage (AWS, Azure, GCP, Oracle)                       |
| Resource       | An infrastructure object (EC2, S3, Security Group, etc.)                        |
| Variables      | Parameterize Terraform configurations                                           |
| Remote Backend | Store Terraform state remotely (S3, GCS, Azure Blob)                            |
| Provisioners   | Scripts that run on the resource after creation (local-exec, remote-exec, file) |

---

# **10.2 Installing Terraform**

```bash
# Download Terraform
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify installation
terraform version
```

---

# **10.3 Configuring Terraform AWS Provider**

```hcl
# provider.tf
provider "aws" {
  region  = "us-east-1"
  profile = "default"
}
```

* Make sure **AWS CLI is configured** with access key and secret:

```bash
aws configure
```

---

# **10.4 Terraform Basics**

1. **Initialize Terraform**

```bash
terraform init
```

2. **Plan Infrastructure**

```bash
terraform plan
```

3. **Apply Infrastructure**

```bash
terraform apply
```

4. **Destroy Infrastructure**

```bash
terraform destroy
```

---

# **10.5 Using Variables**

```hcl
# variables.tf
variable "instance_type" {
  description = "EC2 instance type"
  default     = "t2.micro"
}

variable "ami_id" {
  description = "AMI ID for EC2"
}

# main.tf
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
  tags = {
    Name = "web-instance"
  }
}
```

* Pass variables via CLI:

```bash
terraform apply -var "ami_id=ami-0c94855ba95c71c99"
```

---

# **10.6 Remote Backend & State Locking**

* Store **.tfstate** files remotely in S3 with **DynamoDB** for state locking:

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "terraform-state-bucket"
    key            = "devops/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

* Initialize backend:

```bash
terraform init
```

---

# **10.7 Provisioning AWS Resources**

**Step 1: EC2 Instance**

```hcl
resource "aws_instance" "webserver" {
  ami           = "ami-0c94855ba95c71c99"
  instance_type = "t2.micro"
  tags = {
    Name = "TerraformWebServer"
  }

  provisioner "remote-exec" {
    inline = [
      "sudo apt update",
      "sudo apt install -y nginx",
      "sudo systemctl start nginx"
    ]
  }
}
```

**Step 2: S3 Bucket**

```hcl
resource "aws_s3_bucket" "artifact_bucket" {
  bucket = "devops-artifacts-bucket"
  acl    = "private"
}
```

**Step 3: Security Group**

```hcl
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow HTTP and SSH"
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

# **10.8 Using Provisioners**

1. **File Provisioner** – Upload local files to remote server:

```hcl
provisioner "file" {
  source      = "index.html"
  destination = "/var/www/html/index.html"
}
```

2. **Local Exec Provisioner** – Execute command locally after resource creation:

```hcl
provisioner "local-exec" {
  command = "echo ${aws_instance.webserver.public_ip} > ip.txt"
}
```

3. **Remote Exec Provisioner** – Execute command on the resource:

```hcl
provisioner "remote-exec" {
  inline = [
    "sudo systemctl restart nginx"
  ]
}
```

---

# **10.9 Creating Oracle Database using Terraform**

```hcl
resource "oci_database_db_system" "db_system" {
  compartment_id  = var.compartment_id
  availability_domain = var.ad
  shape           = "VM.Standard2.1"
  subnet_id       = var.subnet_id
  display_name    = "oracle-db"
  database {
    db_name   = "STUDENTDB"
    admin_password = var.db_password
  }
}
```

* Terraform can provision **RDS, MySQL, PostgreSQL, Oracle** databases automatically.

---

# **10.10 Deploy Static Website via Terraform**

```hcl
resource "aws_s3_bucket" "static_website" {
  bucket = "my-static-website-bucket"
  acl    = "public-read"

  website {
    index_document = "index.html"
    error_document = "error.html"
  }
}

resource "aws_s3_bucket_object" "index" {
  bucket = aws_s3_bucket.static_website.bucket
  key    = "index.html"
  source = "index.html"
  acl    = "public-read"
}
```

* Access website: `http://<bucket-name>.s3-website-<region>.amazonaws.com`

---

# **10.11 Summary of Chapter 10**

By completing this chapter, you can:

* Install and configure **Terraform** for AWS
* Use **variables and remote backend** for reusable and safe state management
* Provision **EC2, S3, Security Groups, RDS/Oracle DB**
* Automate infrastructure configuration with **provisioners**
* Deploy **static websites** and manage cloud infrastructure efficiently

---
## **CHAPTER 11 – ADVANCED DEPLOYMENT STRATEGIES: BLUE-GREEN, CANARY, AND A/B TESTING**

---

# **11.1 Introduction**

In real-world DevOps, deploying applications safely without downtime is crucial. **Advanced deployment strategies** ensure **zero downtime, gradual rollout, and quick rollback** if issues occur.

**Key Deployment Strategies:**

| Strategy    | Description                                                                                         |
| ----------- | --------------------------------------------------------------------------------------------------- |
| Blue-Green  | Two identical environments (Blue & Green). Traffic switches to new version instantly after testing. |
| Canary      | Gradual rollout to a small subset of users before full release.                                     |
| A/B Testing | Deploy multiple versions to test features with different user groups.                               |

---

# **11.2 Blue-Green Deployment**

**Concept:**

* **Blue** = current production
* **Green** = new version deployment
* After testing, switch traffic from **Blue → Green**.

**Step-by-Step in Kubernetes:**

1. Deploy Blue version:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: employee
      version: blue
  template:
    metadata:
      labels:
        app: employee
        version: blue
    spec:
      containers:
      - name: employee
        image: employee:v1
        ports:
        - containerPort: 80
```

2. Deploy Green version:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: employee
      version: green
  template:
    metadata:
      labels:
        app: employee
        version: green
    spec:
      containers:
      - name: employee
        image: employee:v2
        ports:
        - containerPort: 80
```

3. Switch traffic using **Service selector**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: employee-service
spec:
  selector:
    app: employee
    version: green   # switch from blue → green
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: LoadBalancer
```

---

# **11.3 Canary Deployment**

**Concept:** Gradually roll out new version to a subset of users.

**Step-by-Step in Kubernetes:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-canary
spec:
  replicas: 1   # start with small fraction
  selector:
    matchLabels:
      app: employee
      version: canary
  template:
    metadata:
      labels:
        app: employee
        version: canary
    spec:
      containers:
      - name: employee
        image: employee:v2
        ports:
        - containerPort: 80
```

* Monitor metrics via **Prometheus/Grafana**
* If successful, increase replicas gradually until 100% rollout.

---

# **11.4 A/B Deployment (Testing)**

**Concept:** Deploy two versions to compare performance or user response.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-a
spec:
  replicas: 2
  selector:
    matchLabels:
      app: employee
      version: a
  template:
    metadata:
      labels:
        app: employee
        version: a
    spec:
      containers:
      - name: employee
        image: employee:feature-a
        ports:
        - containerPort: 80

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: employee-b
spec:
  replicas: 2
  selector:
    matchLabels:
      app: employee
      version: b
  template:
    metadata:
      labels:
        app: employee
        version: b
    spec:
      containers:
      - name: employee
        image: employee:feature-b
        ports:
        - containerPort: 80
```

* Use **Ingress rules or load balancer weights** to route traffic 50:50 between versions A and B.
* Collect analytics to decide which version performs better.

---

# **11.5 Implementing Deployments with Jenkins Pipeline**

**Blue-Green Example:**

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t employee:v2 .'
      }
    }
    stage('Push') {
      steps {
        sh 'docker push employee:v2'
      }
    }
    stage('Deploy Green') {
      steps {
        sh 'kubectl apply -f deployment-green.yml'
      }
    }
    stage('Switch Traffic') {
      steps {
        sh 'kubectl apply -f service-switch.yml'
      }
    }
  }
}
```

* Canary and A/B deployments can also be automated via **Jenkins pipelines** combined with **kubectl** or **Helm charts**.

---

# **11.6 Summary of Chapter 11**

By completing this chapter, you can:

* Implement **Blue-Green, Canary, and A/B deployments** on Kubernetes
* Gradually release new versions safely
* Automate deployments via **Jenkins pipelines**
* Monitor deployments with **Prometheus, Grafana, and Alerts**
* Minimize downtime and improve release reliability

---
## **CHAPTER 12 – CI/CD INTEGRATION WITH JENKINS, GITHUB/GITLAB, AND ARGOCD**

---

# **12.1 Introduction**

CI/CD (Continuous Integration and Continuous Deployment) is a **core DevOps practice** that automates **code integration, testing, and deployment**. This chapter focuses on integrating **Jenkins**, **GitHub/GitLab**, and **ArgoCD** for **fully automated microservices deployment pipelines**.

**Key Concepts:**

| Term          | Description                                                                        |
| ------------- | ---------------------------------------------------------------------------------- |
| CI            | Continuous Integration – automatically build and test code changes.                |
| CD            | Continuous Deployment – automatically deploy tested code to production or staging. |
| Jenkins       | Automation server for building and deploying pipelines.                            |
| GitHub/GitLab | Source code repository for version control.                                        |
| Webhook       | Event triggers from GitHub/GitLab to Jenkins.                                      |
| ArgoCD        | GitOps tool for automated Kubernetes deployment.                                   |

---

# **12.2 Setting Up Jenkins for CI/CD**

1. **Install Jenkins on Ubuntu:**

```bash
sudo apt update
sudo apt install openjdk-11-jdk -y
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

2. **Access Jenkins Web UI:**
   `http://<server-ip>:8080`

3. **Install Required Plugins:**

* Git Plugin
* Pipeline Plugin
* Docker Pipeline
* Kubernetes Plugin

---

# **12.3 Integrating GitHub/GitLab with Jenkins**

1. **Generate SSH Key on Jenkins Server:**

```bash
ssh-keygen -t rsa -b 4096 -C "jenkins@company.com"
cat ~/.ssh/id_rsa.pub
```

2. **Add SSH Key to GitHub/GitLab Repo**

* Settings → Deploy Keys → Add Key

3. **Create Webhook in Repo:**

* Trigger Jenkins job on **push** or **merge request**

---

# **12.4 Jenkins Pipeline for Microservices**

**Example: Student Microservice (Java + Maven)**

```groovy
pipeline {
    agent any
    environment {
        REPO_URL = 'git@github.com:username/student.git'
        DOCKER_IMAGE = 'username/student:latest'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: "${REPO_URL}"
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Docker Build & Push') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE} .'
                sh 'docker push ${DOCKER_IMAGE}'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yml'
            }
        }
    }
}
```

---

# **12.5 Multi-Language Microservices CI/CD**

**.NET API Example:**

```groovy
stage('Build .NET API') {
    steps {
        sh 'dotnet publish -c Release -o publish/'
    }
}

stage('Deploy .NET API') {
    steps {
        sh 'kubectl apply -f k8s/dotnet-deployment.yml'
    }
}
```

**Node.js Microservice Example:**

```groovy
stage('Build Node App') {
    steps {
        sh 'npm install'
        sh 'npm run build'
    }
}

stage('Deploy Node App') {
    steps {
        sh 'kubectl apply -f k8s/node-deployment.yml'
    }
}
```

---

# **12.6 GitOps with ArgoCD**

**Step 1: Install ArgoCD on Kubernetes Cluster**

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Step 2: Access ArgoCD Web UI**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Step 3: Connect ArgoCD to Git Repo**

```bash
argocd repo add git@github.com:username/student.git --ssh-private-key-path ~/.ssh/id_rsa
```

**Step 4: Deploy Application via ArgoCD**

```bash
argocd app create student-app \
    --repo git@github.com:username/student.git \
    --path k8s \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace default
```

* ArgoCD continuously monitors the repo for changes and **auto-syncs deployments**.

---

# **12.7 Managing Artifacts**

1. **S3 Bucket for Artifact Storage**

```bash
aws s3 mb s3://student-artifacts
aws s3 cp target/student.jar s3://student-artifacts/
```

2. **Integrate Artifact Storage in Jenkins Pipeline**

```groovy
stage('Upload Artifact') {
    steps {
        sh 'aws s3 cp target/student.jar s3://student-artifacts/'
    }
}
```

---

# **12.8 CI/CD Monitoring**

* **Prometheus + Grafana:** Monitor pipeline metrics and microservices performance
* **Alerting:** Integrate alerts in case deployments fail or pods crash

---

# **12.9 Summary of Chapter 12**

By completing this chapter, you can:

* Configure **Jenkins** for CI/CD pipelines
* Integrate **GitHub/GitLab** repositories via SSH and webhooks
* Build and deploy **multi-language microservices** (Java, Node.js, .NET)
* Use **ArgoCD for GitOps**-based deployments
* Store and manage **artifacts** in S3
* Monitor deployments and pipelines effectively

---
## **CHAPTER 13 – MONITORING AND ALERTING WITH PROMETHEUS, GRAFANA, AND ZABBIX**

---

# **13.1 Introduction**

In DevOps, **monitoring and alerting** are critical for ensuring application and infrastructure reliability. This chapter explains how to implement monitoring using **Prometheus**, **Grafana**, and **Zabbix**, along with automated alerting for incidents.

**Key Concepts:**

| Tool         | Purpose                                                              |
| ------------ | -------------------------------------------------------------------- |
| Prometheus   | Open-source monitoring & time-series database for metrics collection |
| Grafana      | Visualization tool to create dashboards and analyze metrics          |
| Alertmanager | Prometheus module to send alerts based on rules (email, Slack, etc.) |
| Zabbix       | Infrastructure monitoring for hosts, networks, and applications      |

---

# **13.2 Prometheus Setup**

**Step 1: Install Prometheus on Ubuntu**

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.50.0/prometheus-2.50.0.linux-amd64.tar.gz
tar xvfz prometheus-2.50.0.linux-amd64.tar.gz
sudo cp prometheus-2.50.0.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-2.50.0.linux-amd64/promtool /usr/local/bin/
```

**Step 2: Configure Prometheus (`prometheus.yml`)**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
```

**Step 3: Start Prometheus**

```bash
prometheus --config.file=/etc/prometheus/prometheus.yml
```

* Access web UI at: `http://<server-ip>:9090`

---

# **13.3 Node Exporter Setup (System Metrics)**

1. Download and run Node Exporter:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xvfz node_exporter-1.7.0.linux-amd64.tar.gz
cd node_exporter-1.7.0.linux-amd64
./node_exporter &
```

* Prometheus now scrapes metrics from Node Exporter (CPU, Memory, Disk, Network)

---

# **13.4 Grafana Setup**

**Step 1: Install Grafana**

```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
sudo apt-get update
sudo apt-get install grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

**Step 2: Configure Grafana**

* Access Grafana Web UI: `http://<server-ip>:3000` (default login: admin/admin)
* Add **Prometheus** as a data source
* Create dashboards for:

  * CPU Usage
  * Memory Usage
  * Network Traffic
  * Pod Status (Kubernetes metrics)

---

# **13.5 Prometheus Alertmanager**

**Step 1: Install Alertmanager**

```bash
wget https://github.com/prometheus/alertmanager/releases/download/v0.26.0/alertmanager-0.26.0.linux-amd64.tar.gz
tar xvfz alertmanager-0.26.0.linux-amd64.tar.gz
cd alertmanager-0.26.0.linux-amd64
./alertmanager --config.file=alertmanager.yml &
```

**Step 2: Configure Alertmanager (`alertmanager.yml`)**

```yaml
global:
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'alert@company.com'
  smtp_auth_username: 'alert@company.com'
  smtp_auth_password: 'password'

route:
  receiver: 'email-alert'
receivers:
  - name: 'email-alert'
    email_configs:
      - to: 'admin@company.com'
```

**Step 3: Create Prometheus Alert Rules (`alert.rules`)**

```yaml
groups:
- name: cpu_alert
  rules:
  - alert: HighCPUUsage
    expr: node_cpu_seconds_total{mode="idle"} < 20
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "CPU usage is above 80%"
```

* Prometheus + Alertmanager will send email alerts when metrics exceed thresholds.

---

# **13.6 Zabbix Setup**

1. **Install Zabbix Server**

```bash
sudo apt update
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-agent -y
```

2. **Configure Database for Zabbix**

```bash
mysql -uroot -p
create database zabbix character set utf8 collate utf8_bin;
create user zabbix@localhost identified by 'password';
grant all privileges on zabbix.* to zabbix@localhost;
```

3. **Import initial schema**

```bash
zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix
```

4. **Start Zabbix Server and Agent**

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

* Access Zabbix Web UI: `http://<server-ip>/zabbix`
* Add hosts, templates, and configure **triggers for alerts**.

---

# **13.7 Monitoring Kubernetes with Grafana & Prometheus**

* Install **kube-state-metrics** for detailed Kubernetes metrics
* Configure Grafana dashboards for:

  * Pod health
  * Node usage
  * Deployment status
  * HPA metrics

---

# **13.8 Summary of Chapter 13**

By completing this chapter, you can:

* Monitor **system and application metrics** using Prometheus
* Visualize metrics with Grafana dashboards
* Configure **alerts using Alertmanager**
* Monitor servers, applications, and networks using Zabbix
* Ensure **real-time monitoring** of Kubernetes clusters and microservices

---
## **CHAPTER 14 – SECURITY & IAM (Identity and Access Management) IN DEVOPS**

---

# **14.1 Introduction**

Security is a **critical pillar** of DevOps (often called DevSecOps). Every stage of the CI/CD pipeline, cloud infrastructure, and application deployment must consider **access control, secrets management, and compliance**.

**Key Concepts:**

| Term               | Description                                                       |
| ------------------ | ----------------------------------------------------------------- |
| IAM                | Identity and Access Management; controls user access to resources |
| Secrets Management | Secure storage of sensitive data like passwords, API keys, tokens |
| RBAC               | Role-Based Access Control; grants permissions based on roles      |
| MFA                | Multi-Factor Authentication; adds extra security layer            |
| DevSecOps          | Integrating security practices within the DevOps workflow         |

---

# **14.2 AWS IAM**

AWS IAM allows you to **securely manage users, groups, roles, and permissions**.

**Step 1: Create an IAM User**

1. Go to AWS Management Console → IAM → Users → Add User
2. Enter a username (e.g., `devops-intern`)
3. Select **Programmatic access** for CLI/SDK and **AWS Management Console access** for GUI

**Step 2: Assign Permissions**

* Option 1: Attach existing policy directly (e.g., `AdministratorAccess`)
* Option 2: Use **groups** and attach policies (best practice)

**Step 3: Enable MFA (Multi-Factor Authentication)**

1. Select the user → Security credentials → Manage MFA
2. Use a virtual MFA device (Google Authenticator or Authy)

---

# **14.3 IAM Roles and Policies**

**Roles** allow AWS services to **assume permissions** without storing credentials.

**Step 1: Create an IAM Role**

* Go to IAM → Roles → Create Role → Select AWS Service (e.g., EC2, Lambda)
* Attach policies (e.g., `AmazonS3FullAccess`)

**Step 2: Use the Role in EC2**

* Launch EC2 instance → IAM Role → select the created role
* Now the instance can access S3 or other services **without storing credentials**

**Step 3: Custom IAM Policy Example**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetObject"],
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

---

# **14.4 Secrets Management**

Sensitive information must never be hardcoded.

**Tools for Secrets Management:**

| Tool                | Purpose                                                      |
| ------------------- | ------------------------------------------------------------ |
| AWS Secrets Manager | Store and rotate secrets for AWS resources                   |
| HashiCorp Vault     | Centralized secret storage with fine-grained access control  |
| Kubernetes Secrets  | Store sensitive configuration for pods (passwords, API keys) |

**Step 1: Store Secret in AWS Secrets Manager**

1. Go to AWS Secrets Manager → Store a new secret
2. Select secret type (e.g., Credentials for RDS)
3. Attach IAM policy to EC2 or Lambda to retrieve the secret

**Step 2: Use Secrets in Kubernetes**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=   # base64 encoded
  password: cGFzc3dvcmQ=  # base64 encoded
```

* Mount secret in pod using `envFrom` or `volume`

---

# **14.5 RBAC in Kubernetes**

Kubernetes Role-Based Access Control restricts **who can do what**.

**Step 1: Create Role**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

**Step 2: Create RoleBinding**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
- kind: User
  name: dev-user
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

* Now `dev-user` can only read pods in the `dev` namespace.

---

# **14.6 Security Best Practices in DevOps**

1. **Use Least Privilege Access** – only grant necessary permissions
2. **Rotate Secrets Regularly** – use Secrets Manager or Vault
3. **Enable Logging & Auditing** – CloudTrail, Kubernetes Audit Logs
4. **Implement MFA** – enforce for all privileged accounts
5. **Scan Container Images** – use tools like Trivy, Clair, or Anchore
6. **Patch & Update** – always keep OS, containers, and dependencies updated

---

# **14.7 Summary of Chapter 14**

By completing this chapter, you can:

* Manage **users, roles, and permissions** in AWS and Kubernetes
* Store and manage **secrets securely**
* Apply **RBAC to restrict access**
* Enforce **security best practices** in DevOps pipelines

---
## **CHAPTER 15 – ADVANCED DEPLOYMENT STRATEGIES (BLUE/GREEN, CANARY, A/B)**

---

# **15.1 Introduction**

In modern DevOps, deploying updates to production **without downtime or service disruption** is essential. Advanced deployment strategies help **roll out changes safely** while minimizing risk.

**Key Concepts:**

| Strategy              | Description                                                           |
| --------------------- | --------------------------------------------------------------------- |
| Blue/Green Deployment | Two identical environments; switch traffic to new version instantly   |
| Canary Deployment     | Gradually release updates to a small percentage of users              |
| A/B Deployment        | Serve different versions of a feature to subsets of users for testing |

---

# **15.2 Blue/Green Deployment**

**Step 1: Set Up Two Environments**

* **Blue Environment**: Current live version
* **Green Environment**: New version for testing

**Step 2: Deploy New Version in Green**

```bash
kubectl apply -f deployment-green.yaml
```

**Step 3: Test Green Environment**

* Verify functionality without affecting Blue (live users)

**Step 4: Switch Traffic**

* Update service to point to Green environment:

```bash
kubectl apply -f service-green.yaml
```

* Blue environment remains as a backup in case of rollback

---

# **15.3 Canary Deployment**

**Step 1: Deploy Canary Version**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: todo
      version: canary
  template:
    metadata:
      labels:
        app: todo
        version: canary
    spec:
      containers:
      - name: todo
        image: myregistry/todo:canary
        ports:
        - containerPort: 8080
```

**Step 2: Update Service to Split Traffic**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-service
spec:
  selector:
    app: todo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

* Initially, only a small percentage of users hit the canary version
* Gradually increase traffic as confidence grows

---

# **15.4 A/B Deployment**

**Step 1: Deploy Two Versions (A and B)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: studentapp-v1
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: studentapp
        version: v1
    spec:
      containers:
      - name: studentapp
        image: myregistry/studentapp:v1
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: studentapp-v2
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: studentapp
        version: v2
    spec:
      containers:
      - name: studentapp
        image: myregistry/studentapp:v2
```

**Step 2: Configure Traffic Routing**

* Use **Ingress rules** or **load balancer** to send a subset of users to each version
* Measure metrics and collect user feedback to decide which version performs better

---

# **15.5 Implementing Deployments with Jenkins & ArgoCD**

**Blue/Green Deployment in Jenkins Pipeline:**

```groovy
stage('Deploy Green') {
  steps {
    sh 'kubectl apply -f deployment-green.yaml'
  }
}
stage('Switch Traffic') {
  steps {
    sh 'kubectl apply -f service-green.yaml'
  }
}
```

**Canary Deployment with Jenkins & Kubernetes:**

* Use pipeline to **increment replicas gradually**
* Monitor metrics via Prometheus/Grafana
* Roll back if metrics exceed thresholds

**ArgoCD Deployment:**

* ArgoCD can automate **progressive delivery** for Canary and Blue/Green deployments
* Sync new application manifests with Kubernetes clusters

---

# **15.6 Advantages & Best Practices**

| Strategy   | Pros                                    | Best Practices                                    |
| ---------- | --------------------------------------- | ------------------------------------------------- |
| Blue/Green | Instant rollback, minimal downtime      | Keep environments identical; automate switch      |
| Canary     | Reduced risk; early detection of issues | Monitor metrics, gradually increase traffic       |
| A/B        | Test features in production             | Use feature flags and routing for precise control |

**Tips:**

* Always **monitor metrics** (CPU, memory, errors, response time) during deployment
* Keep a **rollback plan** ready
* Use **automated pipelines** for consistency and repeatability

---

# **15.7 Summary of Chapter 15**

By completing this chapter, you can:

* Implement **Blue/Green deployments** to reduce downtime
* Deploy **Canary releases** for safe incremental updates
* Conduct **A/B testing** to validate new features in production
* Integrate advanced deployments into **CI/CD pipelines** using Jenkins and ArgoCD

---
## **CHAPTER 16 – LOGGING & ELK STACK (ELASTICSEARCH, LOGSTASH, KIBANA)**

---

# **16.1 Introduction**

In DevOps, **centralized logging** is crucial for monitoring, troubleshooting, and debugging applications and infrastructure. The **ELK Stack** is the industry-standard solution for this:

| Component     | Purpose                                                         |
| ------------- | --------------------------------------------------------------- |
| Elasticsearch | Stores and indexes logs for fast search and analytics           |
| Logstash      | Ingests, parses, and transforms logs from multiple sources      |
| Kibana        | Visualizes logs and metrics with dashboards                     |
| Beats         | Lightweight agents that ship logs from servers to Elasticsearch |

---

# **16.2 Installing ELK Stack**

**Step 1: Install Elasticsearch**

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.8.1-linux-x86_64.tar.gz
tar -xzf elasticsearch-8.8.1-linux-x86_64.tar.gz
cd elasticsearch-8.8.1
./bin/elasticsearch
```

* Access Elasticsearch: `http://localhost:9200`

**Step 2: Install Kibana**

```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-8.8.1-linux-x86_64.tar.gz
tar -xzf kibana-8.8.1-linux-x86_64.tar.gz
cd kibana-8.8.1
./bin/kibana
```

* Access Kibana: `http://localhost:5601`

**Step 3: Install Logstash**

```bash
wget https://artifacts.elastic.co/downloads/logstash/logstash-8.8.1-linux-x86_64.tar.gz
tar -xzf logstash-8.8.1-linux-x86_64.tar.gz
cd logstash-8.8.1
```

---

# **16.3 Configuring Logstash**

**Example: Ingest logs from Apache server**

Create `apache.conf`:

```bash
input {
  file {
    path => "/var/log/apache2/access.log"
    start_position => "beginning"
  }
}

filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
  date {
    match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "apache-logs-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

Start Logstash:

```bash
./bin/logstash -f apache.conf
```

---

# **16.4 Configuring Kibana Dashboards**

1. Open Kibana: `http://localhost:5601`
2. Go to **Stack Management → Index Patterns** → Create index pattern `apache-logs-*`
3. Visualize logs using **Discover, Visualize, and Dashboard** tabs

**Example dashboards:**

* HTTP status codes over time
* Top client IPs accessing server
* Response time metrics

---

# **16.5 Using Beats to Ship Logs**

**Step 1: Install Filebeat**

```bash
wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.8.1-linux-x86_64.tar.gz
tar -xzf filebeat-8.8.1-linux-x86_64.tar.gz
cd filebeat-8.8.1
```

**Step 2: Configure Filebeat to ship logs**

Edit `filebeat.yml`:

```yaml
filebeat.inputs:
- type: log
  paths:
    - /var/log/syslog

output.elasticsearch:
  hosts: ["localhost:9200"]
```

Start Filebeat:

```bash
./filebeat -e
```

* Logs now flow from your servers into Elasticsearch and can be visualized in Kibana.

---

# **16.6 Centralized Logging in Kubernetes**

1. Deploy **Filebeat or Fluentd** as DaemonSet in the cluster
2. Ship logs from all pods to Elasticsearch
3. Visualize microservices logs in **Kibana dashboards**
4. Integrate with **Alerting tools** like Grafana and Prometheus for monitoring anomalies

---

# **16.7 Best Practices for Logging**

1. **Centralize all logs** (application, container, OS)
2. **Use structured logging** (JSON format preferred)
3. **Rotate logs** to prevent disk overflow
4. **Use tags and metadata** for easier filtering
5. **Set up alerts** for critical errors

---

# **16.8 Summary of Chapter 16**

By completing this chapter, you can:

* Set up **ELK stack** for centralized logging
* Ingest, parse, and store logs with **Logstash and Beats**
* Visualize logs in **Kibana dashboards**
* Apply logging strategies in **Kubernetes and microservices environments**
* Monitor applications effectively and respond to errors proactively

---
## **CHAPTER 17 – FINAL CAPSTONE PROJECT: FULL DEVOPS PIPELINE IMPLEMENTATION**

---

# **17.1 Introduction**

The **Final Capstone Project** consolidates all skills learned throughout the DevOps internship. It involves designing, deploying, and managing a **full-fledged CI/CD pipeline** for a multi-tier application in a **cloud environment** using Git, Docker, Kubernetes, Jenkins, Terraform, ELK, Prometheus, Grafana, and monitoring tools.

**Objectives:**

1. Deploy a multi-tier application (frontend, backend, database)
2. Implement **CI/CD pipelines** for automation
3. Configure **infrastructure as code (IaC)** using Terraform
4. Set up **container orchestration** with Kubernetes
5. Integrate **monitoring, logging, and alerts**
6. Implement **deployment strategies** (Blue/Green, Canary, A/B)

---

# **17.2 Project Overview**

**Application Stack:**

| Component        | Technology                                  |
| ---------------- | ------------------------------------------- |
| Frontend         | React / Angular                             |
| Backend          | Node.js / .NET / Spring Boot                |
| Database         | MySQL / PostgreSQL / Oracle                 |
| Containerization | Docker                                      |
| Orchestration    | Kubernetes (EKS / Minikube / Kind)          |
| CI/CD            | Jenkins / GitHub Actions / ArgoCD           |
| Monitoring       | Prometheus, Grafana, Alertmanager           |
| Logging          | ELK Stack (Elasticsearch, Logstash, Kibana) |

---

# **17.3 Step 1 – Version Control Setup (Git)**

1. Create a **single Git repository** on GitHub/GitLab/Gitea
2. Clone repo locally:

```bash
git clone git@github.com:username/devops-capstone.git
```

3. Push multiple project components (frontend, backend, Terraform scripts, Kubernetes manifests)
4. Use **branches for features**: `feature/login`, `feature/studentapp`
5. Merge changes via **Pull Requests / Merge Requests**

---

# **17.4 Step 2 – Containerization with Docker**

1. Create Dockerfiles for each component:

**Backend Dockerfile Example:**

```dockerfile
FROM node:16
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

2. Build Docker images:

```bash
docker build -t username/backend:1.0 .
docker build -t username/frontend:1.0 .
```

3. Push images to **Docker Hub**:

```bash
docker push username/backend:1.0
docker push username/frontend:1.0
```

---

# **17.5 Step 3 – Kubernetes Deployment**

1. Create namespaces:

```bash
kubectl create namespace devops-capstone
```

2. Deploy backend, frontend, and database:

```bash
kubectl apply -f k8s/backend-deployment.yml -n devops-capstone
kubectl apply -f k8s/frontend-deployment.yml -n devops-capstone
kubectl apply -f k8s/db-deployment.yml -n devops-capstone
```

3. Expose services using **LoadBalancer or NodePort**
4. Create **Ingress** for external access

---

# **17.6 Step 4 – CI/CD Pipeline with Jenkins**

**Jenkins Pipeline Steps:**

1. Pull source code from Git
2. Build application artifacts:

* Maven for Java
* npm for Node.js
* dotnet for .NET

3. Build Docker images
4. Push Docker images to Docker Hub
5. Deploy/Update Kubernetes cluster

**Pipeline Example (Declarative):**

```groovy
pipeline {
  agent any
  stages {
    stage('Checkout') { steps { git 'git@github.com:username/devops-capstone.git' } }
    stage('Build') { steps { sh 'npm install && npm run build' } }
    stage('Docker Build') { steps { sh 'docker build -t username/frontend:1.0 .' } }
    stage('Push') { steps { sh 'docker push username/frontend:1.0' } }
    stage('Deploy') { steps { sh 'kubectl apply -f k8s/' } }
  }
}
```

---

# **17.7 Step 5 – Infrastructure as Code (Terraform)**

1. Create **Terraform scripts** to provision AWS resources:

* EC2 instances
* S3 buckets (for artifacts)
* VPC, Subnets, Security Groups
* RDS / Database

2. Initialize Terraform and apply:

```bash
terraform init
terraform plan
terraform apply
```

3. Enable **remote state storage** in S3 with **DynamoDB state locking**

---

# **17.8 Step 6 – Monitoring & Logging**

1. Deploy **Prometheus and Grafana** in Kubernetes
2. Configure **metrics collection** from pods and nodes
3. Deploy **ELK stack** to centralize logs
4. Set **alerts** in Prometheus or Alertmanager for CPU, Memory, or Application Errors
5. Create **Grafana dashboards** for real-time visualization

---

# **17.9 Step 7 – Advanced Deployment Strategies**

1. Implement **Blue/Green Deployment** for frontend updates
2. Implement **Canary Deployment** for backend API changes
3. Implement **A/B Testing** for new features

* Use **Jenkins or ArgoCD pipelines** to automate the deployments

---

# **17.10 Step 8 – Testing & Validation**

1. Test endpoints with **Postman / curl**
2. Validate service health via Kubernetes:

```bash
kubectl get pods -n devops-capstone
kubectl get svc -n devops-capstone
```

3. Verify logs in **Kibana**
4. Validate metrics in **Grafana dashboards**

---

# **17.11 Step 9 – Rollback & Disaster Recovery**

* Use **previous Docker images** for rollback:

```bash
kubectl set image deployment/backend backend=username/backend:0.9 -n devops-capstone
```

* Use **Terraform destroy/apply** for infrastructure recovery
* Backup **databases and S3 artifacts** regularly

---

# **17.12 Summary of Capstone Project**

By completing the Capstone Project, you can:

* Build a **production-ready DevOps pipeline**
* Apply **containerization, orchestration, CI/CD, and IaC**
* Integrate **monitoring, logging, and alerting**
* Deploy using **advanced strategies** for zero-downtime releases
* Handle **real-world multi-tier applications**

---
## **CHAPTER 18 – DEVOPS BEST PRACTICES & INTERVIEW PREPARATION**

---

# **18.1 Introduction**

This chapter focuses on **best practices, tips, and preparation strategies** for DevOps roles. It helps consolidate your skills, ensures industry-standard approaches, and prepares you for **interviews and job applications** as a Platform or DevOps Engineer.

---

# **18.2 DevOps Best Practices**

### **1. Version Control**

* Always use **Git** for all projects.
* Follow **branching strategies**: feature branches, release branches, and main/master.
* Use **Pull Requests / Merge Requests** for code review.
* Keep **commit messages clear and descriptive**.

### **2. CI/CD**

* Automate everything from **build, test, and deployment**.
* Use **pipelines** for each microservice.
* Enable **automated rollback** in case of failure.
* Maintain **artifacts in S3 or Nexus** for reproducibility.

### **3. Containerization**

* Use **Docker images** with minimal layers for faster builds.
* Tag images with **version numbers** for rollback.
* Avoid using **latest** tag in production.

### **4. Orchestration**

* Use Kubernetes for **scalability, availability, and resilience**.
* Properly **namespace and label your resources**.
* Implement **ReplicaSets, StatefulSets, DaemonSets** as needed.
* Use **Ingress and Service objects** to manage traffic.

### **5. Infrastructure as Code (IaC)**

* Use Terraform or CloudFormation for **repeatable deployments**.
* Keep code in **Git repository**.
* Enable **remote state and state locking** for collaboration.
* Modularize Terraform code for **reusability**.

### **6. Monitoring & Logging**

* Centralize logs using **ELK Stack**.
* Monitor metrics using **Prometheus and Grafana**.
* Set **alerts** for CPU, memory, and service downtime.
* Maintain dashboards for **real-time insights**.

### **7. Security**

* Never store credentials in plain text.
* Use **Secret Managers** (AWS Secrets Manager, Vault).
* Apply **least privilege** principle in IAM roles.
* Scan Docker images using **Trivy / Clair** for vulnerabilities.

### **8. Deployment Strategies**

* Use **Blue/Green** or **Canary Deployments** for production.
* Use **A/B Testing** for feature rollout.
* Implement **rolling updates** for zero downtime.

### **9. Documentation**

* Maintain **README files** for each project.
* Document **architecture, CI/CD flows, and monitoring dashboards**.
* Version documentation alongside the code.

---

# **18.3 DevOps Interview Preparation**

### **Technical Topics to Focus On**

* **Git & Version Control**
* **Docker & Kubernetes**
* **Jenkins / CI-CD Pipelines**
* **Terraform & IaC**
* **Cloud Platforms**: AWS, Azure, GCP basics
* **Monitoring & Logging**: Prometheus, Grafana, ELK
* **Networking basics**: DNS, Load Balancer, Ports, VPC
* **Security basics**: IAM, Secrets, SSL/TLS

### **Behavioral Questions**

* “Explain a DevOps project you worked on.”
* “How do you handle deployment failures?”
* “Describe a situation where monitoring helped prevent a production issue.”

### **Sample Technical Questions**

1. How do you implement zero-downtime deployment in Kubernetes?
2. Explain how you configure Jenkins pipeline for microservices.
3. What is the difference between StatefulSet and Deployment in Kubernetes?
4. How would you monitor application health in production?
5. How does Terraform remote state work and why is it important?

### **Hands-on Questions**

* Write a Dockerfile for a Node.js application.
* Deploy a multi-tier app in Kubernetes.
* Write a Jenkinsfile to automate build and deployment.
* Configure Prometheus alert for high CPU utilization.

---

# **18.4 Tips for Resume & Portfolio**

1. **Highlight Key Skills**

   * Git, Docker, Kubernetes, Jenkins, Terraform, AWS, CI/CD, Monitoring.
2. **Include Capstone Project**

   * Describe **multi-tier deployment, CI/CD, monitoring, and rollback strategy**.
3. **Show Metrics**

   * Number of containers deployed, services monitored, pipelines created.
4. **Mention Certifications (Optional)**

   * Docker Certified Associate, CKAD, AWS Certified DevOps Engineer.

---

# **18.5 Summary of Chapter 18**

By following this chapter, you will:

* Learn **industry-standard DevOps practices**
* Be prepared for **technical and behavioral interviews**
* Build a **strong resume and portfolio** to showcase your skills
* Be ready for **real-world Platform Engineer or DevOps roles**

---
