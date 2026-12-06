# **Azure Pipeline Agents – Complete Interview Preparation Notes**

Azure Pipeline Agents is one of the most important topics in Azure DevOps, especially for DevOps Engineer, Cloud Engineer, and CI/CD Engineer interviews.

These notes cover all the topics from fundamentals to advanced concepts, including practical examples, YAML configurations, real-time scenarios, troubleshooting commands, and interview questions with answers.

# **1. What are Azure Pipeline Agents?**

## **1.1 Definition**

An **Azure Pipeline Agent** is a software component that runs jobs and executes tasks defined in an Azure DevOps pipeline.

Whenever a pipeline is triggered, Azure DevOps needs a machine or environment to execute the pipeline instructions. This machine is provided through an agent.

For example, suppose you have created a CI/CD pipeline that performs the following operations:

1. Pull source code from Azure Repos.
2. Install Java and Maven.
3. Compile the application.
4. Run unit tests.
5. Perform SonarQube code analysis.
6. Build a Docker image.
7. Push the Docker image to Amazon ECR.
8. Deploy the application to an EKS cluster.

An Azure Pipeline Agent executes these operations.

**In simple words:** Azure DevOps defines what needs to be executed, while the agent provides the environment where those instructions are executed.

## **1.2 How Azure Pipeline Agents work**

[Azure DevOps: A Comprehensive Guide](https://images.openai.com/static-rsc-4/HQndhMvGybJv53ayQ7BaOlYOKXy-rBKyKTe9_Uqxy-cZvCAMO2tU_K8IowNPuQ9J49RGNrfvbY1LZldc3Xqg3DPMuSSSAyZTPHIQ5vkIqEXrjYPcQIW0Q-OPC9WZhVsqIvigwLlYVbTvtwQlVQXT1mJltJ3X2_7339Zf8jOm9U0?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/azure-devops-comprehensive-guide-victor-karabedyants-wpatf?utm_source=chatgpt.com)

The execution flow is:

1. Developer pushes code into Azure Repos or GitHub.
2. Pipeline gets triggered through a CI trigger, PR trigger, or manual execution.
3. Azure DevOps evaluates the pipeline YAML.
4. Azure DevOps identifies the required agent pool.
5. An available agent from that pool is selected.
6. The agent receives the job.
7. The agent downloads the required source code.
8. The agent executes pipeline tasks.
9. Logs and execution status are sent back to Azure DevOps.
10. The job completes successfully or fails.

### **Important components**

| Component           | Description                                   |
| ------------------- | --------------------------------------------- |
| Azure DevOps Server | Coordinates pipeline execution                |
| Agent Pool          | Collection of available agents                |
| Agent               | Executes pipeline jobs                        |
| Job                 | Collection of steps executed by an agent      |
| Task                | Individual operation inside a job             |
| Workspace           | Directory used for pipeline execution         |
| Capabilities        | Software and properties available on an agent |
| Demands             | Requirements an agent must satisfy            |

## **1.3 Why do we need Pipeline Agents?**

Pipeline agents are required because Azure DevOps itself does not directly execute every build and deployment command on your local machine.

Agents provide an execution environment for:

- Building Java, Python, .NET and Node.js applications.
- Running unit and integration tests.
- Building Docker images.
- Running Terraform commands.
- Deploying applications to Kubernetes.
- Executing Ansible playbooks.
- Performing security scans.
- Deploying applications to cloud environments.
- Executing shell and PowerShell scripts.

**Interview answer:**

"Azure Pipeline Agent is a software component responsible for executing pipeline jobs and tasks. It communicates with Azure DevOps, receives assigned jobs, executes build and deployment operations, and sends execution logs and results back to Azure DevOps."

# **2. Microsoft-Hosted Agents**

## **2.1 What are Microsoft-Hosted Agents?**

Microsoft-hosted agents are build and deployment agents that are managed and maintained by Microsoft.

When we use Microsoft-hosted agents, Microsoft provides the virtual machine required to execute pipeline jobs.

We do not need to create, configure, maintain, or patch the underlying virtual machine.

Azure DevOps automatically provisions an agent environment when a pipeline job is executed.

After the job finishes, the hosted VM is discarded.

**In simple words:** Microsoft provides the machine, manages the operating system and tools, and executes our pipeline on that machine.

## **2.2 Architecture of Microsoft-Hosted Agents**

[Microsoft Hosted Agents v/s Self Hosted Agents: Communicate to deploy to target servers | by Prateek Bansal | Medium](https://images.openai.com/static-rsc-4/dv9y8fRZJ3MqIUgGGOutcEMufBBlShVewhMugNakTxnsKiK-TL61qQTmucr_Ub9b4X0-Q8N4zJj_OzCDUcXQmcgrpWMK9Kp_Ckd3T7a2eZUWwy5GfKsqWXRZj21m3xOcmiAH0BQ5y52BnFpPGou2i6Kiy0AmHsvN2m46f7rTQlA?purpose=inline)

[medium.com](https://medium.com/%40prateekbansalind/microsoft-hosted-agents-v-s-self-hosted-agents-communicate-to-deploy-to-target-servers-a5169900f0f5?utm_source=chatgpt.com)

Execution process:

1. Developer triggers the pipeline.
2. Azure DevOps identifies the Microsoft-hosted agent pool.
3. Microsoft provisions an appropriate virtual machine.
4. The agent starts executing the pipeline job.
5. Required source code is downloaded.
6. Build and deployment tasks are executed.
7. Logs are sent to Azure DevOps.
8. After completion, the VM is discarded.

## **2.3 Types of Microsoft-Hosted Agent Images**

Azure DevOps provides different hosted agent images.

| Agent image      | Operating system               |
| ---------------- | ------------------------------ |
| `windows-latest` | Latest supported Windows image |
| `ubuntu-latest`  | Latest supported Ubuntu image  |
| `macOS-latest`   | Latest supported macOS image   |
| `ubuntu-24.04`   | Ubuntu 24.04 image             |
| `windows-2025`   | Windows Server 2025 image      |

Note: The exact available images and their preinstalled software change over time. Always check Microsoft's hosted-agent documentation.

## **2.4 YAML Example – Microsoft-Hosted Agent**

```
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - script: echo "Hello Azure DevOps"
    displayName: 'Print Message'

  - script: |
      java -version
      mvn -version
    displayName: 'Check Java and Maven'
```

Explanation:

- `trigger`: Defines when the pipeline should execute.
- `pool`: Specifies the agent pool.
- `vmImage`: Specifies the Microsoft-hosted VM image.
- `steps`: Defines operations to execute.
- `script`: Executes shell commands on the agent.

## **2.5 Advantages of Microsoft-Hosted Agents**

1. No infrastructure management.
2. No need to install or configure agents manually.
3. Microsoft manages operating system updates.
4. Fresh VM environment for each job.
5. Supports Windows, Linux and macOS.
6. Easy to configure through YAML.
7. Suitable for standard CI/CD workloads.
8. Reduced operational overhead.

## **2.6 Disadvantages of Microsoft-Hosted Agents**

1. Limited customization compared with self-hosted agents.
2. No persistent local machine state between jobs.
3. Cannot directly access private network resources unless connectivity is appropriately configured.
4. Build environments may need dependencies installed during execution.
5. Hosted parallel-job capacity depends on the organization's entitlement.
6. Not suitable for every specialized build environment.
7. Large builds may require additional setup and dependency downloads.

## **2.7 When should we use Microsoft-Hosted Agents?**

Use Microsoft-hosted agents when:

- You want to quickly create CI/CD pipelines.
- Your application uses standard build tools.
- You do not want to maintain infrastructure.
- Your pipeline does not require direct access to private resources.
- Your build and deployment workloads can run in the hosted environment.

**Real-time example:**

Suppose you have a Spring Boot application stored in Azure Repos.

Your pipeline needs to:

- Install Java.
- Execute Maven build.
- Run unit tests.
- Build a Docker image.
- Publish build artifacts.

You can use `ubuntu-latest` because the hosted agent provides a standard Linux build environment.

# **3. Self-Hosted Agents**

## **3.1 What are Self-Hosted Agents?**

Self-hosted agents are agents that we install and configure on infrastructure that we own or manage.

Unlike Microsoft-hosted agents, we are responsible for managing the underlying machine and agent software.

We can install a self-hosted agent on:

- Physical servers.
- Virtual machines.
- Azure Virtual Machines.
- AWS EC2 instances.
- On-premises Linux servers.
- Windows servers.
- Docker-based environments, where supported.

**In simple words:** Microsoft provides the Azure DevOps platform, but we provide and manage the machine that executes pipeline jobs.

## **3.2 Architecture of Self-Hosted Agents**

[Azure DevOps YAML Pipelines - Part 5](https://images.openai.com/static-rsc-4/eAVQccFe-x98okBWGoQ3g3KU7_iAKF6kjAZKuq7vJ6NuoA4iJSqJu28a2h6e_lRDLEPlKtc8haENZ4CT_7jAZe3JoWU5zpYFSX2SfMOeZ4W_Z6hCGSvXDzVWqETIgdlec7_NM4Q-CDfPDFRh0B879s59kdLdrM7Xt90avasIbf0?purpose=inline)

[nathannellans.com](https://www.nathannellans.com/post/azure-devops-yaml-pipelines-part-5?utm_source=chatgpt.com)

Execution process:

1. Create a VM or physical machine.
2. Install the required software.
3. Download the Azure Pipelines agent package.
4. Configure the agent with Azure DevOps.
5. Register the agent in an agent pool.
6. Start the agent service.
7. Trigger the pipeline.
8. Azure DevOps assigns a job to the available agent.
9. The agent executes pipeline tasks.
10. Execution logs are sent to Azure DevOps.

## **3.3 Self-Hosted Agent Installation**

For example, suppose you want to configure a self-hosted agent on an Ubuntu Linux VM.

### **Step 1: Create a VM**

Create an Ubuntu VM on Azure or AWS.

Example configuration:

- OS: Ubuntu Linux.
- CPU: 2 vCPUs.
- RAM: 8 GB.
- Disk: 50 GB.
- Network: Internet connectivity to Azure DevOps.

### **Step 2: Install dependencies**

```
sudo apt update

sudo apt install -y curl wget git tar
```

Install additional build tools required by your application, such as Java, Maven, Docker, or Terraform.

### **Step 3: Create an agent pool**

Navigate to:

Azure DevOps → Organization Settings → Agent Pools → Add Pool.

Provide a name, for example:

`Linux-SelfHosted-Pool`

### **Step 4: Download the agent**

Navigate to:

Organization Settings → Agent Pools → Select Pool → New Agent.

Select Linux and follow the installation instructions provided by Azure DevOps.

The download command and agent version are provided by the portal.

### **Step 5: Extract the agent package**

For example:

```
mkdir myagent

cd myagent

tar zxvf vsts-agent-linux-x64.tar.gz
```

### **Step 6: Configure the agent**

```
./config.sh
```

During configuration, provide:

- Azure DevOps organization URL.
- Authentication method.
- Personal Access Token (PAT), if selected.
- Agent pool name.
- Agent name.
- Work folder.

Example:

```
Organization URL:
https://dev.azure.com/myorganization

Authentication:
PAT

Agent pool:
Linux-SelfHosted-Pool

Agent name:
Linux-Agent-01

Work folder:
_work
```

Use a PAT with the minimum required permissions, protect it, and never expose it in pipeline logs.

### **Step 7: Run the agent**

```
./run.sh
```

This starts the agent interactively.

### **Step 8: Run as a service**

For a persistent production setup:

```
sudo ./svc.sh install

sudo ./svc.sh start
```

Check service status:

```
sudo ./svc.sh status
```

Stop the service:

```
sudo ./svc.sh stop
```

Uninstall the service:

```
sudo ./svc.sh uninstall
```

## **3.4 YAML Example – Self-Hosted Agent**

```
trigger:
  - main

pool:
  name: 'Linux-SelfHosted-Pool'

steps:
  - script: |
      echo "Running on Self-Hosted Agent"
      hostname
      java -version
      mvn -version
    displayName: 'Build Environment Check'
```

Notice the difference:

Microsoft-hosted:

```
pool:
  vmImage: 'ubuntu-latest'
```

Self-hosted:

```
pool:
  name: 'Linux-SelfHosted-Pool'
```

## **3.5 Advantages of Self-Hosted Agents**

1. Complete control over the execution environment.
2. Can install custom software and dependencies.
3. Can access private network resources.
4. Can connect to on-premises infrastructure.
5. Can use persistent caches and local tools.
6. Can customize CPU, memory and storage.
7. Suitable for specialized builds.
8. Can reuse existing infrastructure.
9. Useful for deployments to private Kubernetes clusters.

## **3.6 Disadvantages of Self-Hosted Agents**

1. Infrastructure management is our responsibility.
2. We must install operating system updates.
3. We must manage agent upgrades.
4. Security patches are our responsibility.
5. Disk space and memory must be monitored.
6. Poor configuration can create security risks.
7. Machines may become unavailable.
8. We need to manage scaling and availability.

## **3.7 When should we use Self-Hosted Agents?**

Use self-hosted agents when:

- You need access to private infrastructure.
- You have custom build dependencies.
- You need specialized software.
- Your pipeline requires a specific operating system configuration.
- You want persistent dependency caches.
- You need to deploy to internal Kubernetes clusters or private servers.

**Real-time DevOps example:**

Suppose your company has an internal OpenShift cluster that is not publicly accessible.

Your Azure DevOps pipeline needs to deploy an application to that cluster.

A Microsoft-hosted agent may not be able to access the private cluster.

In this situation, you can install a self-hosted agent on a VM that has network connectivity to the OpenShift cluster.

The pipeline can then execute commands such as:

```
oc login <cluster-url>

oc project dev

oc apply -f deployment.yaml
```

The self-hosted agent executes these commands from inside the accessible network.

# **4. Difference Between Microsoft-Hosted and Self-Hosted Agents**

This is a very frequently asked interview question.

| Parameter             | Microsoft-Hosted                          | Self-Hosted                                 |
| --------------------- | ----------------------------------------- | ------------------------------------------- |
| Infrastructure        | Microsoft manages                         | Organization manages                        |
| VM creation           | Automatic                                 | Manual or automated                         |
| Installation          | No manual agent installation              | Agent installation required                 |
| Maintenance           | Microsoft                                 | Organization                                |
| Software installation | Limited to image and runtime installation | Full control                                |
| Networking            | Hosted environment                        | Can connect to private networks             |
| Customization         | Limited                                   | High                                        |
| Persistence           | Fresh VM for each job                     | Machine state persists                      |
| Caching               | Requires pipeline caching mechanisms      | Local cache can persist                     |
| Security              | Microsoft-managed infrastructure          | Organization manages machine security       |
| Cost                  | Parallel-job entitlement and usage        | Infrastructure and parallel-job entitlement |
| Best use              | Standard CI/CD                            | Custom and private workloads                |

### **Important interview question: Which one is better?**

There is no universally better option.

- Microsoft-hosted agents are better for standard builds where infrastructure management should be minimized.
- Self-hosted agents are better for private network access, custom dependencies, and specialized workloads.

### **Scenario-based interview question**

**Q: Your application is deployed to a private AWS EKS cluster. Which agent would you prefer?**

Answer:

"I would prefer a self-hosted agent running on an EC2 instance inside the AWS VPC or on infrastructure with private connectivity to the EKS cluster. This allows the agent to communicate with the private Kubernetes API endpoint and execute deployment commands securely."

# **5. Agent Pools**

## **5.1 What is an Agent Pool?**

An Agent Pool is a collection of agents that are grouped together to execute pipeline jobs.

Instead of selecting an individual agent manually for every pipeline, we specify an agent pool.

Azure DevOps automatically selects an available and compatible agent from that pool.

**In simple words:** An agent pool is a group of agents from which Azure DevOps selects a machine to execute a pipeline job.

### **Example**

Suppose your organization has 10 self-hosted agents.

Instead of configuring every pipeline with a particular agent name, you can group them into pools.

[Azure DevOps Agent Pools: Role, Security, and Alternatives](https://images.openai.com/static-rsc-4/IE-StXECKGXgoTPPigudraW6GIa9EVLQLU-g1dUaGIoLY6WO0fN0XspzRyvcWnTIafICYhk2PAGy8xtB9o1tIw4MHuZPLKMKBH4i69aYsiOo3l6EUZQsJXAulMe1YFFDVoxO4TTD7Cpv5iXnfOSI-Gsh2_IgkK6sok_0K5s5PCs?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/azure-devops-agent-pools-role-security-alternatives-debasis-mallick-xdkxc?utm_source=chatgpt.com)

Example:

| Agent Pool      | Agents                 | Purpose         |
| --------------- | ---------------------- | --------------- |
| Linux-Pool      | Linux-01, Linux-02     | Linux builds    |
| Windows-Pool    | Windows-01, Windows-02 | .NET builds     |
| Docker-Pool     | Docker-01, Docker-02   | Docker builds   |
| Deployment-Pool | Deploy-01, Deploy-02   | Deployment jobs |

When a pipeline requests `Linux-Pool`, Azure DevOps selects an available compatible Linux agent.

## **5.2 Types of Agent Pools**

### **A. Microsoft-hosted agent pool**

Azure DevOps provides a predefined pool named:

`Azure Pipelines`

Example:

```
pool:
  vmImage: 'ubuntu-latest'
```

The `vmImage` selects the operating system image from the Microsoft-hosted infrastructure.

### **B. Self-hosted agent pool**

Organizations create their own pools and register their self-hosted agents.

Example:

```
pool:
  name: 'Linux-Pool'
```

Azure DevOps selects an available agent from the specified pool.

## **5.3 How to Create an Agent Pool**

Follow these steps:

1. Open Azure DevOps.
2. Navigate to Organization Settings.
3. Select Agent Pools.
4. Click Add Pool.
5. Select the pool type.
6. Enter the pool name.
7. Save the configuration.
8. Add or register agents in that pool.

Example:

```
Pool Name: Production-Deployment-Pool

Agent Name: PROD-AGENT-01

Operating System: Linux

Purpose: Production deployments
```

## **5.4 How to Select an Agent Pool in YAML**

```
trigger:
  - main

pool:
  name: 'Linux-Pool'

steps:
  - script: echo "Running on Linux Pool"
```

## **5.5 How to Select a Specific Agent**

You can use demands to select an agent with specific capabilities.

```
pool:
  name: 'Linux-Pool'
  demands:
    - Agent.Name -equals Linux-Agent-01
```

This job will only be eligible for an agent whose `Agent.Name` capability matches `Linux-Agent-01`.

## **5.6 Organization-Level vs Project-Level Permissions**

Agent pools can be managed at the organization level, while projects can be authorized to use particular pools.

Important permissions include:

- Reader: View pool information.
- User: Use the pool in pipelines.
- Administrator: Manage the pool and its agents and permissions.
- Pipeline permissions: Control which pipelines are authorized to use a pool.

**Interview question:**

What is the difference between an agent and an agent pool?

**Answer:**

"An agent is the actual machine or execution environment that runs pipeline jobs. An agent pool is a logical collection of agents. Azure DevOps uses the pool to select an available agent for executing a job."

# **6. Agent Configuration**

## **6.1 What is Agent Configuration?**

Agent configuration is the process of registering an agent with an Azure DevOps organization and connecting it to an agent pool.

During configuration, we specify details such as:

- Azure DevOps organization URL.
- Authentication method.
- Agent pool.
- Agent name.
- Work directory.
- Whether the agent runs interactively or as a service.

## **6.2 Agent Configuration on Linux**

Basic commands:

```
# Extract agent
tar zxvf vsts-agent-linux-x64.tar.gz

# Configure agent
./config.sh

# Start agent
./run.sh
```

To install as a Linux service:

```
sudo ./svc.sh install

sudo ./svc.sh start

sudo ./svc.sh status
```

To stop the agent:

```
sudo ./svc.sh stop
```

## **6.3 Agent Configuration on Windows**

For Windows:

1. Download the Windows agent package.
2. Extract the ZIP file.
3. Open PowerShell as required.
4. Execute the configuration script.

```
.\config.cmd
```

To install the agent as a Windows service, follow the prompts or use:

```
.\config.cmd --runAsService
```

To start the service, use Windows Services or:

```
Start-Service vstsagent*
```

The exact service name depends on the agent configuration.

## **6.4 Authentication Methods**

An agent needs authentication to register and communicate with Azure DevOps.

Common authentication methods include:

**1. Personal Access Token (PAT)**

- Used during agent configuration.
- Requires appropriate permissions.
- Should have minimum necessary scope.
- Must be protected and rotated according to organizational policy.

**2. Service principal / managed identity**

Depending on the supported configuration and authentication scenario, identities such as service principals or managed identities can be used for specific Azure DevOps or Azure resource access.

Important distinction: The identity used by the agent to communicate with Azure DevOps is not necessarily the same identity used by pipeline tasks to access AWS, Azure, Kubernetes, or other resources.

## **6.5 Agent Workspace Directory Structure**

A self-hosted agent maintains a working directory.

Example:

```
myagent/
│
├── bin/
│
├── externals/
│
├── _diag/
│
├── _work/
│   │
│   ├── 1/
│   │   ├── s/
│   │   ├── b/
│   │   └── a/
│   │
│   └── 2/
│
├── config.sh
│
└── run.sh
```

Important directories:

| Directory   | Purpose                        |
| ----------- | ------------------------------ |
| `bin`       | Agent executable files         |
| `externals` | External runtime dependencies  |
| `_diag`     | Diagnostic logs                |
| `_work`     | Pipeline working directories   |
| `s`         | Source code checkout directory |
| `b`         | Build output directory         |
| `a`         | Artifact staging directory     |

Note: The actual directory structure can vary by agent version and configuration.

## **6.6 Agent Version and Updates**

Azure DevOps agents need to be kept up to date.

For self-hosted agents:

- Agent versions can be upgraded automatically when supported and permitted.
- Administrators can manage the agent lifecycle.
- Outdated agents may eventually stop receiving jobs if they fall below the supported minimum version.

Check the agent version:

```
./bin/Agent.Listener --version
```

Check the agent service:

```
sudo ./svc.sh status
```

**Interview question:**

What happens if an agent is offline?

**Answer:**

"If a self-hosted agent is offline, Azure DevOps cannot assign a job to it. If another compatible agent is available in the same pool, the job can run on that agent. Otherwise, the job waits until an agent becomes available or the job times out."

# **7. Agent Capabilities**

## **7.1 What are Agent Capabilities?**

Agent capabilities are properties that describe the software, tools, and configuration available on an agent.

Azure DevOps uses these capabilities to identify whether an agent is suitable for a particular pipeline job.

Capabilities are especially important for self-hosted agents.

For example, consider a Linux agent with:

- Java 17
- Maven 3.9
- Docker
- Git
- Terraform
- AWS CLI
- kubectl

These installed tools and environment properties can be represented through agent capabilities.

## **7.2 Types of Agent Capabilities**

There are two main types.

### **A. System Capabilities**

System capabilities are automatically detected by the Azure Pipelines agent.

Examples:

| Capability           | Example                         |
| -------------------- | ------------------------------- |
| Agent.Name           | Linux-Agent-01                  |
| Agent.OS             | Linux                           |
| Agent.OSArchitecture | X64                             |
| JAVA_HOME            | /usr/lib/jvm/java-17            |
| Maven                | Installed Maven version or path |
| Docker               | Docker executable availability  |

The exact detected capabilities depend on the agent environment.

### **B. User-Defined Capabilities**

User-defined capabilities are custom properties that administrators manually add to an agent.

Example:

Suppose you have an agent dedicated to Docker builds.

You can add:

```
Capability Name: DockerBuild

Value: True
```

Another example:

```
Capability Name: Environment

Value: Production
```

This helps route specific pipeline jobs to the appropriate agents.

## **7.3 How to Check Agent Capabilities**

Navigate to:

1. Azure DevOps.
2. Organization Settings.
3. Agent Pools.
4. Select your agent pool.
5. Select the required agent.
6. Open the Capabilities tab.

You can view:

- System capabilities.
- User-defined capabilities.
- Operating system.
- Environment variables.
- Installed tools.

## **7.4 How to Add User Capabilities**

Example:

```
Name: Terraform

Value: Installed
```

Another example:

```
Name: JavaVersion

Value: 17
```

These custom capabilities can be used in YAML demands.

## **7.5 Practical Example**

Suppose your organization has three self-hosted agents.

| Agent    | Capabilities       |
| -------- | ------------------ |
| Agent-01 | Java 17, Maven     |
| Agent-02 | Docker, Kubernetes |
| Agent-03 | Terraform, AWS CLI |

You want to execute Terraform deployment only on Agent-03.

You can add a custom capability:

```
Terraform = Installed
```

Then use this YAML:

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Terraform -equals Installed

steps:
  - script: terraform version
    displayName: 'Check Terraform'
```

Azure DevOps will select an available agent that satisfies this demand.

# **8. Agent Demands**

## **8.1 What are Agent Demands?**

Agent demands are requirements specified by a pipeline job to identify an agent with particular capabilities.

Azure DevOps compares the job's demands against the capabilities of agents in the selected pool.

Only compatible agents are eligible to execute the job.

**In simple words:**

- Capabilities describe what an agent has.
- Demands describe what a pipeline job needs.

This is one of the most important differences to remember for interviews.

## **8.2 Types of Demand Conditions**

Two commonly used conditions are:

### **1. Exists**

Checks whether a particular capability exists on the agent.

Example:

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Docker
```

This means the selected agent must have a capability named `Docker`.

### **2. Equals**

Checks whether the capability has a particular value.

Example:

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Agent.OS -equals Linux
```

This means the agent must have the capability `Agent.OS` with value `Linux`.

## **8.3 Multiple Demands**

You can specify multiple demands.

All specified demands must match.

Example:

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Agent.OS -equals Linux
    - Docker
    - Terraform
```

This requires an eligible Linux agent with both Docker and Terraform capabilities.

## **8.4 Practical Example – Java Application**

Suppose your pipeline requires:

- Linux operating system.
- Java 17.
- Maven.

You can define:

```
pool:
  name: 'Linux-Pool'
  demands:
    - Agent.OS -equals Linux
    - JavaVersion -equals 17
    - Maven

steps:
  - script: |
      java -version
      mvn -version
    displayName: 'Verify Build Tools'
```

The agent must satisfy all the requirements.

## **8.5 Capabilities vs Demands**

| Capabilities                                   | Demands                                |
| ---------------------------------------------- | -------------------------------------- |
| Describe agent properties                      | Specify job requirements               |
| Defined or detected on agents                  | Defined in pipeline YAML or Classic UI |
| Represent available software and configuration | Used for agent selection               |
| Example: Docker installed                      | Example: Docker required               |
| Agent-side information                         | Job-side requirement                   |

**Interview answer:**

"Capabilities are properties of an agent that describe the tools and configuration available on it. Demands are requirements defined by a pipeline job. Azure DevOps matches demands against capabilities and schedules the job on an available compatible agent."

# **9. Parallel Jobs**

## **9.1 What are Parallel Jobs?**

Parallel jobs define how many pipeline jobs an Azure DevOps organization can execute simultaneously.

For example, suppose your organization has five pipelines:

- Pipeline A – Java application build.
- Pipeline B – Python application build.
- Pipeline C – Docker image build.
- Pipeline D – Terraform deployment.
- Pipeline E – Kubernetes deployment.

If your organization has only two parallel jobs, only two eligible jobs can execute at the same time. The remaining jobs wait in the queue.

**In simple words:** Parallel jobs control how many jobs can run simultaneously in an Azure DevOps organization.

## **9.2 Example of Parallel Job Execution**

[Configurar e pagar por os trabalhos paralelos - Azure DevOps | Microsoft Learn](https://images.openai.com/static-rsc-4/sjTjC254pszKbOLzvgFjuFteEsoSVCPKDSblzVVG6M5skKbJmr2MaufL_10ru9kxq0XgONT3l51zbQLmsrjJPywvymkhYmZif-TLq1Un8jxbhANZt05n8Yt9gVl38CgEFJVpToobvuEus0PjrYZ3ebEoAqOwLXWCillnw-fvjCc?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-pt/azure/devops/pipelines/licensing/concurrent-jobs?view=azure-devops\&utm_source=chatgpt.com)

Suppose:

- Total pipelines: 5
- Parallel jobs available: 2

Execution:

| Time  | Pipeline 1 | Pipeline 2 | Pipeline 3 | Pipeline 4 | Pipeline 5 |
| ----- | ---------- | ---------- | ---------- | ---------- | ---------- |
| 10:00 | Running    | Running    | Queued     | Queued     | Queued     |
| 10:05 | Completed  | Running    | Running    | Queued     | Queued     |
| 10:10 | Completed  | Completed  | Running    | Running    | Queued     |
| 10:15 | Completed  | Completed  | Completed  | Running    | Running    |

The jobs execute as parallel slots become available.

## **9.3 How Many Parallel Jobs Do We Need?**

Suppose your organization has:

- 10 developers.
- 10 pipelines.
- 5 self-hosted agents.

If you have only two parallel jobs, only two jobs can execute concurrently, even though five agents are available.

To run five jobs simultaneously, you need:

- Five available agents.
- Five parallel-job slots.
- All five agents must be eligible for their respective jobs.

Remember: Having five agents does not automatically mean five jobs can run simultaneously.

## **9.4 Microsoft-Hosted vs Self-Hosted Parallel Jobs**

Azure DevOps distinguishes between Microsoft-hosted and self-hosted parallel-job capacity.

**Microsoft-hosted:**

- Uses Microsoft-managed infrastructure.
- Requires the appropriate Microsoft-hosted parallel-job entitlement.
- Additional capacity may need to be purchased.

**Self-hosted:**

- Uses your own agent infrastructure.
- Requires available agents.
- In Azure DevOps Services, self-hosted parallel-job capacity has its own entitlement rules and free grants.

For example, having three self-hosted agents does not necessarily mean you can execute three jobs concurrently if your parallel-job capacity is lower.

## **9.5 How to Check Parallel Jobs**

Navigate to:

1. Azure DevOps Organization.
2. Organization Settings.
3. Pipelines.
4. Parallel jobs.

Here you can check the available parallel-job capacity and usage.

## **9.6 YAML Example – Parallel Execution**

You can define multiple jobs in a pipeline.

```
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

jobs:

- job: Build
  steps:
    - script: echo "Building Application"

- job: Test
  steps:
    - script: echo "Running Tests"

- job: SecurityScan
  steps:
    - script: echo "Running Security Scan"
```

These three jobs can execute in parallel because none has an explicit dependency on another.

However, they still require sufficient parallel-job capacity.

## **9.7 Sequential vs Parallel Execution**

**Sequential execution:**

```
jobs:

- job: Build
  steps:
    - script: echo "Building"

- job: Test
  dependsOn: Build
  steps:
    - script: echo "Testing"

- job: Deploy
  dependsOn: Test
  steps:
    - script: echo "Deploying"
```

Execution:

Build → Test → Deploy.

**Parallel execution:**

```
jobs:

- job: Build
  steps:
    - script: echo "Building"

- job: SecurityScan
  steps:
    - script: echo "Security Scanning"

- job: UnitTest
  steps:
    - script: echo "Running Unit Tests"
```

Execution:

Build, SecurityScan and UnitTest can run simultaneously.

## **9.8 Important Interview Question**

**Q: You have five agents in an agent pool but only two parallel jobs. How many jobs can execute simultaneously?**

Answer:

"Only two jobs can execute simultaneously because parallel-job capacity controls concurrency at the organization level. The remaining jobs wait in the queue, even if additional agents are available."

# **10. Troubleshooting Agent Issues**

This is particularly important for practical DevOps interviews.

You should understand how to troubleshoot agent connectivity, availability, permissions, dependencies, workspace problems, and job execution failures.

## **10.1 Agent is Offline**

**Problem:**

Azure DevOps shows the self-hosted agent status as Offline.

Possible reasons:

- VM is stopped.
- Agent service is stopped.
- Network connectivity issue.
- Authentication problem.
- Agent process crashed.
- Firewall is blocking communication.

**Troubleshooting steps:**

Step 1: Check whether the VM is running.

Step 2: Check the agent service.

Linux:

```
sudo ./svc.sh status
```

Step 3: Start the agent service.

```
sudo ./svc.sh start
```

Step 4: Check the agent diagnostic logs.

```
ls -ltr _diag/
```

Step 5: Check network connectivity to Azure DevOps.

```
curl -I https://dev.azure.com
```

Step 6: Verify the agent status in Azure DevOps.

Expected result:

Agent should show Online.

## **10.2 Pipeline Job Is Stuck in Queue**

**Problem:**

Pipeline is triggered but remains in the queued state.

Possible reasons:

1. No available agent.
2. All agents are busy.
3. Agent is offline.
4. Demands do not match agent capabilities.
5. Parallel-job capacity is exhausted.
6. Pipeline does not have permission to use the pool.

**Troubleshooting:**

- Check agent pool status.
- Check agent availability.
- Check parallel-job capacity.
- Check YAML pool configuration.
- Check demands and capabilities.
- Verify pipeline permissions.

Example YAML:

```
pool:
  name: 'Linux-Pool'
  demands:
    - Agent.OS -equals Linux
```

If no eligible Linux agent exists, the job cannot run.

## **10.3 Agent Not Found in Agent Pool**

**Problem:**

You installed an agent, but it is not visible in Azure DevOps.

Possible reasons:

- Agent configuration failed.
- Wrong organization URL.
- Wrong pool selected.
- Authentication failure.
- Agent registration was not completed.

**Solution:**

Run the configuration script again after verifying the installation and registration details.

```
./config.sh
```

Check the agent registration in:

Organization Settings → Agent Pools → Required Pool.

## **10.4 Pipeline Fails Because Java Is Not Installed**

**Problem:**

Pipeline error:

```
java: command not found
```

Possible reason:

Java is not installed on the agent, or the PATH environment variable is incorrect.

**Solution:**

Check Java:

```
java -version
```

Check Java installation:

```
which java
```

Check JAVA_HOME:

```
echo $JAVA_HOME
```

Install Java if necessary, or configure the correct environment variables.

Example:

```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk

export PATH=$JAVA_HOME/bin:$PATH
```

For a persistent configuration, configure the environment appropriately and restart the agent service when required.

## **10.5 Disk Space Issues**

**Problem:**

Pipeline fails during checkout or Docker build.

Example error:

```
No space left on device
```

Possible reasons:

- Old workspaces.
- Large Docker images.
- Old containers.
- Build artifacts.
- Temporary files.
- Docker cache.

**Solution:**

Check disk usage:

```
df -h
```

Check directory usage:

```
du -sh /home/azureagent/*
```

Check Docker disk usage:

```
docker system df
```

Remove unnecessary Docker resources only after confirming they are safe to delete.

```
docker image prune -a
```

Clean old workspaces carefully.

Important: Do not blindly delete the complete agent directory or active workspace while jobs are running.

## **10.6 Permission Denied Error**

**Problem:**

Pipeline fails with:

```
Permission denied
```

Possible reasons:

- Agent service user lacks permissions.
- Script does not have execute permission.
- Docker socket permissions are incorrect.
- Deployment directory permissions are insufficient.

**Solution:**

Check permissions:

```
ls -l script.sh
```

Grant execution permission:

```
chmod +x script.sh
```

Check the current user:

```
whoami
```

Check Docker access:

```
docker ps
```

Grant only the permissions required by the job. Avoid unnecessarily running agents with root privileges.

## **10.7 Agent Communication Failure**

**Problem:**

Agent cannot communicate with Azure DevOps.

Possible reasons:

- Proxy configuration issue.
- DNS resolution failure.
- Firewall restrictions.
- TLS or certificate problems.
- Internet connectivity issue.

**Troubleshooting commands:**

```
ping dev.azure.com
```

```
nslookup dev.azure.com
```

```
curl -Iv https://dev.azure.com
```

Note: Ping may be blocked even when HTTPS connectivity works. HTTPS connectivity is the more relevant test.

Azure Pipelines agents generally initiate outbound communication to Azure DevOps over HTTPS. You normally do not need to expose an inbound port on the agent for Azure DevOps to assign jobs.

## **10.8 Agent Capability Not Detected**

**Problem:**

You installed Terraform, but Azure DevOps cannot find the Terraform capability.

Possible reasons:

- Terraform is not in PATH.
- Agent service was not restarted.
- Capability detection has not refreshed.
- Terraform was installed for a different user.

**Solution:**

Check:

```
terraform version

which terraform

echo $PATH
```

Restart the agent service after updating environment variables:

```
sudo ./svc.sh stop

sudo ./svc.sh start
```

Refresh or recheck capabilities in Azure DevOps.

Alternatively, define a user capability manually.

## **10.9 Pipeline Works on Local Machine but Fails on Agent**

**Problem:**

The application builds successfully on a developer's laptop but fails on the pipeline agent.

Possible reasons:

- Different Java version.
- Different Maven version.
- Missing dependencies.
- Environment variables not configured.
- Different OS.
- Different file permissions.
- Missing certificates or network access.

**Solution:**

Compare the local and agent environments.

Execute:

```
java -version

mvn -version

git --version

docker --version
```

Use consistent tool versions and explicitly configure the required dependencies.

## **10.10 Agent Version Is Outdated**

**Problem:**

Azure DevOps reports that the agent version is not supported.

Solution:

- Check the currently installed agent version.
- Upgrade to a supported version.
- Restart the agent service.
- Verify the agent shows Online.

Keep self-hosted agents updated according to your organization's maintenance policy.

## **10.11 Diagnostic Logs**

The agent stores diagnostic logs in the `_diag` directory.

Example:

```
cd myagent

cd _diag

ls -ltr
```

You can inspect the logs using:

```
tail -f Agent_*.log
```

Diagnostic logs help investigate:

- Agent registration failures.
- Authentication failures.
- Communication issues.
- Job assignment problems.
- Agent listener failures.

### **Troubleshooting summary**

| Issue              | First check                          |
| ------------------ | ------------------------------------ |
| Agent offline      | Agent service status                 |
| Job queued         | Pool availability and parallel slots |
| Agent not found    | Registration and pool                |
| Java not found     | `java -version`                      |
| No disk space      | `df -h`                              |
| Permission denied  | `ls -l`, `whoami`                    |
| Network issue      | `curl`, `nslookup`                   |
| Capability missing | PATH and agent restart               |
| Build failure      | Tool versions and dependencies       |
| Outdated agent     | Agent version and update             |

# **11. Real-Time DevOps Scenario – End-to-End Agent Implementation**

Consider a company that has a Java-based microservices application.

The application is stored in Azure Repos and needs to be deployed to an AWS EKS cluster.

The CI/CD workflow is:

[BRUNO FUGA ADV](https://images.openai.com/static-rsc-4/t3F6WSrpOKPk7X36os_drdl3jH9t9KUw25EHb2jHq6m14il_jGgTo_0xY_6O_S9KnOAWWDqhdFjmiWjH_5zrf1l8JUN4zb24LUMijD7mEB1l3w3Vwhj-UfbYSrL6qWbkcTRui7sGXyMcf873viWfBEnKDxy2y3n07ARc549igUw?purpose=inline)

[brunofuga.adv.br](https://brunofuga.adv.br/?s=continuous-integration-using-jenkins-nexus-sonarqube-and-slack-by-cc-NEEB5ptk\&utm_source=chatgpt.com)

### **Project requirements**

1. Source code is stored in Azure Repos.
2. Maven is used for building the application.
3. SonarQube is used for code analysis.
4. Docker is used to create the container image.
5. Amazon ECR stores Docker images.
6. Amazon EKS runs the application.

### **Agent configuration**

We create an EC2 instance inside the AWS VPC.

Install:

- Java 17.
- Maven.
- Docker.
- AWS CLI.
- kubectl.
- Git.

Register the EC2 instance as a self-hosted agent in Azure DevOps.

### **Pipeline YAML example**

```
trigger:
  - main

pool:
  name: 'AWS-DevOps-Pool'

steps:

  - checkout: self

  - script: |
      java -version
      mvn -version
    displayName: 'Verify Tools'

  - script: |
      mvn clean package
    displayName: 'Build Application'

  - script: |
      docker build -t myapp:$(Build.BuildId) .
    displayName: 'Build Docker Image'

  - script: |
      aws sts get-caller-identity
    displayName: 'Verify AWS Access'

  - script: |
      aws eks update-kubeconfig \
        --region ap-south-1 \
        --name my-eks-cluster

      kubectl get nodes
    displayName: 'Connect to EKS'
```

This is an illustrative pipeline. In production, configure AWS authentication using a secure service connection or approved workload identity mechanism, push the image to ECR, and deploy it with an appropriate manifest or Helm chart.

### **Why did we choose a self-hosted agent?**

Because:

1. We want control over installed dependencies.
2. We need AWS CLI and Kubernetes tools.
3. We may need private network connectivity.
4. We can maintain custom build configurations.
5. We can reuse local dependency caches.

### **Interview answer**

"In one of my DevOps scenarios, I would configure a self-hosted agent on an EC2 instance. I would install Java, Maven, Docker, AWS CLI and kubectl, register the agent in an Azure DevOps agent pool, and configure the pipeline to use that pool. The agent would execute build, containerization and deployment tasks. I would also configure appropriate IAM permissions and private connectivity to EKS."

# **12. Important Advanced Concepts**

## **12.1 Can one agent execute multiple jobs simultaneously?**

No. An Azure Pipelines agent executes one job at a time.

If you want multiple jobs to execute simultaneously, you need multiple available agents and sufficient parallel-job capacity.

## **12.2 What happens when an agent becomes busy?**

Azure DevOps checks whether another compatible agent is available in the pool.

- If available, the job can be assigned to that agent.
- If unavailable, the job remains queued until an eligible agent becomes available and a parallel slot is free.

## **12.3 Does a self-hosted agent retain data between pipeline runs?**

Yes. A self-hosted agent is generally reused across pipeline runs.

For example, it can retain:

- Downloaded dependencies.
- Docker images.
- Local build caches.
- Previously checked-out repository data.

However, pipeline workspaces can be cleaned automatically depending on checkout and workspace-cleanup settings.

## **12.4 Does a Microsoft-hosted agent retain data?**

No. Microsoft-hosted agents provide a fresh VM for each job.

If one job installs a tool or creates a file, another job should not assume that the tool or file will be available on its own fresh VM.

Use pipeline artifacts to transfer files between jobs.

## **12.5 What is the difference between an agent and a deployment target?**

An agent executes the pipeline commands.

A deployment target is the environment or machine where the application is deployed.

Example:

- Agent: EC2 instance running Azure Pipelines agent software.
- Deployment target: AWS EKS cluster.

The agent executes `kubectl apply` to deploy the application to EKS.

## **12.6 Can we use a Docker container as an agent?**

Yes. Azure Pipelines supports self-hosted agents running in Docker containers.

This is useful when you want a standardized agent environment with predefined tools and dependencies.

## **12.7 What is the difference between an agent pool and a deployment group?**

An agent pool groups agents that run pipeline jobs.

Deployment groups are a classic release-pipeline feature that organize target machines for deployment.

Do not confuse deployment groups with agent pools.

## **12.8 What are Managed DevOps Pools?**

Managed DevOps Pools is a Microsoft-managed service for creating customized Azure DevOps agent pools.

It reduces the operational work involved in managing agent infrastructure.

It provides more customization and scaling options than standard Microsoft-hosted agents.

Another related concept is Azure Virtual Machine Scale Sets agents, which use VM scale sets to automatically scale self-hosted agent infrastructure.

# **13. Most Important Azure Pipeline Agent Interview Questions and Answers**

These are questions you should prepare before attending a DevOps interview.

### **Q1. What is an Azure Pipeline Agent?**

An Azure Pipeline Agent is software that executes pipeline jobs and tasks. It receives jobs from Azure DevOps, performs build or deployment operations, and sends execution results back to Azure DevOps.

### **Q2. What are the different types of agents?**

The primary types are:

1. Microsoft-hosted agents.
2. Self-hosted agents.

Azure DevOps also supports Managed DevOps Pools and VM Scale Set agents, among other agent options.

### **Q3. What is a Microsoft-hosted agent?**

It is an agent managed by Microsoft. Microsoft provisions the virtual machine, maintains the environment, and discards the VM after the job finishes.

### **Q4. What is a self-hosted agent?**

It is an agent installed and managed by the organization on its own infrastructure, such as an Azure VM, AWS EC2 instance, or on-premises server.

### **Q5. What is an agent pool?**

An agent pool is a logical collection of agents. Azure DevOps selects an available compatible agent from the pool to execute pipeline jobs.

### **Q6. What is the difference between capabilities and demands?**

Capabilities describe the software and configuration available on an agent. Demands specify the requirements of a pipeline job.

### **Q7. What are system capabilities?**

System capabilities are automatically detected by the agent, such as operating system, machine name, and certain installed tools or environment variables.

### **Q8. What are user capabilities?**

User capabilities are custom properties manually added by an administrator to an agent.

### **Q9. What is the purpose of demands?**

Demands help Azure DevOps select an agent that satisfies the requirements of a pipeline job.

### **Q10. What are parallel jobs?**

Parallel jobs determine how many pipeline jobs an organization can execute simultaneously.

### **Q11. If we have 10 agents but only 2 parallel jobs, how many jobs execute simultaneously?**

Only two jobs can execute simultaneously because parallel-job capacity is two.

### **Q12. Can multiple agents exist in one agent pool?**

Yes. An agent pool can contain multiple agents, and Azure DevOps selects an available compatible agent.

### **Q13. Can one agent execute multiple jobs simultaneously?**

No. One agent executes one job at a time.

### **Q14. What happens if an agent is offline?**

Azure DevOps cannot assign a job to that agent. If another compatible agent exists, it can execute the job. Otherwise, the job waits in the queue.

### **Q15. Why would you choose a self-hosted agent?**

For custom dependencies, private network access, specialized infrastructure, persistent caches, and greater control over the execution environment.

### **Q16. Why would you choose a Microsoft-hosted agent?**

For standard CI/CD workloads where we want Microsoft to manage the underlying infrastructure and agent maintenance.

### **Q17. How do you configure a self-hosted agent?**

I create a VM, install the required dependencies, download the Azure Pipelines agent, execute `config.sh` or `config.cmd`, register it with the organization and agent pool, and start the agent service.

### **Q18. How do you troubleshoot an offline agent?**

I check whether the VM is running, verify the agent service status, inspect diagnostic logs, verify authentication and check outbound network connectivity to Azure DevOps.

### **Q19. What is the&#x20;**`_work`**&#x20;directory?**

It is the agent working directory where pipeline jobs maintain source code, build outputs, artifacts and other temporary working files.

### **Q20. Where can you find agent diagnostic logs?**

Inside the `_diag` directory of the agent installation.

### **Q21. Can a Microsoft-hosted agent access a private Kubernetes cluster?**

Not by default. The cluster must be reachable through an appropriate network configuration. A self-hosted agent with private connectivity is often the simpler choice.

### **Q22. What happens if no agent matches the demands?**

If no agent in the pool has matching capabilities, the job cannot be assigned and eventually fails. If compatible agents exist but are busy, it waits for one to become available.

### **Q23. Can we install Docker, Terraform and Java on a self-hosted agent?**

Yes. We can install the required tools and configure their environment variables and PATH.

### **Q24. How can we improve pipeline execution speed using self-hosted agents?**

- Use dependency caching.
- Reuse Docker image layers.
- Avoid unnecessary downloads.
- Use sufficient CPU, RAM and storage.
- Optimize build steps.
- Use parallel jobs where appropriate.

### **Q25. What is the difference between an agent and a job?**

An agent is the execution environment. A job is a logical group of steps that the agent executes.

# **14. Practical YAML Configurations – Quick Revision**

These examples are especially useful for technical interviews.

**1. Microsoft-hosted Ubuntu agent**

```
pool:
  vmImage: 'ubuntu-latest'
```

**2. Microsoft-hosted Windows agent**

```
pool:
  vmImage: 'windows-latest'
```

**3. Microsoft-hosted macOS agent**

```
pool:
  vmImage: 'macOS-latest'
```

**4. Self-hosted agent pool**

```
pool:
  name: 'Linux-Pool'
```

**5. Agent selection using OS demand**

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Agent.OS -equals Linux
```

**6. Agent selection using custom capability**

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Terraform -equals Installed
```

**7. Agent selection using agent name**

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Agent.Name -equals Linux-Agent-01
```

**8. Multiple demands**

```
pool:
  name: 'DevOps-Pool'
  demands:
    - Agent.OS -equals Linux
    - Docker
    - Terraform
```

**9. Multiple parallel jobs**

```
jobs:

- job: Build
  steps:
    - script: echo "Build"

- job: Test
  steps:
    - script: echo "Test"

- job: Security
  steps:
    - script: echo "Security Scan"
```

**10. Sequential jobs**

```
jobs:

- job: Build
  steps:
    - script: echo "Build"

- job: Deploy
  dependsOn: Build
  steps:
    - script: echo "Deploy"
```

# **15. Most Important Topics to Remember Before Interview**

| Topic                           | Priority  |
| ------------------------------- | --------- |
| Microsoft-hosted vs Self-hosted | Very High |
| Agent and Agent Pool            | Very High |
| Agent Capabilities              | Very High |
| Agent Demands                   | Very High |
| Parallel Jobs                   | Very High |
| Self-hosted agent installation  | Very High |
| Agent troubleshooting           | Very High |
| Agent configuration             | High      |
| Agent workspace directories     | High      |
| Managed DevOps Pools            | Medium    |
| VM Scale Set agents             | Medium    |
| Agent authentication            | High      |

## **16. Final Interview Revision – One-Minute Explanation**

If the interviewer asks you to explain Azure Pipeline Agents in one answer, use this:

"Azure Pipeline Agents are responsible for executing jobs and tasks defined in Azure DevOps pipelines. There are two primary types: Microsoft-hosted and self-hosted agents.

Microsoft-hosted agents are managed by Microsoft. We select an operating system image such as Ubuntu or Windows, and Microsoft provisions a fresh VM for each job.

Self-hosted agents are installed on infrastructure managed by our organization, such as Azure VMs, AWS EC2 instances, or on-premises servers. They provide more control over software installation, networking and configuration.

Agents are organized into agent pools. Each agent has capabilities that describe its installed software and configuration. Pipeline jobs can define demands to ensure that they run on compatible agents.

Parallel jobs control how many jobs can execute simultaneously across the organization. If jobs remain queued, I would troubleshoot agent availability, pool permissions, capability-demand matching and parallel-job capacity.

For production deployments involving private infrastructure, I would generally consider self-hosted agents with appropriate network access and security controls."

## **Official Microsoft documentation – Further reading**

These are the official references for the concepts covered above:

1. [Azure Pipelines Agents – Complete documentation](https://learn.microsoft.com/azure/devops/pipelines/agents/agents?tabs=browser\&view=azure-devops\&utm_source=chatgpt.com).
2. [Microsoft-hosted agents](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?tabs=yaml\&view=vsts\&utm_source=chatgpt.com).
3. [Pipeline runs and agent selection](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/runs?view=azure-devops\&utm_source=chatgpt.com).
4. [Jobs in Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/phases?tab=yaml\&tabs=yaml\&view=azure-devops\&utm_source=chatgpt.com).
5. [Microsoft-hosted agent troubleshooting](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?tabs=yaml\&view=azure-devops\&wt.mc_id=DT-MVP-5005327\&utm_source=chatgpt.com).

**My recommendation:** For an AWS DevOps Engineer interview, pay particular attention to self-hosted agents on EC2, agent pools, capabilities and demands, private EKS connectivity, parallel jobs, and troubleshooting. These concepts help connect Azure DevOps theory with real-world CI/CD implementation.
