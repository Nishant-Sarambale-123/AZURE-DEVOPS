# **Docker and Kubernetes Integration – Azure DevOps Interview Notes**

This is a very important topic for **Azure DevOps Engineer / AWS DevOps Engineer / Kubernetes Engineer interviews**.

Docker and Kubernetes integration in Azure DevOps mainly involves building Docker images, pushing them to Azure Container Registry (ACR), and deploying those images to Azure Kubernetes Service (AKS) using Kubernetes manifests or Helm charts.

I will cover each topic in detail, including practical implementation, YAML examples, commands, real-time scenarios, troubleshooting, and interview questions.

# **1. Docker Image Creation**

## **1.1 What is Docker?**

Docker is a containerization platform that allows developers to package an application and its dependencies into a lightweight, portable unit called a container.

A Docker container contains:

- Application code
- Runtime environment
- Required libraries
- Dependencies
- Configuration
- Startup commands

Docker ensures that applications run consistently across different environments.

For example, an application developed on a developer's laptop can run in the same way on a test server, staging server, or production server.

## **1.2 What is a Docker Image?**

A Docker image is a read-only template used to create Docker containers.

It contains all the necessary components required to run an application.

Example:

```
Application Source Code
        |
        v
     Dockerfile
        |
        v
    Docker Build
        |
        v
    Docker Image
        |
        v
   Docker Container
```

**Image vs Container**

| Docker Image                | Docker Container        |
| --------------------------- | ----------------------- |
| Blueprint or template       | Running instance        |
| Read-only template          | Runtime environment     |
| Used to create containers   | Created from images     |
| Can be stored in a registry | Runs on Docker Engine   |
| Example: nginx:latest       | Running Nginx container |

## **1.3 What is a Dockerfile?**

A Dockerfile is a text file containing instructions to build a Docker image.

Example Dockerfile for a Java Spring Boot application:

```
# Base image
FROM eclipse-temurin:17-jdk

# Set working directory
WORKDIR /app

# Copy application JAR
COPY target/app.jar app.jar

# Expose application port
EXPOSE 8080

# Start application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### **Important Dockerfile instructions**

| Instruction | Purpose                               |
| ----------- | ------------------------------------- |
| FROM        | Specifies the base image              |
| WORKDIR     | Sets the working directory            |
| COPY        | Copies files from host to image       |
| ADD         | Copies files and can extract archives |
| RUN         | Executes commands during image build  |
| CMD         | Provides default container command    |
| ENTRYPOINT  | Defines the main container process    |
| EXPOSE      | Documents the application port        |
| ENV         | Sets environment variables            |
| ARG         | Defines build-time variables          |
| USER        | Specifies the runtime user            |
| LABEL       | Adds metadata to the image            |
| VOLUME      | Defines a mount point                 |

### **Difference between CMD and ENTRYPOINT**

**CMD:**

- Provides default command or arguments.
- Can easily be overridden when starting a container.

**ENTRYPOINT:**

- Defines the main executable.
- Normally remains the primary command when running a container.
- Arguments can be supplied through CMD or runtime arguments.

Example:

```
FROM ubuntu:22.04

ENTRYPOINT ["echo"]

CMD ["Hello Docker"]
```

Running:

```
docker run myimage
```

Output:

```
Hello Docker
```

Running:

```
docker run myimage Hello Kubernetes
```

Output:

```
Hello Kubernetes
```

## **1.4 How to build a Docker image?**

First, create a Dockerfile in your application repository.

Build the Docker image:

```
docker build -t myapp:v1 .
```

Explanation:

- `docker build`: Builds the image.
- `-t`: Assigns a name and tag.
- `myapp:v1`: Image name and version.
- `.`: Current directory as the build context.

Check images:

```
docker images
```

Run the container:

```
docker run -d -p 8080:8080 --name mycontainer myapp:v1
```

Check running containers:

```
docker ps
```

Check application logs:

```
docker logs mycontainer
```

Stop the container:

```
docker stop mycontainer
```

Remove the container:

```
docker rm mycontainer
```

## **1.5 Docker image tagging**

Tagging is important because every application release should have an identifiable image version.

Example:

```
docker build -t myapp:1.0 .
docker build -t myapp:1.1 .
docker build -t myapp:2.0 .
```

In production environments, avoid depending on `latest` because it does not identify a specific release reliably.

A better approach is to use:

- Build ID
- Git commit SHA
- Semantic version
- Release version

Example:

```
docker build -t myapp:$(Build.BuildId) .
```

Or:

```
docker build -t myapp:$(Build.SourceVersion) .
```

**Interview question: Why do we use Docker in CI/CD pipelines?**

Answer:

Docker provides a consistent application environment across development, testing, and production. In CI/CD pipelines, we build Docker images automatically, package application dependencies, scan images for vulnerabilities, push images to a container registry, and deploy them to Kubernetes.

# **2. Push Docker Images to Azure Container Registry (ACR)**

## **2.1 What is Azure Container Registry?**

Azure Container Registry (ACR) is a private container registry service provided by Microsoft Azure.

It is used to store and manage Docker and OCI-compatible container images.

Similar services:

| Cloud / Platform | Container Registry       |
| ---------------- | ------------------------ |
| Azure            | Azure Container Registry |
| AWS              | Amazon ECR               |
| Google Cloud     | Artifact Registry        |
| Docker           | Docker Hub               |

### **Why do we need ACR?**

Suppose we have a Java application.

We build a Docker image using Dockerfile.

Now, where should we store that image?

We cannot depend on an individual developer's local Docker environment.

We need a centralized registry.

ACR provides:

- Centralized image storage
- Private image repositories
- Image version management
- Authentication and authorization
- Integration with AKS
- Image vulnerability scanning capabilities through supported security integrations
- Geo-replication on supported tiers

## **2.2 ACR architecture**

**Azure DevOps Pipeline**

Build and package application

**Docker Build**

Create Docker image

**Azure Container Registry (ACR)**

Store versioned Docker images

**Azure Kubernetes Service (AKS)**

Pull image and deploy application

## **2.3 Create an Azure Container Registry**

Using Azure CLI:

```
az login
```

Create a resource group:

```
az group create \
  --name myResourceGroup \
  --location centralindia
```

Create ACR:

```
az acr create \
  --resource-group myResourceGroup \
  --name myacrregistry \
  --sku Basic
```

Note: ACR registry names must be globally unique and contain only supported characters.

## **2.4 Login to ACR**

```
az acr login --name myacrregistry
```

Check the login server:

```
az acr show \
  --name myacrregistry \
  --query loginServer
```

Example output:

```
myacrregistry.azurecr.io
```

## **2.5 Tag Docker image for ACR**

First, build the image:

```
docker build -t myapp:v1 .
```

Tag it with the ACR login server:

```
docker tag myapp:v1 \
myacrregistry.azurecr.io/myapp:v1
```

The image naming format is:

```
<ACR-LOGIN-SERVER>/<REPOSITORY>:<TAG>
```

## **2.6 Push image to ACR**

```
docker push myacrregistry.azurecr.io/myapp:v1
```

Verify the image:

```
az acr repository list \
  --name myacrregistry \
  --output table
```

List image tags:

```
az acr repository show-tags \
  --name myacrregistry \
  --repository myapp \
  --output table
```

## **2.7 Pull image from ACR**

```
docker pull myacrregistry.azurecr.io/myapp:v1
```

## **2.8 Authentication methods for ACR**

Common authentication options:

1. Microsoft Entra ID authentication.
2. Managed identity.
3. Service principal.
4. Admin user credentials (not recommended for production workloads).

For production, managed identity or workload identity-based authentication is generally preferred where supported.

**Important interview question: How does AKS pull Docker images from ACR?**

Answer:

AKS needs permission to pull images from ACR. We can configure integration between AKS and ACR using:

```
az aks update \
  --name myAKSCluster \
  --resource-group myResourceGroup \
  --attach-acr myacrregistry
```

This grants the AKS kubelet identity the required image-pull permission, typically through the `AcrPull` role for a registry using the standard role-assignment model.

When a Kubernetes Pod is created, the AKS node pulls the required image from ACR.

# **3. Kubernetes Manifests**

## **3.1 What are Kubernetes manifests?**

Kubernetes manifests are YAML or JSON files used to define the desired state of Kubernetes resources.

Instead of manually creating Kubernetes resources using commands, we define them in YAML files and apply them using `kubectl`.

Common Kubernetes manifest resources:

- Pod
- Deployment
- Service
- ConfigMap
- Secret
- Ingress
- Namespace
- PersistentVolume
- PersistentVolumeClaim
- HorizontalPodAutoscaler

Example directory structure:

```
my-application/
│
├── Dockerfile
├── azure-pipelines.yml
│
└── k8s/
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    └── ingress.yaml
```

## **3.2 Kubernetes Deployment YAML**

A Deployment manages application Pods and ReplicaSets.

Example:

```
apiVersion: apps/v1

kind: Deployment

metadata:
  name: myapp-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: myapp

  template:
    metadata:
      labels:
        app: myapp

    spec:
      containers:
        - name: myapp

          image: myacrregistry.azurecr.io/myapp:v1

          ports:
            - containerPort: 8080

          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"

            limits:
              memory: "512Mi"
              cpu: "500m"
```

### **Explanation**

| Field              | Description                                 |
| ------------------ | ------------------------------------------- |
| apiVersion         | Kubernetes API version                      |
| kind               | Type of resource                            |
| metadata           | Resource name and labels                    |
| replicas           | Number of desired Pods                      |
| selector           | Identifies Pods managed by Deployment       |
| template           | Pod specification                           |
| containers         | Container configuration                     |
| image              | Docker image location                       |
| containerPort      | Application container port                  |
| resources.requests | Minimum resource requirement for scheduling |
| resources.limits   | Maximum resource usage limit                |

If we specify:

```
replicas: 3
```

Kubernetes tries to maintain three application Pods.

If one Pod crashes, the Deployment controller works to create a replacement.

## **3.3 Kubernetes Service YAML**

A Service provides stable network access to application Pods.

Example:

```
apiVersion: v1

kind: Service

metadata:
  name: myapp-service

spec:
  type: ClusterIP

  selector:
    app: myapp

  ports:
    - port: 80

      targetPort: 8080

      protocol: TCP
```

### **Kubernetes Service types**

| Service Type | Description                                                                        |
| ------------ | ---------------------------------------------------------------------------------- |
| ClusterIP    | Exposes service internally within the cluster                                      |
| NodePort     | Exposes service through a port on each node                                        |
| LoadBalancer | Provisions an external or internal cloud load balancer, depending on configuration |
| ExternalName | Maps service to an external DNS name                                               |

### **Deployment vs Service**

**Deployment:**

- Manages Pods.
- Maintains the desired number of replicas.
- Handles rolling updates.
- Supports rollback through ReplicaSets.

**Service:**

- Provides stable network access.
- Routes traffic to matching Pods.
- Uses labels and selectors.
- Can expose applications internally or externally.

## **3.4 Apply Kubernetes manifests**

Connect to AKS:

```
az aks get-credentials \
  --resource-group myResourceGroup \
  --name myAKSCluster
```

Check cluster connectivity:

```
kubectl get nodes
```

Apply Deployment:

```
kubectl apply -f deployment.yaml
```

Apply Service:

```
kubectl apply -f service.yaml
```

Apply complete directory:

```
kubectl apply -f k8s/
```

Check resources:

```
kubectl get pods
kubectl get deployments
kubectl get services
```

Check detailed Pod information:

```
kubectl describe pod <pod-name>
```

Check logs:

```
kubectl logs <pod-name>
```

**Interview question: What is declarative deployment?**

Answer:

Declarative deployment means defining the desired state of Kubernetes resources in YAML manifests. Kubernetes continuously tries to maintain the actual cluster state according to the desired state.

For example, if we define three replicas, Kubernetes attempts to maintain three running Pods.

# **4. Helm Charts**

## **4.1 What is Helm?**

Helm is a package manager for Kubernetes.

It helps us define, install, upgrade, and manage Kubernetes applications using reusable templates called Helm Charts.

Think of Helm as a package manager similar to:

- npm for Node.js
- Maven for Java
- apt for Ubuntu
- Helm for Kubernetes

Without Helm, we need to maintain multiple Kubernetes YAML files.

For example:

```
deployment.yaml
service.yaml
configmap.yaml
ingress.yaml
```

When deploying to multiple environments, we may need different values.

Helm simplifies this using templates and values files.

## **4.2 What is a Helm Chart?**

A Helm Chart is a collection of files that define a Kubernetes application.

Example structure:

```
myapp-chart/
│
├── Chart.yaml
│
├── values.yaml
│
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── configmap.yaml
```

### **Important Helm files**

**1. Chart.yaml**

Contains chart metadata.

```
apiVersion: v2

name: myapp

description: My Kubernetes Application

type: application

version: 1.0.0

appVersion: "1.0"
```

**2. values.yaml**

Contains configurable values.

```
replicaCount: 3

image:
  repository: myacrregistry.azurecr.io/myapp
  tag: "v1"

service:
  type: ClusterIP
  port: 80

containerPort: 8080
```

**3. templates/deployment.yaml**

Contains a Kubernetes Deployment template.

```
apiVersion: apps/v1

kind: Deployment

metadata:
  name: {{ .Release.Name }}-deployment

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app: {{ .Release.Name }}

  template:
    metadata:
      labels:
        app: {{ .Release.Name }}

    spec:
      containers:
        - name: myapp

          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

          ports:
            - containerPort: {{ .Values.containerPort }}
```

### **How Helm works**

**Helm Chart**

Chart.yaml + values.yaml + templates

**Helm Template Rendering**

Combines templates with values

**Kubernetes YAML Manifests**

Generated resource definitions

**AKS Cluster**

Creates or updates Kubernetes resources

## **4.3 Important Helm commands**

Install Helm chart:

```
helm install myapp ./myapp-chart
```

Check installed releases:

```
helm list
```

Upgrade release:

```
helm upgrade myapp ./myapp-chart
```

Upgrade with different values:

```
helm upgrade myapp ./myapp-chart \
  -f values-dev.yaml
```

Rollback release:

```
helm rollback myapp 1
```

Check release history:

```
helm history myapp
```

Uninstall release:

```
helm uninstall myapp
```

Validate chart:

```
helm lint ./myapp-chart
```

Render templates without deploying:

```
helm template myapp ./myapp-chart
```

## **4.4 Helm deployment across environments**

Suppose we have three environments:

- Development
- QA
- Production

We can maintain different values files.

**values-dev.yaml**

```
replicaCount: 1

image:
  tag: dev
```

**values-qa.yaml**

```
replicaCount: 2

image:
  tag: qa
```

**values-prod.yaml**

```
replicaCount: 5

image:
  tag: prod
```

Deploy to development:

```
helm upgrade --install myapp ./myapp-chart \
  -f values-dev.yaml \
  --namespace dev \
  --create-namespace
```

Deploy to QA:

```
helm upgrade --install myapp ./myapp-chart \
  -f values-qa.yaml \
  --namespace qa \
  --create-namespace
```

Deploy to production:

```
helm upgrade --install myapp ./myapp-chart \
  -f values-prod.yaml \
  --namespace prod \
  --create-namespace
```

**Interview question: Why do we use Helm instead of Kubernetes YAML files?**

Answer:

Helm provides templating, reusable deployment configurations, environment-specific values, release management, version history, and rollback capabilities. It reduces duplication and makes Kubernetes deployments easier to manage across multiple environments.

# **5. AKS Deployment**

## **5.1 What is AKS?**

Azure Kubernetes Service (AKS) is Microsoft's managed Kubernetes service.

It allows us to deploy, manage, and scale containerized applications without managing the entire Kubernetes control plane ourselves.

Azure manages the Kubernetes control plane, while we configure and operate the worker nodes and workloads.

### **AKS architecture**

[Container & Kubernetes Guide - Wasil Zafar](https://images.openai.com/static-rsc-4/ERBdXo9LFVBsRYiXmsUtQM7VuqxxQMI8VhsdzDAcLMDObf3RfyPndwjyIn-wRiuI_Ly0h9ws_WNXw9vHvj72KtjxKgbITcom3Qxenpkl5_eK8em5lvHSOt17G7Uw7vFtKr9yUi_q1FicUILDFfUru_k56ZI1YRXJBozEHajcyfE?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/cloud-computing/cloud-container-kubernetes-guide.html?utm_source=chatgpt.com)

Important components:

| Component          | Description                                      |
| ------------------ | ------------------------------------------------ |
| Control Plane      | Manages cluster operations                       |
| API Server         | Entry point for Kubernetes API requests          |
| Scheduler          | Assigns Pods to suitable nodes                   |
| Controller Manager | Maintains desired cluster state                  |
| etcd               | Stores Kubernetes cluster state                  |
| Worker Nodes       | Machines where application Pods run              |
| kubelet            | Manages Pods on worker nodes                     |
| kube-proxy         | Implements Service networking rules              |
| Container Runtime  | Runs application containers                      |
| Node Pool          | Group of worker nodes with similar configuration |

## **5.2 Create an AKS cluster**

Create a resource group:

```
az group create \
  --name myResourceGroup \
  --location centralindia
```

Create AKS:

```
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 2 \
  --generate-ssh-keys
```

Attach ACR:

```
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --attach-acr myacrregistry
```

Get AKS credentials:

```
az aks get-credentials \
  --resource-group myResourceGroup \
  --name myAKSCluster
```

Verify cluster:

```
kubectl get nodes
```

## **5.3 Deploy application to AKS**

Once the AKS cluster is ready, deploy the application.

Using Kubernetes manifests:

```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Using Helm:

```
helm upgrade --install myapp ./myapp-chart \
  --namespace dev \
  --create-namespace
```

Check deployment:

```
kubectl get deployments
```

Check Pods:

```
kubectl get pods -o wide
```

Check Services:

```
kubectl get services
```

## **5.4 AKS deployment using Azure DevOps pipeline**

In a real-time project, we automate the entire process using Azure Pipelines.

Typical workflow:

1. Developer pushes code to Azure Repos or GitHub.
2. Azure Pipeline triggers automatically.
3. Maven or another build tool builds the application.
4. Unit tests execute.
5. Docker image is created.
6. Docker image is scanned.
7. Image is pushed to ACR.
8. Azure DevOps connects to AKS.
9. Kubernetes manifests or Helm charts are deployed.
10. Application health is verified.

[🚀 Building a Production-Grade CI/CD Pipeline on AKS Using Azure DevOps (End to End) | by Tinijmercy | Medium](https://images.openai.com/static-rsc-4/YIKeDlrf89hyR4h9mXDgvazShsEFfXqSQzOfotRuo2lMslPZCLKgZeSxNsREQMTFfmt0sCg_NC5m5BkkQhVtTa3uVIBioxVfiETVpVnGMIjOlQbCrrGcMhq6Mw4RS2SPkjjQxLMhg0iUyk3XgnEpWyVaFyw55yLox-g1bfBJe4Q?purpose=inline)

[medium.com](https://medium.com/%40tinijmercy2001/building-a-production-grade-ci-cd-pipeline-on-aks-using-azure-devops-end-to-end-3b7bf57df5ca?utm_source=chatgpt.com)

# **6. Kubernetes Service Connections**

## **6.1 What is a Service Connection?**

A Service Connection in Azure DevOps is a configuration that allows pipelines to authenticate and communicate with external services.

For example:

- Azure subscriptions
- Azure Container Registry
- Azure Kubernetes Service
- GitHub
- Docker registries
- Other cloud providers

Without service connections, the pipeline would not automatically have the necessary authentication to access Azure resources.

## **6.2 Why do we need Kubernetes service connections?**

Suppose we want to deploy an application from Azure DevOps to AKS.

Azure DevOps needs authentication to access the AKS cluster.

We configure an appropriate service connection and grant it the necessary permissions.

The pipeline can then use the connection to execute deployment tasks.

## **6.3 Types of service connections**

Common examples:

| Service Connection     | Purpose                              |
| ---------------------- | ------------------------------------ |
| Azure Resource Manager | Connects to Azure resources          |
| Docker Registry        | Authenticates with Docker registries |
| Kubernetes             | Connects to Kubernetes clusters      |
| GitHub                 | Accesses GitHub repositories         |

For modern Azure-to-AKS deployment pipelines, an Azure Resource Manager service connection is commonly used with Azure CLI or Kubernetes deployment tasks.

## **6.4 How to create an Azure service connection**

Steps:

1. Open Azure DevOps.
2. Select your project.
3. Navigate to Project Settings.
4. Open Service Connections.
5. Click New Service Connection.
6. Select Azure Resource Manager.
7. Select the appropriate authentication method.
8. Select the Azure subscription.
9. Configure the required scope and permissions.
10. Save the service connection.

Example service connection name:

```
Azure-DevOps-Connection
```

For ACR, create or configure a Docker Registry service connection if using the Docker registry tasks.

Example:

```
ACR-Service-Connection
```

## **6.5 Permissions required**

For pushing images to ACR:

- Appropriate ACR push permissions.
- For registries using repository-level ABAC permissions, the corresponding repository writer role may be required.

For deploying to AKS:

- Authentication to the AKS API server.
- Kubernetes RBAC permissions for the required namespace and resources.
- Azure permissions to retrieve cluster credentials, depending on the authentication method.

For AKS image pulling:

\- AKS kubelet identity needs the appropriate ACR pull permission.

**Important interview question: What is the difference between ACR authentication and AKS authentication?**

Answer:

ACR authentication is used by the CI pipeline to push Docker images into the registry.

AKS authentication is used by the deployment pipeline to connect to the Kubernetes cluster and deploy application resources.

Separately, AKS worker nodes need image-pull permission to retrieve images from ACR.

# **7. Rolling Deployments**

## **7.1 What is a Rolling Deployment?**

A Rolling Deployment is a Kubernetes deployment strategy in which application Pods are gradually replaced with new Pods without taking down the entire application.

It helps achieve minimal downtime during application updates.

Suppose we currently have three running Pods:

```
Version 1

Pod-1 → v1
Pod-2 → v1
Pod-3 → v1
```

We want to deploy version 2.

During the rolling update, Kubernetes gradually replaces old Pods with new Pods.

```
During Deployment

Pod-1 → v2
Pod-2 → v1
Pod-3 → v1
```

Then:

```
Pod-1 → v2
Pod-2 → v2
Pod-3 → v1
```

Finally:

```
Pod-1 → v2
Pod-2 → v2
Pod-3 → v2
```

[Mastering Kubernetes Live Cluster Updates: A Complete DevOps and Platform Engineering Guide | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/i7WLqJwVU8PwL3DnNkqhvmuESb2YelsFs4LB4GSiEViexGsEp7z1tBtfSsqZ2HSxvuvpCI7MfswPXV6jbN3YUe30QG43fzZzfxzCTDo1Rauu9J43OE5RL5fxARgzhfmmXmbSg8ZSrwNLt9ivLQLbqUT6YF55P4Wxdg1PPiAORIA?purpose=inline)

[medium.com](https://medium.com/%40salwan.mohamed/mastering-kubernetes-live-cluster-updates-a-complete-devops-and-platform-engineering-guide-80379eed6252?utm_source=chatgpt.com)

## **7.2 Configure rolling deployment**

Example:

```
apiVersion: apps/v1

kind: Deployment

metadata:
  name: myapp

spec:
  replicas: 3

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: myapp

  template:
    metadata:
      labels:
        app: myapp

    spec:
      containers:
        - name: myapp

          image: myacrregistry.azurecr.io/myapp:v2

          ports:
            - containerPort: 8080
```

### **Important rolling update parameters**

**maxSurge**

Defines the maximum number of additional Pods that can be created above the desired replica count during a rolling update.

Example:

```
replicas: 3
maxSurge: 1
```

Kubernetes can temporarily run four Pods.

**maxUnavailable**

Defines the maximum number of Pods that can be unavailable during an update.

Example:

```
replicas: 3
maxUnavailable: 0
```

Kubernetes should maintain all three desired replicas as available during the update.

For this to work, the cluster must have sufficient capacity and the new Pods must become Ready.

## **7.3 Perform rolling update**

Update the image:

```
kubectl set image deployment/myapp \
  myapp=myacrregistry.azurecr.io/myapp:v2
```

Monitor rollout:

```
kubectl rollout status deployment/myapp
```

Check rollout history:

```
kubectl rollout history deployment/myapp
```

Check Pods:

```
kubectl get pods
```

## **7.4 Rolling deployment benefits**

- Minimal downtime.
- Gradual replacement of application Pods.
- Easy integration with CI/CD.
- Controlled application updates.
- Supports deployment monitoring.
- Supports rollback.

**Interview question: What happens if new Pods fail during a rolling update?**

Answer:

If new Pods fail to become Ready, the rollout may stop progressing. Kubernetes does not necessarily remove all old healthy Pods immediately. We can investigate using `kubectl describe pod`, `kubectl logs`, and `kubectl rollout status`. If required, we can roll back to the previous stable revision.

# **8. Rollback Strategies**

## **8.1 What is rollback?**

Rollback means reverting an application to a previous stable version when a new deployment causes problems.

Example:

- Version 1 is working properly.
- Version 2 is deployed.
- Version 2 introduces application errors.
- We roll back to version 1.

This helps restore application availability.

## **8.2 Kubernetes rollback**

Kubernetes Deployments maintain rollout history through ReplicaSets.

Check rollout history:

```
kubectl rollout history deployment/myapp
```

Example:

```
REVISION  CHANGE-CAUSE
1         Initial deployment
2         Updated application to v2
3         Updated application to v3
```

Rollback to previous revision:

```
kubectl rollout undo deployment/myapp
```

Rollback to a specific revision:

```
kubectl rollout undo deployment/myapp --to-revision=1
```

Check rollout status:

```
kubectl rollout status deployment/myapp
```

Verify:

```
kubectl get pods
```

## **8.3 Helm rollback**

Helm also supports release history and rollback.

Check history:

```
helm history myapp
```

Example:

```
REVISION  STATUS
1         superseded
2         deployed
3         deployed
```

Rollback to revision 2:

```
helm rollback myapp 2
```

Check release:

```
helm list
```

Important: Helm rollback restores the previous release configuration and Kubernetes resources managed by that release. It does not automatically roll back external database changes or other resources outside its management.

## **8.4 Azure DevOps pipeline rollback**

We can implement rollback through a separate pipeline stage.

Example:

```
- stage: Rollback

  displayName: Rollback Deployment

  jobs:

    - job: RollbackJob

      steps:

        - script: |
            kubectl rollout undo deployment/myapp

          displayName: Rollback Kubernetes Deployment
```

For Helm:

```
- stage: Rollback

  jobs:

    - job: RollbackJob

      steps:

        - script: |
            helm rollback myapp 1

          displayName: Rollback Helm Release
```

In a production pipeline, we should pass the correct release revision dynamically rather than hardcoding revision 1.

## **8.5 Different deployment strategies**

| Strategy   | Description                                        | Benefit                |
| ---------- | -------------------------------------------------- | ---------------------- |
| Rolling    | Gradually replaces old Pods                        | Minimal downtime       |
| Recreate   | Stops old Pods before starting new Pods            | Simple deployment      |
| Blue-Green | Maintains two environments and switches traffic    | Fast traffic switching |
| Canary     | Sends traffic to a small percentage of new version | Limits deployment risk |

### **Blue-Green deployment**

[How to set up blue-green deployments with CircleCI - CircleCI](https://images.openai.com/static-rsc-4/NGYxqG8DS_Rj7YHGZ7wfiEdkoftHqdzQuKAaj_zpMudlmE8ehCJsAmC1b5IahoDgDg_wTIqAw4dr_NX46xNkpt6VPnML3rlSYlgiJA14yytyn53I5fMe-q0lQiyBJykLB6ogPSALZUAWh6qpuUse4qTeGJ7hEqx8I9rZQ6sDqXg?purpose=inline)

[circleci.com](https://circleci.com/blog/how-to-set-up-blue-green-deployments-with-circleci/?utm_source=chatgpt.com)

In Blue-Green deployment:

- Blue environment runs the current production version.
- Green environment runs the new version.
- We test the green environment.
- Once verified, we switch traffic to green.
- If something fails, traffic can be switched back to blue.

### **Canary deployment**

[Progressive Delivery on Kubernetes: From Blue-Green Deployments to GitOps-Powered Rollouts | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/lggbjKNTJ1Cg1Ybqo5vi0diqVm-uhlWJVAvZtnW1fLGlzGXOOZHmKcxkD2KwMTkoC9Hyib9GQ-7agS1iFRbd-iYnUqmVMrIXNZiXm9QDcTlccBzJ1eSARZ0qAFkbgrQY2P1bkGgHVquhYDG_TWBAJiG-eHdLkfBu9i7DHk05kwQ?purpose=inline)

[medium.com](https://medium.com/%40salwan.mohamed/progressive-delivery-on-kubernetes-from-blue-green-deployments-to-gitops-powered-rollouts-743722c2ecb5?utm_source=chatgpt.com)

In Canary deployment:

- Most traffic goes to the stable version.
- A small percentage goes to the new version.
- We monitor application health and metrics.
- If everything is good, we gradually increase traffic.
- If problems occur, we stop the rollout and redirect traffic to the stable version.

Note: Kubernetes Deployment alone does not provide advanced percentage-based traffic splitting. This typically requires a service mesh, ingress controller, or progressive delivery controller.

# **9. Complete Azure DevOps CI/CD Pipeline – Docker + ACR + AKS**

This is one of the most important practical interview topics.

Let's consider a real-time project:

**Scenario:** We have a Java Spring Boot application. We want to build the application, create a Docker image, push it to ACR, and deploy it to AKS using Azure DevOps.

## **9.1 Architecture**

[Azure DevOps CI/CD Pipeline with AKS Deployment — Process-Flow Diagram | Diagrams.so](https://images.openai.com/static-rsc-4/LRqoUv6n9MGcjdTzzhEjnel8MB6HYstsSF2QG1hXMnHZo4G_bfRwjANrlMji8Gd4iUCfHBv9r694vT0HGFConDQCdf7_CmqnHG6oN2vABFeZAIAprewTD4b1lUSRwCJlRitNS3zuYcztx2oonJnDpdk2xgHJKnllC9cypJdxGVQ?purpose=inline)

[diagrams.so](https://diagrams.so/d/blog-azure-devops-cicd-aks-pipeline?utm_source=chatgpt.com)

Complete workflow:

```
Developer
    |
    v
Azure Repos / GitHub
    |
    v
Azure DevOps Pipeline
    |
    v
Maven Build
    |
    v
Unit Testing
    |
    v
Docker Image Build
    |
    v
Image Security Scan
    |
    v
Push Image to ACR
    |
    v
AKS Authentication
    |
    v
Deploy using Helm / Kubernetes YAML
    |
    v
Rolling Update
    |
    v
Application Running on AKS
```

## **9.2 Azure Pipeline YAML example**

The following example uses an Azure Resource Manager service connection for Azure CLI operations and a Docker Registry service connection for pushing the image.

Assumptions:

- Azure DevOps project is configured.
- ACR and AKS are already created.
- Service connections are configured with appropriate permissions.
- The repository contains a Dockerfile and Helm chart.
- An agent has the required Docker, Azure CLI, kubectl, and Helm tools.

```

trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  imageName: myapp
  imageTag: $(Build.BuildId)
  acrName: myacrregistry
  acrLoginServer: myacrregistry.azurecr.io
  aksName: myAKSCluster
  resourceGroup: myResourceGroup

stages:

# Stage 1: Build Application

- stage: Build

  jobs:
    - job: BuildJob

      steps:
        - task: Maven@4
          inputs:
            mavenPomFile: pom.xml
            goals: clean package
            publishJUnitResults: true
            testResultsFiles: '**/surefire-reports/TEST-*.xml'

# Stage 2: Docker Build and Push

- stage: Docker

  dependsOn: Build

  jobs:
    - job: DockerJob

      steps:

        - task: Docker@2
          displayName: Build and Push Docker Image

          inputs:
            containerRegistry: ACR-Service-Connection
            repository: $(imageName)
            command: buildAndPush
            Dockerfile: Dockerfile
            tags: |
              $(imageTag)

# Stage 3: Deploy to AKS

- stage: Deploy

  dependsOn: Docker

  jobs:
    - job: DeployJob

      steps:

        - task: AzureCLI@2

          displayName: Deploy Application to AKS

          inputs:
            azureSubscription: Azure-DevOps-Connection
            scriptType: bash
            scriptLocation: inlineScript

            inlineScript: |

              az aks get-credentials \
                --resource-group $(resourceGroup) \
                --name $(aksName) \
                --overwrite-existing

              helm upgrade --install myapp ./myapp-chart \
                --namespace dev \
                --create-namespace \
                --set image.repository=$(acrLoginServer)/$(imageName) \
                --set image.tag=$(imageTag)

              kubectl rollout status deployment/myapp \
                --namespace dev \
                --timeout=180s

```

### **Explanation of pipeline**

**Stage 1 – Build**

- Checks out source code.
- Compiles the Java application.
- Executes tests.
- Packages the application into a JAR file.

**Stage 2 – Docker**

- Reads Dockerfile.
- Builds Docker image.
- Uses the ACR service connection.
- Pushes the image into Azure Container Registry.
- Uses the Azure DevOps Build ID as the image tag.

**Stage 3 – Deploy**

- Authenticates with Azure using the Azure Resource Manager service connection.
- Retrieves AKS cluster credentials.
- Deploys the application using Helm.
- Uses the image tag generated during the build.
- Waits for the Kubernetes rollout to complete.

Important implementation detail: the Helm chart's `values.yaml` must define `image.repository` and `image.tag`, and its Deployment template must use those values. Also, the deployment name in the `kubectl rollout status` command must match the actual Deployment generated by your Helm chart.

# **10. Real-Time Troubleshooting Scenarios**

These scenarios are particularly important for DevOps interviews.

## **Scenario 1: Docker image is not pushing to ACR**

**Problem:**

Pipeline fails with:

```
unauthorized: authentication required
```

Possible reasons:

- Incorrect ACR credentials.
- Service connection issue.
- Missing ACR push permissions.
- Expired service principal credentials.
- Incorrect registry name.

Troubleshooting:

```
az acr login --name myacrregistry
```

Check the registry:

```
az acr show --name myacrregistry
```

Verify that the pipeline identity has the required image-push role.

## **Scenario 2: AKS Pod is showing ImagePullBackOff**

**Problem:**

```
NAME       READY   STATUS
myapp      0/1     ImagePullBackOff
```

Possible reasons:

- Image does not exist in ACR.
- Incorrect image name.
- Incorrect image tag.
- AKS does not have permission to pull images.
- Private registry authentication problem.

Troubleshooting:

```
kubectl describe pod myapp
```

Check image:

```
az acr repository show-tags \
  --name myacrregistry \
  --repository myapp
```

Attach ACR:

```
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --attach-acr myacrregistry
```

## **Scenario 3: Pod is showing CrashLoopBackOff**

**Problem:**

Application container repeatedly starts and crashes.

Possible reasons:

- Application startup failure.
- Incorrect environment variables.
- Missing configuration.
- Database connection failure.
- Application port or configuration issue.
- Insufficient memory.

Troubleshooting:

```
kubectl logs <pod-name>
```

Check previous container logs:

```
kubectl logs <pod-name> --previous
```

Describe Pod:

```
kubectl describe pod <pod-name>
```

## **Scenario 4: AKS deployment is stuck**

**Problem:**

Pipeline deployment stage is taking too long.

Possible reasons:

- New Pods are not becoming Ready.
- Image pull failure.
- Insufficient node resources.
- Readiness probe failure.
- Incorrect configuration.
- Scheduling problems.

Commands:

```
kubectl rollout status deployment/myapp
```

```
kubectl get pods -o wide
```

```
kubectl describe deployment myapp
```

```
kubectl get events --sort-by=.metadata.creationTimestamp
```

## **Scenario 5: New deployment is causing application errors**

**Problem:**

Version 2 was deployed, but application requests are failing.

Solution:

First, investigate the logs and deployment health.

If rollback is required:

```
kubectl rollout undo deployment/myapp
```

Verify:

```
kubectl rollout status deployment/myapp
```

## **Scenario 6: Helm deployment fails**

**Problem:**

```
Error: UPGRADE FAILED
```

Possible reasons:

- Invalid Helm template.
- Incorrect values file.
- Kubernetes resource conflict.
- Insufficient RBAC permissions.
- Invalid image configuration.

Troubleshooting:

```
helm lint ./myapp-chart
```

```
helm template myapp ./myapp-chart
```

```
helm status myapp
```

```
helm history myapp
```

# **11. Important Interview Questions and Answers**

### **Q1. Explain the complete Docker-to-AKS deployment process.**

**Answer:**

First, developers push application code into the source code repository. Azure DevOps triggers the CI pipeline and builds the application using Maven. After successful compilation and testing, we build a Docker image using the Dockerfile.

We then authenticate with Azure Container Registry using a service connection and push the Docker image with a unique tag.

In the CD stage, we authenticate with AKS and deploy the application using Kubernetes manifests or Helm charts. Kubernetes pulls the image from ACR and creates the required Pods. We verify deployment health using rollout status, Pod status, and application logs.

### **Q2. What is the difference between ACR and AKS?**

| ACR                       | AKS                              |
| ------------------------- | -------------------------------- |
| Container registry        | Managed Kubernetes service       |
| Stores Docker images      | Runs containerized applications  |
| Used for image management | Used for container orchestration |
| Provides image storage    | Provides scheduling and scaling  |
| Similar to AWS ECR        | Similar to AWS EKS               |

### **Q3. How does Kubernetes know which Docker image to deploy?**

We specify the image name and tag inside the Kubernetes Deployment YAML file.

Example:

```
containers:
  - name: myapp
    image: myacrregistry.azurecr.io/myapp:v1
```

The Kubernetes scheduler assigns the Pod to a node, and the node's container runtime pulls the required image using its registry permissions.

### **Q4. What is the difference between Helm and Kubernetes YAML?**

Kubernetes YAML directly defines resources such as Deployments and Services.

Helm uses reusable templates and values files to generate Kubernetes YAML dynamically.

Helm is useful when deploying the same application across multiple environments.

### **Q5. How do you deploy an application without downtime?**

I use Kubernetes rolling deployment with appropriate `maxSurge` and `maxUnavailable` settings.

I also configure readiness and liveness probes, ensure enough cluster capacity, and monitor application health during deployment.

For more advanced deployment requirements, I can use Blue-Green or Canary deployment strategies.

### **Q6. How do you rollback a failed deployment?**

For Kubernetes Deployment:

```
kubectl rollout undo deployment/myapp
```

For Helm:

```
helm rollback myapp <revision>
```

After rollback, I verify Pod health, rollout status, and application logs.

### **Q7. What is the difference between Docker Hub and ACR?**

Docker Hub is a general-purpose container registry service, whereas ACR is Azure's managed private container registry that integrates with Azure identity, access management, and AKS.

### **Q8. How do you pass environment-specific configurations?**

I use separate Helm values files or Kubernetes ConfigMaps and Secrets.

For example:

```
values-dev.yaml
values-qa.yaml
values-prod.yaml
```

This allows us to deploy the same application image with different configurations in each environment.

### **Q9. What happens if the image tag is incorrect?**

Kubernetes cannot pull the requested image and the Pod may enter `ErrImagePull` or `ImagePullBackOff`.

I verify the repository and tag in ACR and correct the Deployment image reference.

### **Q10. What is the difference between rolling update and rollback?**

Rolling update is used to gradually deploy a new application version.

Rollback is used to revert to an earlier stable application version when the new deployment causes issues.

# **12. Important Commands – Quick Revision**

| Task                | Command                                                              |
| ------------------- | -------------------------------------------------------------------- |
| Build Docker image  | `docker build -t myapp:v1 .`                                         |
| List images         | `docker images`                                                      |
| Run container       | `docker run -d -p 8080:8080 myapp:v1`                                |
| Tag image           | `docker tag myapp:v1 myacr.azurecr.io/myapp:v1`                      |
| Login to ACR        | `az acr login --name myacr`                                          |
| Push image          | `docker push myacr.azurecr.io/myapp:v1`                              |
| Pull image          | `docker pull myacr.azurecr.io/myapp:v1`                              |
| Get AKS credentials | `az aks get-credentials -g rg -n aks`                                |
| Check nodes         | `kubectl get nodes`                                                  |
| Apply YAML          | `kubectl apply -f deployment.yaml`                                   |
| Check Pods          | `kubectl get pods`                                                   |
| Check Services      | `kubectl get svc`                                                    |
| Pod logs            | `kubectl logs pod-name`                                              |
| Describe Pod        | `kubectl describe pod pod-name`                                      |
| Update image        | `kubectl set image deployment/myapp myapp=myacr.azurecr.io/myapp:v2` |
| Rollout status      | `kubectl rollout status deployment/myapp`                            |
| Rollback            | `kubectl rollout undo deployment/myapp`                              |
| Helm install        | `helm install myapp ./chart`                                         |
| Helm upgrade        | `helm upgrade myapp ./chart`                                         |
| Helm history        | `helm history myapp`                                                 |
| Helm rollback       | `helm rollback myapp 1`                                              |

# **13. What You Should Be Able to Explain in an Interview**

**Docker and Kubernetes integration – Interview preparation checklist**

0 of 18 completed

0%

Explain Docker image and container differences

Write a Dockerfile for a Java application

Build and tag Docker images

Push Docker images to ACR

Explain ACR authentication and permissions

Write Kubernetes Deployment YAML

Write Kubernetes Service YAML

Explain ConfigMaps and Secrets

Explain Helm chart structure

Deploy Helm charts to different environments

Explain AKS architecture

Configure Azure DevOps service connections

Create an end-to-end Docker-to-AKS pipeline

Explain Kubernetes rolling deployments

Explain Blue-Green and Canary deployments

Perform Kubernetes and Helm rollback

Troubleshoot ImagePullBackOff and CrashLoopBackOff

Troubleshoot failed AKS deployments

Reset checklist

## **14. Real-Time Project Explanation for Interviews**

You can use the following answer when an interviewer asks:

**"How have you implemented Docker and Kubernetes integration in Azure DevOps?"**

"I worked on an application deployment workflow using Azure DevOps, Docker, Azure Container Registry, and Azure Kubernetes Service.

We maintained the application source code in Git. Whenever developers pushed changes to the configured branch, the Azure DevOps CI pipeline was triggered.

In the CI stage, we used Maven to compile the Java application and execute unit tests. After successful validation, we created a Docker image using the Dockerfile.

We authenticated with Azure Container Registry through an Azure DevOps service connection, tagged the image using the build ID, and pushed it to ACR.

In the CD stage, we authenticated with the AKS cluster and deployed the application using Helm charts and Kubernetes manifests.

We maintained separate configuration files for development, QA, and production environments. Kubernetes Deployments handled rolling updates, and we monitored the rollout status to ensure that the new Pods became healthy.

If a deployment caused issues, we used Kubernetes rollout undo or Helm rollback to restore the previous stable version.

We also troubleshot common issues such as ImagePullBackOff, CrashLoopBackOff, failed deployments, and readiness probe failures."

**My recommendation:** For an Azure DevOps Engineer interview, give extra attention to the complete Azure DevOps → Docker → ACR → AKS workflow, Helm deployment, service connections, and troubleshooting. These are the areas where interviewers can easily move from theoretical questions to practical scenarios.
