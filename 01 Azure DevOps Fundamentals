# **Azure DevOps Fundamentals – Complete Interview Preparation Notes**



Beginner to Advanced

Interview Focused



These notes cover all the topics you listed, with detailed explanations, real-time DevOps examples, architecture, practical scenarios, and interview questions with answers.

The objective is not just to memorize definitions. You should be able to explain **what Azure DevOps is, how its components work together, how an organization uses it in a real project, and how it supports the complete software development lifecycle.**

# **1. What is Azure DevOps?**

## **1.1 Definition**

**Azure DevOps** is a cloud-based DevOps platform provided by Microsoft that offers a collection of tools and services to manage the complete Software Development Life Cycle (SDLC).

It helps development and operations teams collaborate, plan work, manage source code, build applications, run automated tests, deploy applications, and monitor project progress.

In simple words:

Azure DevOps is a centralized platform where developers, testers, DevOps engineers, project managers, and operations teams can work together to develop, test, and deploy applications.

It supports automation, collaboration, continuous integration (CI), and continuous delivery/deployment (CD).

**Official platform:** [Microsoft Azure DevOps](https://azure.microsoft.com/en-us/products/devops?utm_source=chatgpt.com)

## **1.2 Why do we need Azure DevOps?**

Consider a company developing an e-commerce application.

The company has:

- Developers writing application code.
- Testers validating application functionality.
- DevOps engineers managing CI/CD pipelines.
- Operations engineers managing infrastructure.
- Project managers tracking tasks and deadlines.

Without a centralized DevOps platform, teams might use different tools for source code, project tracking, testing, and deployment.

This creates several problems:

1. Developers and testers may not communicate effectively.
2. Code changes may not be tracked properly.
3. Manual builds and deployments consume time.
4. Bugs may be discovered late.
5. Deployment processes may be inconsistent.
6. Project managers may not have visibility into progress.
7. Collaboration between development and operations teams becomes difficult.

Azure DevOps solves these problems by providing integrated tools in one platform.

## **1.3 Main objectives of Azure DevOps**

| Objective          | Explanation                                                        |
| ------------------ | ------------------------------------------------------------------ |
| Collaboration      | Allows developers, testers, and operations teams to work together. |
| Version control    | Maintains source code and tracks code changes.                     |
| CI/CD automation   | Automates building, testing, and deploying applications.           |
| Project management | Tracks tasks, bugs, user stories, and sprint progress.             |
| Quality assurance  | Supports automated testing and test management.                    |
| Package management | Stores and shares application packages.                            |
| Security           | Provides access control, permissions, and authentication.          |
| Traceability       | Connects code commits, builds, work items, and deployments.        |

## **1.4 Real-time example**

Suppose you are working on an online banking application.

A developer develops a new login feature.

The workflow looks like this:

**Azure Boards**

Developer creates a User Story and Task.

**Azure Repos**

Developer writes code and pushes it to Git repository.

**Azure Pipelines – CI**

Automatically builds the application and runs tests.

**Azure Artifacts**

Stores the generated packages, if configured.

**Azure Pipelines – CD**

Deploys the application to Development, QA, and Production.

**Application running**

Team validates the deployed application.

This is an example of how different Azure DevOps components work together.

## **1.5 Key features of Azure DevOps**

- Supports Git and Team Foundation Version Control (TFVC).
- Supports YAML-based and Classic CI/CD pipelines.
- Supports Microsoft-hosted and self-hosted agents.
- Supports integration with Azure, AWS, Kubernetes, Docker, GitHub, and other tools.
- Supports automated testing.
- Supports Agile project management.
- Supports pull requests and branch policies.
- Supports package management.
- Provides dashboards, reporting, and traceability.

**Interview question: What is Azure DevOps?**

**Answer:**

Azure DevOps is a Microsoft-provided DevOps platform that helps organizations manage the complete software development lifecycle. It provides services such as Azure Boards for project management, Azure Repos for source code management, Azure Pipelines for CI/CD automation, Azure Test Plans for testing, and Azure Artifacts for package management. It helps teams improve collaboration, automate software delivery, and maintain application quality.

# **2. Azure DevOps vs GitHub**

## **2.1 What is GitHub?**

GitHub is a cloud-based platform primarily used for hosting Git repositories, version control, collaboration, and software development.

It allows developers to:

- Store source code.
- Create branches.
- Commit and push changes.
- Create pull requests.
- Review code.
- Manage issues.
- Automate workflows using GitHub Actions.

Official website: [GitHub](https://github.com/?utm_source=chatgpt.com)

## **2.2 Difference between Azure DevOps and GitHub**

Both Azure DevOps and GitHub are development platforms. They provide overlapping capabilities, but their focus and toolsets are different.

| Feature               | Azure DevOps                                 | GitHub                                           |
| --------------------- | -------------------------------------------- | ------------------------------------------------ |
| Primary purpose       | Complete DevOps lifecycle management         | Code hosting and developer collaboration         |
| Source control        | Azure Repos                                  | GitHub Repositories                              |
| CI/CD                 | Azure Pipelines                              | GitHub Actions                                   |
| Project management    | Azure Boards                                 | GitHub Issues and Projects                       |
| Package management    | Azure Artifacts                              | GitHub Packages                                  |
| Testing               | Azure Test Plans                             | Testing integrations and Actions workflows       |
| Code review           | Pull Requests                                | Pull Requests                                    |
| Security              | Permissions, policies, security integrations | GitHub security features and repository controls |
| Documentation         | Azure Wiki                                   | GitHub Wiki and Markdown                         |
| Cloud integration     | Strong Azure integration                     | Integrates with multiple cloud providers         |
| Self-hosted execution | Self-hosted agents                           | Self-hosted runners                              |

## **2.3 Azure DevOps components and their GitHub equivalents**

**Azure DevOps**

Microsoft DevOps platform

**GitHub**

Git-based developer platform

Azure Repos

GitHub Repositories

Azure Pipelines

GitHub Actions

Azure Boards

GitHub Issues / Projects

Azure Artifacts

GitHub Packages

Azure Test Plans

Testing integrations

Azure Wiki

GitHub Wiki

## **2.4 Important differences**

**1. Azure Repos vs GitHub Repositories**

Both provide Git-based version control.

For example:

- A developer creates a feature branch.
- Makes code changes.
- Commits the changes.
- Pushes the branch.
- Creates a Pull Request.
- Another developer reviews and approves it.
- The changes are merged into the main branch.

This workflow is supported by both platforms.

**2. Azure Pipelines vs GitHub Actions**

Both are CI/CD automation tools.

Azure Pipelines uses pipeline YAML files, commonly named `azure-pipelines.yml`.

GitHub Actions uses workflow YAML files, generally stored under:

`.github/workflows/`

Example Azure Pipeline:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Building application"
    displayName: Build Application

  - script: echo "Running tests"
    displayName: Run Tests
```

Example GitHub Actions workflow:

```
name: CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build application
        run: echo "Building application"

      - name: Run tests
        run: echo "Running tests"
```

**3. Azure Boards vs GitHub Projects**

Azure Boards provides structured Agile project management features, including:

- Epics
- Features
- User Stories
- Tasks
- Bugs
- Sprints
- Backlogs
- Kanban boards

GitHub provides Issues and Projects for work tracking, planning, and collaboration.

## **2.5 Can Azure DevOps and GitHub work together?**

Yes. They can be integrated.

Example:

- Source code is maintained in GitHub.
- CI/CD is managed using Azure Pipelines.
- Project work is tracked in Azure Boards.
- Packages are stored in Azure Artifacts.
- Deployment happens to an AWS EKS cluster.

This is a valid real-world DevOps architecture.

**Interview question: Which is better, Azure DevOps or GitHub?**

**Answer:**

Both platforms are useful, depending on organizational requirements. Azure DevOps provides an integrated suite of services for project management, source control, CI/CD, testing, and package management. GitHub is widely used for Git-based collaboration and offers GitHub Actions for automation. Organizations can also integrate both platforms instead of choosing only one.

**Important interview point:** Azure DevOps is not a replacement for GitHub, and GitHub is not limited to source code management. GitHub also provides CI/CD, project management, security, and package management capabilities.

## **2.6 When should an organization use Azure DevOps or GitHub?**

Use Azure DevOps when:

- The organization needs integrated work tracking, source control, testing, and release management.
- Teams use Azure Boards for structured Agile project management.
- Enterprise-level permissions and workflows are important.
- Existing systems already use Azure DevOps.

Use GitHub when:

- The organization primarily works with GitHub repositories.
- Developers use GitHub Actions for CI/CD.
- Open-source collaboration is important.
- The organization wants GitHub's developer collaboration and security ecosystem.

Remember: Both can be used together in enterprise environments.

# **3. Azure DevOps Services vs Azure DevOps Server**

This is an important interview topic.

Azure DevOps is available in two deployment models:

1. Azure DevOps Services – Cloud-based.
2. Azure DevOps Server – Self-hosted/on-premises.

## **3.1 Azure DevOps Services**

Azure DevOps Services is Microsoft's cloud-hosted DevOps platform.

Microsoft manages the underlying infrastructure, servers, availability, maintenance, and platform updates.

Users access it through a web browser.

Example URL:

```
https://dev.azure.com/organization-name
```

### **How does it work?**

Suppose an organization wants to implement CI/CD using Azure DevOps.

Instead of installing and maintaining Azure DevOps servers, the organization creates an Azure DevOps organization directly on Microsoft's cloud platform.

The organization can then:

- Create projects.
- Create Git repositories.
- Configure pipelines.
- Add users and teams.
- Manage work items.
- Run builds and deployments.

Microsoft manages the Azure DevOps platform infrastructure.

### **Advantages**

1. No need to maintain Azure DevOps application servers.
2. Automatic platform updates.
3. Easy to scale as the organization grows.
4. Accessible through the internet, subject to configured access controls.
5. Integration with Microsoft Entra ID.
6. Supports Microsoft-hosted and self-hosted agents.
7. Reduced infrastructure administration.

### **Example**

A company has 100 developers working from different locations.

Instead of maintaining an internal Azure DevOps server, it uses Azure DevOps Services.

All developers connect to the same organization and access their respective projects and repositories.

## **3.2 Azure DevOps Server**

Azure DevOps Server is Microsoft's self-hosted version of Azure DevOps.

It is installed and maintained on an organization's own infrastructure, such as its data center or supported cloud infrastructure.

It provides similar core capabilities to Azure DevOps Services, but the organization manages the underlying deployment.

Example:

```
https://devops.company.com/tfs
```

The exact URL depends on the organization's configuration and server version.

### **How does it work?**

Suppose a banking organization has strict internal data security policies.

The organization does not want its DevOps platform hosted as a Microsoft-managed SaaS service.

It installs Azure DevOps Server within its controlled infrastructure.

The internal IT team manages:

- Azure DevOps Server installation.
- SQL Server databases.
- Server configuration.
- Backups and recovery.
- Network connectivity.
- Authentication and access.
- Upgrades and patching.

### **Advantages**

1. Greater control over infrastructure.
2. Data remains within the organization's managed environment.
3. Supports internal network and security requirements.
4. Allows organizations to control upgrade schedules.
5. Useful for organizations with specific on-premises integration requirements.

### **Disadvantages**

1. Infrastructure maintenance is required.
2. Server upgrades are the organization's responsibility.
3. Backup and disaster recovery must be configured.
4. Hardware and database resources must be managed.
5. Scaling requires infrastructure planning.

## **3.3 Detailed comparison**

| Feature             | Azure DevOps Services                          | Azure DevOps Server                          |
| ------------------- | ---------------------------------------------- | -------------------------------------------- |
| Deployment          | Cloud-hosted SaaS                              | Self-hosted                                  |
| Infrastructure      | Managed by Microsoft                           | Managed by organization                      |
| Installation        | Not required                                   | Required                                     |
| Maintenance         | Microsoft                                      | Organization                                 |
| Updates             | Microsoft-managed                              | Organization-controlled                      |
| Accessibility       | Internet-based service                         | Depends on network configuration             |
| Data hosting        | Microsoft-managed cloud                        | Organization-controlled infrastructure       |
| Database management | Microsoft                                      | Organization                                 |
| Backup              | Platform-managed service capabilities          | Organization manages server/database backups |
| Scaling             | Cloud service                                  | Infrastructure planning required             |
| Security            | Microsoft cloud security and configured access | Organization manages infrastructure security |
| Use case            | Organizations preferring cloud services        | Organizations requiring self-hosting         |

## **3.4 Architecture comparison**

**Azure DevOps Services**

Users / Developers

Microsoft Cloud

Azure DevOps Services

Microsoft manages platform infrastructure.

**Azure DevOps Server**

Users / Developers

Company Network

Company-managed Azure DevOps Server

Organization manages platform infrastructure.

## **3.5 Can Azure DevOps Server be connected to cloud environments?**

Yes.

For example, Azure DevOps Server can be hosted within a company's data center, while its pipelines deploy applications to AWS EKS or Azure Kubernetes Service, provided network connectivity, authentication, agents, and required integrations are configured.

The location of the DevOps platform does not restrict the target deployment environment.

**Interview question: What is the main difference between Azure DevOps Services and Azure DevOps Server?**

**Answer:**

Azure DevOps Services is a Microsoft-managed cloud-based platform where Microsoft handles the underlying infrastructure, maintenance, and updates. Azure DevOps Server is a self-hosted solution installed on an organization's infrastructure. The organization is responsible for server maintenance, database management, backups, security, and upgrades. Services is suitable for organizations preferring cloud-based DevOps, whereas Server is suitable for organizations requiring infrastructure control and specific on-premises requirements.

Official reference: [Azure DevOps Services vs Server documentation](https://learn.microsoft.com/en-us/azure/devops/server/choose-server-azure-devops-services?utm_source=chatgpt.com).

# **4. Azure DevOps Architecture**

## **4.1 What is Azure DevOps architecture?**

Azure DevOps architecture describes how different services, users, repositories, agents, pipelines, databases, and deployment environments interact to support software development and delivery.

It explains how a developer's code change travels through the DevOps lifecycle until the application is deployed to the target environment.

Azure DevOps follows a client/server-based service model.

In Azure DevOps Services, Microsoft manages the cloud infrastructure. In Azure DevOps Server, the organization manages the server-side infrastructure.

## **4.2 High-level Azure DevOps architecture**

## **Azure DevOps architecture**

**Users and Teams**

Developers • Testers • DevOps Engineers • Project Managers

**Azure DevOps Organization**

Identity • Access • Organization-level settings

**Azure DevOps Project**

**Azure Boards**

Plan and track work

**Azure Repos**

Manage source code

**Azure Pipelines**

Build and deploy

**Azure Test Plans**

Manage testing

**Azure Artifacts**

Manage packages

**Dashboards**

View progress

**Pipeline Execution**

Triggers → Jobs → Agents → Tasks → Results

Microsoft-hosted agents

Self-hosted agents

**Target Infrastructure**

Development • QA • UAT • Production

Azure • AWS • GCP • Kubernetes • On-premises

This is a conceptual architecture showing the relationship between the main services, not a physical network or server deployment diagram.

## **4.3 Architecture components explained**

### **1. Users**

Users interact with Azure DevOps through the web portal, supported clients, IDE integrations, and APIs.

Common user roles include:

- Developer: Writes and commits application code.
- DevOps Engineer: Configures CI/CD pipelines and deployment automation.
- Tester: Creates and executes test cases.
- Project Manager: Tracks tasks, user stories, and sprint progress.
- Administrator: Manages permissions, projects, users, and organizational settings.

### **2. Organization**

An organization is the top-level logical container in Azure DevOps Services.

It contains projects, users, policies, and organizational configurations.

Example:

```
Organization: ABC-Banking
```

### **3. Project**

A project is a logical workspace inside an organization.

It contains resources such as:

- Repositories.
- Pipelines.
- Boards.
- Test plans.
- Artifacts.
- Dashboards.

Example:

```
Organization: ABC-Banking

Projects:
  Banking-Application
  Payment-Application
  Customer-Portal
```

### **4. Repository**

A repository stores the application's source code and its version history.

Example:

```
Banking-Application
       |
       |--- src/
       |--- pom.xml
       |--- Dockerfile
       |--- azure-pipelines.yml
       |--- README.md
```

Developers use Git commands to interact with repositories.

```
git clone <repository-url>

git checkout -b feature/login

git add .

git commit -m "Add login functionality"

git push origin feature/login
```

### **5. Pipeline**

A pipeline automates the build, test, and deployment processes.

There are two major concepts:

**Continuous Integration (CI)**

CI automatically builds and validates application changes whenever code is committed or pushed, according to configured triggers.

Typical CI activities:

1. Checkout source code.
2. Install dependencies.
3. Compile application.
4. Run unit tests.
5. Perform code quality checks.
6. Build Docker image.
7. Push image to a container registry.

**Continuous Delivery/Deployment (CD)**

CD automates the release and deployment of the application to different environments.

Typical CD activities:

1. Select a successful build artifact or image.
2. Deploy to Development.
3. Run validation tests.
4. Obtain approval if required.
5. Deploy to QA or UAT.
6. Promote to Production.

### **6. Agent**

An agent is a machine or execution environment that runs pipeline jobs.

Azure Pipelines uses agents to execute tasks such as:

- Git checkout.
- Maven build.
- Docker build.
- Terraform execution.
- Kubernetes deployment.
- Shell scripts.

There are two important types.

**Microsoft-hosted agent**

Microsoft provides and manages the build machine.

Example:

```
pool:
  vmImage: ubuntu-latest
```

The pipeline runs on a Microsoft-hosted Ubuntu environment.

Advantages:

- No need to maintain build infrastructure.
- Easy to configure.
- Suitable for many standard workloads.

**Self-hosted agent**

The organization installs and manages the agent on its own machine or VM.

Example:

```
pool:
  name: My-Self-Hosted-Pool
```

Advantages:

- Access to internal networks.
- Custom software and dependencies.
- Control over machine configuration.
- Useful for private infrastructure and restricted environments.

### **7. Target infrastructure**

After successful CI/CD execution, the application is deployed to its destination.

Examples:

- Azure Virtual Machines.
- Azure Kubernetes Service (AKS).
- AWS EC2.
- AWS EKS.
- On-premises servers.
- Docker-based environments.

**Important interview point:** Azure DevOps is not limited to deploying applications on Azure. It can deploy to AWS, GCP, Kubernetes, and on-premises environments.

## **4.4 Real-time end-to-end architecture example**

Consider a Java Spring Boot banking application deployed on AWS EKS.

## **Java application CI/CD workflow**

1. **Developer writes code**

   Developer updates Java application code.
2. **Azure Repos**

   Developer pushes changes to the feature branch and creates a pull request.
3. **Pull Request validation**

   Reviewers check code and branch policies are evaluated.
4. **Azure Pipelines – CI**

   Pipeline checks out code, builds using Maven, runs tests, and performs SonarQube analysis.
5. **Docker and ECR**

   Docker image is built and pushed to Amazon ECR.
6. **Azure Pipelines – CD**

   Deployment pipeline updates the Kubernetes deployment on AWS EKS.
7. **Validation**

   Team checks pods, services, application health, and deployment status.

Example pipeline tools:

| Activity           | Tool                 |
| ------------------ | -------------------- |
| Source control     | Azure Repos          |
| CI/CD              | Azure Pipelines      |
| Build              | Maven                |
| Code quality       | SonarQube            |
| Containerization   | Docker               |
| Container registry | Amazon ECR           |
| Orchestration      | Amazon EKS           |
| Deployment         | Helm / kubectl       |
| Monitoring         | Prometheus / Grafana |

This is a useful example to explain Azure DevOps in an interview for an AWS DevOps Engineer position.

## **4.5 What happens when a developer commits code?**

This is a commonly asked architecture question.

1. Developer pushes code to the repository.
2. A configured trigger detects the repository change.
3. Azure Pipelines queues a pipeline run.
4. An available agent picks up the job.
5. The agent downloads the required source code.
6. Pipeline tasks execute.
7. Build and test results are published.
8. Artifacts are generated or images are pushed to a registry.
9. Deployment stages run when their conditions are satisfied.
10. Results and logs are available in Azure DevOps.

## **4.6 What is the role of an agent pool?**

An agent pool is a collection of agents that can execute pipeline jobs.

For example:

```
Agent Pool: Linux-Pool

    Agent-01
    Agent-02
    Agent-03
```

If multiple pipelines need execution, Azure Pipelines can schedule jobs on available agents, subject to parallel-job limits and agent availability.

**Interview question: What is an Azure DevOps agent?**

**Answer:**

An Azure DevOps agent is a machine or execution environment that runs pipeline jobs. It performs activities such as source code checkout, application compilation, testing, Docker image creation, and deployment. Azure Pipelines supports Microsoft-hosted agents, which are managed by Microsoft, and self-hosted agents, which are maintained by the organization.

# **5. Azure DevOps Components**

Azure DevOps provides five major core services.

1. Azure Boards
2. Azure Repos
3. Azure Pipelines
4. Azure Test Plans
5. Azure Artifacts

These five services are extremely important for interviews.

## **5.1 Azure Boards**

[Define, capture, triage, and manage bugs in Azure Boards - Azure Boards | Microsoft Learn](https://images.openai.com/static-rsc-4/ARMS4I6u_Es4dWuToP6z-q8CaD0b9BdJBwu1j26NGMrHWYQ0e7AwsDEhjS6rX2zezDGUFbFkF76-0ryl9BHhEsLfbrS5Wt2SObG3gSRK9DLwQU6uqtvPl0yO511BmQycOS4ToPVvaMIQF5R3aMrQ3V2yaazgPWWBmNxSJlvEHCw?purpose=inline)

**Azure Boards**

Project Management

Plan, track, organize, and manage development work.

Azure Boards is a work management service used to plan and track the software development lifecycle.

It helps teams organize work into tasks, bugs, user stories, features, and epics.

### **Main features of Azure Boards**

**1. Work Items**

A work item is an individual record used to track work in Azure DevOps.

Examples:

- Epic
- Feature
- User Story
- Product Backlog Item
- Task
- Bug
- Issue

The exact work item types depend on the selected process.

**2. Backlogs**

A backlog is a prioritized list of work that the team plans to complete.

Example:

```
Product Backlog

1. User Login
2. Fund Transfer
3. Account Statement
4. Transaction History
5. Password Reset
```

The Product Owner prioritizes backlog items based on business value.

**3. Sprint Planning**

A sprint is a fixed period during which a team completes selected work.

For example:

```
Sprint 1: 1 Dec - 14 Dec

Tasks:
  - Login API development
  - Login UI development
  - Unit testing
  - Code review
```

**4. Kanban Board**

A Kanban board visually represents work status.

Example:

**To Do**

2 items

**In Progress**

2 items

**Done**

1 item

Fund Transfer API

Task #102

Password Reset

Story #105

Login API

Task #103

Login UI

Task #104

Repository Setup

Task #101

**5. Dashboards and Reporting**

Azure Boards supports:

- Sprint burndown charts.
- Velocity charts.
- Work item queries.
- Task tracking.
- Team dashboards.

### **Real-time example**

A project manager creates a User Story called "Implement customer login functionality."

The story is divided into tasks:

- Develop login API.
- Develop login UI.
- Configure authentication.
- Write unit tests.
- Perform integration testing.

Developers update task status as work progresses.

The project manager monitors the board to understand how much work is completed.

**Interview question: What is Azure Boards?**

Azure Boards is an Agile work-tracking service in Azure DevOps. It helps teams manage user stories, tasks, bugs, epics, and features. It provides backlogs, Kanban boards, sprint planning, queries, dashboards, and reporting to track project progress.

## **5.2 Azure Repos**

[Azure Repos - スプリント159 更新 | Microsoft Learn](https://images.openai.com/static-rsc-4/p6zZ1wANAMs5k6nqyV6xoF2aVSiyxgTxPz4TfQ8EXZuLLgvziFhTMkr9YTtk1ImQBdavlngRskTwQRxNrym8_D_lxESbtk8ykmplTuMq99DA843iYMY2l_XQrY_bmaUGuYjWPpHqrOrMunDP_DGymfymRq5JhUUcAq-EoEmhwRY?purpose=inline)

**Azure Repos**

Source Code Management

Store, manage, and collaborate on application source code.

Azure Repos is a source control management service that allows developers to store and manage code changes.

It supports two types of version control:

1. Git
2. Team Foundation Version Control (TFVC)

### **A. Git**

Git is a distributed version control system.

Every developer can have a local copy of the repository and its history.

Common Git operations:

```
git clone <repository-url>

git checkout -b feature/login

git add .

git commit -m "Add login functionality"

git push origin feature/login

git pull origin main
```

### **B. TFVC**

TFVC stands for Team Foundation Version Control.

It is a centralized version control system where the central server maintains version history.

Unlike Git, TFVC does not use the same distributed repository model.

### **Important Azure Repos features**

**1. Repository**

Stores application source code and related files.

**2. Branches**

Branches allow developers to work on different features independently.

Example:

```
main
 |
 |--- develop
 |
 |--- feature/login
 |
 |--- feature/payment
 |
 |--- bugfix/session-timeout
```

**3. Pull Requests**

A Pull Request (PR) is a request to merge changes from one branch into another branch.

Example:

```
feature/login  --->  Pull Request  --->  main
```

The reviewer checks the changes before approving the merge.

**4. Branch Policies**

Branch policies protect important branches such as `main` and `release`.

Common policies:

- Require a minimum number of reviewers.
- Require successful builds.
- Require linked work items.
- Require resolution of comments.
- Limit direct changes to protected branches.

**5. Code Review**

Developers review each other's code to identify:

- Coding mistakes.
- Security issues.
- Performance problems.
- Incorrect business logic.

### **Real-time example**

Suppose three developers work on a banking application.

- Developer 1 works on login.
- Developer 2 works on payment.
- Developer 3 works on transaction history.

Each developer creates a separate branch and commits their changes.

They create PRs to merge their code into the main branch.

After reviews and required validations, changes are merged.

**Interview question: What is Azure Repos?**

Azure Repos is a source control service in Azure DevOps used to manage application code and its version history. It supports Git and TFVC. It provides repositories, branches, commits, pull requests, code reviews, and branch policies to help development teams collaborate.

## **5.3 Azure Pipelines**

[Build Your First CI/CD Pipeline using Azure DevOps | by Mike Pfeiffer | Medium](https://images.openai.com/static-rsc-4/D4eanuXB7v6k_7JNp-TJ_3Bf6V61a01S6EAnXEaOZW77yyiYaid-ZGJ2AEKVwTpkeZ2NfXpM1ICANaCBj-lgLz81yWPubEyq6WUjguYOHDx4VfTUT1fSQoMhMUwpp8-yCRGsBoGIv5CLOTDQPgnE2NVBVcAcFbTneUjaigrbsQU?purpose=inline)

**Azure Pipelines**

CI/CD Automation

Automate building, testing, and deploying applications.

Azure Pipelines is a CI/CD service that automates application development and deployment workflows.

It supports:

- Java
- .NET
- Python
- Node.js
- PHP
- Go
- Docker
- Kubernetes

It can deploy applications to Azure, AWS, GCP, and on-premises environments.

### **A. Continuous Integration (CI)**

Continuous Integration is a practice in which developers frequently merge code changes into a shared repository.

Each change can trigger an automated build and test process.

Typical CI pipeline:

```
Developer Push
      |
      v
Source Code Checkout
      |
      v
Install Dependencies
      |
      v
Compile Application
      |
      v
Run Unit Tests
      |
      v
SonarQube Analysis
      |
      v
Build Docker Image
      |
      v
Push Image to Registry
```

### **B. Continuous Delivery (CD)**

Continuous Delivery ensures that validated application changes can be released to production through an automated and controlled process.

A production deployment may require manual approval.

### **C. Continuous Deployment**

Continuous Deployment automatically deploys every change that passes the required pipeline validations to production, without a separate manual release approval.

### **Difference between Continuous Delivery and Continuous Deployment**

| Continuous Delivery                             | Continuous Deployment                             |
| ----------------------------------------------- | ------------------------------------------------- |
| Application is always ready for release.        | Changes are automatically released to production. |
| Production release may require manual approval. | No separate manual production release approval.   |
| Provides controlled release management.         | Provides fully automated release management.      |

### **D. Pipeline types**

Azure Pipelines supports:

**1. YAML Pipelines**

The pipeline is defined in a YAML file stored in the repository.

Example:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: Maven@4
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
```

Advantages:

- Pipeline as Code.
- Version controlled.
- Easy to review.
- Reusable and maintainable.

**2. Classic Pipelines**

Classic pipelines are configured through the Azure DevOps graphical user interface.

You can configure build and release tasks without writing the complete pipeline definition in YAML.

### **E. Important Azure Pipelines terminology**

| Term               | Meaning                                         |
| ------------------ | ----------------------------------------------- |
| Pipeline           | Complete automated workflow                     |
| Stage              | Logical section of a pipeline                   |
| Job                | Collection of steps executed by an agent        |
| Step               | Individual action in a job                      |
| Task               | Reusable unit of pipeline functionality         |
| Agent              | Machine that executes jobs                      |
| Agent Pool         | Collection of available agents                  |
| Trigger            | Event that starts a pipeline                    |
| Artifact           | Output produced by a pipeline                   |
| Variable           | Stores reusable configuration values            |
| Environment        | Logical deployment target                       |
| Approval           | Manual authorization before proceeding          |
| Service Connection | Authenticated connection to an external service |

### **F. Stages, Jobs, Steps, and Tasks**

Understand this hierarchy carefully.

```
Pipeline
   |
   |--- Stage 1: Build
   |       |
   |       |--- Job 1
   |               |
   |               |--- Step 1: Checkout
   |               |--- Step 2: Maven Build
   |               |--- Step 3: Run Tests
   |
   |--- Stage 2: Deploy
           |
           |--- Job 1
                   |
                   |--- Step 1: Login to Registry
                   |--- Step 2: Deploy Application
```

- Pipeline: Complete workflow.
- Stage: Major phase, such as Build or Deploy.
- Job: Unit of execution within a stage.
- Step: Individual action within a job.
- Task: A packaged implementation of an operation that can be used as a pipeline step.

### **G. Triggers**

A trigger determines when a pipeline should run.

Common trigger types:

1. CI trigger – when code is pushed.
2. PR trigger – when a pull request is created or updated, subject to configuration and repository support.
3. Scheduled trigger – at a configured time.
4. Pipeline completion trigger – after another pipeline completes.
5. Manual trigger – when a user manually starts the pipeline.

### **H. Service Connections**

A service connection allows Azure Pipelines to authenticate with external services.

Examples:

- Azure Resource Manager.
- AWS.
- Docker Registry.
- Kubernetes.
- GitHub.

For example, if Azure Pipelines deploys an application to AWS EKS, it needs the appropriate AWS credentials or federated identity configuration, network access, and Kubernetes authorization.

### **Real-time example**

A developer pushes Java code to Azure Repos.

Azure Pipelines:

1. Checks out code.
2. Runs Maven build.
3. Executes unit tests.
4. Runs SonarQube analysis.
5. Builds a Docker image.
6. Pushes the image to Amazon ECR.
7. Deploys the image to AWS EKS.

**Interview question: What is Azure Pipelines?**

Azure Pipelines is a CI/CD automation service in Azure DevOps. It automates application building, testing, and deployment. It supports YAML and Classic pipelines, different programming languages, multiple operating systems, hosted and self-hosted agents, and deployments to Azure, AWS, GCP, Kubernetes, and on-premises environments.

## **5.4 Azure Test Plans**

[什麼是 Azure Test Plans？ 手動、探勘和自動化測試工具。 - Azure Test Plans | Microsoft Learn](https://images.openai.com/static-rsc-4/OdfOl5zeI93ahuwuhvu7WJ-42g3lZcnhXjgkSVEuHHTfxG9Us6-CFnJXccs2lLOvqyH-jS4C50Dn8AYTLfFJ4o74591a-FaW4tgw3AJ87eMcsAziocHPn7HHxrrctL35Vd6mPe0xzWgexPuh3Sm0c6vkgKG_8jHokARP_AzQdZs?purpose=inline)

**Azure Test Plans**

Testing and Quality Assurance

Plan, manage, and execute software testing.

Azure Test Plans is a testing management service that helps QA teams validate application functionality.

It supports:

- Manual testing.
- Exploratory testing.
- Test case management.
- Test suites.
- Test plans.
- Testing progress tracking.
- Automated test integration.

### **Important terminology**

**1. Test Plan**

A test plan is a collection of testing activities designed for a particular release, feature, or sprint.

Example:

```
Test Plan: Banking Application Release 1.0
```

**2. Test Suite**

A test suite is a collection of related test cases.

Example:

```
Test Suite: Login Testing

  - Valid username and password
  - Invalid username
  - Invalid password
  - Account lockout
  - Password reset
```

**3. Test Case**

A test case contains steps and expected results to verify a particular functionality.

Example:

```
Test Case: Verify successful login

Step 1: Open the login page.
Step 2: Enter valid username.
Step 3: Enter valid password.
Step 4: Click Login.

Expected Result:
User should successfully log in.
```

### **Real-time example**

The development team completes a login feature.

The QA team creates test cases for:

- Valid credentials.
- Invalid credentials.
- Password reset.
- Account lockout.
- Session timeout.

They execute the tests and record pass/fail results.

If a test fails, a bug can be created and linked to the relevant work item.

**Interview question: What is Azure Test Plans?**

Azure Test Plans is a testing management service used to create test plans, test suites, and test cases. It supports manual, exploratory, and automated testing integrations. It helps QA teams validate application functionality and track testing progress.

## **5.5 Azure Artifacts**

[Azure Artifacts | Microsoft Azure](https://images.openai.com/static-rsc-4/Z6nOf-CbiLrwVov2vlPf0ZEt0y4lkU5a9dgQDYv9GaagErhJ75tpOdPfUXl7uAL1Lio1v9QFPajD4hLnYviN8AHaCaZ-Wi3I7bLeAyz3ljmicOV1g1Ln-h_8NuRXcqdflQJm_vQ7UIgbRzj6N37lWBXRhniXhabMwxfPMe68jTY?purpose=inline)

**Azure Artifacts**

Package Management

Store, share, and manage software packages.

Azure Artifacts is a package management service that allows developers to create, host, and share packages.

It provides package feeds for managing dependencies and application libraries.

### **Supported package types**

- Maven
- npm
- NuGet
- Python
- Universal Packages
- Cargo packages, through supported integrations and workflows

### **What is a package?**

A package is a reusable collection of code or files that can be shared between applications.

Examples:

- Java JAR files.
- .NET NuGet packages.
- Node.js npm packages.
- Python packages.

### **What is an Artifact Feed?**

An Artifact Feed is a repository or collection where packages are stored and managed.

Example:

```
Organization: ABC-Banking

Azure Artifacts
      |
      |--- Feed: Java-Packages
      |
      |--- Feed: Node-Packages
      |
      |--- Feed: Python-Packages
```

### **Real-time example**

Suppose a company develops multiple Java applications.

Application A uses a common authentication library.

Instead of copying the same source code into every project, the team creates a reusable Java library and publishes its JAR package to Azure Artifacts.

Other applications can consume the package as a dependency.

### **Azure Artifacts vs Build Artifacts**

This is a useful interview distinction.

| Azure Artifacts             | Pipeline Build Artifacts                                   |
| --------------------------- | ---------------------------------------------------------- |
| Package management service  | Output of a pipeline run                                   |
| Stores reusable packages    | Stores build outputs                                       |
| Supports package feeds      | Stores files such as ZIP, JAR, and test reports            |
| Supports dependency sharing | Supports passing build outputs between stages or pipelines |

**Interview question: What is Azure Artifacts?**

Azure Artifacts is a package management service in Azure DevOps that allows teams to host, publish, and share packages such as Maven, npm, NuGet, and Python packages. It helps developers manage dependencies and reuse common libraries across applications.

## **5.6 Summary of all five components**

| Component        | Main purpose       | Example                       |
| ---------------- | ------------------ | ----------------------------- |
| Azure Boards     | Project management | Create user stories and tasks |
| Azure Repos      | Version control    | Store Git repositories        |
| Azure Pipelines  | CI/CD automation   | Build and deploy applications |
| Azure Test Plans | Testing management | Create and execute test cases |
| Azure Artifacts  | Package management | Store Maven and npm packages  |

**Easy way to remember:**

- Boards = Plan
- Repos = Code
- Pipelines = Build and Deploy
- Test Plans = Test
- Artifacts = Packages

# **6. Organization, Projects and Teams**

This is another very important Azure DevOps fundamentals topic.

Understand the hierarchy first.

## **6.1 Azure DevOps hierarchy**

```
Azure DevOps Organization
          |
          |
          |--- Project 1
          |       |
          |       |--- Team A
          |       |--- Team B
          |       |
          |       |--- Repositories
          |       |--- Pipelines
          |       |--- Boards
          |
          |
          |--- Project 2
          |       |
          |       |--- Team C
          |       |--- Team D
          |
          |       |--- Repositories
          |       |--- Pipelines
          |
          |
          |--- Project 3
                  |
                  |--- Team E
```

The hierarchy is:

**Organization → Projects → Teams**

A project can contain multiple teams. Each team has its own work-tracking configuration, such as backlogs, boards, area paths, and iteration settings.

## **6.2 What is an Organization?**

An organization is the top-level container in Azure DevOps Services.

It provides a central place to manage:

- Projects.
- Users.
- Access permissions.
- Billing.
- Organization settings.
- Extensions.
- Policies.

Example:

```
Organization Name: ABC-Technologies

URL:
https://dev.azure.com/ABC-Technologies
```

Inside this organization, the company can create multiple projects.

### **Why do we need an organization?**

Suppose a company has different business units:

- Banking.
- Healthcare.
- E-commerce.
- Insurance.

Instead of managing completely separate Azure DevOps accounts for each unit, the company can organize its work into projects within an organization.

### **Organization-level administration**

Organization administrators can manage:

- Organization settings.
- Users and access.
- Billing and licensing.
- Project creation permissions.
- Policies.
- Extensions.

## **6.3 What is a Project?**

A project is a logical workspace within an organization.

It is used to organize all the resources associated with a specific application, product, or business initiative.

Example:

```
Organization: ABC-Technologies

Project 1: Banking-Application
Project 2: Payment-Gateway
Project 3: Customer-Portal
```

Each project can have:

- Multiple Git repositories.
- Multiple pipelines.
- Multiple teams.
- Work items.
- Test plans.
- Artifact feeds.
- Dashboards.

### **Why do we need projects?**

Projects help separate work based on business requirements.

For example:

The Banking Application team and Payment Gateway team may have different:

- Source code.
- Developers.
- Release schedules.
- Permissions.
- Work items.
- Pipeline configurations.

Creating separate projects provides logical separation.

### **Project-level settings**

Project administrators can manage:

- Project users and permissions.
- Repositories.
- Pipelines.
- Boards.
- Teams.
- Project-level dashboards.
- Project settings.

## **6.4 What is a Team?**

A team is a group of people working together on a particular product, application, or area of responsibility within a project.

Azure DevOps automatically creates a default team when a project is created.

You can also create additional teams.

Example:

```
Organization: ABC-Technologies

Project: Banking-Application

Teams:
   |
   |--- Development Team
   |       - Java Developers
   |       - Backend Developers
   |
   |--- QA Team
   |       - Manual Testers
   |       - Automation Testers
   |
   |--- DevOps Team
           - DevOps Engineers
           - Cloud Engineers
```

### **What does a team manage?**

A team can manage:

- Team members.
- Team dashboards.
- Backlogs.
- Kanban boards.
- Sprint planning.
- Iterations.
- Area paths.

### **Team vs Project**

| Project                             | Team                         |
| ----------------------------------- | ---------------------------- |
| Logical workspace                   | Group of people              |
| Contains repositories and pipelines | Works with project resources |
| Has project-level settings          | Has team-level settings      |
| Can contain multiple teams          | Belongs to a project         |
| Organizes a product or initiative   | Organizes people and work    |

## **6.5 Real-time example: Banking company**

Suppose ABC Technologies is developing a banking application.

**Organization: ABC Technologies**

**Project: Banking Application**

**Development Team**

Develop login, payment, and account features.

**QA Team**

Test features and validate bugs.

**DevOps Team**

Manage CI/CD and infrastructure.

**Security Team**

Review security and compliance.

All teams collaborate within the same project but can have different boards, work items, permissions, and responsibilities.

## **6.6 Can one organization have multiple projects?**

Yes.

An organization can contain multiple projects, and each project can contain multiple teams.

For example:

```
ABC-Technologies
    |
    |--- Banking Project
    |--- Healthcare Project
    |--- Insurance Project
    |--- E-commerce Project
```

Microsoft documents a limit of up to 1,000 projects per Azure DevOps organization.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **6.7 What is the difference between Area Path and Iteration Path?**

These are important concepts associated with teams and Azure Boards.

**Area Path**

An Area Path is used to categorize work based on a product, feature, or functional area.

Example:

```
Banking Application
      |
      |--- Login
      |--- Payment
      |--- Account Management
```

If a developer works on the payment functionality, the work item can be assigned to the Payment area.

**Iteration Path**

An Iteration Path is used to organize work based on time periods, such as sprints or milestones.

Example:

```
Banking Application
      |
      |--- Sprint 1
      |--- Sprint 2
      |--- Sprint 3
      |--- Sprint 4
```

### **Area Path vs Iteration Path**

| Area Path                                  | Iteration Path                          |
| ------------------------------------------ | --------------------------------------- |
| Represents where the work belongs          | Represents when the work is planned     |
| Organizes work by functional area          | Organizes work by sprint or time period |
| Example: Payment                           | Example: Sprint 1                       |
| Used for team ownership and categorization | Used for sprint planning and scheduling |

**Interview question: What is the difference between Organization, Project, and Team?**

**Answer:**

An organization is the top-level container in Azure DevOps Services that manages projects, users, and organizational settings. A project is a logical workspace that contains repositories, pipelines, boards, and other development resources. A team is a group of people working within a project and managing their own work through backlogs, boards, and sprint planning.

# **7. Agile, Scrum and Kanban**

This is one of the most important topics because Azure DevOps is widely used for Agile project management.

Before understanding Scrum and Kanban, understand the meaning of Agile.

## **7.1 What is Agile?**

Agile is a software development methodology that focuses on delivering software in small, incremental steps, continuously collecting feedback, and adapting to changing requirements.

Instead of developing the entire application and delivering it at the end, Agile divides the work into smaller pieces.

These pieces are developed, tested, and delivered continuously.

### **Why do we need Agile?**

Consider a company developing a banking application.

The complete application requires:

- Login functionality.
- Payment functionality.
- Account management.
- Transaction history.
- Password reset.
- Notifications.

In a traditional sequential approach, the team might attempt to complete all features before delivering the application.

In Agile, the team divides the application into smaller features and delivers them incrementally.

Example:

```
Banking Application

Sprint 1:
  Login functionality

Sprint 2:
  Account management

Sprint 3:
  Fund transfer

Sprint 4:
  Transaction history

Sprint 5:
  Notifications
```

Each sprint produces a potentially usable increment of the application.

### **Main principles of Agile**

1. Customer satisfaction through early and continuous delivery.
2. Welcome changing requirements.
3. Deliver working software frequently.
4. Developers and business stakeholders collaborate.
5. Continuous communication.
6. Focus on working software.
7. Continuous improvement.
8. Regular feedback and adaptation.

### **Advantages of Agile**

- Faster delivery.
- Better collaboration.
- Early identification of bugs.
- Continuous feedback.
- Flexible requirement management.
- Improved product quality.
- Better visibility into project progress.

## **7.2 Agile Software Development Lifecycle**

A typical Agile development workflow looks like this:

## **Agile development lifecycle**

1. **Requirement Gathering**

   Understand business requirements and customer expectations.
2. **Product Backlog Creation**

   Create and prioritize user stories, features, and tasks.
3. **Sprint Planning**

   Select backlog items for the upcoming sprint.
4. **Development**

   Developers implement the selected functionality.
5. **Testing**

   QA engineers validate functionality and report defects.
6. **Sprint Review**

   Demonstrate completed functionality to stakeholders.
7. **Sprint Retrospective**

   Discuss what went well and what should improve.
8. **Next Sprint**

   Use feedback and updated priorities to continue development.

## **7.3 What is Scrum?**

Scrum is an Agile framework used to manage complex software development work through short, fixed-length iterations called Sprints.

A sprint is generally one to four weeks long, with two weeks being a common duration.

Scrum defines specific roles, events, and artifacts.

### **Scrum roles**

There are three primary Scrum accountabilities.

**1. Product Owner**

The Product Owner is responsible for maximizing the value of the product.

Responsibilities:

- Understand business requirements.
- Manage the Product Backlog.
- Prioritize features.
- Define and clarify user stories.
- Communicate with stakeholders.
- Ensure the team understands business priorities.

Example:

The Product Owner decides that login functionality is more important than notification functionality and prioritizes it accordingly.

**2. Scrum Master**

The Scrum Master helps the team understand and implement Scrum effectively.

Responsibilities:

- Facilitate Scrum events.
- Remove impediments.
- Help improve team collaboration.
- Support continuous improvement.
- Help the team follow Scrum practices.

Example:

If a developer is blocked because they don't have access to a required environment, the Scrum Master helps remove that blocker.

**3. Developers**

Developers are the people in the Scrum Team who create the usable product increment.

This can include:

- Software developers.
- Test engineers.
- DevOps engineers.
- Other specialists needed to deliver the product.

Their responsibilities include:

- Developing features.
- Writing code.
- Testing functionality.
- Fixing defects.
- Collaborating with other team members.
- Delivering a usable increment.

**Interview point:** Scrum has three accountabilities: Product Owner, Scrum Master, and Developers. A Scrum Team is cross-functional and self-managing.

## **7.4 Scrum events**

There are five key Scrum events, including the Sprint itself.

### **1. Sprint**

A Sprint is a fixed-length period during which the team works to achieve a Sprint Goal and create a usable product increment.

Example:

```
Sprint Duration: 2 Weeks

Start: Monday, 7 December
End: Friday, 18 December

Sprint Goal:
Implement and test customer login functionality.
```

### **2. Sprint Planning**

Sprint Planning happens at the beginning of the Sprint.

The team discusses:

- What work can be completed?
- Why is the Sprint valuable?
- How will the selected work be completed?

Example:

The team selects:

- Login API.
- Login UI.
- Authentication integration.
- Unit testing.

### **3. Daily Scrum**

Daily Scrum is a 15-minute event for Developers to inspect progress toward the Sprint Goal and adapt their plan.

Common discussion points in many teams include:

1. What did I complete?
2. What will I work on today?
3. Is anything blocking my progress?

Important: These three questions are a common stand-up format, not mandatory questions in the Scrum Guide.

### **4. Sprint Review**

The team presents the completed increment to stakeholders and discusses the product's progress.

Example:

Developers demonstrate the new banking login functionality to the Product Owner.

Feedback is collected and may influence future backlog priorities.

### **5. Sprint Retrospective**

The team discusses how to improve its working process.

Example:

```
What went well?
  - Successful sprint delivery.
  - Good team collaboration.

What went wrong?
  - Testing started late.
  - Environment access was delayed.

Action items:
  - Start testing earlier.
  - Improve environment readiness.
```

## **7.5 Scrum artifacts**

There are three main Scrum artifacts.

**1. Product Backlog**

The Product Backlog is an ordered list of everything needed to improve the product.

Example:

```
Product Backlog

1. Customer Login
2. Fund Transfer
3. Account Statement
4. Password Reset
5. Transaction History
```

The Product Owner is accountable for effective Product Backlog management.

**2. Sprint Backlog**

The Sprint Backlog contains:

- Sprint Goal.
- Selected Product Backlog Items.
- Actionable plan to deliver them.

Example:

```
Sprint 1 Backlog

1. Login API
2. Login UI
3. Authentication
4. Unit Testing
```

**3. Increment**

An Increment is a usable product outcome that meets the Definition of Done.

Example:

At the end of Sprint 1, the team has completed and validated the customer login functionality.

### **Product Backlog vs Sprint Backlog**

| Product Backlog                       | Sprint Backlog                                |
| ------------------------------------- | --------------------------------------------- |
| Contains all prioritized product work | Contains work selected for the current Sprint |
| Managed by the Product Owner          | Created and managed by Developers             |
| Can cover multiple future sprints     | Focuses on one current Sprint                 |
| Continuously evolves                  | Updated as the team learns during the Sprint  |

## **7.6 How Scrum works in Azure DevOps**

Azure Boards supports Scrum-based work tracking.

For example, when you create a project using the Scrum process, the typical work item hierarchy is:

**Epic**

Online Banking System

**Feature**

Customer Authentication

**Product Backlog Item (PBI)**

Implement customer login

**Task**

Develop API / Write tests

The Scrum process also supports Bug and Impediment work item types.

### **Important Scrum terminology in Azure DevOps**

| Scrum concept        | Azure DevOps                  |
| -------------------- | ----------------------------- |
| Product Backlog      | Backlogs                      |
| Product Backlog Item | PBI work item                 |
| Sprint               | Iteration Path                |
| Sprint Backlog       | Sprint backlog                |
| Sprint progress      | Sprint taskboard and burndown |
| Defect               | Bug                           |
| Work hierarchy       | Epic → Feature → PBI → Task   |

**Example in Azure DevOps:**

A Product Owner creates an Epic called "Online Banking."

Under this Epic, the team creates a Feature called "Customer Authentication."

Under the Feature, they create a Product Backlog Item called "Implement customer login."

The Developers break the PBI into smaller tasks.

The team selects these items during Sprint Planning and tracks their progress using the Azure Boards Sprint Taskboard.

## **7.7 What is Kanban?**

Kanban is an Agile and Lean method used to visualize work, manage workflow, and improve the continuous flow of work.

It uses a visual board to show the status of tasks.

Unlike Scrum, Kanban does not require fixed-length sprints.

Work moves continuously from one stage to another.

### **Example of Kanban**

Consider a DevOps team handling daily tickets.

The team receives different requests:

- Jenkins pipeline failure.
- Kubernetes pod issue.
- Deployment failure.
- Infrastructure access request.
- Monitoring alert configuration.

The team manages these requests through a Kanban board.

## **DevOps Kanban board**

**New**

Jenkins failure

Access request

**Active**

Pod issue

Grafana alert

**Review**

Pipeline fix

**Done**

Deployment fix

As work progresses, team members move tickets between columns.

For example:

```
New
  |
  v
Active
  |
  v
Review
  |
  v
Done
```

### **Main principles of Kanban**

1. Visualize the workflow.
2. Limit Work in Progress (WIP).
3. Manage the flow of work.
4. Make process policies explicit.
5. Implement feedback loops.
6. Improve continuously.

### **What is WIP?**

WIP stands for Work in Progress.

It represents the number of tasks currently being worked on.

For example:

```
Active Column

WIP Limit: 3

Current Tasks:
1. Jenkins pipeline failure
2. EKS pod issue
3. Docker build failure
```

If the WIP limit is three, the team should avoid starting a fourth task until capacity becomes available.

### **Why are WIP limits important?**

WIP limits:

- Reduce multitasking.
- Prevent overloading team members.
- Identify bottlenecks.
- Improve work completion.
- Help maintain predictable workflow.

### **Kanban advantages**

- Continuous workflow.
- No mandatory fixed-length sprints.
- Better visibility.
- Easy task prioritization.
- Reduced bottlenecks.
- Improved productivity.

## **7.8 How Kanban works in Azure DevOps**

Azure Boards provides Kanban boards where teams can visualize and manage work.

Typical workflow:

```
New → Active → Resolved → Closed
```

The actual states and columns can be customized based on the selected process and team requirements.

Azure Boards also supports:

- Configurable columns.
- WIP limits.
- Swimlanes.
- Card customization.
- Work-in-progress tracking.
- Cumulative flow diagrams.

### **Example**

A DevOps team receives 20 operational tickets.

The team does not want to work in fixed two-week sprints because tickets arrive continuously.

Instead, it uses Kanban.

Every ticket is placed on the board and moved through the workflow until completion.

This makes Kanban useful for many support, maintenance, and operational teams.

## **7.9 Agile vs Scrum vs Kanban**

This comparison is frequently asked in interviews.

| Feature              | Agile                        | Scrum                                            | Kanban                                          |
| -------------------- | ---------------------------- | ------------------------------------------------ | ----------------------------------------------- |
| Definition           | Broad approach and values    | Agile framework                                  | Workflow management method                      |
| Nature               | Philosophy/mindset           | Structured framework                             | Flow-based method                               |
| Work delivery        | Incremental and iterative    | Sprint-based                                     | Continuous flow                                 |
| Fixed-length sprints | Not required                 | Yes                                              | Not required                                    |
| Roles                | No mandatory roles           | Product Owner, Scrum Master, Developers          | No mandatory prescribed roles                   |
| Meetings             | Depends on approach          | Defined Scrum events                             | Feedback meetings as needed                     |
| Work planning        | Flexible                     | Sprint Planning                                  | Continuous prioritization                       |
| WIP limits           | Not prescribed               | Not a required Scrum rule                        | Core practice                                   |
| Change during work   | Adaptable                    | Sprint Goal protected; scope can be renegotiated | Work can be reprioritized under agreed policies |
| Best suited for      | Adaptive product development | Teams using structured iterations                | Continuous work and operational support         |

### **Easy way to understand**

- Agile = Overall approach to software development.
- Scrum = Framework that uses fixed-length Sprints.
- Kanban = Method that visualizes and manages continuous workflow.

## **7.10 Scrum vs Kanban: Real-world DevOps example**

Suppose you are working in a DevOps team.

**Scenario 1: Scrum**

Your team is developing a new CI/CD platform.

The work includes:

- Jenkins installation.
- Git integration.
- Docker integration.
- Kubernetes deployment.
- Monitoring integration.

The team plans the work in two-week Sprints.

At the beginning of each Sprint, the team selects work. At the end, it reviews the completed work.

This is a Scrum-based approach.

**Scenario 2: Kanban**

Your team handles daily production issues.

Examples:

- Deployment failure.
- Kubernetes pod crash.
- Jenkins job failure.
- Access request.
- Monitoring alert issue.

Tickets arrive continuously, so the team uses a Kanban board to track and complete them.

This is a Kanban-based approach.

## **7.11 Which process should we choose in Azure DevOps?**

Azure Boards offers four default processes:

| Process | Work item structure                          | Best suited for          |
| ------- | -------------------------------------------- | ------------------------ |
| Basic   | Epic → Issue → Task                          | Simple work tracking     |
| Agile   | Epic → Feature → User Story → Task           | Agile development        |
| Scrum   | Epic → Feature → Product Backlog Item → Task | Scrum teams              |
| CMMI    | Epic → Feature → Requirement → Task          | Formal change management |

**CMMI** stands for Capability Maturity Model Integration.

It is useful in environments requiring formal requirements, change requests, risks, reviews, and audit trails.

Important points:

- You select the process when creating a project.
- Each process defines work item types, workflows, and planning tools.
- Azure DevOps supports customization through inherited processes in supported configurations.
- You cannot directly switch an existing project's base process to another process.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

  Microsoft Learn+1



## **7.12 What is a User Story?**

A User Story describes a feature or requirement from the end user's perspective.

Common format:

```
As a <user>,
I want <functionality>,
So that <business value>.
```

Example:

```
As a banking customer,

I want to log in using my username
and password,

So that I can securely access
my bank account.
```

### **What are Acceptance Criteria?**

Acceptance Criteria define the conditions that must be satisfied for a User Story to be considered complete.

Example:

User Story: Customer Login.

Acceptance Criteria:

1. User can log in with valid credentials.
2. Invalid credentials display an error.
3. Account is locked after the configured number of failed attempts.
4. Password must be handled securely.
5. Successful login redirects the user to the dashboard.

### **User Story vs Task vs Bug**

| Work item  | Purpose                      | Example                         |
| ---------- | ---------------------------- | ------------------------------- |
| User Story | Describes user functionality | Customer login                  |
| Task       | Smaller unit of work         | Develop login API               |
| Bug        | Identifies a defect          | Login fails with valid password |

## **7.13 What is an Epic and Feature?**

**Epic**

An Epic represents a large business initiative or a significant body of work.

Example:

Online Banking Platform.

**Feature**

A Feature represents a specific capability within an Epic.

Example:

Customer Authentication.

**User Story / PBI**

Describes a particular piece of functionality.

Example:

Customer can log in securely.

**Task**

Represents smaller implementation work.

Example:

Develop authentication API.

Hierarchy:

```
Epic
  |
  |--- Feature
          |
          |--- User Story / PBI
                    |
                    |--- Task
                    |--- Task
```

Remember that the exact hierarchy depends on the selected Azure Boards process.

# **8. Important Azure DevOps Interview Questions and Answers**

These questions cover the concepts interviewers commonly ask after checking your Azure DevOps fundamentals.

## **Q1. What are the five main services of Azure DevOps?**

**Answer:**

Azure DevOps provides five main services:

1. Azure Boards – Project management and work tracking.
2. Azure Repos – Source code management.
3. Azure Pipelines – CI/CD automation.
4. Azure Test Plans – Testing management.
5. Azure Artifacts – Package management.

## **Q2. What is the difference between Azure DevOps and Azure Cloud?**

**Answer:**

Azure DevOps is a platform used for software development, project management, CI/CD, and automation.

Azure Cloud is Microsoft's cloud computing platform that provides infrastructure and services such as Virtual Machines, Storage Accounts, Virtual Networks, AKS, and Azure SQL Database.

Azure DevOps can be used to deploy applications and infrastructure to Azure Cloud.

## **Q3. Is Azure DevOps only used for Azure deployments?**

**Answer:**

No. Azure DevOps supports deployments to multiple cloud platforms and infrastructure environments, including AWS, Azure, GCP, Kubernetes, and on-premises servers.

For example, we can use Azure Pipelines to build a Java application, create a Docker image, push it to Amazon ECR, and deploy it to Amazon EKS.

## **Q4. What is the difference between Git and Azure Repos?**

**Answer:**

Git is a distributed version control system used to track source code changes.

Azure Repos is a source control service provided by Azure DevOps that hosts Git repositories and supports collaboration features such as pull requests, branch policies, and code reviews.

Git is the version control technology, whereas Azure Repos is a platform that provides repository hosting and management.

## **Q5. What is a Pull Request?**

**Answer:**

A Pull Request is a request to merge code changes from one branch into another branch.

For example, a developer creates a feature branch, makes changes, pushes the branch, and creates a PR to merge the changes into main.

The reviewers examine the changes, required validations run, and the PR is merged after the required approvals.

## **Q6. What is the difference between a Pipeline, Stage, Job, and Step?**

**Answer:**

- Pipeline: Complete CI/CD workflow.
- Stage: Logical division of the pipeline, such as Build or Deploy.
- Job: Collection of steps executed as a unit.
- Step: Individual action performed within a job.

Example:

```
Pipeline
  |
  |--- Build Stage
  |       |
  |       |--- Build Job
  |               |
  |               |--- Checkout
  |               |--- Maven Build
  |               |--- Unit Tests
  |
  |--- Deploy Stage
          |
          |--- Deploy Job
                  |
                  |--- Docker Login
                  |--- Kubernetes Deploy
```

## **Q7. What is the difference between Microsoft-hosted and self-hosted agents?**

**Answer:**

Microsoft-hosted agents are build machines provided and managed by Microsoft. We don't need to maintain the underlying machine.

Self-hosted agents are installed and managed by the organization on its own infrastructure.

Self-hosted agents are useful when pipelines need access to private networks, internal resources, custom software, or specialized configurations.

## **Q8. What is a Service Connection?**

**Answer:**

A Service Connection is a configured connection that allows Azure Pipelines to authenticate and interact with external services.

For example, if we want to deploy an application to AWS EKS, we configure an appropriate AWS authentication mechanism and Kubernetes access so that the pipeline can communicate with the target environment.

## **Q9. What is the difference between an Organization and a Project?**

**Answer:**

An organization is the top-level container that manages multiple projects.

A project is a workspace within an organization that contains repositories, pipelines, boards, and other development resources.

One organization can contain multiple projects, and each project can contain multiple teams.

## **Q10. What is the difference between Scrum and Kanban?**

**Answer:**

Scrum is an Agile framework that organizes work into fixed-length Sprints, generally one to four weeks.

Kanban is a workflow management method that visualizes work and focuses on continuous delivery without requiring fixed-length Sprints.

Scrum uses defined accountabilities and events, whereas Kanban emphasizes visualization, WIP limits, and continuous workflow improvement.

# **9. Practical Scenario-Based Interview Questions**

These are particularly useful for DevOps Engineer interviews.

### **Scenario 1: Developer pushes code to Azure Repos. How can you automatically trigger a pipeline?**

**Answer:**

We configure a CI trigger in the Azure Pipeline YAML file.

Example:

```
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Pipeline triggered successfully"
```

Whenever a new commit is pushed to the main branch, the pipeline is triggered according to the configured conditions.

### **Scenario 2: Your pipeline is failing. How will you troubleshoot it?**

**Answer:**

I follow these steps:

1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select the failed pipeline run.
4. Identify the failed stage and job.
5. Open the job logs.
6. Identify the failing task.
7. Check error messages and dependencies.
8. Fix the issue.
9. Commit and push the changes.
10. Rerun the pipeline and verify the result.

### **Scenario 3: Your pipeline needs to deploy an application to AWS EKS. What do you need?**

**Answer:**

We need:

1. Azure Pipeline configuration.
2. An available pipeline agent.
3. AWS authentication using an approved credential or federation mechanism.
4. Appropriate IAM permissions.
5. AWS CLI and kubectl.
6. EKS cluster connectivity.
7. Kubernetes RBAC permissions.
8. Deployment manifests or Helm charts.
9. Appropriate service connections or secure pipeline configuration.

### **Scenario 4: How can you prevent developers from directly pushing code to the main branch?**

**Answer:**

We can configure branch policies in Azure Repos.

For example:

- Require pull requests.
- Require a minimum number of reviewers.
- Require successful build validation.
- Require linked work items.
- Require resolution of review comments.

This ensures changes are reviewed and validated before merging into main.

### **Scenario 5: What happens if a self-hosted agent goes offline?**

**Answer:**

If the pipeline needs that agent, its job cannot execute while the agent is unavailable.

I would:

1. Check whether the agent machine is running.
2. Check agent service status.
3. Verify network connectivity.
4. Check agent logs.
5. Verify authentication and pool registration.
6. Restart or reconfigure the agent if required.
7. Rerun the pipeline after confirming agent availability.

### **Scenario 6: Can multiple teams work in the same Azure DevOps project?**

**Answer:**

Yes. Azure DevOps allows multiple teams within the same project.

For example, Development, QA, and DevOps teams can work in one project with their own team boards, backlogs, iterations, and area paths.

### **Scenario 7: What is the difference between a build artifact and a Docker image?**

**Answer:**

A build artifact is an output generated by the build process, such as a JAR, ZIP, or other application package.

A Docker image is a packaged application containing the application and its required runtime dependencies, which can be used to create containers.

For example, Maven can generate a JAR file, and Docker can package that JAR into a Docker image.

# **10. Practical Learning Checklist**

After studying these notes, practice the following tasks in an Azure DevOps organization.

**Azure DevOps practical checklist**

0/23 completed

Create an Azure DevOps organization

Create a new project

Understand Organization, Project and Team settings

Add users and configure permissions

Create a Git repository

Clone the repository locally

Create feature and development branches

Commit and push code

Create a Pull Request

Configure branch policies

Create a YAML CI pipeline

Configure Microsoft-hosted agent

Understand self-hosted agent configuration

Configure pipeline variables

Create Build and Deploy stages

Understand pipeline artifacts

Configure a service connection

Explore Azure Boards and create a User Story

Create tasks under a User Story

Create a Sprint and assign work items

Explore Kanban boards and WIP limits

Understand Azure Test Plans

Explore Azure Artifacts and package feeds

Reset checklist

# **11. Official Microsoft Learning Resources**

Use these official resources alongside your notes:

1. [What is Azure DevOps?](https://learn.microsoft.com/en-us/azure/devops/user-guide/what-is-azure-devops?utm_source=chatgpt.com) – Overall introduction and services.
2. [Azure DevOps Getting Started](https://learn.microsoft.com/en-us/azure/devops/get-started/?utm_source=chatgpt.com) – Organization and project setup.
3. [Projects and Organization](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/about-projects?utm_source=chatgpt.com) – Organization and project hierarchy.
4. [Azure Boards Processes](https://learn.microsoft.com/en-us/azure/devops/boards/work-items/guidance/choose-process?utm_source=chatgpt.com) – Agile, Scrum, Basic, and CMMI.
5. [Azure Pipelines Documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/?utm_source=chatgpt.com) – CI/CD concepts and practical implementation.
6. [Azure Repos Documentation](https://learn.microsoft.com/en-us/azure/devops/repos/?utm_source=chatgpt.com) – Git and source control.

# **12. Final Interview Revision – Must Remember**

Before moving to the next Azure DevOps topic, make sure you can answer these without looking at the notes.

| No. | Interview topic                        | Priority  |
| --- | -------------------------------------- | --------- |
| 1   | What is Azure DevOps?                  | High      |
| 2   | Azure DevOps vs GitHub                 | High      |
| 3   | Azure DevOps Services vs Server        | High      |
| 4   | Azure DevOps architecture              | High      |
| 5   | Five Azure DevOps components           | Very high |
| 6   | Organization vs Project vs Team        | Very high |
| 7   | Git vs Azure Repos                     | High      |
| 8   | CI vs CD                               | Very high |
| 9   | Microsoft-hosted vs Self-hosted agents | Very high |
| 10  | Pipeline, Stage, Job, Step, Task       | Very high |
| 11  | Agile vs Scrum vs Kanban               | Very high |
| 12  | Epic, Feature, User Story, Task, Bug   | High      |
| 13  | Product Backlog vs Sprint Backlog      | High      |
| 14  | Area Path vs Iteration Path            | Medium    |
| 15  | Service Connections                    | High      |

**My recommendation for your DevOps interview preparation:** Don't stop at theoretical definitions. Focus especially on Azure Repos, YAML pipelines, agents, service connections, CI/CD, and deployment architecture. These concepts connect directly with the Jenkins, GitHub Actions, Kubernetes, and AWS EKS workflows you work with.

**Next topic in your Azure DevOps learning sequence:** Azure Repos – Git Integration, Branching Strategies, Pull Requests, Branch Policies, Merge Strategies, and Practical Git Commands.
