# **Azure Cloud Integration – Detailed Interview Notes**

These notes cover all the Azure cloud services mentioned in your syllabus, from beginner to advanced level, with practical DevOps scenarios, architecture, commands, YAML examples, troubleshooting, and interview questions.

The focus is on **Azure DevOps Engineer / AWS DevOps Engineer / Cloud Engineer / SRE interviews**, especially how Azure services integrate with CI/CD pipelines.

# **1. Azure Cloud Integration – Introduction**

## **1.1 What is Azure Cloud Integration?**

Azure Cloud Integration means connecting different Azure cloud services, infrastructure components, applications, containers, storage, monitoring tools, and deployment pipelines to build, deploy, operate, and monitor applications.

For example, consider a Java-based application:

1. Developers push source code to Azure Repos.
2. Azure Pipelines triggers a CI pipeline.
3. Maven builds the Java application.
4. Docker builds a container image.
5. The image is pushed to Azure Container Registry (ACR).
6. Azure Kubernetes Service (AKS) pulls the image.
7. The application runs inside AKS.
8. Azure Key Vault provides secrets and certificates.
9. Azure Monitor collects infrastructure metrics.
10. Application Insights monitors application performance and exceptions.

This is an example of end-to-end Azure Cloud Integration.

## **1.2 Azure Cloud Integration Architecture**

[Kubernetes vs Docker | Microsoft Azure](https://images.openai.com/static-rsc-4/582VRTJh02JxEc-yvG7DWDa-E0KF8Du7xYwIRZkq5E-ULXWRTHxfFJ9R3Vj0t953NRBetrvifFcPmRngMdBgmt2Xldcm6Bs4kUI7Hd4UucRY_XXzfQ5NLhZJRpsUgaq-NOFV8qRUv3jAhk-Sa9O9ElCCZ8EODBd72eWWY2hSYvM?purpose=inline)

[azure.microsoft.com](https://azure.microsoft.com/en-in/resources/cloud-computing-dictionary/kubernetes-vs-docker?utm_source=chatgpt.com)

**Typical application deployment flow:**

```
             Developer
                 |
                 v
          Azure Repos (Git)
                 |
                 v
          Azure Pipelines
                 |
          +------+------+
          |             |
          v             v
       Maven         SonarQube
          |
          v
      Docker Build
          |
          v
   Azure Container Registry
          |
          v
   Azure Kubernetes Service
          |
          v
     Application Pods
          |
     +----+---------+
     |              |
     v              v
 Azure Key Vault  Azure Monitor
                    |
                    v
             Application Insights
```

## **1.3 Important Azure Services**

| Service              | Purpose                               |
| -------------------- | ------------------------------------- |
| Resource Groups      | Logical grouping of Azure resources   |
| Virtual Machines     | Cloud-based virtual servers           |
| AKS                  | Managed Kubernetes service            |
| ACR                  | Container image registry              |
| App Services         | Managed application hosting           |
| Azure Storage        | Object, file, queue and table storage |
| Key Vault            | Secrets, keys and certificates        |
| Azure Monitor        | Monitoring and observability          |
| Application Insights | Application performance monitoring    |
| Azure CLI            | Command-line management               |
| Azure PowerShell     | PowerShell-based Azure management     |

# **2. Azure Resource Groups**

## **2.1 What is an Azure Resource Group?**

An Azure Resource Group is a logical container used to organize and manage related Azure resources.

It allows administrators and DevOps engineers to manage multiple Azure resources together.

For example, consider an application called BankingApp.

You can create a resource group:

```
rg-banking-dev
```

Inside this resource group, you can create:

```
rg-banking-dev
     |
     |---- Azure Virtual Machine
     |
     |---- Azure Storage Account
     |
     |---- Azure Key Vault
     |
     |---- Azure App Service
     |
     |---- Azure Monitor Resources
```

All these resources belong to the same logical resource group.

## **2.2 Why Do We Use Resource Groups?**

Resource Groups help with:

1. Resource organization.
2. Access management.
3. Cost tracking and reporting.
4. Resource lifecycle management.
5. Resource deployment.
6. Resource deletion.
7. Applying Azure policies.
8. Infrastructure management using Terraform or ARM templates.

## **2.3 Resource Group Characteristics**

**1. Logical container**

A resource group is a logical grouping of resources, not a physical data center or server.

**2. Resource location**

Every resource group has a location where its metadata is stored.

Important: Resources inside a resource group can exist in different Azure regions, depending on the resource type and its supported configuration.

**3. Lifecycle management**

You can deploy, update, or delete resources individually or manage the group as a whole.

When you delete a resource group, Azure attempts to delete all resources inside it.

**4. Access control**

You can assign RBAC roles at the resource group level.

For example:

- Developer: Contributor access.
- DevOps Engineer: Contributor access.
- Security Team: Reader access.
- Administrator: Owner access.

**5. Resource organization**

You can create separate resource groups for different environments.

```
rg-banking-dev
rg-banking-qa
rg-banking-uat
rg-banking-prod
```

This makes environment management easier.

## **2.4 Resource Group vs Subscription vs Management Group**

This is a very common interview question.

| Feature  | Management Group        | Subscription                | Resource Group          |
| -------- | ----------------------- | --------------------------- | ----------------------- |
| Purpose  | Organize subscriptions  | Billing and access boundary | Organize resources      |
| Contains | Subscriptions           | Resource groups             | Resources               |
| Scope    | Higher-level governance | Subscription-level          | Resource-level grouping |
| Policy   | Can apply               | Can apply                   | Can apply               |
| RBAC     | Supported               | Supported                   | Supported               |

Hierarchy:

```
Microsoft Entra Tenant
       |
       v
Management Group
       |
       v
Subscription
       |
       v
Resource Group
       |
       v
Azure Resources
```

## **2.5 Azure CLI Commands**

Login:

```
az login
```

List subscriptions:

```
az account list --output table
```

Select subscription:

```
az account set --subscription "SUBSCRIPTION_ID"
```

Create resource group:

```
az group create \
  --name rg-banking-dev \
  --location centralindia
```

List resource groups:

```
az group list --output table
```

Show resource group details:

```
az group show \
  --name rg-banking-dev
```

Delete resource group:

```
az group delete \
  --name rg-banking-dev \
  --yes
```

## **2.6 Resource Groups in Azure DevOps**

Suppose you want to deploy infrastructure using Terraform.

The pipeline can:

1. Authenticate with Azure.
2. Select the required subscription.
3. Create or reference a resource group.
4. Deploy infrastructure into that resource group.
5. Deploy the application.

Example:

```
az group create \
  --name rg-myapp-dev \
  --location centralindia

terraform init

terraform plan

terraform apply -auto-approve
```

## **2.7 Interview Questions**

**Q1. What is an Azure Resource Group?**

An Azure Resource Group is a logical container used to organize related Azure resources. It helps manage resource deployment, access control, policies, monitoring, and lifecycle management.

**Q2. Can one resource group contain resources from different Azure regions?**

Yes. A resource group can contain resources from different regions, although some resource types have regional limitations.

**Q3. Can one Azure resource belong to multiple resource groups?**

No. An individual Azure resource belongs to only one resource group at a time.

**Q4. What happens when we delete a resource group?**

Azure attempts to delete all resources contained in that resource group. Therefore, deleting a resource group should be treated as a potentially destructive operation.

**Q5. What is the difference between resource group and subscription?**

A subscription is a billing and management boundary that contains resource groups. A resource group is a logical container for Azure resources.

# **3. Azure Virtual Machines (VMs)**

## **3.1 What is an Azure Virtual Machine?**

Azure Virtual Machine is an Infrastructure as a Service (IaaS) offering that allows you to create virtual servers in Microsoft Azure.

You can use Azure VMs to run:

- Windows Server.
- Linux operating systems.
- Web applications.
- Databases.
- Jenkins servers.
- Docker workloads.
- Build agents.
- Application servers.

For example, you can create an Ubuntu VM in Azure and install Jenkins on it.

[Run a Windows VM on Azure - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/2xpNoFWvMqwPeL2Kz60Dc7wBL_YukNWa1dK8Gxe9GJj_lbnGFn4kCk-jyHwoF9iO_f3n8O0rOeHdrD22qiBIwvkh-iPAXgn4em1D0LxGL4gPPgKxysrhvORsCd6NdIWrC-JaWU4JqFPry9dZstT_BZgVfYaUd1PJXLY4we0Y7yU?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/n-tier/windows-vm?utm_source=chatgpt.com)

## **3.2 Azure VM Architecture**

An Azure VM generally consists of the following components:

**1. VM Size**

Defines CPU, RAM, and other compute capabilities.

Examples:

- Standard_B2s
- Standard_D2s_v5
- Standard_D4s_v5

**2. Operating System Disk**

Contains the operating system.

Examples:

- Ubuntu.
- Red Hat Enterprise Linux.
- Windows Server.

**3. Data Disk**

Used to store application data, logs, databases, and other files.

**4. Network Interface Card (NIC)**

Connects the VM to an Azure Virtual Network.

**5. Virtual Network (VNet)**

Provides private network connectivity.

**6. Network Security Group (NSG)**

Controls inbound and outbound network traffic through security rules.

**7. Public IP**

Provides internet-facing connectivity when configured.

**8. Managed Identity**

Allows the VM to authenticate to supported Azure services without storing credentials.

## **3.3 Azure VM Networking**

Example:

```
             Internet
                 |
                 v
             Public IP
                 |
                 v
           Network Security
               Group
                 |
                 v
             Azure VNet
                 |
                 v
              Subnet
                 |
                 v
            Azure VM
```

### **What is NSG?**

Network Security Group is used to control network traffic.

For example:

| Port | Protocol | Purpose |
| ---- | -------- | ------- |
| 22   | TCP      | SSH     |
| 80   | TCP      | HTTP    |
| 443  | TCP      | HTTPS   |
| 3389 | TCP      | RDP     |
| 8080 | TCP      | Jenkins |

Example NSG rules:

- Allow port 22 from an approved administrator IP.
- Allow port 443 from the internet if hosting a public HTTPS service.
- Deny unnecessary inbound traffic.

Never expose SSH or RDP to the entire internet without a strong security requirement and additional controls.

## **3.4 How to Create an Azure VM Using CLI**

Login:

```
az login
```

Create resource group:

```
az group create \
  --name rg-vm-dev \
  --location centralindia
```

Create Ubuntu VM:

```
az vm create \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys
```

Open an SSH connection:

```
az vm show \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev \
  --show-details \
  --query publicIps \
  --output tsv
```

Then:

```
ssh azureuser@PUBLIC_IP
```

## **3.5 Important Azure VM Operations**

Start VM:

```
az vm start \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev
```

Stop VM:

```
az vm stop \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev
```

Deallocate VM:

```
az vm deallocate \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev
```

Restart VM:

```
az vm restart \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev
```

List VMs:

```
az vm list --output table
```

Check VM details:

```
az vm show \
  --resource-group rg-vm-dev \
  --name vm-ubuntu-dev
```

Important interview point:

**Stopping vs Deallocating**

- Stop: Shuts down the guest OS. Depending on how it is stopped, the VM may remain allocated and continue to incur compute charges.
- Deallocate: Releases the compute allocation. VM compute charges generally stop, but disks and other associated resources can still incur charges.

## **3.6 Azure VM Scale Sets (VMSS)**

Azure Virtual Machine Scale Sets allow you to create and manage a group of identical or similarly configured VMs.

They are useful when applications require automatic scaling.

Example:

```
           Load Balancer
                 |
       +---------+---------+
       |         |         |
       v         v         v
      VM1       VM2       VM3
```

If traffic increases, VMSS can scale out.

Example:

```
Minimum instances = 2
Maximum instances = 10
```

When CPU usage increases beyond a configured threshold, additional VMs can be added.

## **3.7 Azure VM Backup and Availability**

Important concepts:

- Azure Backup: Protects VM data and supports recovery.
- Availability Zones: Separate physical locations within an Azure region.
- Availability Sets: Help distribute VMs across fault and update domains.
- Managed Disks: Azure-managed disk storage.
- Azure Site Recovery: Supports disaster recovery and replication scenarios.

## **3.8 Practical DevOps Use Cases**

As a DevOps Engineer, you might use Azure VMs for:

1. Hosting Jenkins.
2. Running self-hosted Azure DevOps agents.
3. Installing Docker.
4. Hosting monitoring tools.
5. Running legacy applications.
6. Executing deployment scripts.
7. Hosting build and automation infrastructure.

## **3.9 Interview Questions**

**Q1. What is Azure VM?**

Azure VM is an IaaS service that provides virtualized compute resources in Azure. It allows users to control the operating system, installed software, configurations, and application workloads.

**Q2. What is the difference between Azure VM and App Service?**

Azure VM provides more control over the operating system and infrastructure, whereas App Service is a managed PaaS service where Azure handles much of the underlying infrastructure.

**Q3. What is an NSG?**

An NSG is a network security feature that controls inbound and outbound traffic using rules based on IP addresses, ports, protocols, and priorities.

**Q4. What is VMSS?**

VM Scale Sets allow you to deploy and manage multiple VM instances with automatic scaling and load balancing capabilities.

**Q5. How do you troubleshoot a VM that is not accessible?**

I would check:

1. VM power state.
2. Public or private IP address.
3. NSG inbound rules.
4. VNet and subnet configuration.
5. Routing and firewall settings.
6. SSH/RDP service status.
7. Boot diagnostics.
8. VM health and Azure platform status.

# **4. Azure Kubernetes Service (AKS)**

## **4.1 What is AKS?**

Azure Kubernetes Service (AKS) is Microsoft's managed Kubernetes service.

It allows organizations to deploy, manage, scale, and operate containerized applications using Kubernetes.

Azure manages much of the Kubernetes control-plane infrastructure, while users manage worker node pools and application workloads.

[Container & Kubernetes Guide - Wasil Zafar](https://images.openai.com/static-rsc-4/ERBdXo9LFVBsRYiXmsUtQM7VuqxxQMI8VhsdzDAcLMDObf3RfyPndwjyIn-wRiuI_Ly0h9ws_WNXw9vHvj72KtjxKgbITcom3Qxenpkl5_eK8em5lvHSOt17G7Uw7vFtKr9yUi_q1FicUILDFfUru_k56ZI1YRXJBozEHajcyfE?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/cloud-computing/cloud-container-kubernetes-guide.html?utm_source=chatgpt.com)

## **4.2 Why Do We Use AKS?**

AKS is used for:

1. Container orchestration.
2. Microservices deployment.
3. Application scaling.
4. High availability.
5. Rolling updates.
6. Container management.
7. Self-healing applications.
8. CI/CD integration.
9. Service discovery.
10. Load balancing.

## **4.3 AKS Architecture**

AKS has two major components.

### **A. Control Plane**

The control plane manages the Kubernetes cluster.

Important components:

**1. API Server**

The API Server is the central communication point for Kubernetes.

All Kubernetes operations communicate through the API Server.

Example:

```
kubectl get pods
```

The kubectl client sends a request to the API Server.

**2. Scheduler**

The scheduler decides which worker node should run a newly created Pod.

It considers:

- CPU availability.
- Memory availability.
- Node selectors.
- Taints and tolerations.
- Affinity and anti-affinity.
- Resource requests.

**3. Controller Manager**

Maintains the desired state of the cluster.

For example, if a Deployment requires three replicas but only two Pods are running, the controllers work to create another Pod.

**4. etcd**

Stores Kubernetes cluster state and configuration.

In AKS, Microsoft manages the control-plane infrastructure, including the managed etcd service.

### **B. Worker Nodes**

Worker nodes execute application workloads.

They contain:

- Kubelet.
- Container runtime.
- Networking components.
- Pods.
- Application containers.

Example:

```
              AKS Cluster
                   |
          +--------+--------+
          |                 |
          v                 v
      Control Plane     Worker Nodes
          |                 |
      API Server        Node 1
      Scheduler          |
      Controllers      +--+--+
      etcd              |     |
                       Pod1  Pod2
```

## **4.4 Important Kubernetes Objects in AKS**

| Component         | Purpose                                        |
| ----------------- | ---------------------------------------------- |
| Pod               | Smallest deployable Kubernetes unit            |
| Deployment        | Manages stateless application replicas         |
| Service           | Exposes Pods through a stable network endpoint |
| ConfigMap         | Stores non-sensitive configuration             |
| Secret            | Stores sensitive configuration data            |
| Namespace         | Logically separates workloads                  |
| Ingress           | Manages external HTTP/HTTPS routing            |
| StatefulSet       | Manages stateful workloads                     |
| DaemonSet         | Runs a Pod on selected nodes                   |
| Persistent Volume | Represents storage in the cluster              |
| HPA               | Automatically scales Pod replicas              |
| Network Policy    | Controls Pod-to-Pod network communication      |

## **4.5 Create AKS Cluster Using Azure CLI**

Create resource group:

```
az group create \
  --name rg-aks-dev \
  --location centralindia
```

Create AKS cluster:

```
az aks create \
  --resource-group rg-aks-dev \
  --name aks-banking-dev \
  --node-count 2 \
  --node-vm-size Standard_D2s_v5 \
  --generate-ssh-keys \
  --attach-acr acrbankingdev
```

Note: The ACR must exist before using `--attach-acr`.

Get AKS credentials:

```
az aks get-credentials \
  --resource-group rg-aks-dev \
  --name aks-banking-dev
```

Check cluster nodes:

```
kubectl get nodes
```

Check Pods:

```
kubectl get pods -A
```

Check Deployments:

```
kubectl get deployments -A
```

## **4.6 AKS Deployment YAML Example**

Suppose you have a Docker image stored in ACR:

```
acrbankingdev.azurecr.io/banking-app:v1
```

Create a Kubernetes deployment:

```

apiVersion: apps/v1
kind: Deployment

metadata:
  name: banking-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: banking-app

  template:
    metadata:
      labels:
        app: banking-app

    spec:
      containers:
        - name: banking-container

          image: acrbankingdev.azurecr.io/banking-app:v1

          ports:
            - containerPort: 8080

          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"

            limits:
              cpu: "500m"
              memory: "512Mi"

```

Apply deployment:

```
kubectl apply -f deployment.yaml
```

Check Pods:

```
kubectl get pods
```

Check deployment:

```
kubectl get deployment banking-app
```

## **4.7 Expose Application Using Kubernetes Service**

```
apiVersion: v1
kind: Service

metadata:
  name: banking-service

spec:
  type: LoadBalancer

  selector:
    app: banking-app

  ports:
    - port: 80
      targetPort: 8080
```

Apply:

```
kubectl apply -f service.yaml
```

Check service:

```
kubectl get svc
```

Azure provisions an external load balancer for a supported LoadBalancer service configuration.

## **4.8 AKS Autoscaling**

There are two important types of scaling.

**1. Horizontal Pod Autoscaler (HPA)**

HPA increases or decreases the number of Pod replicas.

Example:

```
Minimum replicas = 2
Maximum replicas = 10
CPU target = 70%
```

If CPU usage increases, HPA can increase Pod replicas, provided the required metrics and resources are available.

Example YAML:

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: banking-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: banking-app

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

**2. Cluster Autoscaler**

Cluster Autoscaler adjusts the number of worker nodes based on scheduling requirements.

Example:

```
Minimum Nodes = 2
Maximum Nodes = 5
```

If Pods cannot be scheduled because of insufficient node resources, Cluster Autoscaler may add nodes.

**Difference:**

| HPA                            | Cluster Autoscaler                                             |
| ------------------------------ | -------------------------------------------------------------- |
| Scales Pods                    | Scales worker nodes                                            |
| Application-level scaling      | Infrastructure-level scaling                                   |
| Changes replica count          | Changes node count                                             |
| Responds to configured metrics | Responds to unschedulable Pods and node utilization conditions |

## **4.9 AKS and Azure DevOps Integration**

A typical CI/CD pipeline:

```
Developer
    |
    v
Azure Repos
    |
    v
Azure Pipelines
    |
    v
Maven Build
    |
    v
Docker Build
    |
    v
Azure Container Registry
    |
    v
AKS Deployment
    |
    v
Application Running
```

Example deployment task:

```
- task: KubernetesManifest@1
  displayName: Deploy to AKS
  inputs:
    action: deploy
    kubernetesServiceConnection: 'aks-connection'
    namespace: 'default'
    manifests: |
      k8s/deployment.yaml
      k8s/service.yaml
    containers: |
      acrbankingdev.azurecr.io/banking-app:$(Build.BuildId)
```

The Kubernetes service connection provides the pipeline with access to the AKS cluster.

## **4.10 AKS Troubleshooting Commands**

Check Pods:

```
kubectl get pods -A
```

Describe Pod:

```
kubectl describe pod POD_NAME
```

View logs:

```
kubectl logs POD_NAME
```

Previous container logs:

```
kubectl logs POD_NAME --previous
```

Check events:

```
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check node resources:

```
kubectl top nodes
```

Check Pod resources:

```
kubectl top pods
```

Check services:

```
kubectl get svc
```

Check endpoints:

```
kubectl get endpoints
```

### **Common AKS Problems**

| Problem             | Possible Reason                                        |
| ------------------- | ------------------------------------------------------ |
| CrashLoopBackOff    | Application crashes repeatedly                         |
| ImagePullBackOff    | Image not found or authentication failure              |
| Pending Pod         | Insufficient resources or scheduling constraints       |
| OOMKilled           | Container exceeded its memory limit                    |
| Node NotReady       | Node health or networking issue                        |
| Service unavailable | Incorrect selector, endpoints or network configuration |
| Ingress failure     | Ingress controller, DNS or TLS configuration issue     |

## **4.11 AKS Interview Questions**

**Q1. What is AKS?**

AKS is a managed Kubernetes service provided by Microsoft Azure. It simplifies Kubernetes cluster deployment and management.

**Q2. What is the difference between AKS and Kubernetes?**

Kubernetes is an open-source container orchestration platform. AKS is Microsoft's managed Kubernetes offering built on Kubernetes.

**Q3. How does AKS pull images from ACR?**

AKS can access ACR through an appropriately configured managed identity and the required AcrPull permission. The `--attach-acr` option can configure this integration for supported registry configurations.

**Q4. What is the difference between HPA and Cluster Autoscaler?**

HPA scales application Pods, whereas Cluster Autoscaler scales the underlying worker nodes.

**Q5. How do you troubleshoot ImagePullBackOff in AKS?**

I check:

1. Image name.
2. Image tag.
3. ACR repository.
4. ACR authentication.
5. Managed identity permissions.
6. Network connectivity.
7. Pod events.

**Q6. How do you deploy a new application version in AKS?**

I update the container image tag in the Deployment manifest and apply the updated manifest using kubectl or an Azure DevOps pipeline. Kubernetes performs a rolling update based on the Deployment strategy.

# **5. Azure Container Registry (ACR)**

## **5.1 What is Azure Container Registry?**

Azure Container Registry (ACR) is a private container registry service provided by Microsoft Azure.

It is used to store and manage container images and related OCI artifacts.

In simple terms, ACR is similar to:

- Docker Hub.
- AWS Elastic Container Registry (ECR).
- Google Artifact Registry.

ACR allows organizations to securely store Docker images and make them available to services such as AKS, Azure Container Apps, and Azure App Service.

[ACR - Azure Container Registry](https://images.openai.com/static-rsc-4/ZaJnlQvFZpkVTK8uXbYQABp9dDMrfTTroMVySKpGdaUjNUmsDWeWS8qaT_-QjqbsNu0EJyKainwopMTCy5yZIaH1HKVPvr3zNbuqWPXxIDnI2cexRIbW509LMnNRhdG0jYkAnSS9dU0NW3gyrJUKfWepnE49PdMpAksWXcbLWfM?purpose=inline)

[pt.linkedin.com](https://pt.linkedin.com/pulse/acr-azure-container-registry-erick-medeiros?utm_source=chatgpt.com)

## **5.2 Why Do We Use ACR?**

ACR is used for:

1. Storing Docker images.
2. Managing image versions.
3. Private container image storage.
4. Integrating with CI/CD pipelines.
5. Deploying applications to AKS.
6. Managing image security.
7. Scanning images for vulnerabilities using supported security integrations.
8. Replicating images across regions with supported registry configurations.

## **5.3 ACR Architecture**

```
       Developer
           |
           v
      Source Code
           |
           v
      Docker Build
           |
           v
     Docker Image
           |
           v
   Azure Container Registry
           |
           v
     Image Repository
           |
       +---+---+
       |       |
       v       v
      AKS    App Service
       |       |
       v       v
   Containers Applications
```

## **5.4 Important ACR Terminology**

**1. Registry**

A registry is the Azure resource that stores container images.

Example:

```
acrbankingdev.azurecr.io
```

**2. Repository**

A repository contains related images for an application.

Example:

```
acrbankingdev.azurecr.io/banking-app
```

**3. Image Tag**

A tag identifies a particular version of an image.

Examples:

```
banking-app:v1
banking-app:v2
banking-app:latest
```

**4. Image Digest**

A digest uniquely identifies an image manifest using a cryptographic hash.

Example:

```
sha256:abcd1234...
```

Digest-based deployment is useful when you need an immutable reference to a specific image.

**5. Image Pull**

Downloading an image from ACR to a container runtime.

**6. Image Push**

Uploading a locally built image to ACR.

## **5.5 ACR Pricing and SKUs**

ACR offers different service tiers:

| SKU      | Description                                                                   |
| -------- | ----------------------------------------------------------------------------- |
| Basic    | Entry-level registry for learning and development                             |
| Standard | Higher storage and throughput capabilities                                    |
| Premium  | Advanced capabilities such as geo-replication and private networking features |

Choose the SKU based on storage, performance, networking, and availability requirements.

## **5.6 Create ACR Using Azure CLI**

Create resource group:

```
az group create \
  --name rg-banking-dev \
  --location centralindia
```

Create ACR:

```
az acr create \
  --resource-group rg-banking-dev \
  --name acrbankingdev \
  --sku Basic
```

Login to ACR:

```
az acr login \
  --name acrbankingdev
```

Check registry details:

```
az acr show \
  --name acrbankingdev \
  --resource-group rg-banking-dev
```

List registries:

```
az acr list --output table
```

## **5.7 Build and Push Docker Image to ACR**

Suppose you have a Java application with a Dockerfile.

Build the Docker image:

```
docker build -t banking-app:v1 .
```

Tag the image:

```
docker tag banking-app:v1 \
  acrbankingdev.azurecr.io/banking-app:v1
```

Login to ACR:

```
az acr login --name acrbankingdev
```

Push image:

```
docker push \
  acrbankingdev.azurecr.io/banking-app:v1
```

List repositories:

```
az acr repository list \
  --name acrbankingdev \
  --output table
```

List image tags:

```
az acr repository show-tags \
  --name acrbankingdev \
  --repository banking-app \
  --output table
```

Delete an image tag:

```
az acr repository delete \
  --name acrbankingdev \
  --image banking-app:v1
```

Be careful: Deleting a tag can affect workloads that depend on that image reference.

## **5.8 ACR Integration with AKS**

This is one of the most important DevOps interview topics.

AKS needs permission to pull container images from ACR.

There are different authentication approaches:

**Method 1: Managed Identity**

The recommended approach for many Azure-native deployments.

You assign the required image-pull permission to the AKS kubelet identity.

Example:

```
az aks update \
  --name aks-banking-dev \
  --resource-group rg-banking-dev \
  --attach-acr acrbankingdev
```

This configures the supported ACR integration and grants the necessary pull access.

**Method 2: Kubernetes Image Pull Secret**

You can create a Kubernetes Secret containing registry credentials.

Example:

```
kubectl create secret docker-registry acr-secret \
  --docker-server=acrbankingdev.azurecr.io \
  --docker-username=USERNAME \
  --docker-password=PASSWORD
```

Then reference it in your Pod specification:

```
spec:
  imagePullSecrets:
    - name: acr-secret
```

For production, prefer managed identity or another secure identity-based method where supported instead of manually managing registry passwords.

## **5.9 ACR in Azure DevOps Pipeline**

Example pipeline:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:

- task: Docker@2
  displayName: Build and Push Image
  inputs:
    command: buildAndPush
    repository: banking-app
    dockerfile: Dockerfile
    containerRegistry: acr-service-connection
    tags: |
      $(Build.BuildId)
      latest
```

Here:

- Docker\@2 builds and pushes the image.
- `containerRegistry` references an Azure DevOps Docker Registry service connection.
- `repository` specifies the image repository.
- `tags` specifies image versions.

## **5.10 ACR Security Best Practices**

1. Use managed identities wherever possible.
2. Avoid hardcoding passwords.
3. Use private endpoints where required.
4. Disable public network access when appropriate.
5. Enable vulnerability scanning through supported security tooling.
6. Use immutable image digests for production deployments.
7. Implement image retention policies.
8. Avoid using `latest` as the only production image tag.
9. Use least-privilege access.
10. Enable diagnostic logging.

## **5.11 Interview Questions**

**Q1. What is ACR?**

ACR is a managed private container registry service in Azure used to store and manage Docker and OCI container images.

**Q2. What is the difference between Docker Hub and ACR?**

Docker Hub is a general-purpose container registry, whereas ACR is integrated with Azure identity, networking, AKS, and Azure DevOps services.

**Q3. How do you push an image to ACR?**

I build the image using Docker, authenticate with ACR using Azure CLI or a service connection, tag the image with the ACR login server, and push it to the registry.

**Q4. How does AKS authenticate with ACR?**

AKS can use its kubelet managed identity with the required image-pull permission to pull images from ACR.

**Q5. What is the difference between image tag and digest?**

A tag is a human-readable image identifier that can potentially be changed. A digest is a content-based immutable identifier for an image manifest.

# **6. Azure App Services**

## **6.1 What is Azure App Service?**

Azure App Service is a Platform as a Service (PaaS) offering used to host web applications, REST APIs, and mobile application backends.

It allows developers to deploy applications without managing the underlying virtual machines, operating system patching, and much of the infrastructure maintenance.

Supported application technologies include:

- .NET.
- Java.
- Node.js.
- Python.
- PHP.
- Custom Docker containers.

[学习使用Web应用体系架构 - Azure开发者资源站，技术文章，开源书籍，技术问答 - AzureDeveloper](https://images.openai.com/static-rsc-4/Jh3nS9I_mKyq73xECj1vEQOzhH3ATHolv9iO-g2-11A_89AGZ6620_29wYyeL_nKXKiEQrHwsd9L44C9-OulzsCaUCjlADXsy65RYPQJqKh63tZAuhQD_ZWzQh2gjR6VFJeHpBzeyJvOZA-tRYl282h-k49-HJo9O47gYjzLHi4?purpose=inline)

[azuredeveloper.cn](https://www.azuredeveloper.cn/article-how-to-use-web-architecture-on-azure?utm_source=chatgpt.com)

## **6.2 Why Do We Use Azure App Service?**

App Service is useful because:

1. No need to manage underlying VMs.
2. Supports automatic scaling.
3. Supports deployment slots.
4. Provides HTTPS support.
5. Integrates with Azure DevOps.
6. Supports custom domains.
7. Integrates with Application Insights.
8. Supports managed identity.
9. Provides application configuration settings.
10. Supports deployment from container registries.

## **6.3 App Service Architecture**

```
           Users
              |
              v
           Internet
              |
              v
        Azure App Service
              |
       +------+------+
       |             |
       v             v
    Web App        REST API
       |             |
       +------+------+
              |
              v
          Database
```

The application runs on an Azure-managed hosting environment.

## **6.4 Important App Service Concepts**

### **A. App Service Plan**

An App Service Plan defines the compute resources and hosting capacity for your applications.

It determines:

- CPU and memory resources.
- Number of instances.
- Pricing tier.
- Scaling capabilities.
- Operating system and hosting capabilities.

Example:

```
App Service Plan: asp-banking-prod
        |
        +---- Web App 1
        |
        +---- Web App 2
        |
        +---- API App
```

Multiple apps can share one App Service Plan.

They share the underlying compute resources of that plan.

### **B. Web App**

A Web App is the actual application hosted on App Service.

Example:

```
bankingportal.azurewebsites.net
```

### **C. Deployment Slots**

Deployment slots are separate live environments within an App Service application.

Example:

```
Production Slot
       |
       |
   Staging Slot
```

You can deploy a new version to staging, test it, and then swap staging with production.

This helps reduce deployment downtime and deployment risk.

### **D. Application Settings**

Used to store application configuration such as:

```
DB_HOST
DB_NAME
APP_ENV
API_URL
```

Sensitive values should be stored in Key Vault or referenced through Key Vault integration instead of hardcoding secrets.

### **E. Custom Domains**

You can configure your own domain.

Example:

```
www.bankingcompany.com
```

### **F. Managed Identity**

App Service can use a system-assigned or user-assigned managed identity to access services such as Azure Key Vault without storing credentials in application configuration.

## **6.5 App Service Deployment Methods**

You can deploy applications using:

1. Azure DevOps pipelines.
2. GitHub Actions.
3. ZIP deployment.
4. Azure CLI.
5. Visual Studio.
6. Container images from ACR.
7. Supported package-based deployment methods.

## **6.6 Create App Service Using Azure CLI**

Create a resource group:

```
az group create \
  --name rg-app-dev \
  --location centralindia
```

Create an App Service Plan:

```
az appservice plan create \
  --name asp-banking-dev \
  --resource-group rg-app-dev \
  --sku B1 \
  --is-linux
```

Create a Web App:

```
az webapp create \
  --resource-group rg-app-dev \
  --plan asp-banking-dev \
  --name bankingportal123 \
  --runtime "JAVA:17-java17"
```

Check Web Apps:

```
az webapp list \
  --resource-group rg-app-dev \
  --output table
```

## **6.7 Deploy Application Using Azure CLI**

For a supported ZIP deployment package:

```
az webapp deploy \
  --resource-group rg-app-dev \
  --name bankingportal123 \
  --src-path app.zip \
  --type zip
```

## **6.8 Deployment Slots**

Create a staging slot:

```
az webapp deployment slot create \
  --resource-group rg-app-dev \
  --name bankingportal123 \
  --slot staging
```

Swap staging and production:

```
az webapp deployment slot swap \
  --resource-group rg-app-dev \
  --name bankingportal123 \
  --slot staging \
  --target-slot production
```

### **How does slot swapping work?**

Suppose version 1 is running in production.

You deploy version 2 into staging.

```
Before Swap:

Production = Version 1
Staging    = Version 2
```

After testing, perform a swap.

```
After Swap:

Production = Version 2
Staging    = Version 1
```

Azure handles the slot transition. Some application settings can be configured as slot-specific so they do not move during the swap.

## **6.9 App Service Autoscaling**

App Service supports scaling.

**Scale Up (Vertical Scaling)**

Increasing the resources of the App Service Plan.

Example:

```
B1 → S1 → P1v3
```

**Scale Out (Horizontal Scaling)**

Increasing the number of application instances.

Example:

```
1 instance → 3 instances → 5 instances
```

Scale-out can be configured manually or through supported autoscale rules.

## **6.10 Azure DevOps Pipeline Integration**

Example:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:

- task: Maven@4
  inputs:
    mavenPomFile: pom.xml
    goals: package

- task: AzureWebApp@1
  inputs:
    azureSubscription: azure-service-connection
    appType: webAppLinux
    appName: bankingportal123
    package: '$(System.DefaultWorkingDirectory)/**/*.jar'
```

The pipeline:

1. Checks out source code.
2. Builds the Java application.
3. Generates the JAR package.
4. Authenticates using the Azure service connection.
5. Deploys the package to App Service.

Always ensure the deployment package format matches the selected App Service deployment method.

## **6.11 App Service vs AKS vs Virtual Machine**

Very important interview comparison.

| Feature                   | App Service       | AKS                             | Virtual Machine             |
| ------------------------- | ----------------- | ------------------------------- | --------------------------- |
| Service model             | PaaS              | Managed Kubernetes              | IaaS                        |
| Infrastructure management | Mostly Azure      | Shared responsibility           | Customer                    |
| Container support         | Yes               | Native Kubernetes orchestration | Yes, with installed runtime |
| OS control                | Limited           | Node-level control varies       | High                        |
| Scaling                   | App/plan scaling  | Pod and node scaling            | Manual or VMSS              |
| Best use case             | Web apps and APIs | Microservices and containers    | Custom infrastructure       |

## **6.12 Interview Questions**

**Q1. What is Azure App Service?**

Azure App Service is a PaaS service that allows developers to host web applications and REST APIs without managing the underlying infrastructure.

**Q2. What is an App Service Plan?**

An App Service Plan defines the compute resources, pricing tier, and scaling capabilities used by App Service applications.

**Q3. What are deployment slots?**

Deployment slots provide separate environments, such as staging and production, allowing applications to be tested before swapping into production.

**Q4. What is the difference between scale-up and scale-out?**

Scale-up increases the compute capacity of existing instances, whereas scale-out increases the number of instances.

**Q5. When would you choose AKS over App Service?**

I would choose AKS when the application requires Kubernetes orchestration, containerized microservices, advanced deployment strategies, or greater control over container workloads. For simpler web applications and APIs, App Service is often easier to operate.

# **7. Azure Storage**

## **7.1 What is Azure Storage?**

Azure Storage is Microsoft's cloud storage platform used to store different types of application and infrastructure data.

It provides scalable, durable, and highly available storage services.

Azure Storage is commonly used for:

- Application files.
- Images.
- Videos.
- Documents.
- Backups.
- Logs.
- Database exports.
- Static website content.
- Queue messages.
- Structured NoSQL data.

[How To Generate SAS Token and View URL For Azure Blob Storage In Blazor Apps With .NET 7](https://images.openai.com/static-rsc-4/ML2or4oAMpdaN8dlehbwkZfc_fz1Gn2p6GQCo_tqF8xckaYsRIvanqC9VyaN7tPCKolVKX725GnB1DE4lw1LNqR-xBLqUzY85TCBq9lNwMDUE_xZo7GNJCZSkpc8GEDIb09A2CHQ9U1d3dy2L-JTaw2fp91u1RUqQ-zJO7HZsKU?purpose=inline)

[c-sharpcorner.com](https://www.c-sharpcorner.com/article/how-to-generate-sas-token-and-view-url-for-azure-blob-storage-in-blazor-apps-wit/?utm_source=chatgpt.com)

## **7.2 Types of Azure Storage**

There are four major storage services.

[Understanding Windows Azure Blob Storage (A Quick Overview) - CodeProject](https://images.openai.com/static-rsc-4/APMW4o8ZN18TcLrUxdz_asornS60rmb96TmSlR0CGnrhyYIrP3l1W4wtnANr3hm9i57va1HLNBkWKcJUfivAtrhVStPtXiLGWRsyJchH3yLlVcL_zkCWU16lN0B1jPRxv_9-DXYkPZBF_QQYw5mLtrJioT6AcWXZ8gp7WheWAPg?purpose=inline)

**1. Azure Blob Storage**

Stores unstructured data such as images, videos, documents, backups, and log files.

[Hybrid file sharing service Azure File Sync 丸紅ネットワークソリューションズ  | IPROS GMS](https://images.openai.com/static-rsc-4/qT5i8wqrhkg9aTUBsjhD8FCttbzBMJDJQttPc7w-K8DSpHrpd0oIPouSaMJT_Qjem8TviMPo1SEPoNrA90fmGQPXTW49DUkvjbDFsVlPzgZXTIBjjFFHX6Rrh4a2sx-HrxG1n6tPUwnBIiDgjpK6d5J-1ynZd0J1x77uPS_wK_k?purpose=inline)

**2. Azure Files**

Provides managed file shares accessible through SMB and, for supported configurations, NFS.

[Azure Storage Queue color icon in PNG, SVG](https://images.openai.com/static-rsc-4/SmcOkSPglRh_LGpgMo-C8YYZ6jayDAS1_5SIp83SGcwqrR-FrIZBd14j25bjwGBiQpTces7m_asAQlih5hvw4GD37sYHJiz33EL4u2Sjkk0O2MZtKMFXfwuSfCFQSO3PjeyWku5Ag05EisbQRCPHaF57b9xbl46VRsNkF-IvdM8?purpose=inline)

**3. Azure Queue Storage**

Stores messages for asynchronous communication between application components.

[Azure Storage Table Logo PNG Vector (AI,  SVG) Free Download](https://images.openai.com/static-rsc-4/Xr3tH4wIx5hA5X3ddhqs-mFGxzcpkIc8w_HKpw-CcV4pDbYh5bB5wrmTq1iekNpGax8V-x4iahP1iC2ajNnPVn5GBTN_2viN7hmnFCancbpTYt0X683FcJ7i9SJT22otYF1eyKtwPJfYzqiLOu-m9m4rytNrYAzK2OIkHaewpMg?purpose=inline)

**4. Azure Table Storage**

Provides a NoSQL key-value storage service for structured, non-relational data.

## **7.3 Azure Blob Storage**

Blob stands for Binary Large Object.

It is used for storing unstructured data.

Examples:

- PDF documents.
- Images.
- Videos.
- Application logs.
- Backup files.
- Static website files.

### **Blob Storage Hierarchy**

```
Storage Account
      |
      v
   Container
      |
      +---- image1.png
      |
      +---- document.pdf
      |
      +---- backup.zip
```

### **Types of Blobs**

**1. Block Blob**

Used for general-purpose object storage such as images, documents, and application files.

**2. Append Blob**

Optimized for append operations, commonly useful for log-type workloads.

**3. Page Blob**

Designed for random read/write operations and used in scenarios such as Azure VM disks.

## **7.4 Azure Files**

Azure Files provides fully managed file shares.

You can access them from:

- Windows.
- Linux.
- Applications.
- On-premises environments.
- Azure VMs.
- Supported Kubernetes workloads.

Example:

```
Storage Account
       |
       v
    File Share
       |
       +---- scripts/
       |
       +---- config/
       |
       +---- reports/
```

Azure Files can be useful when multiple VMs need to access a shared filesystem.

## **7.5 Azure Queue Storage**

Queue Storage provides asynchronous messaging.

Example:

```
Application A
      |
      v
  Queue Storage
      |
      v
Application B
```

Application A places a message in the queue.

Application B retrieves and processes the message.

This helps decouple applications.

For more advanced messaging features, Azure Service Bus is another important Azure service, but it is separate from Azure Queue Storage.

## **7.6 Azure Table Storage**

Table Storage is a NoSQL key-value data store.

It stores data in entities identified by:

- PartitionKey.
- RowKey.

Example:

| PartitionKey | RowKey | CustomerName |
| ------------ | ------ | ------------ |
| India        | 101    | Rahul        |
| India        | 102    | Amit         |
| USA          | 103    | John         |

It is useful for workloads that do not require relational database features.

## **7.7 Storage Account**

A Storage Account is the top-level Azure resource that provides access to Azure Storage services.

Example:

```
stbankingdev
      |
      +---- Blob Containers
      |
      +---- File Shares
      |
      +---- Queues
      |
      +---- Tables
```

A storage account provides:

- Unique namespace.
- Access endpoints.
- Security settings.
- Redundancy configuration.
- Performance options.
- Network restrictions.

## **7.8 Storage Redundancy Options**

This is a frequently asked interview topic.

| Option | Full Form                  | Description                                            |
| ------ | -------------------------- | ------------------------------------------------------ |
| LRS    | Locally Redundant Storage  | Multiple copies within one data center                 |
| ZRS    | Zone-Redundant Storage     | Copies across availability zones in a region           |
| GRS    | Geo-Redundant Storage      | Replication to a secondary region                      |
| GZRS   | Geo-Zone-Redundant Storage | Zone redundancy in primary region plus geo-replication |

There are also read-access variants:

- RA-GRS.
- RA-GZRS.

These provide read access to the secondary region under supported conditions.

## **7.9 Azure Storage Access Tiers**

Blob Storage offers different access tiers.

| Tier    | Purpose                                                                   |
| ------- | ------------------------------------------------------------------------- |
| Hot     | Frequently accessed data                                                  |
| Cool    | Infrequently accessed data                                                |
| Cold    | Rarely accessed data                                                      |
| Archive | Long-term data retention with offline access and rehydration requirements |

Example:

```
Application Logs:
Recent logs       → Hot
Older logs        → Cool
Historical logs   → Cold
Long-term backups → Archive
```

The Archive tier is not directly readable like the online tiers; data must be rehydrated before access.

## **7.10 Create Storage Account Using Azure CLI**

Create a storage account:

```
az storage account create \
  --name stbankingdev123 \
  --resource-group rg-banking-dev \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2
```

List storage accounts:

```
az storage account list \
  --output table
```

Show storage account:

```
az storage account show \
  --name stbankingdev123 \
  --resource-group rg-banking-dev
```

## **7.11 Create Blob Container**

```
az storage container create \
  --name application-logs \
  --account-name stbankingdev123 \
  --auth-mode login
```

Upload a file:

```
az storage blob upload \
  --account-name stbankingdev123 \
  --container-name application-logs \
  --name app.log \
  --file app.log \
  --auth-mode login
```

List blobs:

```
az storage blob list \
  --account-name stbankingdev123 \
  --container-name application-logs \
  --output table \
  --auth-mode login
```

Download a blob:

```
az storage blob download \
  --account-name stbankingdev123 \
  --container-name application-logs \
  --name app.log \
  --file downloaded-app.log \
  --auth-mode login
```

These commands use Microsoft Entra authentication. The logged-in identity must have the appropriate data-plane permissions, such as Storage Blob Data Contributor for uploads.

## **7.12 Azure Storage Security**

Important security concepts:

**1. Storage Account Keys**

Storage accounts can have access keys that provide broad access to storage data.

Avoid hardcoding these keys.

**2. Shared Access Signature (SAS)**

SAS provides delegated, limited access to storage resources.

You can control:

- Permissions.
- Expiry time.
- Allowed protocols.
- Resource scope.

**3. Microsoft Entra ID Authentication**

Allows users and workloads to access storage using identity-based authentication.

**4. Private Endpoint**

Allows private network access to supported Azure Storage endpoints through Azure Private Link.

**5. Encryption**

Azure Storage encrypts data at rest. Secure transport using HTTPS should also be enforced.

## **7.13 Azure Storage in DevOps**

Practical use cases:

1. Store Terraform remote state.
2. Store application artifacts.
3. Store deployment packages.
4. Store application logs.
5. Store backup files.
6. Store static website content.
7. Share files between workloads using Azure Files.
8. Store build outputs for downstream deployment jobs.

Example Terraform backend:

```
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstate123"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"
  }
}
```

This stores Terraform state in Azure Blob Storage.

## **7.14 Interview Questions**

**Q1. What are the four main Azure Storage services?**

Blob Storage, Azure Files, Queue Storage, and Table Storage.

**Q2. What is the difference between Blob Storage and Azure Files?**

Blob Storage is primarily object storage for unstructured data, whereas Azure Files provides managed file shares accessible through file-sharing protocols.

**Q3. What is SAS?**

Shared Access Signature provides delegated access to storage resources with restricted permissions and an expiry period.

**Q4. What is LRS vs GRS?**

LRS maintains multiple copies within a primary region's local data center, whereas GRS additionally replicates data to a secondary region.

**Q5. How is Azure Storage used in Terraform?**

Azure Blob Storage can be used as a remote backend for storing Terraform state files, allowing teams to share state and coordinate infrastructure management.

# **8. Azure Key Vault**

## **8.1 What is Azure Key Vault?**

Azure Key Vault is a cloud service used to securely store and manage sensitive information such as:

- Passwords.
- Database credentials.
- API keys.
- Application secrets.
- Encryption keys.
- SSL/TLS certificates.

It helps protect sensitive information from being exposed in application code, configuration files, and CI/CD pipelines.

[Create & Read certificate from Azure Key Vault](https://images.openai.com/static-rsc-4/5OiNZZ2kz77urPNSTgK1OILZeVjiX37gBVyWy5bQ21EgT-AeeQTcxvPBxPrxlb9wK2k1HwaHeYeQgYQNnEq1N4frA63g1KrX0CbXlHgyOAicpdYFE-TBmHgIXl2-FmNZ7SAo-t60DPLMsD13XeSIIWiCgzb6QiQbhjY2uwDbwUs?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/create-read-certificate-from-azure-key-vault-rajat-agrawal-aligarian?utm_source=chatgpt.com)

## **8.2 Why Do We Use Azure Key Vault?**

Suppose you have a Java application that connects to a database.

You need:

```
DB_USERNAME=admin
DB_PASSWORD=MyPassword123
```

If you directly store these values in your Git repository, anyone with repository access may see them.

Instead, store them in Key Vault.

```
Java Application
       |
       v
Managed Identity
       |
       v
Azure Key Vault
       |
       v
Database Credentials
```

The application retrieves the secret securely when needed.

## **8.3 Main Components of Azure Key Vault**

There are three major object types.

### **A. Secrets**

Secrets store sensitive values.

Examples:

```
DB_PASSWORD
API_KEY
JWT_SECRET
APPLICATION_PASSWORD
```

### **B. Keys**

Keys are used for cryptographic operations.

Examples:

- Encryption.
- Decryption.
- Signing.
- Verification.

Key Vault can perform supported cryptographic operations without requiring the application to directly handle private key material.

### **C. Certificates**

Certificates are used for:

- HTTPS.
- SSL/TLS.
- Application authentication.
- Identity verification.

## **8.4 Key Vault Authentication**

Key Vault supports identity-based access.

Important concepts:

**1. Microsoft Entra ID**

Azure's identity and access management service.

**2. Managed Identity**

An identity assigned to an Azure resource, allowing it to authenticate to Azure services without storing credentials.

Two types:

- System-assigned managed identity.
- User-assigned managed identity.

**System-assigned identity:**

Created automatically for a particular Azure resource and tied to its lifecycle.

**User-assigned identity:**

Created as a standalone Azure resource and can be assigned to multiple supported resources.

## **8.5 Key Vault Access Management**

Two important authorization models:

**1. Azure RBAC**

Permissions are assigned through Azure role-based access control.

Example roles:

- Key Vault Administrator.
- Key Vault Secrets Officer.
- Key Vault Secrets User.
- Key Vault Reader.

**2. Key Vault Access Policies**

An older, separate permission model where you assign permissions for keys, secrets, and certificates directly.

For new deployments, Azure RBAC is generally recommended when suitable.

Important: Azure control-plane permissions and data-plane permissions are different. Having Contributor access on a resource group does not automatically mean that you can read Key Vault secrets.

## **8.6 Create Key Vault Using Azure CLI**

Create Key Vault:

```
az keyvault create \
  --name kv-banking-dev123 \
  --resource-group rg-banking-dev \
  --location centralindia
```

Store a secret:

```
az keyvault secret set \
  --vault-name kv-banking-dev123 \
  --name DBPassword \
  --value "MySecurePassword"
```

Retrieve a secret:

```
az keyvault secret show \
  --vault-name kv-banking-dev123 \
  --name DBPassword \
  --query value \
  --output tsv
```

List secrets:

```
az keyvault secret list \
  --vault-name kv-banking-dev123 \
  --output table
```

Never print actual production secrets into pipeline logs or terminal output.

## **8.7 Azure Key Vault Integration with Azure DevOps**

Azure DevOps pipelines can retrieve secrets from Key Vault.

There are two common methods.

### **Method 1: AzureKeyVault\@2 Task**

Example:

```
steps:

- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'azure-service-connection'
    KeyVaultName: 'kv-banking-dev123'
    SecretsFilter: '*'
    RunAsPreJob: true

- script: |
    echo "Secrets retrieved successfully"
  displayName: 'Continue deployment'
```

The service connection needs appropriate authentication and Key Vault permissions.

Secrets are made available as secret pipeline variables. Avoid printing their values.

### **Method 2: Variable Group Integration**

Azure DevOps supports linking a variable group to Azure Key Vault.

Example:

```
Azure DevOps
     |
     v
Library
     |
     v
Variable Group
     |
     v
Azure Key Vault
     |
     v
Secrets
```

You select the Azure subscription, Key Vault, and secrets to link.

The pipeline can then consume those secret variables.

## **8.8 Key Vault Integration with AKS**

AKS workloads can access Key Vault through supported integrations, such as the Secrets Store CSI Driver with the Azure Key Vault provider.

Architecture:

```
        AKS Pod
           |
           v
      Workload Identity
           |
           v
      Microsoft Entra ID
           |
           v
      Azure Key Vault
           |
           v
      Application Secret
```

Important concepts:

- Azure Workload Identity.
- Microsoft Entra ID.
- Secrets Store CSI Driver.
- SecretProviderClass.
- Key Vault permissions.

This allows applications to retrieve secrets without hardcoding them in Kubernetes manifests.

## **8.9 Key Vault Security Best Practices**

1. Use managed identities.
2. Follow least-privilege access.
3. Enable soft delete.
4. Enable purge protection for important production vaults.
5. Configure network restrictions.
6. Use private endpoints where required.
7. Enable audit logging.
8. Rotate secrets periodically.
9. Avoid exposing secret values in logs.
10. Monitor unauthorized access attempts.

## **8.10 Interview Questions**

**Q1. What is Azure Key Vault?**

Azure Key Vault is a cloud service used to securely store and manage secrets, cryptographic keys, and certificates.

**Q2. What is the difference between Key Vault Secret, Key, and Certificate?**

- Secret: Stores sensitive values such as passwords and API keys.
- Key: Performs cryptographic operations.
- Certificate: Stores and manages certificates used for secure communication and authentication.

**Q3. How do you integrate Key Vault with Azure DevOps?**

I configure an Azure service connection with appropriate identity and permissions, and then use AzureKeyVault\@2 or a Key Vault-linked variable group to retrieve secrets securely during pipeline execution.

**Q4. What is Managed Identity?**

Managed Identity is an Azure-managed identity that allows supported Azure resources to authenticate to other services without storing credentials in application code.

**Q5. What is the difference between system-assigned and user-assigned managed identity?**

System-assigned identity is linked to one Azure resource's lifecycle, whereas user-assigned identity is independently managed and can be associated with multiple supported resources.

# **9. Azure Monitor**

## **9.1 What is Azure Monitor?**

Azure Monitor is Microsoft's centralized monitoring and observability platform.

It collects, analyzes, and visualizes monitoring data from Azure infrastructure, applications, networks, and other supported environments.

It helps DevOps engineers identify:

- High CPU utilization.
- High memory utilization.
- Application failures.
- Infrastructure failures.
- Network issues.
- Resource availability problems.
- Performance degradation.

[Azure Monitor – Übersicht - Azure Monitor | Microsoft Learn](https://images.openai.com/static-rsc-4/PDc1yJ40XBYTMvu5E1KChI7aWglLaNyYK88We003th_E4Nrm66_6ZhqoSwYidtjFJnAAx1I6uAx3Cr6MjriWaZBm01oGHXIaladmLtVGej41n9EKUYAwHJnToKBhfsI0A8PeK33afL7DGNVYNi4_a9K2pGqMLpdVACpPrElkI40?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/de-de/azure/azure-monitor/fundamentals/overview?utm_source=chatgpt.com)

## **9.2 Why Do We Use Azure Monitor?**

Azure Monitor helps with:

1. Infrastructure monitoring.
2. Application monitoring.
3. Log collection.
4. Metrics collection.
5. Alerting.
6. Dashboard creation.
7. Performance analysis.
8. Troubleshooting.
9. Availability monitoring.
10. Operational reporting.

## **9.3 Azure Monitor Architecture**

Azure Monitor collects different types of monitoring data.

```
       Azure Resources
             |
      +------+------+
      |             |
      v             v
    Metrics        Logs
      |             |
      v             v
  Metrics         Log Analytics
  Database        Workspace
      |             |
      +------+------+
             |
             v
       Azure Monitor
             |
      +------+------+
      |             |
      v             v
    Alerts       Workbooks
      |
      v
  Action Groups
      |
      v
 Notifications
```

## **9.4 Azure Monitor Metrics**

Metrics are numerical measurements collected over time.

Examples:

- CPU percentage.
- Memory utilization, where supported by the relevant monitoring agent or integration.
- Network traffic.
- Disk IOPS.
- Request count.
- Response time.

Example:

```
VM CPU Utilization

10:00 AM → 20%
10:05 AM → 35%
10:10 AM → 85%
10:15 AM → 95%
```

You can configure an alert when CPU utilization exceeds a defined threshold.

Example:

```
Condition:
CPU > 80%

Duration:
5 minutes

Action:
Send notification
```

## **9.5 Azure Monitor Logs**

Logs contain detailed records about events and operations.

Examples:

- Application errors.
- VM system logs.
- Audit logs.
- AKS container logs.
- Security events.
- Resource diagnostic logs.

Azure Monitor Logs uses a Log Analytics workspace for storing and querying log data.

## **9.6 What is Log Analytics Workspace?**

A Log Analytics workspace is an Azure resource used to collect, store, and query log data.

It supports Kusto Query Language (KQL).

Example:

```
AzureActivity
| take 10
```

This retrieves a sample of Azure Activity records.

Another example:

```
AzureActivity
| where ActivityStatusValue == "Failure"
| project TimeGenerated, Caller, OperationNameValue
| order by TimeGenerated desc
```

This identifies failed Azure activity operations.

## **9.7 Important Azure Monitor Concepts**

**1. Metrics Explorer**

Used to visualize resource metrics.

**2. Log Analytics**

Used to query and analyze collected logs.

**3. Alerts**

Used to detect conditions and trigger notifications or automated actions.

**4. Action Groups**

Define what happens when an alert fires.

Examples:

- Email.
- SMS, where supported.
- Webhook.
- Azure Function.
- Logic App.
- ITSM integration.

**5. Workbooks**

Used to create interactive monitoring reports and dashboards.

**6. Diagnostic Settings**

Used to route supported resource logs and metrics to destinations such as Log Analytics workspaces, Storage Accounts, or Event Hubs.

## **9.8 Azure Monitor Alerts**

Types of alerts include:

- Metric alerts.
- Log search alerts.
- Activity Log alerts.
- Prometheus alerts for supported Azure Monitor managed service configurations.

Example:

```
Alert Name:
High-CPU-Alert

Resource:
Azure VM

Condition:
CPU > 80%

Evaluation:
Every 5 minutes

Action:
Email DevOps Team
```

### **What happens when an alert is triggered?**

1. Azure Monitor evaluates the configured condition.
2. The condition becomes true.
3. An alert is generated.
4. The associated action group executes.
5. The DevOps team receives a notification or an automated action is triggered.

## **9.9 Azure Monitor in AKS**

Azure Monitor can monitor AKS clusters using supported monitoring integrations.

It can collect:

- Node metrics.
- Pod metrics.
- Container logs.
- Cluster events.
- Kubernetes performance data.

Azure Monitor for containers is commonly associated with Container Insights.

For Prometheus-based monitoring, Azure Monitor managed service for Prometheus can collect metrics, and Azure Managed Grafana can visualize them.

## **9.10 Azure Monitor Interview Questions**

**Q1. What is Azure Monitor?**

Azure Monitor is a centralized monitoring platform that collects and analyzes metrics and logs from Azure infrastructure and applications.

**Q2. What is the difference between metrics and logs?**

Metrics are numerical measurements over time, whereas logs contain detailed event and diagnostic records.

**Q3. What is Log Analytics Workspace?**

It is a centralized service for storing and querying monitoring logs using KQL.

**Q4. What is KQL?**

Kusto Query Language is used to query and analyze log data in Azure Monitor and Log Analytics.

**Q5. What is an Action Group?**

An Action Group defines the notifications or automated actions that should execute when an alert is triggered.

**Q6. How would you monitor high CPU usage on an Azure VM?**

I would use Azure Monitor Metrics Explorer to view CPU percentage, create a metric alert with an appropriate threshold and evaluation period, and configure an Action Group to notify the operations team.

# **10. Application Insights**

## **10.1 What is Application Insights?**

Application Insights is an Application Performance Management (APM) feature within Azure Monitor.

It helps developers and DevOps engineers monitor application performance, errors, availability, and user requests.

It is mainly focused on application-level observability.

[Application Insights OpenTelemetry observability overview - Azure Monitor | Azure Docs](https://images.openai.com/static-rsc-4/K9Lpr8xFm-D4h030wUpg_gEXvphOPCS660POYwNsSShJzlwGEjd4McUkotjOnvEmQQjeeRrLHhzDG7b4xt8emX8SaqBg_YZlS72Wxg6d1Am88U-AfQTl5Uxi1_FS0_bEIZix_66ITQ1lE7_rRmMED579oyDvajGbV3PlU7agGPA?purpose=inline)

[docs.azure.cn](https://docs.azure.cn/en-us/azure-monitor/app/app-insights-overview?utm_source=chatgpt.com)

## **10.2 Why Do We Use Application Insights?**

Application Insights helps identify:

1. Application exceptions.
2. Slow API requests.
3. Failed HTTP requests.
4. Application dependencies.
5. Response times.
6. Availability issues.
7. Distributed transaction problems.
8. Application usage patterns.

## **10.3 Application Insights Architecture**

```
       User Request
             |
             v
        Web Application
             |
      +------+------+
      |             |
      v             v
    Request       Dependency
    Tracking      Tracking
      |             |
      +------+------+
             |
             v
      Application Insights
             |
      +------+------+
      |             |
      v             v
  Performance     Failures
      |             |
      v             v
    Metrics       Exceptions
```

## **10.4 Important Application Insights Features**

### **A. Application Map**

Shows how different application components communicate.

Example:

```
Frontend
   |
   v
Backend API
   |
   +------> SQL Database
   |
   +------> External Payment API
```

You can identify which dependency is slow or failing.

### **B. Live Metrics**

Shows near-real-time application telemetry, subject to sampling and configuration.

Examples:

- Incoming requests.
- Failed requests.
- Response time.
- Server activity.

### **C. Failures**

Helps identify:

- HTTP 500 errors.
- Failed dependencies.
- Application exceptions.
- Failed requests.

### **D. Performance**

Used to identify slow requests and dependencies.

### **E. Availability Tests**

Used to check whether an application endpoint is accessible from configured test locations.

### **F. Transaction Diagnostics**

Helps investigate individual requests and associated operations.

## **10.5 Application Insights Telemetry**

Application Insights collects different telemetry types.

| Telemetry    | Purpose                                  |
| ------------ | ---------------------------------------- |
| Requests     | Incoming application requests            |
| Dependencies | Calls to databases and external services |
| Exceptions   | Application exceptions                   |
| Traces       | Application log messages                 |
| Events       | Custom application events                |
| Metrics      | Numerical application measurements       |
| Availability | Endpoint availability results            |

## **10.6 How to Integrate Application Insights**

Typical process:

1. Create an Application Insights resource.
2. Configure the application to send telemetry.
3. Add the supported Application Insights SDK or instrumentation.
4. Configure the connection string.
5. Deploy the application.
6. Open Application Insights.
7. Analyze requests, exceptions, dependencies, and performance.

Modern Azure Monitor Application Insights resources are workspace-based.

## **10.7 Example Java Application Integration**

A Java application can use the supported Azure Monitor OpenTelemetry integration.

A simplified configuration example:

```
export APPLICATIONINSIGHTS_CONNECTION_STRING="your-connection-string"
```

The application must also include and configure the appropriate instrumentation and exporter.

The connection string identifies the telemetry destination. It is not an authorization secret by itself, but it should still be handled as configuration and protected against unnecessary exposure.

## **10.8 Application Insights KQL Queries**

These are useful interview examples.

**Query 1: Check recent requests**

```
requests
| order by timestamp desc
| take 20
```

**Query 2: Find failed requests**

```
requests
| where success == false
| project timestamp, name, resultCode, duration
| order by timestamp desc
```

**Query 3: Find application exceptions**

```
exceptions
| order by timestamp desc
| take 20
```

**Query 4: Find slow requests**

```
requests
| where duration > 2s
| project timestamp, name, duration
| order by duration desc
```

**Query 5: Find failed dependencies**

```
dependencies
| where success == false
| project timestamp, name, target, resultCode
| order by timestamp desc
```

## **10.9 Azure Monitor vs Application Insights**

This is a very important interview question.

| Feature             | Azure Monitor                                | Application Insights                      |
| ------------------- | -------------------------------------------- | ----------------------------------------- |
| Main purpose        | Overall monitoring platform                  | Application performance monitoring        |
| Focus               | Infrastructure and application observability | Application behavior                      |
| Metrics             | Yes                                          | Application metrics                       |
| Logs                | Yes                                          | Application telemetry                     |
| Exceptions          | Through collected logs and telemetry         | Dedicated exception tracking              |
| Dependency tracking | Depends on integrations                      | Built-in application telemetry capability |
| Alerts              | Yes                                          | Uses Azure Monitor alerting               |

**Simple explanation:**

Azure Monitor is the broader monitoring platform, while Application Insights provides application-focused telemetry and performance monitoring within Azure Monitor.

## **10.10 Practical DevOps Scenario**

Suppose your production Java API is running on Azure App Service.

Users report that the application is slow.

As a DevOps Engineer, I would:

1. Open Application Insights.
2. Check request response times.
3. Identify slow API endpoints.
4. Check dependency calls.
5. Review exceptions.
6. Run KQL queries.
7. Identify whether the issue is application-related or database-related.
8. Coordinate with the development team.
9. Configure alerts to detect similar problems in the future.

## **10.11 Interview Questions**

**Q1. What is Application Insights?**

Application Insights is an APM capability within Azure Monitor that provides application performance monitoring, request tracking, dependency tracking, exception monitoring, and availability monitoring.

**Q2. What is dependency tracking?**

Dependency tracking monitors calls made by an application to external services such as databases, APIs, and other systems.

**Q3. What is the difference between Azure Monitor and Application Insights?**

Azure Monitor is the overall monitoring platform, whereas Application Insights specializes in application-level performance and telemetry.

**Q4. How do you troubleshoot a slow application?**

I check request duration, failed requests, dependency response times, exceptions, and application traces using Application Insights and KQL queries.

**Q5. What is distributed tracing?**

Distributed tracing tracks a request as it travels across multiple services and components, helping identify where delays and failures occur.

# **11. Azure CLI**

## **11.1 What is Azure CLI?**

Azure CLI (Command-Line Interface) is a cross-platform command-line tool used to create, manage, configure, and automate Azure resources.

It allows DevOps engineers to interact with Azure through commands instead of manually navigating the Azure Portal.

Azure CLI supports:

- Windows.
- Linux.
- macOS.
- Azure Cloud Shell.
- CI/CD pipelines.
- Automation scripts.

Azure CLI commands generally start with:

```
az
```

## **11.2 Why Do We Use Azure CLI?**

Azure CLI is useful for:

1. Creating Azure resources.
2. Managing virtual machines.
3. Deploying applications.
4. Managing AKS clusters.
5. Creating storage accounts.
6. Managing Key Vault.
7. Configuring networking.
8. Managing access permissions.
9. Automating infrastructure.
10. Integrating Azure with CI/CD pipelines.

## **11.3 Azure CLI Architecture**

```
       DevOps Engineer
              |
              v
          Azure CLI
              |
              v
        Azure Resource
         Manager API
              |
              v
        Azure Resources
              |
      +-------+-------+
      |       |       |
      v       v       v
     VM      AKS    Storage
```

Azure CLI sends requests to Azure management interfaces, primarily Azure Resource Manager for resource management operations.

## **11.4 Install Azure CLI**

On Ubuntu Linux:

```
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

Check version:

```
az version
```

On Windows, you can install Azure CLI using the official Microsoft installer or supported package managers.

## **11.5 Important Azure CLI Commands**

### **A. Authentication Commands**

Login:

```
az login
```

Login using a service principal:

```
az login \
  --service-principal \
  --username CLIENT_ID \
  --password CLIENT_SECRET \
  --tenant TENANT_ID
```

For automation, prefer federated credentials or managed identity where supported instead of long-lived client secrets.

Check current account:

```
az account show
```

List subscriptions:

```
az account list --output table
```

Change subscription:

```
az account set \
  --subscription "SUBSCRIPTION_ID"
```

### **B. Resource Group Commands**

Create:

```
az group create \
  --name rg-dev \
  --location centralindia
```

List:

```
az group list --output table
```

Show:

```
az group show \
  --name rg-dev
```

Delete:

```
az group delete \
  --name rg-dev
```

### **C. Virtual Machine Commands**

Create:

```
az vm create \
  --resource-group rg-dev \
  --name vm-dev \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys
```

List:

```
az vm list --output table
```

Start:

```
az vm start \
  --resource-group rg-dev \
  --name vm-dev
```

Stop:

```
az vm stop \
  --resource-group rg-dev \
  --name vm-dev
```

Restart:

```
az vm restart \
  --resource-group rg-dev \
  --name vm-dev
```

### **D. AKS Commands**

Create AKS:

```
az aks create \
  --resource-group rg-dev \
  --name aks-dev \
  --node-count 2 \
  --generate-ssh-keys
```

Get credentials:

```
az aks get-credentials \
  --resource-group rg-dev \
  --name aks-dev
```

List AKS clusters:

```
az aks list --output table
```

Scale AKS node pool:

```
az aks scale \
  --resource-group rg-dev \
  --name aks-dev \
  --node-count 3
```

Delete AKS:

```
az aks delete \
  --resource-group rg-dev \
  --name aks-dev
```

### **E. ACR Commands**

Create:

```
az acr create \
  --resource-group rg-dev \
  --name acrdev123 \
  --sku Basic
```

Login:

```
az acr login \
  --name acrdev123
```

List repositories:

```
az acr repository list \
  --name acrdev123
```

List image tags:

```
az acr repository show-tags \
  --name acrdev123 \
  --repository banking-app
```

### **F. Storage Commands**

Create storage account:

```
az storage account create \
  --name stdev123 \
  --resource-group rg-dev \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2
```

Create container:

```
az storage container create \
  --name logs \
  --account-name stdev123 \
  --auth-mode login
```

Upload blob:

```
az storage blob upload \
  --account-name stdev123 \
  --container-name logs \
  --name app.log \
  --file app.log \
  --auth-mode login
```

### **G. Key Vault Commands**

Create Key Vault:

```
az keyvault create \
  --name kvdev123 \
  --resource-group rg-dev \
  --location centralindia
```

Create secret:

```
az keyvault secret set \
  --vault-name kvdev123 \
  --name DBPassword \
  --value "SecureValue"
```

List secrets:

```
az keyvault secret list \
  --vault-name kvdev123
```

### **H. App Service Commands**

Create App Service Plan:

```
az appservice plan create \
  --name asp-dev \
  --resource-group rg-dev \
  --sku B1 \
  --is-linux
```

Create Web App:

```
az webapp create \
  --resource-group rg-dev \
  --plan asp-dev \
  --name mywebapp123 \
  --runtime "NODE:20-lts"
```

Restart Web App:

```
az webapp restart \
  --resource-group rg-dev \
  --name mywebapp123
```

Check Web App:

```
az webapp show \
  --resource-group rg-dev \
  --name mywebapp123
```

## **11.6 Azure CLI Output Formats**

Azure CLI supports different output formats.

Example:

```
az vm list --output table
```

Common formats:

| Format | Purpose                         |
| ------ | ------------------------------- |
| json   | Complete structured JSON output |
| jsonc  | Colored JSON output             |
| table  | Human-readable table            |
| tsv    | Tab-separated values            |
| yaml   | YAML-formatted output           |

Example:

```
az vm list \
  --query "[].{Name:name,Location:location}" \
  --output table
```

Here:

- `--query` filters the returned JSON data using JMESPath.
- `--output table` formats the result as a table.

## **11.7 Azure CLI in Azure DevOps Pipelines**

Azure CLI is frequently used inside CI/CD pipelines to automate Azure operations.

Example:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:

- task: AzureCLI@2
  displayName: Azure Resource Management
  inputs:
    azureSubscription: 'azure-service-connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |

      az account show

      az group list --output table

      az vm list --output table
```

### **What is AzureCLI\@2?**

AzureCLI\@2 is an Azure DevOps pipeline task that executes Azure CLI commands using an Azure Resource Manager service connection.

The service connection provides the pipeline with an authenticated identity.

Typical uses:

- Creating infrastructure.
- Deploying applications.
- Managing resource groups.
- Managing AKS.
- Uploading files.
- Configuring Azure resources.

## **11.8 Azure CLI vs Azure Portal**

| Feature           | Azure CLI            | Azure Portal           |
| ----------------- | -------------------- | ---------------------- |
| Interface         | Command line         | Graphical UI           |
| Automation        | Excellent            | Limited                |
| Bulk operations   | Easy through scripts | More manual            |
| CI/CD integration | Excellent            | Not the usual approach |
| Learning          | Requires commands    | Easier for beginners   |
| Repeatability     | High with scripts    | More manual            |

## **11.9 Interview Questions**

**Q1. What is Azure CLI?**

Azure CLI is a cross-platform command-line tool used to manage Azure resources through commands and automation scripts.

**Q2. What is the difference between Azure CLI and Azure Portal?**

Azure Portal provides a graphical interface, whereas Azure CLI provides command-line access that is especially useful for automation and CI/CD pipelines.

**Q3. What is the AzureCLI\@2 task?**

It is an Azure DevOps pipeline task that executes Azure CLI commands using an authenticated Azure service connection.

**Q4. How do you authenticate Azure CLI?**

We can authenticate using interactive login, service principals, managed identity, or supported federated authentication methods.

**Q5. What is the purpose of&#x20;**`az account set`**?**

It selects the Azure subscription that subsequent Azure CLI commands should use.

**Q6. What is the purpose of&#x20;**`--query`**?**

It filters or extracts specific information from Azure CLI JSON output using JMESPath expressions.

# **12. Azure PowerShell**

## **12.1 What is Azure PowerShell?**

Azure PowerShell is a collection of PowerShell modules used to manage and automate Azure resources.

It allows administrators and DevOps engineers to interact with Azure using PowerShell cmdlets.

Azure CLI uses commands beginning with `az`, whereas Azure PowerShell uses commands such as:

```
Get-AzResourceGroup
New-AzResourceGroup
Get-AzVM
New-AzVM
```

Azure PowerShell is particularly useful for Windows-based automation and PowerShell scripting.

## **12.2 Why Do We Use Azure PowerShell?**

Azure PowerShell is used for:

1. Managing Azure resources.
2. Creating virtual machines.
3. Managing resource groups.
4. Managing storage accounts.
5. Configuring networking.
6. Automating infrastructure.
7. Managing access permissions.
8. Integrating with Azure DevOps.
9. Performing bulk operations.
10. Writing reusable PowerShell scripts.

## **12.3 Azure PowerShell Architecture**

```
       DevOps Engineer
              |
              v
       PowerShell Script
              |
              v
       Azure PowerShell
          Modules
              |
              v
       Azure Management
             APIs
              |
              v
        Azure Resources
```

## **12.4 Install Azure PowerShell**

Install Az module:

```
Install-Module -Name Az -Repository PSGallery -Force
```

Import module:

```
Import-Module Az
```

Check installed modules:

```
Get-Module -ListAvailable Az
```

Check PowerShell version:

```
$PSVersionTable
```

## **12.5 Azure PowerShell Authentication**

Login:

```
Connect-AzAccount
```

Select subscription:

```
Set-AzContext -SubscriptionId "SUBSCRIPTION_ID"
```

Check current account:

```
Get-AzContext
```

List subscriptions:

```
Get-AzSubscription
```

For CI/CD, use an Azure service connection with supported workload identity federation or another approved authentication method.

## **12.6 Important Azure PowerShell Commands**

### **A. Resource Group Management**

Create resource group:

```
New-AzResourceGroup `
  -Name "rg-dev" `
  -Location "CentralIndia"
```

List resource groups:

```
Get-AzResourceGroup
```

Get particular resource group:

```
Get-AzResourceGroup `
  -Name "rg-dev"
```

Delete resource group:

```
Remove-AzResourceGroup `
  -Name "rg-dev" `
  -Force
```

### **B. Virtual Machine Management**

List VMs:

```
Get-AzVM
```

Create VM-related infrastructure using PowerShell:

```
$rg = "rg-dev"
$location = "CentralIndia"
$vnet = "vnet-dev"

New-AzResourceGroup `
  -Name $rg `
  -Location $location
```

Start VM:

```
Start-AzVM `
  -ResourceGroupName "rg-dev" `
  -Name "vm-dev"
```

Stop VM:

```
Stop-AzVM `
  -ResourceGroupName "rg-dev" `
  -Name "vm-dev" `
  -Force
```

Restart VM:

```
Restart-AzVM `
  -ResourceGroupName "rg-dev" `
  -Name "vm-dev"
```

### **C. Storage Account Management**

Create storage account:

```
New-AzStorageAccount `
  -ResourceGroupName "rg-dev" `
  -Name "stdev123" `
  -Location "CentralIndia" `
  -SkuName "Standard_LRS" `
  -Kind "StorageV2"
```

List storage accounts:

```
Get-AzStorageAccount
```

Get storage account:

```
Get-AzStorageAccount `
  -ResourceGroupName "rg-dev" `
  -Name "stdev123"
```

### **D. Key Vault Management**

Create Key Vault:

```
New-AzKeyVault `
  -Name "kvdev123" `
  -ResourceGroupName "rg-dev" `
  -Location "CentralIndia"
```

List Key Vaults:

```
Get-AzKeyVault
```

Retrieve secret metadata:

```
Get-AzKeyVaultSecret `
  -VaultName "kvdev123"
```

Accessing secret values requires the appropriate data-plane permissions. Handle returned secret values securely.

### **E. AKS Management**

Get AKS cluster:

```
Get-AzAksCluster `
  -ResourceGroupName "rg-dev"
```

Create AKS cluster:

```
New-AzAksCluster `
  -ResourceGroupName "rg-dev" `
  -Name "aks-dev" `
  -NodeCount 2
```

Delete AKS:

```
Remove-AzAksCluster `
  -ResourceGroupName "rg-dev" `
  -Name "aks-dev"
```

## **12.7 Azure PowerShell in Azure DevOps**

Azure DevOps provides the AzurePowerShell\@5 task for executing PowerShell scripts authenticated through an Azure Resource Manager service connection.

Example:

```
trigger:
  - main

pool:
  vmImage: windows-latest

steps:

- task: AzurePowerShell@5
  displayName: Manage Azure Resources

  inputs:
    azureSubscription: 'azure-service-connection'
    ScriptType: InlineScript
    Inline: |

      Get-AzContext

      Get-AzResourceGroup

      Get-AzVM

    azurePowerShellVersion: LatestVersion
    pwsh: true
```

The `pwsh: true` setting runs PowerShell Core where supported.

## **12.8 Azure CLI vs Azure PowerShell**

Very important interview comparison.

| Feature            | Azure CLI                        | Azure PowerShell                       |
| ------------------ | -------------------------------- | -------------------------------------- |
| Command format     | `az vm list`                     | `Get-AzVM`                             |
| Scripting language | Shell/Bash or PowerShell         | PowerShell                             |
| Operating systems  | Cross-platform                   | Cross-platform with PowerShell         |
| Output             | JSON, table, TSV, YAML           | PowerShell objects                     |
| Pipeline task      | AzureCLI\@2                      | AzurePowerShell\@5                     |
| Best suited for    | General Azure command automation | PowerShell-based administration        |
| Data handling      | JSON/JMESPath                    | Object pipeline and PowerShell cmdlets |

## **12.9 Azure PowerShell Advantages**

1. Object-based output.
2. Powerful scripting capabilities.
3. Easy integration with Windows administration.
4. Supports reusable functions.
5. Supports loops and conditional statements.
6. Supports automation of bulk operations.
7. Useful for complex administrative workflows.

## **12.10 Example PowerShell Automation Script**

Suppose you want to list all virtual machines and their power states.

```
$vms = Get-AzVM -Status

foreach ($vm in $vms) {

    Write-Output "VM Name: $($vm.Name)"

    $state = $vm.Statuses |
        Where-Object {
            $_.Code -like "PowerState/*"
        }

    Write-Output "VM Status: $($state.DisplayStatus)"
}
```

This script:

1. Retrieves Azure VMs with status information.
2. Iterates through each VM.
3. Extracts the power state.
4. Displays the VM name and state.

## **12.11 Interview Questions**

**Q1. What is Azure PowerShell?**

Azure PowerShell is a collection of PowerShell modules that allows administrators and DevOps engineers to manage Azure resources using PowerShell cmdlets.

**Q2. What is the difference between Azure CLI and Azure PowerShell?**

Azure CLI uses `az` commands and is useful for cross-platform command-line automation. Azure PowerShell uses PowerShell cmdlets and provides object-based output and advanced scripting capabilities.

**Q3. What is the Az module?**

The Az module is the collection of PowerShell modules used to manage Azure resources.

**Q4. What is Connect-AzAccount?**

It authenticates the user or automation identity with Azure PowerShell.

**Q5. What is Get-AzVM?**

It retrieves information about Azure virtual machines.

**Q6. What is AzurePowerShell\@5?**

It is an Azure DevOps pipeline task that executes Azure PowerShell scripts using an authenticated Azure service connection.

# **13. End-to-End Azure DevOps Real-Time Project Scenario**

This is one of the most important sections for interviews because interviewers often ask how you integrate multiple Azure services in a real project.

## **13.1 Project Scenario: Java Banking Application on AKS**

Suppose an organization is developing a Java-based banking application using microservices architecture.

The application needs to be built, containerized, deployed, secured, and monitored using Azure services.

[Medium](https://images.openai.com/static-rsc-4/yDuINxD5MCAeBPwPPBNqJoIyXaSvXmn24ICxLwvWvT62o0UaPz-tQGgcVnb2pcVrJVN_wATtFCoxNaUO-LGm8CbFBxpvrEhm3tuOjYcF1ak4uLc-Ik3e_75LE8lU5DvhU4hjJxHXXd9wUsuJKOQPWoiwD44A-Gh6_IE22yOjkP4?purpose=inline)

[medium.com](https://medium.com/%40ayobamieae/automating-kubernetes-deployments-with-azure-devops-gitops-and-aks-a-security-first-ci-cd-f554e189b985?utm_source=chatgpt.com)

### **Step 1: Source Code Management**

Developers push code into Azure Repos.

```
Azure Repos
    |
    v
Feature Branch
    |
    v
Pull Request
    |
    v
Main Branch
```

Branch policies and pull-request reviews ensure code quality.

### **Step 2: CI Pipeline**

Azure Pipelines triggers automatically when developers push code.

Activities:

- Checkout source code.
- Install JDK.
- Build using Maven.
- Run unit tests.
- Perform SonarQube analysis.
- Generate application JAR.

### **Step 3: Docker Image Creation**

The CI pipeline creates a Docker image.

```
docker build -t banking-app:v1 .
```

### **Step 4: Push Image to ACR**

The pipeline authenticates with Azure Container Registry.

```
docker push acrbankingdev.azurecr.io/banking-app:v1
```

### **Step 5: Deploy Application to AKS**

The CD pipeline deploys the application using Kubernetes manifests or Helm charts.

```
kubectl apply -f deployment.yaml
```

AKS pulls the image from ACR using the appropriate managed identity permissions.

### **Step 6: Secrets Management**

The application needs database credentials.

Instead of storing credentials in YAML files, we store them in Azure Key Vault.

The application accesses Key Vault through managed identity or workload identity, depending on the deployment.

### **Step 7: Application Hosting**

AKS hosts the microservices.

For applications that do not require Kubernetes, Azure App Service can be used as an alternative hosting platform.

### **Step 8: Monitoring**

Azure Monitor collects infrastructure and platform metrics.

Application Insights collects application telemetry.

We monitor:

- CPU usage.
- Memory utilization.
- Pod health.
- API response time.
- Application exceptions.
- Failed HTTP requests.
- Database dependency performance.

### **Step 9: Alerting**

Configure alerts:

```
CPU Utilization > 80%
       |
       v
Azure Monitor Alert
       |
       v
Action Group
       |
       v
Email to DevOps Team
```

### **Step 10: Production Release**

After testing in QA and UAT:

- Deploy the approved application version to production.
- Verify application health.
- Check monitoring dashboards.
- Validate API availability.
- Monitor logs and exceptions.

## **13.2 Complete Architecture Summary**

| Requirement               | Azure Service           |
| ------------------------- | ----------------------- |
| Organize infrastructure   | Resource Groups         |
| Host virtual servers      | Virtual Machines        |
| Run Kubernetes workloads  | AKS                     |
| Store container images    | ACR                     |
| Host web applications     | App Service             |
| Store files and backups   | Azure Storage           |
| Store credentials         | Key Vault               |
| Monitor infrastructure    | Azure Monitor           |
| Monitor application       | Application Insights    |
| Automate Azure operations | Azure CLI               |
| PowerShell automation     | Azure PowerShell        |
| CI/CD                     | Azure Pipelines         |
| Infrastructure as Code    | Terraform / ARM / Bicep |

# **14. Important Azure Service Comparisons for Interviews**

These comparisons are especially important because interviewers frequently ask scenario-based questions.

## **14.1 AWS vs Azure Services**

Since you are preparing for both AWS DevOps and Azure DevOps roles, remember these equivalents.

| AWS Service           | Azure Equivalent                                                       |
| --------------------- | ---------------------------------------------------------------------- |
| AWS EC2               | Azure Virtual Machines                                                 |
| AWS EKS               | Azure Kubernetes Service                                               |
| AWS ECR               | Azure Container Registry                                               |
| AWS S3                | Azure Blob Storage                                                     |
| AWS IAM               | Microsoft Entra ID + Azure RBAC                                        |
| AWS Secrets Manager   | Azure Key Vault                                                        |
| AWS CloudWatch        | Azure Monitor                                                          |
| AWS CodePipeline      | Azure Pipelines                                                        |
| AWS CodeCommit        | Azure Repos (Git)                                                      |
| AWS Elastic Beanstalk | Azure App Service (similar PaaS use case)                              |
| AWS Systems Manager   | Azure management and automation services (not a one-to-one equivalent) |
| AWS CloudFormation    | ARM Templates / Bicep                                                  |
| AWS CLI               | Azure CLI                                                              |

## **14.2 AKS vs ACR**

| AKS                             | ACR                        |
| ------------------------------- | -------------------------- |
| Kubernetes service              | Container registry         |
| Runs containerized applications | Stores container images    |
| Manages Pods and deployments    | Manages image repositories |
| Provides orchestration          | Provides image storage     |
| Similar to AWS EKS              | Similar to AWS ECR         |

**Interview answer:**

ACR stores Docker images, while AKS runs and manages containerized applications. In a typical deployment, developers push Docker images to ACR and AKS pulls those images to run application containers.

## **14.3 Azure Monitor vs Log Analytics vs Application Insights**

| Service                 | Main Responsibility                |
| ----------------------- | ---------------------------------- |
| Azure Monitor           | Overall monitoring platform        |
| Log Analytics Workspace | Stores and queries logs            |
| Application Insights    | Application performance monitoring |

## **14.4 Azure VM vs AKS vs App Service**

| Scenario                            | Recommended Service |
| ----------------------------------- | ------------------- |
| Need full OS control                | Azure VM            |
| Need Kubernetes orchestration       | AKS                 |
| Need simple web application hosting | App Service         |
| Need microservices architecture     | AKS                 |
| Need legacy application hosting     | Azure VM            |
| Need managed API hosting            | App Service         |
| Need container registry             | ACR                 |

## **14.5 Azure CLI vs Azure PowerShell**

| Azure CLI                       | Azure PowerShell                               |
| ------------------------------- | ---------------------------------------------- |
| Commands start with `az`        | Cmdlets start with verbs such as Get, New, Set |
| Example: `az vm list`           | Example: `Get-AzVM`                            |
| Uses JMESPath for querying      | Uses PowerShell object pipeline                |
| Good for shell-based automation | Good for PowerShell automation                 |
| AzureCLI\@2                     | AzurePowerShell\@5                             |

# **15. Top 30 Azure Cloud Integration Interview Questions**

These questions cover conceptual, practical, and scenario-based interviews.

## **Basic-Level Questions**

**Q1. What is Azure Cloud Integration?**

Azure Cloud Integration involves connecting different Azure services, infrastructure, applications, storage, monitoring, and deployment pipelines to build and operate cloud-based applications.

**Q2. What is an Azure Resource Group?**

A logical container that organizes related Azure resources for management, access control, and lifecycle operations.

**Q3. What is Azure Virtual Machine?**

An IaaS service that provides virtualized computing resources such as CPU, memory, storage, and networking.

**Q4. What is AKS?**

A managed Kubernetes service that allows us to deploy and manage containerized applications on Azure.

**Q5. What is ACR?**

A private container registry used to store and manage Docker and OCI images.

**Q6. What is Azure App Service?**

A PaaS service used to host web applications, REST APIs, and supported custom container applications.

**Q7. What is Azure Storage?**

A cloud storage platform providing Blob, Files, Queue, and Table Storage services.

**Q8. What is Azure Key Vault?**

A service used to securely manage secrets, encryption keys, and certificates.

**Q9. What is Azure Monitor?**

A centralized platform for collecting and analyzing infrastructure and application monitoring data.

**Q10. What is Application Insights?**

An application performance monitoring capability within Azure Monitor.

## **Intermediate-Level Questions**

**Q11. How do you integrate ACR with AKS?**

I configure the AKS kubelet identity with the required ACR image-pull permissions. For supported configurations, I can use `az aks update --attach-acr` to establish the integration.

**Q12. How do you deploy a Docker image to AKS?**

First, build the Docker image, push it to ACR, update the image reference in the Kubernetes Deployment manifest, and apply the manifest using kubectl or a CI/CD pipeline.

**Q13. How do you store database passwords securely?**

I store database credentials in Azure Key Vault and allow the application to retrieve them through an authorized managed identity.

**Q14. How do you monitor an Azure VM?**

I use Azure Monitor to collect CPU, disk, network, and other supported metrics. I configure alerts for important thresholds.

**Q15. How do you monitor application exceptions?**

I use Application Insights to analyze exceptions, failed requests, traces, and dependency failures.

**Q16. What is a deployment slot in App Service?**

It is a separate application environment, such as staging, where we can deploy and test a new version before swapping it into production.

**Q17. What is the difference between LRS and GRS?**

LRS stores redundant copies within the primary region's local data center, while GRS also replicates data to a secondary region.

**Q18. What is a managed identity?**

It is an identity managed by Azure that enables Azure resources to authenticate to supported services without storing credentials.

**Q19. What is a Log Analytics Workspace?**

It is a centralized log data store where we can query and analyze collected logs using KQL.

**Q20. What is the difference between HPA and Cluster Autoscaler?**

HPA scales application Pods, whereas Cluster Autoscaler scales Kubernetes worker nodes.

## **Advanced and Scenario-Based Questions**

**Q21. Your AKS Pod is showing ImagePullBackOff. How do you troubleshoot it?**

I would check:

1. Container image name.
2. Image tag.
3. ACR repository.
4. ACR authentication.
5. Managed identity permissions.
6. Network connectivity.
7. Pod events.

**Q22. Your application is running but users are receiving HTTP 500 errors. How do you troubleshoot?**

I would:

1. Check Application Insights failures.
2. Review application exceptions.
3. Analyze application logs.
4. Check database connectivity.
5. Review dependency failures.
6. Check recent deployments.
7. Identify the root cause and implement a fix.

**Q23. How would you securely deploy an application to AKS?**

I would use ACR for private image storage, managed identity or workload identity for Azure authentication, Key Vault for secrets, Kubernetes RBAC for access control, and network policies for workload isolation where appropriate.

**Q24. How would you implement zero or minimal downtime deployment?**

For AKS, I would use rolling updates, readiness probes, appropriate replica counts, and controlled rollout strategies. For App Service, I would use deployment slots and slot swapping.

**Q25. How would you implement autoscaling in Azure?**

For AKS, I would configure HPA for Pod scaling and Cluster Autoscaler for node scaling. For App Service, I would configure autoscale rules based on metrics such as CPU or request load.

**Q26. How would you manage different environments in Azure?**

I would create separate resource groups or appropriately isolated resource boundaries for development, QA, UAT, and production. I would use Terraform or Bicep for repeatable provisioning and separate environment-specific configuration.

**Q27. How would you manage secrets in Azure DevOps?**

I would integrate Azure Key Vault with Azure DevOps using a service connection and either AzureKeyVault\@2 or a linked variable group. I would avoid storing credentials in source code or printing secrets in logs.

**Q28. How would you troubleshoot an Azure VM that is consuming high CPU?**

I would check Azure Monitor metrics, connect to the VM if accessible, inspect running processes using Linux or Windows tools, review application logs, and identify the process causing the high CPU usage.

**Q29. How would you monitor an AKS cluster?**

I would use Azure Monitor Container Insights for supported cluster and container monitoring, Azure Monitor managed Prometheus for Prometheus metrics, and Application Insights for application telemetry.

**Q30. Explain an end-to-end Azure DevOps deployment.**

I would explain the following flow:

1. Developers push code to Azure Repos.
2. Azure Pipelines triggers the CI pipeline.
3. Maven builds the application.
4. SonarQube performs code quality analysis.
5. Docker creates the container image.
6. ACR stores the image.
7. CD pipeline deploys the image to AKS.
8. Key Vault provides secrets.
9. Azure Monitor collects infrastructure metrics.
10. Application Insights monitors application performance.

# **16. Important Commands – Quick Revision Cheat Sheet**

Use this section for last-minute interview revision.

| Task                    | Azure CLI                   |
| ----------------------- | --------------------------- |
| Login                   | `az login`                  |
| Check account           | `az account show`           |
| List subscriptions      | `az account list`           |
| Create resource group   | `az group create`           |
| List resource groups    | `az group list`             |
| Create VM               | `az vm create`              |
| Start VM                | `az vm start`               |
| Stop VM                 | `az vm stop`                |
| Create AKS              | `az aks create`             |
| Get AKS credentials     | `az aks get-credentials`    |
| List AKS                | `az aks list`               |
| Create ACR              | `az acr create`             |
| Login to ACR            | `az acr login`              |
| Create Storage          | `az storage account create` |
| Create Key Vault        | `az keyvault create`        |
| Create Key Vault secret | `az keyvault secret set`    |
| Create App Service      | `az webapp create`          |
| Restart App Service     | `az webapp restart`         |

### **Important PowerShell Commands**

| Task                  | Azure PowerShell       |
| --------------------- | ---------------------- |
| Login                 | `Connect-AzAccount`    |
| Get account context   | `Get-AzContext`        |
| Select subscription   | `Set-AzContext`        |
| Create resource group | `New-AzResourceGroup`  |
| List resource groups  | `Get-AzResourceGroup`  |
| Get VM                | `Get-AzVM`             |
| Start VM              | `Start-AzVM`           |
| Stop VM               | `Stop-AzVM`            |
| Get AKS               | `Get-AzAksCluster`     |
| Get Storage           | `Get-AzStorageAccount` |
| Get Key Vault         | `Get-AzKeyVault`       |

# **17. Priority Topics for Azure DevOps Interviews**

I recommend preparing these topics particularly well because they connect directly with DevOps engineering responsibilities.

## **Azure Cloud Integration – Study Priority**

**AKS + ACR integration**

Very High

Docker build, image push/pull, Kubernetes deployment, HPA, autoscaling, troubleshooting.

**Azure Key Vault**

Very High

Secrets, managed identity, service connections, pipeline integration, workload identity.

**Azure Monitor + Application Insights**

Very High

Metrics, logs, KQL, alerts, dashboards, application troubleshooting.

**Azure CLI + PowerShell**

High

Authentication, resource management, automation and Azure DevOps pipeline tasks.

**Azure Storage**

High

Blob, Files, redundancy, SAS, security and Terraform remote state.

**Azure App Service**

High

App Service Plan, deployment slots, scaling and CI/CD deployment.

**Azure Virtual Machines**

Medium

VM creation, networking, NSG, VMSS and troubleshooting.

**Resource Groups**

Medium

Hierarchy, RBAC, resource organization and lifecycle management.

## **18. How to Explain Your Azure Cloud Knowledge in an Interview**

Here is a sample answer you can use:

"I have knowledge of Azure cloud services and their integration with DevOps workflows. I understand Azure Resource Groups for organizing infrastructure, Azure Virtual Machines for compute workloads, AKS for Kubernetes orchestration, and ACR for storing Docker images.

I also understand Azure App Service for hosting web applications, Azure Storage for application data and backups, and Azure Key Vault for securely managing secrets and certificates.

For monitoring, I have studied Azure Monitor and Application Insights for infrastructure metrics, application logs, exception tracking, and performance monitoring.

Additionally, I can use Azure CLI and Azure PowerShell to automate Azure resource management and integrate these operations into Azure DevOps CI/CD pipelines."

**My recommendation:** Give extra attention to AKS, ACR, Key Vault, Azure Monitor, and Azure DevOps integration. These topics connect most directly to your existing AWS, Kubernetes, Docker, Terraform, Jenkins, and DevOps experience.
