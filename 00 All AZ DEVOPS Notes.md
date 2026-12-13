# **AZURE DEVOPS – COMPLETE INTERVIEW PREPARATION NOTES**



Complete learning roadmap

AWS DevOps Engineer preparation



These notes cover **all 12 Azure DevOps topics and every subtopic** from your roadmap. They are structured for 3+ years of DevOps Engineer interview preparation.

The explanations include:

- Interview-ready definitions.
- Architecture and working principles.
- Real-time project scenarios.
- Practical commands and YAML examples.
- Differences between important concepts.
- Troubleshooting scenarios.
- Frequently asked interview questions with answers.

**Important:** Since your target role is AWS DevOps Engineer, pay particular attention to Git, CI/CD, YAML, Terraform, Docker, Kubernetes, security and monitoring. These concepts transfer directly to AWS-based DevOps environments.&#x20;

# **1. Azure DevOps Fundamentals**

## **1.1 What is Azure DevOps?**

**Definition:**

Azure DevOps is a Microsoft cloud-based DevOps platform that provides tools to manage the complete software development lifecycle, including planning, coding, building, testing, deploying and monitoring applications.

It helps development and operations teams collaborate and automate software delivery.

Azure DevOps provides five major services:

## **Azure DevOps components**

**Azure Boards**

Project management, tasks, bugs, sprints

**Azure Repos**

Git repositories and source code management

**Azure Pipelines**

CI/CD automation and deployments

**Azure Test Plans**

Manual and exploratory testing

**Azure Artifacts**

Package and artifact management

### **Why do we use Azure DevOps?**

1. Automates software build and deployment.
2. Provides centralized source code management.
3. Supports continuous integration and delivery.
4. Improves collaboration between developers and operations.
5. Automates testing.
6. Manages project tasks and bugs.
7. Supports Infrastructure as Code.
8. Integrates with Azure and other cloud platforms.
9. Provides security and access management.
10. Reduces manual deployment errors.

### **Real-time example**

Suppose a company develops a Java Spring Boot banking application.

The development workflow is:

1. Developer writes Java code.
2. Developer pushes code to Azure Repos.
3. Azure Pipeline automatically triggers.
4. Maven compiles the application.
5. Unit tests execute.
6. SonarQube performs code quality analysis.
7. Docker builds the application image.
8. Image is pushed to Azure Container Registry.
9. Application is deployed to AKS.
10. Monitoring tools monitor application health.

This is an example of an automated CI/CD workflow.

## **1.2 Azure DevOps vs GitHub**

| Feature            | Azure DevOps                | GitHub                   |
| ------------------ | --------------------------- | ------------------------ |
| Repository         | Azure Repos                 | GitHub Repositories      |
| CI/CD              | Azure Pipelines             | GitHub Actions           |
| Project management | Azure Boards                | GitHub Projects          |
| Package management | Azure Artifacts             | GitHub Packages          |
| Testing            | Azure Test Plans            | GitHub integrations      |
| Code review        | Pull Requests               | Pull Requests            |
| Security           | Azure security integrations | GitHub Advanced Security |
| Cloud integration  | Strong Azure integration    | Multi-cloud integration  |

**Interview question: Can we use GitHub with Azure Pipelines?**

Yes. Azure Pipelines supports GitHub repositories as a source code repository. We can configure GitHub integration and trigger Azure Pipelines whenever developers push code or create pull requests.

## **1.3 Azure DevOps Services vs Azure DevOps Server**

| Azure DevOps Services                          | Azure DevOps Server                      |
| ---------------------------------------------- | ---------------------------------------- |
| Cloud-based SaaS                               | Self-hosted/on-premises                  |
| Managed by Microsoft                           | Managed by organization                  |
| No infrastructure maintenance for the platform | Organization manages infrastructure      |
| Microsoft handles platform updates             | Organization manages upgrades            |
| Accessible through Microsoft cloud             | Hosted within organization's environment |
| Subscription-based service                     | Licensing and deployment requirements    |

**Interview question: Which one would you prefer?**

I would prefer Azure DevOps Services for most cloud-native projects because Microsoft manages the underlying platform, updates and availability. Azure DevOps Server is useful when an organization requires on-premises hosting or specific infrastructure and compliance controls.

## **1.4 Azure DevOps Architecture**

The architecture consists of:

- Organization: Top-level account or administrative boundary.
- Projects: Separate environments for teams and applications.
- Repositories: Store application source code.
- Pipelines: Automate build and deployment.
- Agents: Execute pipeline jobs.
- Artifacts: Store build outputs and packages.
- Service connections: Connect Azure DevOps to external services.
- Users and permissions: Control access.

[DevSecOps for Azure | Security | eBook](https://images.openai.com/static-rsc-4/00hpL62w2XqrEfVYCVGml6AlK6cyg6TM8FpvcUljoi0Yd60vrqfxrU3FViIbGHQ1Hy-A0IAfZYMrAz8dTUszgctWUJfEA4pYgh_ZGOmoPGP-fR3t_6P_iwSPcNv020SQmC5GmE_NyvhmSR7NdM5XP9pSHNX0ssWY9jXJCv9b4nk?purpose=inline)

[packtpub.com](https://www.packtpub.com/en-us/product/devsecops-for-azure-9781837633333?utm_source=chatgpt.com)

### **How does Azure DevOps work?**

1. Organization is created.
2. Project is created.
3. Repository is configured.
4. Developers push code.
5. Pipeline is triggered.
6. Agent executes pipeline.
7. Application is built and tested.
8. Artifact is generated.
9. Deployment pipeline deploys the application.
10. Monitoring verifies application health.

## **1.5 Organization, Projects and Teams**

**Organization**

An organization is the top-level container that contains projects, users, policies and resources.

Example:

`company-devops`

**Project**

A project is a logical container for application development activities.

Example:

- Banking Application
- E-commerce Application
- Payment Gateway

**Team**

A team is a group of developers, testers, administrators and DevOps engineers working on a particular project.

### **Example hierarchy**

```
Organization: ABC-Technology
│
├── Project: Banking-Application
│   ├── Team: Development
│   ├── Team: QA
│   ├── Team: DevOps
│   ├── Repositories
│   └── Pipelines
│
└── Project: Payment-Application
    ├── Team: Development
    ├── Team: QA
    └── Pipelines
```

## **1.6 Agile, Scrum and Kanban**

**Agile**

Agile is a software development methodology that focuses on iterative development, continuous feedback and collaboration.

**Scrum**

Scrum is an Agile framework where work is divided into fixed-duration iterations called sprints.

Common Scrum concepts:

- Product Owner: Defines product requirements and priorities.
- Scrum Master: Facilitates Scrum practices.
- Development Team: Implements the requirements.
- Sprint: Fixed development period, commonly 1–4 weeks.
- Sprint Planning: Selects work for the sprint.
- Daily Stand-up: Daily progress discussion.
- Sprint Review: Demonstrates completed work.
- Retrospective: Discusses improvements.

**Kanban**

Kanban is a visual workflow management method that tracks work using columns.

Example:

```
To Do → In Progress → Code Review → Testing → Done
```

### **Scrum vs Kanban**

| Scrum                     | Kanban                    |
| ------------------------- | ------------------------- |
| Uses fixed-length sprints | Continuous workflow       |
| Sprint planning           | Continuous prioritization |
| Sprint backlog            | Kanban board              |
| Defined Scrum roles       | No mandatory roles        |
| Sprint goals              | Work-in-progress limits   |

### **Interview questions**

**Q1. What is Azure DevOps?**

Azure DevOps is a Microsoft DevOps platform that provides services such as Azure Boards, Repos, Pipelines, Test Plans and Artifacts to manage the software development lifecycle.

**Q2. What is the difference between an organization and a project?**

An organization is the top-level container, while a project is a logical workspace inside an organization where teams manage repositories, pipelines and work items.

**Q3. What is the difference between Scrum and Kanban?**

Scrum follows fixed-length sprints, whereas Kanban manages continuous work through workflow stages and work-in-progress limits.

# **2. Azure Boards**

## **2.1 What is Azure Boards?**

Azure Boards is a project management service in Azure DevOps used to plan, track and manage development activities.

It helps teams manage:

- Tasks.
- Bugs.
- User stories.
- Features.
- Epics.
- Sprint planning.
- Work progress.

It provides visibility into project status and team productivity.

## **2.2 Work Items**

A work item represents a task or activity that needs to be completed.

Examples:

- Develop login functionality.
- Fix payment gateway bug.
- Configure CI/CD pipeline.
- Deploy application to AKS.
- Configure monitoring alerts.

Each work item can contain:

- Title.
- Description.
- Assigned user.
- Status.
- Priority.
- Acceptance criteria.
- Due dates.
- Related work items.

## **2.3 Epics, Features, User Stories and Tasks**

Azure Boards uses a hierarchical structure.

**Epic**

Large business requirement

**Feature**

Major functionality

**User Story**

Requirement from the user's perspective

**Task**

Individual implementation activity

Example: Banking application.

**Epic:** Online Banking Application.

**Feature:** User Authentication.

**User Story:** As a customer, I want to log in securely.

**Tasks:**

1. Develop login API.
2. Create login UI.
3. Integrate authentication.
4. Perform unit testing.
5. Deploy application.

## **2.4 Bug Tracking**

A bug represents an issue in the application.

Example:

The payment application fails when a customer submits a payment.

The QA engineer creates a bug with:

- Bug title.
- Description.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity.
- Priority.
- Assigned developer.

Typical workflow:

```
New → Active → Resolved → Closed
```

The exact workflow depends on the selected process template and customization.

## **2.5 Sprint Planning**

Sprint planning is the process of selecting work items for an upcoming sprint.

Steps:

1. Product Owner prioritizes backlog.
2. Team reviews user stories.
3. Team estimates effort.
4. Tasks are assigned.
5. Sprint duration is selected.
6. Sprint backlog is finalized.

Example:

Sprint duration: 2 weeks.

| Work item                     | Assigned team member |
| ----------------------------- | -------------------- |
| Develop login API             | Developer            |
| Fix payment bug               | Developer            |
| Write test cases              | QA                   |
| Configure deployment pipeline | DevOps               |
| Deploy to staging             | DevOps               |

## **2.6 Backlogs**

A backlog is a prioritized list of pending development work.

Types:

- Product Backlog: Overall product requirements.
- Sprint Backlog: Work selected for the current sprint.
- Portfolio Backlog: Higher-level epics and features.

## **2.7 Queries and Dashboards**

**Queries**

Queries help search and filter work items.

Examples:

- All active bugs.
- Tasks assigned to a particular user.
- Work items in the current sprint.
- High-priority issues.

Types of queries:

- Flat list of work items.
- Work items and direct links.
- Tree of work items.

**Dashboards**

Dashboards provide a visual overview of project progress.

Common widgets:

- Sprint burndown.
- Velocity.
- Work item chart.
- Query results.
- Build history.
- Deployment status.

## **2.8 Boards and Workflow Management**

Boards visually represent work item progress.

Example:

```
New → Active → Resolved → Closed
```

Teams can move work items between columns as work progresses.

### **Interview questions**

**Q1. What is Azure Boards?**

Azure Boards is a project management service used to manage work items, user stories, bugs, tasks, backlogs and sprint planning.

**Q2. What is the difference between an Epic and a User Story?**

An Epic represents a large business requirement, while a User Story represents a smaller functional requirement from the user's perspective.

**Q3. What is a sprint?**

A sprint is a fixed-duration development iteration during which a team completes a selected set of work items.

**Q4. What is a backlog?**

A backlog is a prioritized list of pending work items that need to be implemented.

# **3. Azure Repos (Git)**

High interview priority

## **3.1 What is Azure Repos?**

Azure Repos is a source code management service in Azure DevOps.

It allows developers to store, manage, version and collaborate on source code.

Azure Repos supports:

1. Git repositories.
2. TFVC (Team Foundation Version Control).

Git is a distributed version control system.

Every developer can maintain a local copy of the repository.

## **3.2 Git Fundamentals**

Important Git terminology:

| Term       | Meaning                               |
| ---------- | ------------------------------------- |
| Repository | Stores project files and Git history  |
| Commit     | Saves a snapshot of changes           |
| Branch     | Independent line of development       |
| Clone      | Downloads repository locally          |
| Fetch      | Downloads remote updates              |
| Pull       | Fetches and integrates changes        |
| Push       | Uploads local commits                 |
| Merge      | Combines branches                     |
| Rebase     | Replays commits onto another base     |
| Stash      | Temporarily saves uncommitted changes |
| HEAD       | Reference to current checkout         |
| Origin     | Common default remote name            |

## **3.3 Create Repositories**

Steps:

1. Open Azure DevOps.
2. Select the organization.
3. Open the project.
4. Select Repos.
5. Select Files.
6. Create a new repository.
7. Enter repository name.
8. Initialize with README if required.

Example repository:

`banking-application`

## **3.4 Clone, Fetch and Pull**

**Clone**

Downloads a complete repository to the local machine.

```
git clone https://dev.azure.com/company/project/_git/banking-app
```

**Fetch**

Downloads updates from the remote repository without integrating them into the current branch.

```
git fetch origin
```

**Pull**

Downloads and integrates changes from the remote branch.

```
git pull origin main
```

### **Fetch vs Pull**

| Fetch                                   | Pull                               |
| --------------------------------------- | ---------------------------------- |
| Downloads remote changes                | Downloads and integrates changes   |
| Does not update current branch contents | Updates current branch             |
| Safer for inspecting changes            | Convenient for updating local work |

## **3.5 Branching Strategies**

Branching allows multiple developers to work independently.

Common branches:

- Main: Production-ready code.
- Develop: Development integration.
- Feature: New functionality.
- Release: Release preparation.
- Hotfix: Urgent production fixes.

### **GitFlow strategy**

```
main
  |
  └── develop
        |
        ├── feature/login
        ├── feature/payment
        |
        └── release/1.0
                |
                └── main

hotfix branches are created from main.
```

Example commands:

```
git checkout main

git pull origin main

git checkout -b feature/login

git add .

git commit -m "Add login functionality"

git push origin feature/login
```

## **3.6 Feature and Release Branches**

**Feature branch**

Used to develop a specific functionality without directly modifying the main branch.

Example:

`feature/payment-api`

**Release branch**

Used to prepare a release version.

Example:

`release/2.0`

The release branch is used for final testing, bug fixes and release stabilization.

## **3.7 Pull Requests (PR)**

A Pull Request is a request to merge changes from one branch into another branch.

Example:

```
feature/login → main
```

Pull Request workflow:

1. Developer creates a feature branch.
2. Developer modifies code.
3. Developer commits changes.
4. Developer pushes branch.
5. Developer creates a PR.
6. Reviewers review the code.
7. CI pipeline executes.
8. Required checks are completed.
9. PR is approved.
10. Code is merged.

## **3.8 Code Reviews**

Code review is the process of reviewing changes before merging them.

Reviewers verify:

- Code quality.
- Coding standards.
- Security issues.
- Performance.
- Duplicate code.
- Potential bugs.
- Test coverage.

## **3.9 Merge Conflicts**

A merge conflict occurs when Git cannot automatically combine changes.

Example:

Developer A modifies line 10 in a file.

Developer B modifies the same line.

When both changes are merged, Git may report a conflict.

Commands:

```
git status

git pull origin main
```

Open the conflicting file and resolve the conflict.

Then:

```
git add .

git commit -m "Resolve merge conflict"

git push origin feature/login
```

## **3.10 Branch Policies**

Branch policies enforce rules before code can be merged.

Common policies:

- Minimum number of reviewers.
- Required build validation.
- Required linked work items.
- Comment resolution.
- Restricted merge types.
- Automatically included reviewers.

Example:

For production branch `main`, we configure:

- Minimum two reviewers.
- Successful build validation.
- No direct pushes.
- Resolved comments.

This improves code quality and prevents unauthorized changes.

## **3.11 Merge vs Rebase vs Squash**

| Merge                     | Rebase                    | Squash                      |
| ------------------------- | ------------------------- | --------------------------- |
| Combines branch histories | Replays commits           | Combines multiple commits   |
| May create merge commit   | Creates new commit hashes | Creates one combined commit |
| Preserves branch history  | Creates linear history    | Simplifies target history   |

**Merge example:**

```
git checkout main
git merge feature/login
```

**Rebase example:**

```
git checkout feature/login
git rebase main
```

**Squash example:**

```
git checkout main
git merge --squash feature/login
git commit -m "Implement login feature"
```

Important: Squash merge is also available as a PR completion strategy in Azure Repos.

## **3.12 Git Permissions**

Azure Repos supports access control through permissions and groups.

Common permissions:

- Read: View repository.
- Contribute: Push code.
- Create branch: Create branches.
- Create tag: Create tags.
- Contribute to pull requests.
- Force push: Rewrite history or delete branches.

Best practices:

1. Follow least privilege.
2. Restrict force pushes.
3. Protect main branches.
4. Use PR approvals.
5. Avoid shared user accounts.
6. Review permissions regularly.

### **Important Git commands for interviews**

| Command                   | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| `git init`                | Initialize repository                     |
| `git clone URL`           | Clone repository                          |
| `git status`              | Check working tree                        |
| `git add .`               | Stage changes                             |
| `git commit -m "msg"`     | Commit changes                            |
| `git push`                | Push changes                              |
| `git pull`                | Pull changes                              |
| `git fetch`               | Fetch remote changes                      |
| `git branch`              | List branches                             |
| `git checkout -b dev`     | Create and switch branch                  |
| `git switch main`         | Switch branch                             |
| `git merge dev`           | Merge branch                              |
| `git rebase main`         | Rebase branch                             |
| `git log --oneline`       | View commit history                       |
| `git stash`               | Stash changes                             |
| `git stash pop`           | Restore stashed changes                   |
| `git reset --soft HEAD~1` | Undo last commit, keep staged changes     |
| `git revert HEAD`         | Create a commit that reverses last commit |
| `git cherry-pick HASH`    | Apply a specific commit                   |
| `git remote -v`           | List remote repositories                  |

### **Interview questions**

**Q1. What is Git?**

Git is a distributed version control system used to track source code changes and enable collaboration among developers.

**Q2. What is the difference between Git and Azure Repos?**

Git is a version control system, while Azure Repos is a repository hosting service that supports Git and TFVC.

**Q3. What is a Pull Request?**

A Pull Request is a request to merge changes from one branch into another after code review and validation.

**Q4. What happens when a merge conflict occurs?**

Git cannot automatically combine conflicting changes. We manually resolve the conflict, stage the corrected file and complete the merge.

**Q5. How do you protect the main branch?**

I configure branch policies such as mandatory reviewers, build validation, comment resolution and restrictions on direct pushes.

**Q6. What is the difference between reset and revert?**

Reset moves the branch reference and can rewrite local history. Revert creates a new commit that reverses an earlier commit. Revert is generally safer for shared branches.

# **4. Azure Pipelines – CI/CD**

Very high interview priority

## **4.1 What is CI/CD?**

CI/CD stands for Continuous Integration and Continuous Delivery/Deployment.

It is a DevOps practice that automates building, testing and deploying applications.

**Continuous Integration (CI)**

Developers frequently merge code into a shared repository. Every change is automatically built and tested.

Benefits:

- Early detection of bugs.
- Faster feedback.
- Reduced integration issues.
- Improved code quality.

**Continuous Delivery (CD)**

After successful CI, the application is prepared for deployment.

The production deployment may require manual approval.

**Continuous Deployment**

Every successful change that passes all required checks is automatically deployed to production.

### **CI/CD workflow**

[CI/CD pipeline using Azure DevOps](https://images.openai.com/static-rsc-4/5rnp0G0scf2zslyIrtREe0qwKviFgMayBeRHppLWcN8ZzKo4lkLmybcxE03Gx8uiCBFMbyJfplGd5ArT1sq3lyb48r3MFhBCuI_CxZeBGBb7PiSQv1SEDQGPHLfjRKgDH986R7umxvnMaDWEmzsDBJdTaoN8xIbvF9-dRfBIb5M?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/cicd-pipeline-using-azure-devops-faisal-khan-9vojf?utm_source=chatgpt.com)

```
Developer
    |
    v
Azure Repos
    |
    v
Azure Pipeline
    |
    v
Build Application
    |
    v
Run Unit Tests
    |
    v
SonarQube Analysis
    |
    v
Create Artifact
    |
    v
Deploy to Dev
    |
    v
Deploy to QA
    |
    v
Approval
    |
    v
Deploy to Production
```

## **4.2 Build Pipelines**

A build pipeline automates compilation, testing and packaging.

Example for Java:

1. Checkout code.
2. Install/configure JDK.
3. Execute Maven build.
4. Run unit tests.
5. Perform code quality analysis.
6. Generate JAR file.
7. Publish artifact.

Example:

```
mvn clean package
```

Output:

```
target/application.jar
```

## **4.3 Release Pipelines**

A release pipeline automates application deployment to different environments.

Example:

```
Build Artifact
      |
      v
Development
      |
      v
QA
      |
      v
UAT
      |
      v
Production
```

Release pipelines can include:

- Deployment tasks.
- Environment variables.
- Approvals.
- Deployment strategies.
- Rollback operations.

Modern Azure DevOps YAML pipelines can define both build and deployment stages. Classic release pipelines are also available.

## **4.4 YAML Pipelines**

YAML pipelines define CI/CD workflows as code.

Benefits:

- Version-controlled pipelines.
- Reusable templates.
- Easy collaboration.
- Consistent configuration.
- Automated execution.

Example: Java Maven CI pipeline.

```
trigger:
  branches:
    include:
      - main
      - develop

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - task: Maven@4
    inputs:
      mavenPomFile: pom.xml
      goals: clean package
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
```

This pipeline triggers when changes are pushed to main or develop and runs a Maven build.

## **4.5 Classic Pipelines**

Classic pipelines are configured through the Azure DevOps graphical interface.

Types:

1. Classic Build Pipeline.
2. Classic Release Pipeline.

Advantages:

- Easy to configure through UI.
- Useful for beginners.
- Visual task configuration.

Disadvantages:

- Configuration is not naturally stored as code.
- Reusability can be harder.
- Tracking configuration changes is less convenient.

### **YAML vs Classic pipelines**

| YAML                   | Classic                              |
| ---------------------- | ------------------------------------ |
| Defined in YAML        | Configured through UI                |
| Pipeline as Code       | GUI-based                            |
| Stored in Git          | Configuration stored in Azure DevOps |
| Supports templates     | Reuse through task groups            |
| Easier version control | Less straightforward version control |

## **4.6 Pipeline Triggers**

Triggers determine when pipelines execute.

Types:

**CI Trigger**

Executes pipeline when code is pushed.

```
trigger:
  branches:
    include:
      - main
      - develop
```

**PR Trigger**

Validates pull requests.

```
pr:
  branches:
    include:
      - main
```

For Azure Repos Git, PR build validation is generally configured through branch policies rather than relying on the YAML `pr` trigger.

**Scheduled Trigger**

Executes pipeline at a particular time.

```
schedules:
- cron: "0 2 * * *"
  displayName: Daily Build
  branches:
    include:
      - main
  always: true
```

This example runs daily at 2 AM UTC.

**Pipeline Completion Trigger**

Executes one pipeline after another pipeline completes.

Example:

Build pipeline completes → Deployment pipeline starts.

## **4.7 Pipeline Variables**

Variables store reusable values in pipelines.

Example:

```
variables:
  appName: banking-app
  environment: dev
  imageTag: latest

steps:
- script: echo $(appName)
```

Variables are useful for:

- Application names.
- Environment names.
- Build numbers.
- Image tags.
- File paths.
- Configuration values.

### **Types of variables**

- YAML variables.
- UI-defined variables.
- Variable group variables.
- Pipeline variables.
- Output variables.
- Environment variables.

## **4.8 Variable Groups**

Variable groups store reusable variables that can be shared across pipelines.

Example:

Variable group: `dev-config`

```
APP_NAME = banking-app
ENVIRONMENT = dev
DATABASE_URL = ...
```

YAML:

```
variables:
- group: dev-config

steps:
- script: echo $(APP_NAME)
```

Variable groups can also be linked to Azure Key Vault.

Secrets should be stored in a secure secret store instead of hardcoding them in YAML.

## **4.9 Pipeline Parameters**

Parameters allow users to pass values when a pipeline runs.

Example:

```
parameters:
- name: environment
  type: string
  default: dev
  values:
    - dev
    - qa
    - prod

steps:
- script: echo Deploying to ${{ parameters.environment }}
```

### **Variables vs Parameters**

| Variables                                                | Parameters                                |
| -------------------------------------------------------- | ----------------------------------------- |
| Can be mutable                                           | Immutable after template expansion        |
| Can hold secret values                                   | Cannot be used as secret storage          |
| Evaluated at runtime or compile time depending on syntax | Generally compile-time                    |
| Useful for configuration                                 | Useful for controlling pipeline structure |

## **4.10 Templates**

Templates allow pipeline components to be reused.

Example:

`templates/build.yml`

```
parameters:
- name: buildCommand
  type: string
  default: clean package

steps:
- script: mvn ${{ parameters.buildCommand }}
```

Main pipeline:

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- template: templates/build.yml
  parameters:
    buildCommand: clean package
```

Types of templates:

- Step templates.
- Job templates.
- Stage templates.
- Variable templates.

## **4.11 Stages, Jobs and Steps**

These are the fundamental components of a YAML pipeline.

**Pipeline**

Complete workflow

**Stage**

Build / Test / Deploy

**Job**

Group of tasks executed by an agent

**Step**

Individual task or script

**Stage:** Logical phase of the pipeline.

Example: Build, Test, Deploy.

**Job:** Collection of steps executed on an agent.

**Step:** Individual task or script.

Example:

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

stages:
- stage: Build
  jobs:
  - job: BuildApplication
    steps:
    - script: echo "Build started"
    - script: mvn clean package

- stage: Deploy
  dependsOn: Build
  jobs:
  - job: DeployApplication
    steps:
    - script: echo "Deploy started"
```

## **4.12 Tasks**

A task is a predefined action that executes a particular operation.

Examples:

- Maven\@4: Maven build.
- Docker\@2: Docker operations.
- KubernetesManifest\@1: Kubernetes manifest deployment.
- AzureCLI\@2: Azure CLI commands.
- PublishBuildArtifacts\@1: Publish artifacts.

Example:

```
- task: Docker@2
  inputs:
    command: buildAndPush
    repository: banking-app
    dockerfile: '**/Dockerfile'
    containerRegistry: my-acr-connection
    tags: |
      $(Build.BuildId)
```

## **4.13 Conditions**

Conditions control whether a stage, job or step executes.

Common conditions:

| Condition             | Meaning                                                                  |
| --------------------- | ------------------------------------------------------------------------ |
| `succeeded()`         | Executes if previous dependencies succeeded                              |
| `failed()`            | Executes if a dependency failed                                          |
| `always()`            | Executes regardless of previous result, subject to cancellation behavior |
| `succeededOrFailed()` | Executes on success or failure, but not cancellation                     |
| `eq()`                | Checks equality                                                          |
| `ne()`                | Checks inequality                                                        |

Example:

```
- script: echo "Deploying"
  condition: succeeded()
```

Run a deployment only for main:

```
condition: and(
  succeeded(),
  eq(variables['Build.SourceBranch'], 'refs/heads/main')
)
```

## **4.14 Approvals and Checks**

Approvals and checks control deployment access.

Example:

Before production deployment:

1. Build completes.
2. QA deployment completes.
3. Production approval is requested.
4. Authorized manager approves.
5. Production deployment starts.

Common checks include:

- Manual approvals.
- Branch control.
- Business hours.
- Required templates.
- Exclusive locks.
- REST API checks.

These are typically configured on protected resources such as environments and service connections.

## **4.15 Artifacts**

Artifacts are files or packages generated during the build process.

Examples:

- JAR files.
- WAR files.
- Docker images.
- ZIP files.
- Test reports.
- Deployment manifests.

Publishing a pipeline artifact:

```
- publish: $(System.DefaultWorkingDirectory)/target
  artifact: application
```

Downloading:

```
- download: current
  artifact: application
```

### **Artifacts vs Build Artifacts vs Pipeline Artifacts**

Azure DevOps provides both Pipeline Artifacts and Build Artifacts. Pipeline Artifacts are generally preferred for modern Azure Pipelines when supported.

Artifacts are important because the same build output can be promoted through different environments.

## **4.16 Pipeline Caching**

Caching improves pipeline execution time by reusing previously downloaded dependencies.

Example:

```
- task: Cache@2
  inputs:
    key: 'maven | "$(Agent.OS)" | **/pom.xml'
    restoreKeys: |
      maven | "$(Agent.OS)"
    path: $(HOME)/.m2/repository
```

Benefits:

- Reduces dependency downloads.
- Improves build speed.
- Reduces unnecessary network usage.

Caching is not the same as artifact publishing. Cache is reusable data for performance; artifacts are outputs that need to be retained and promoted.

### **Interview questions**

**Q1. What is CI/CD?**

CI/CD automates software integration, testing, packaging and delivery, enabling faster and more reliable software releases.

**Q2. What is the difference between CI and CD?**

CI focuses on automatically building and testing code changes. CD focuses on preparing and deploying validated application builds to environments.

**Q3. What is a YAML pipeline?**

A YAML pipeline is a pipeline defined using YAML configuration files, which can be stored and version-controlled alongside application code.

**Q4. What is the difference between a stage, job and step?**

A stage is a logical phase, a job is a collection of tasks executed by an agent, and a step is an individual task or script.

**Q5. What is a variable group?**

A variable group stores reusable configuration values and secrets that can be shared across multiple pipelines.

**Q6. How do you deploy only when code is merged into main?**

I configure branch triggers and deployment conditions to ensure production deployment executes only for the main branch.

**Q7. How do you handle production deployment approvals?**

I configure environment-level approvals and checks so an authorized person must approve the deployment before it proceeds.

**Q8. What happens if a pipeline fails?**

I inspect the failed stage and job logs, identify the root cause, fix the configuration or application issue, and rerun the pipeline.

# **5. Azure Pipeline Agents**

## **5.1 What is an Azure Pipeline Agent?**

An Azure Pipeline Agent is software that executes pipeline jobs.

It communicates with Azure DevOps and performs activities such as:

- Downloading source code.
- Running build commands.
- Executing tests.
- Building Docker images.
- Deploying applications.
- Publishing artifacts.

## **5.2 Microsoft-hosted Agents**

Microsoft-hosted agents are managed by Microsoft.

Examples:

```
pool:
  vmImage: ubuntu-latest
```

Other images:

```
pool:
  vmImage: windows-latest
```

```
pool:
  vmImage: macos-latest
```

Advantages:

- No server maintenance.
- Automatically provisioned.
- Easy to configure.
- Suitable for standard builds.
- Fresh VM for each job.

Disadvantages:

- Limited customization.
- Limited execution time and storage.
- Private network access may require additional configuration.
- Available software depends on the selected image.

## **5.3 Self-hosted Agents**

Self-hosted agents are installed and managed by the organization.

They can run on:

- Linux VM.
- Windows VM.
- Physical servers.
- Cloud VMs.
- Kubernetes environments.

Advantages:

- Full control.
- Custom software installation.
- Private network access.
- Persistent configuration and caching.
- Control over infrastructure.

Disadvantages:

- Maintenance responsibility.
- Security patching.
- Capacity planning.
- Agent availability management.

### **Microsoft-hosted vs Self-hosted**

| Microsoft-hosted                    | Self-hosted                      |
| ----------------------------------- | -------------------------------- |
| Managed by Microsoft                | Managed by organization          |
| Fresh environment per job           | Environment may persist          |
| Less customization                  | More customization               |
| No agent infrastructure maintenance | Requires maintenance             |
| Convenient for general workloads    | Useful for specialized workloads |

## **5.4 Agent Pools**

An agent pool is a collection of agents.

Example:

```
Azure DevOps
    |
    └── Agent Pools
          |
          ├── Linux-Pool
          │     ├── Agent-01
          │     └── Agent-02
          |
          └── Windows-Pool
                ├── Agent-03
                └── Agent-04
```

YAML:

```
pool:
  name: Linux-Pool
```

## **5.5 Agent Configuration**

Basic self-hosted agent setup:

1. Create an agent pool.
2. Download the agent package.
3. Extract the package.
4. Run the configuration script.
5. Enter Azure DevOps organization URL.
6. Provide authentication credentials.
7. Select the agent pool.
8. Configure the agent.
9. Start the agent service.

Linux commands:

```
mkdir myagent

cd myagent

tar zxvf vsts-agent-linux-x64.tar.gz

./config.sh
```

Start the agent:

```
./run.sh
```

In production, configure the agent as a service and follow the supported service-management procedure.

## **5.6 Agent Capabilities**

Capabilities represent software and environment details available on an agent.

Examples:

- Java.
- Maven.
- Docker.
- Node.js.
- Python.
- Git.

Example:

```
Agent: Linux-Agent-01

Capabilities:
Java = 17
Maven = 3.9
Docker = 27
Git = 2.40
```

Azure Pipelines can use these capabilities to select suitable agents.

## **5.7 Agent Demands**

Demands specify the capabilities required by a pipeline job.

Example:

```
pool:
  name: Linux-Pool
  demands:
    - java
```

The pipeline selects an eligible agent satisfying the demand.

## **5.8 Parallel Jobs**

Parallel jobs determine how many jobs can execute simultaneously.

Example:

```
Job 1 → Agent 1
Job 2 → Agent 2
Job 3 → Agent 3
```

Parallel execution reduces total pipeline execution time.

The number of concurrent jobs depends on the organization's purchased or granted parallel-job capacity and available agents.

## **5.9 Troubleshooting Agent Issues**

Common problems:

**Problem 1: Agent is offline**

Possible causes:

- Agent service stopped.
- Network connectivity issue.
- Authentication expired.
- Machine shutdown.

Solution:

```
./run.sh
```

Check service status and network connectivity.

**Problem 2: Job is stuck in queue**

Possible causes:

- No available agent.
- Incorrect agent pool.
- Agent offline.
- Demand not satisfied.
- Parallel-job capacity exhausted.

**Problem 3: Maven command not found**

Solution:

```
mvn -version
```

Install Maven or configure the correct PATH.

**Problem 4: Docker permission denied**

Solution:

Check Docker service and agent permissions.

```
docker ps
```

### **Interview questions**

**Q1. What is an Azure Pipeline Agent?**

An agent is software that executes pipeline jobs and performs build, test and deployment operations.

**Q2. What is the difference between hosted and self-hosted agents?**

Hosted agents are managed by Microsoft, while self-hosted agents are installed and maintained by the organization.

**Q3. When would you use a self-hosted agent?**

When the pipeline requires custom software, private network access, specialized hardware or persistent build environments.

**Q4. Why does a pipeline remain queued?**

Possible reasons include unavailable agents, incorrect pools, unsatisfied demands or exhausted parallel-job capacity.

# **6. Azure Artifacts**

## **6.1 What is Azure Artifacts?**

Azure Artifacts is a package management service used to create, host, share and consume software packages.

It supports multiple package formats.

Examples:

- Maven.
- npm.
- NuGet.
- Python.
- Universal Packages.

## **6.2 Package Feeds**

A feed is a repository that stores and manages packages.

Example:

```
Azure Artifacts
      |
      └── Banking-Feed
            |
            ├── banking-api-1.0
            ├── banking-api-1.1
            ├── common-library-2.0
            └── payment-library-1.5
```

Benefits:

- Centralized package management.
- Version control.
- Package sharing.
- Access permissions.
- Dependency management.

## **6.3 Maven Packages**

Maven packages are Java dependencies and libraries.

Example dependency:

```
<dependency>
    <groupId>com.company</groupId>
    <artifactId>common-library</artifactId>
    <version>1.0.0</version>
</dependency>
```

Azure Artifacts can host private Maven packages.

Developers configure the feed in Maven settings and project configuration.

## **6.4 npm Packages**

npm packages are used in Node.js applications.

Example:

```
npm install express
```

Azure Artifacts supports private npm registries and package sharing.

## **6.5 NuGet Packages**

NuGet is a package manager for .NET applications.

Example:

```
dotnet add package Newtonsoft.Json
```

Azure Artifacts can host internal .NET packages.

## **6.6 Python Packages**

Python dependencies can be managed through pip.

Example:

```
pip install requests
```

Azure Artifacts can host private Python packages.

## **6.7 Package Versioning**

Versioning helps identify package releases.

Example:

```
1.0.0
1.0.1
1.1.0
2.0.0
```

Semantic Versioning:

```
MAJOR.MINOR.PATCH
```

- MAJOR: Breaking changes.
- MINOR: New backward-compatible features.
- PATCH: Backward-compatible bug fixes.

## **6.8 Artifact Publishing and Downloading**

Publishing means uploading packages to a feed.

Downloading means retrieving packages for application builds.

Example workflow:

```
Developer
    |
    v
Build Application
    |
    v
Generate Package
    |
    v
Publish to Azure Artifacts
    |
    v
Another Application
    |
    v
Download Dependency
```

### **Interview questions**

**Q1. What is Azure Artifacts?**

Azure Artifacts is a package management service that allows teams to host, share and consume packages such as Maven, npm, NuGet and Python packages.

**Q2. What is a package feed?**

A feed is a repository that stores packages and makes them available to authorized users and pipelines.

**Q3. What is semantic versioning?**

Semantic versioning follows MAJOR.MINOR.PATCH to communicate breaking changes, new features and bug fixes.

**Q4. What is the difference between an artifact and a package?**

An artifact is a general build output, while a package is a structured and versioned distributable component such as a Maven or npm package.

# **7. Azure Test Plans**

## **7.1 What is Azure Test Plans?**

Azure Test Plans is a testing management service used to organize, execute and track manual and exploratory testing activities.

It helps QA teams verify application functionality and identify defects.

## **7.2 Manual Testing**

Manual testing involves testing an application without fully automated execution.

Example:

A QA engineer manually tests a banking login application.

Test steps:

1. Open login page.
2. Enter username.
3. Enter password.
4. Click Login.
5. Verify successful authentication.

Expected result: User should be redirected to the dashboard.

## **7.3 Test Cases**

A test case describes the steps required to validate a specific functionality.

Example:

| Field           | Value                   |
| --------------- | ----------------------- |
| Test Case       | TC001                   |
| Scenario        | Valid Login             |
| Input           | Valid username/password |
| Expected Result | Login successful        |
| Actual Result   | Login successful        |
| Status          | Passed                  |

## **7.4 Test Suites**

A test suite is a collection of related test cases.

Types:

- Static Test Suite: Manually selected test cases.
- Requirement-based Test Suite: Test cases linked to requirements.
- Query-based Test Suite: Test cases selected using queries.

Example:

```
Login Test Suite
    |
    ├── Valid Login
    ├── Invalid Login
    ├── Password Reset
    └── Account Lock
```

## **7.5 Test Runs**

A test run represents the execution of test cases.

Test results may include:

- Passed.
- Failed.
- Blocked.
- Not Applicable.

A QA engineer can record execution details and link failures to bugs.

## **7.6 Exploratory Testing**

Exploratory testing is a testing approach where testers explore the application without strictly following predefined test cases.

Example:

A tester explores a payment application by trying different transaction amounts, invalid inputs, network interruptions and unexpected user actions.

The objective is to identify unexpected defects.

## **7.7 Automated Testing Integration**

Azure Test Plans can work with automated testing frameworks and Azure Pipelines.

Examples:

- JUnit.
- TestNG.
- Selenium.
- Playwright.
- NUnit.

Example Maven command:

```
mvn clean test
```

JUnit results can be published through Azure Pipelines:

```
- task: PublishTestResults@2
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    failTaskOnFailedTests: true
```

### **Interview questions**

**Q1. What is Azure Test Plans?**

Azure Test Plans is a service used to manage manual testing, exploratory testing, test cases, test suites and test execution.

**Q2. What is a test suite?**

A test suite is a collection of related test cases organized around a feature or requirement.

**Q3. What is exploratory testing?**

Exploratory testing involves testing an application without strictly predefined test cases to discover unexpected defects.

**Q4. Can Azure Pipelines execute automated tests?**

Yes. Azure Pipelines can execute tests using frameworks such as JUnit, TestNG, Selenium and NUnit and publish test results.

# **8. Infrastructure as Code (IaC)**

Very high interview priority

## **8.1 What is Infrastructure as Code?**

Infrastructure as Code is the practice of provisioning and managing infrastructure using configuration files instead of manually creating resources.

We can create:

- Virtual machines.
- Networks.
- Storage.
- Databases.
- Kubernetes clusters.
- Load balancers.
- Security groups.

Benefits:

1. Automation.
2. Repeatability.
3. Version control.
4. Consistency.
5. Faster provisioning.
6. Reduced human errors.
7. Infrastructure documentation.

## **8.2 Terraform Integration**

Terraform is an Infrastructure as Code tool developed by HashiCorp.

It supports multiple cloud providers, including:

- AWS.
- Azure.
- Google Cloud.
- Kubernetes.

Terraform uses declarative configuration files written in HCL.

Example:

```
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "dev-resource-group"
  location = "East US"
}
```

This configuration creates an Azure Resource Group.

## **8.3 ARM Templates**

ARM stands for Azure Resource Manager.

ARM templates are JSON-based Infrastructure as Code templates used to deploy Azure resources.

Example use cases:

- Resource Groups.
- Virtual Machines.
- Storage Accounts.
- Virtual Networks.
- AKS.

## **8.4 Bicep**

Bicep is a declarative language used to define Azure infrastructure.

It provides a simpler syntax compared with ARM JSON templates.

Example:

```
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'mystorageaccount123'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

### **Terraform vs ARM vs Bicep**

| Terraform                   | ARM                     | Bicep                    |
| --------------------------- | ----------------------- | ------------------------ |
| HCL language                | JSON                    | Bicep language           |
| Multi-cloud                 | Azure-focused           | Azure-focused            |
| State management            | Azure Resource Manager  | Azure Resource Manager   |
| Large provider ecosystem    | Native Azure deployment | Native Azure deployment  |
| Popular for multi-cloud IaC | Native Azure IaC        | Simplified ARM authoring |

## **8.5 Infrastructure Provisioning Through Pipelines**

We can automate infrastructure deployment through Azure Pipelines.

Example workflow:

```
Developer Pushes Terraform Code
             |
             v
       Azure Repos
             |
             v
       Azure Pipeline
             |
             v
       Terraform Init
             |
             v
       Terraform Validate
             |
             v
       Terraform Plan
             |
             v
       Approval
             |
             v
       Terraform Apply
             |
             v
     Infrastructure Created
```

## **8.6 Terraform Plan and Apply**

Important Terraform commands:

```
terraform init
```

Initializes Terraform and downloads required providers.

```
terraform fmt
```

Formats configuration files.

```
terraform validate
```

Validates configuration syntax and internal consistency.

```
terraform plan
```

Shows proposed infrastructure changes.

```
terraform apply
```

Applies the planned infrastructure changes.

```
terraform destroy
```

Destroys managed infrastructure.

### **Terraform lifecycle**

```
Write Configuration
        |
        v
terraform init
        |
        v
terraform fmt
        |
        v
terraform validate
        |
        v
terraform plan
        |
        v
terraform apply
        |
        v
Infrastructure Created
```

## **8.7 Remote State Management**

Terraform state stores information about managed infrastructure.

By default, Terraform stores state locally in:

```
terraform.tfstate
```

For team environments, remote state is recommended.

Examples:

- Azure Storage Account.
- AWS S3 with appropriate state-locking configuration.
- Other supported remote backends.

Benefits:

- Centralized state.
- Team collaboration.
- State consistency.
- Better access control.
- Reduced risk of losing state.

For Azure, an Azure Storage Account can be used as a remote backend.

Example:

```
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-rg"
    storage_account_name = "tfstatestorage"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"
  }
}
```

## **8.8 Service Connections**

A service connection allows Azure Pipelines to authenticate with external services.

Examples:

- Azure Resource Manager.
- AWS.
- Kubernetes.
- Docker Registry.
- GitHub.

For Azure deployments, service connections commonly use workload identity federation, managed identities where supported, or service principals.

For AWS deployments, an AWS service connection can authenticate the pipeline with AWS.

Best practice: Prefer short-lived credentials and workload identity federation instead of long-lived access keys where supported.

### **Example Terraform pipeline**

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- script: terraform init
  displayName: Terraform Init

- script: terraform validate
  displayName: Terraform Validate

- script: terraform plan -out=tfplan
  displayName: Terraform Plan

- script: terraform apply -auto-approve tfplan
  displayName: Terraform Apply
```

Production caution

The above is a simplified example. In production, configure authenticated remote state, secure credentials, plan review, environment approvals and protected apply stages. Do not automatically apply infrastructure changes to production without appropriate controls.

### **Interview questions**

**Q1. What is Infrastructure as Code?**

IaC is a practice of managing infrastructure through configuration files instead of manual provisioning.

**Q2. What is Terraform?**

Terraform is a declarative Infrastructure as Code tool used to provision and manage resources across multiple cloud providers.

**Q3. What is Terraform state?**

Terraform state is a file or remote data structure that maintains the mapping between Terraform configuration and actual infrastructure resources.

**Q4. Why do we use remote state?**

Remote state provides centralized infrastructure state management and allows multiple team members to work collaboratively.

**Q5. What is the difference between Terraform plan and apply?**

Plan previews the infrastructure changes, while apply executes the changes.

**Q6. What is a service connection?**

A service connection securely connects Azure DevOps pipelines to external services such as Azure, AWS, Kubernetes and container registries.

# **9. Azure Cloud Integration**

## **9.1 What is Azure Cloud Integration?**

Azure Cloud Integration means connecting Azure DevOps pipelines with Azure cloud services to automate infrastructure provisioning, application deployment and monitoring.

## **9.2 Azure Resource Groups**

A Resource Group is a logical container used to organize and manage Azure resources.

Example:

```
Resource Group: Banking-RG
    |
    ├── Virtual Machine
    ├── Storage Account
    ├── Virtual Network
    ├── Key Vault
    └── Application Insights
```

Benefits:

- Resource organization.
- Access management.
- Lifecycle management.
- Cost tracking.
- Deployment management.

## **9.3 Azure Virtual Machines**

Azure Virtual Machines provide compute resources in the cloud.

They can host:

- Applications.
- Databases.
- Build agents.
- Web servers.
- Custom workloads.

Common VM operating systems:

- Ubuntu.
- RHEL.
- Windows Server.

Useful Azure CLI commands:

```
az vm list
```

```
az vm show --resource-group my-rg --name my-vm
```

```
az vm start --resource-group my-rg --name my-vm
```

```
az vm stop --resource-group my-rg --name my-vm
```

## **9.4 Azure Kubernetes Service (AKS)**

AKS is Microsoft's managed Kubernetes service.

It simplifies deploying and managing containerized applications.

Architecture:

```
Azure DevOps Pipeline
        |
        v
Docker Build
        |
        v
Azure Container Registry
        |
        v
AKS Cluster
        |
        ├── Node Pool
        │     ├── Node 1
        │     └── Node 2
        |
        └── Kubernetes Pods
              ├── Application
              └── Application
```

Important AKS concepts:

- Cluster.
- Node pool.
- Nodes.
- Pods.
- Deployments.
- Services.
- ConfigMaps.
- Secrets.
- Ingress.
- Horizontal Pod Autoscaler.

## **9.5 Azure Container Registry (ACR)**

ACR is a managed container registry service used to store Docker and OCI images.

Example:

```
az acr login --name myregistry
```

Build and push:

```
docker build -t myregistry.azurecr.io/banking-app:v1 .
```

```
docker push myregistry.azurecr.io/banking-app:v1
```

ACR stores container images and makes them available for deployment to AKS and other container platforms.

## **9.6 Azure App Services**

Azure App Service is a managed platform for hosting web applications and APIs.

It supports:

- .NET.
- Java.
- Node.js.
- Python.
- PHP.
- Containerized applications.

Advantages:

- Managed hosting.
- Deployment slots.
- Autoscaling.
- SSL support.
- Monitoring integration.

Example:

Deploying a Spring Boot application to Azure App Service.

## **9.7 Azure Storage**

Azure Storage provides cloud storage services.

Major services:

| Service       | Purpose                 |
| ------------- | ----------------------- |
| Blob Storage  | Object storage          |
| File Storage  | Managed file shares     |
| Queue Storage | Message queues          |
| Table Storage | NoSQL key-value storage |
| Disk Storage  | VM disks                |

Example: Storing application logs, backups and static files in Blob Storage.

## **9.8 Azure Key Vault**

Azure Key Vault securely stores sensitive information.

Examples:

- Passwords.
- API keys.
- Certificates.
- Database credentials.
- Encryption keys.

Benefits:

- Centralized secret management.
- Access control.
- Secret rotation.
- Audit logging.
- Integration with Azure services.

Azure DevOps can retrieve secrets from Key Vault through an authorized service connection and linked variable group or pipeline task.

## **9.9 Azure Monitor**

Azure Monitor is Microsoft's monitoring platform for collecting and analyzing telemetry.

It monitors:

- Infrastructure.
- Virtual machines.
- Applications.
- Containers.
- Network performance.
- Resource utilization.

It supports metrics, logs, alerts and dashboards.

## **9.10 Application Insights**

Application Insights is an application performance monitoring feature within Azure Monitor.

It tracks:

- Application requests.
- Response time.
- Exceptions.
- Dependencies.
- Failures.
- Availability.
- Application performance.

Example:

If an API response time increases from 200 ms to 5 seconds, Application Insights can help identify slow dependencies and failing requests.

## **9.11 Log Analytics**

Azure Log Analytics is used to query and analyze log data stored in a Log Analytics workspace.

It uses Kusto Query Language (KQL).

Example:

```
AzureActivity
| where TimeGenerated > ago(24h)
| summarize count() by OperationNameValue
```

This query counts Azure activity operations over the previous 24 hours.

Example to find errors:

```
AppExceptions
| where TimeGenerated > ago(1h)
| project TimeGenerated, ExceptionType, ProblemId
| order by TimeGenerated desc
```

## **9.12 Azure CLI**

Azure CLI is a command-line tool used to manage Azure resources.

Login:

```
az login
```

List subscriptions:

```
az account list
```

Select subscription:

```
az account set --subscription "SUBSCRIPTION_ID"
```

List resource groups:

```
az group list
```

Create resource group:

```
az group create \
  --name dev-rg \
  --location eastus
```

## **9.13 Azure PowerShell**

Azure PowerShell is used to manage Azure resources through PowerShell cmdlets.

Login:

```
Connect-AzAccount
```

List resource groups:

```
Get-AzResourceGroup
```

Create resource group:

```
New-AzResourceGroup -Name dev-rg -Location eastus
```

### **Azure CLI vs Azure PowerShell**

| Azure CLI                 | Azure PowerShell               |
| ------------------------- | ------------------------------ |
| Cross-platform CLI        | PowerShell module              |
| Uses `az` commands        | Uses PowerShell cmdlets        |
| Bash-friendly             | PowerShell scripting           |
| Good for shell automation | Good for PowerShell automation |

### **Interview questions**

**Q1. What is a Resource Group?**

A Resource Group is a logical container used to organize and manage related Azure resources.

**Q2. What is AKS?**

AKS is a managed Kubernetes service used to deploy, scale and manage containerized applications in Azure.

**Q3. What is ACR?**

Azure Container Registry is a managed service for storing and distributing container images.

**Q4. What is Azure Key Vault?**

Azure Key Vault is a service used to securely store secrets, keys and certificates.

**Q5. What is the difference between Azure Monitor and Application Insights?**

Azure Monitor provides broad monitoring for Azure resources and applications. Application Insights focuses on application performance monitoring and telemetry.

**Q6. What is Log Analytics?**

Log Analytics is a service for querying and analyzing log data using KQL.

# **10. Docker and Kubernetes Integration**

Very high interview priority

## **10.1 Docker Image Creation**

Docker is a containerization platform used to package applications and dependencies into portable images.

Important concepts:

- Dockerfile.
- Docker Image.
- Docker Container.
- Docker Registry.
- Docker Volume.
- Docker Network.

Example Dockerfile for Java application:

```
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build image:

```
docker build -t banking-app:v1 .
```

Run container:

```
docker run -d -p 8080:8080 banking-app:v1
```

List containers:

```
docker ps
```

## **10.2 Push Images to ACR**

Login:

```
az acr login --name myregistry
```

Tag image:

```
docker tag banking-app:v1 \
myregistry.azurecr.io/banking-app:v1
```

Push:

```
docker push myregistry.azurecr.io/banking-app:v1
```

Verify:

```
az acr repository list --name myregistry
```

## **10.3 Kubernetes Manifests**

Kubernetes manifests define the desired state of Kubernetes resources.

They are generally written in YAML.

Common Kubernetes objects:

- Deployment.
- Service.
- ConfigMap.
- Secret.
- Ingress.
- Namespace.
- PersistentVolume.
- PersistentVolumeClaim.
- Job.
- CronJob.

Example Deployment:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: banking-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: banking-app

  template:
    metadata:
      labels:
        app: banking-app

    spec:
      containers:
      - name: banking-app
        image: myregistry.azurecr.io/banking-app:v1

        ports:
        - containerPort: 8080
```

Apply:

```
kubectl apply -f deployment.yaml
```

Check pods:

```
kubectl get pods
```

Check deployment:

```
kubectl get deployments
```

## **10.4 Helm Charts**

Helm is a Kubernetes package manager.

It simplifies deployment and management of Kubernetes applications.

A Helm chart commonly contains:

```
banking-chart/
    |
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
          ├── deployment.yaml
          ├── service.yaml
          └── ingress.yaml
```

**Chart.yaml**

Contains chart metadata.

**values.yaml**

Contains configurable deployment values.

Example:

```
replicaCount: 2

image:
  repository: myregistry.azurecr.io/banking-app
  tag: v1

service:
  port: 80
```

Install:

```
helm install banking-release ./banking-chart
```

Upgrade:

```
helm upgrade banking-release ./banking-chart
```

Rollback:

```
helm rollback banking-release 1
```

## **10.5 AKS Deployment**

Deployment workflow:

```
Azure Repos
    |
    v
Azure Pipeline
    |
    v
Maven Build
    |
    v
Docker Build
    |
    v
Push Image to ACR
    |
    v
Connect to AKS
    |
    v
Helm Deployment
    |
    v
Application Running
```

A pipeline can authenticate to AKS through an authorized Kubernetes or Azure Resource Manager service connection, depending on the configuration.

## **10.6 Kubernetes Service Connections**

A Kubernetes service connection allows Azure Pipelines to authenticate with a Kubernetes cluster.

It can be used for:

- Deployments.
- Updating manifests.
- Helm deployments.
- Managing Kubernetes resources.

Security best practice:

Use restricted Kubernetes permissions rather than giving the pipeline unrestricted cluster-admin access.

## **10.7 Rolling Deployments**

A rolling deployment gradually replaces old application pods with new ones.

Example:

```
Old Version: 3 Pods

Pod 1 → v1
Pod 2 → v1
Pod 3 → v1

Rolling Update:

Pod 1 → v2
Pod 2 → v2
Pod 3 → v2
```

Kubernetes updates pods gradually according to the deployment strategy.

Example:

```
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

This configuration permits one extra pod during updates and prevents planned unavailability of existing replicas during the rollout, assuming the application and cluster can support the additional capacity.

## **10.8 Rollback Strategies**

Rollback means reverting to a previously working application version.

Check rollout history:

```
kubectl rollout history deployment banking-app
```

Rollback:

```
kubectl rollout undo deployment banking-app
```

Check rollout status:

```
kubectl rollout status deployment banking-app
```

Helm rollback:

```
helm rollback banking-release 1
```

### **Interview questions**

**Q1. What is Docker?**

Docker is a containerization platform used to package applications and dependencies into portable containers.

**Q2. What is the difference between a Docker image and a container?**

An image is a read-only template used to create containers. A container is a running or stopped instance of an image.

**Q3. What is ACR?**

ACR is a container registry used to store and distribute container images.

**Q4. What is Helm?**

Helm is a Kubernetes package manager used to define, install, upgrade and manage Kubernetes applications.

**Q5. What is a Kubernetes Deployment?**

A Deployment manages application pods and ensures the desired number of replicas are running.

**Q6. What is a rolling deployment?**

A rolling deployment gradually replaces old application instances with new ones without requiring a complete application shutdown.

**Q7. How do you rollback a failed Kubernetes deployment?**

I check rollout history and use `kubectl rollout undo deployment deployment-name` to return to a previous ReplicaSet.

**Q8. What happens if a new pod fails during deployment?**

Kubernetes may fail to complete the rollout. I check pod status, events, logs, readiness probes and image availability, then fix the issue or roll back.

# **11. Security and Best Practices**

High interview priority

## **11.1 Service Connections**

A service connection provides authentication between Azure DevOps and external services.

Examples:

- Azure Resource Manager.
- AWS.
- Kubernetes.
- Docker Registry.
- GitHub.

Use cases:

- Deploy application to AKS.
- Push Docker images to ACR.
- Provision Azure infrastructure.
- Deploy resources to AWS.

Best practices:

- Use least privilege.
- Prefer workload identity federation.
- Avoid hardcoded credentials.
- Restrict access to service connections.
- Audit service connection usage.

## **11.2 Managed Identities**

Managed Identity is an Azure identity feature that allows services to authenticate with other Azure services without storing credentials in application code.

Types:

**System-assigned managed identity**

- Created for a particular Azure resource.
- Lifecycle tied to that resource.
- Deleted when the resource is deleted.

**User-assigned managed identity**

- Created independently.
- Can be assigned to multiple Azure resources.
- Has an independent lifecycle.

Example:

An Azure VM accesses Azure Key Vault using its managed identity.

The VM does not need a hardcoded password or client secret.

## **11.3 Azure Key Vault Integration**

Key Vault securely stores sensitive values.

Example:

```
Azure Pipeline
      |
      v
Service Connection
      |
      v
Azure Key Vault
      |
      v
Retrieve Database Password
      |
      v
Application Deployment
```

A pipeline can use a Key Vault-linked variable group.

Best practices:

- Never store passwords in YAML.
- Restrict secret access.
- Enable auditing.
- Rotate credentials.
- Avoid printing secret values.

## **11.4 Secret Management**

Secrets include:

- Database passwords.
- API tokens.
- SSH private keys.
- Access keys.
- Certificates.

Never store secrets in:

- Git repositories.
- Dockerfiles.
- Plain-text configuration files.
- Public logs.
- Application source code.

Use:

- Azure Key Vault.
- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- Secure pipeline variables.

## **11.5 Secure Pipeline Variables**

Azure DevOps supports secret variables.

Example:

```
variables:
- name: databasePassword
  value: $(DB_PASSWORD)
```

The actual secret should be configured securely through the pipeline UI, variable group or Key Vault integration.

Avoid:

```
variables:
  password: MyPassword123
```

This is insecure because the password is exposed in source-controlled YAML.

## **11.6 RBAC**

RBAC stands for Role-Based Access Control.

It manages access according to roles and permissions.

Azure built-in roles:

- Owner.
- Contributor.
- Reader.
- User Access Administrator.

Example:

A developer may receive Contributor access to a development resource group, while production access is restricted.

**Principle of least privilege:** Users should receive only the permissions required to perform their work.

## **11.7 Branch Protection**

Branch protection prevents unauthorized or unsafe changes.

Examples:

- Mandatory PR.
- Minimum reviewer count.
- Successful build validation.
- Comment resolution.
- Restricted direct pushes.
- Restricted force pushes.

## **11.8 Pipeline Permissions**

Pipeline permissions control who can:

- Create pipelines.
- Edit pipelines.
- Run pipelines.
- Access variable groups.
- Use service connections.
- Access secure files.
- Deploy to protected environments.

Important: A pipeline should not automatically receive permission to every service connection or secret in the organization.

## **11.9 SonarQube Integration**

SonarQube is a code quality and security analysis tool.

It identifies:

- Bugs.
- Vulnerabilities.
- Code smells.
- Duplicated code.
- Maintainability issues.
- Test coverage information.

Integration workflow:

```
Developer Pushes Code
        |
        v
Azure Pipeline
        |
        v
Maven Build
        |
        v
SonarQube Analysis
        |
        v
Quality Gate
        |
        v
Build Pass / Fail
```

Example Maven command:

```
mvn clean verify sonar:sonar \
-Dsonar.projectKey=banking-app
```

A quality gate determines whether the project meets defined quality criteria.

Examples:

- No new blocker issues.
- Minimum coverage.
- No critical vulnerabilities.
- Acceptable duplication.

The actual conditions depend on the configured quality gate.

## **11.10 Trivy Image Scanning**

Trivy is an open-source vulnerability scanner.

It scans:

- Container images.
- Filesystems.
- Git repositories.
- Infrastructure as Code.
- Kubernetes configurations.

Example:

```
trivy image banking-app:v1
```

Scan for high and critical vulnerabilities:

```
trivy image \
--severity HIGH,CRITICAL \
banking-app:v1
```

CI/CD integration:

```
Build Docker Image
       |
       v
Trivy Scan
       |
       v
Check Vulnerabilities
       |
       v
Pass or Fail Pipeline
       |
       v
Push to Registry
```

### **Interview questions**

**Q1. What is a service connection?**

A service connection securely connects Azure Pipelines to external systems such as Azure, AWS, Docker registries and Kubernetes clusters.

**Q2. What is a managed identity?**

A managed identity provides an automatically managed identity for Azure resources to authenticate with supported services without storing credentials in code.

**Q3. What is RBAC?**

RBAC is a permission management approach that assigns access based on predefined roles.

**Q4. How do you secure secrets in Azure DevOps?**

I use Azure Key Vault, secret variables, restricted variable groups and secure service connections. I avoid hardcoding credentials and prevent secrets from appearing in pipeline logs.

**Q5. What is SonarQube?**

SonarQube is a code quality and security analysis tool used to detect bugs, vulnerabilities and code smells.

**Q6. What is Trivy?**

Trivy is a vulnerability scanner used to scan container images, filesystems, IaC and other software artifacts.

**Q7. What is the difference between SonarQube and Trivy?**

SonarQube focuses on source code quality and security analysis, while Trivy primarily scans dependencies, container images, filesystems and infrastructure configurations for security risks.

# **12. Monitoring and Troubleshooting**

Very high interview priority

## **12.1 Pipeline Logs**

Pipeline logs provide execution details for every stage, job and step.

They help identify:

- Build failures.
- Compilation errors.
- Test failures.
- Authentication errors.
- Deployment failures.
- Network issues.
- Agent problems.

Example:

```
Starting: Maven Build

[INFO] Scanning for projects...
[INFO] Compiling source code...

[ERROR] Compilation failure

BUILD FAILURE
```

The engineer needs to identify the root cause from the failed task logs.

## **12.2 Failed Pipeline Troubleshooting**

Common pipeline failures:

| Problem                | Possible cause       | Solution                            |
| ---------------------- | -------------------- | ----------------------------------- |
| Pipeline not triggered | Incorrect trigger    | Verify branch and path filters      |
| Agent unavailable      | Agent offline        | Check agent status                  |
| Maven build failure    | Compilation error    | Inspect Maven logs                  |
| Docker build failure   | Dockerfile issue     | Validate Dockerfile                 |
| Registry push failure  | Authentication issue | Verify registry connection          |
| Deployment failure     | Cluster connectivity | Check service connection            |
| Test failure           | Application defect   | Review test reports                 |
| Permission denied      | Missing permissions  | Check RBAC and pipeline permissions |

### **Troubleshooting approach**

1. Identify the failed stage.
2. Open the failed job.
3. Inspect the failed task.
4. Read the complete error message.
5. Identify whether the issue is code, configuration, infrastructure or permissions.
6. Reproduce the issue if required.
7. Apply the fix.
8. Rerun the pipeline.
9. Verify successful deployment.

## **12.3 Build Failures**

Common build failures:

**Maven dependency failure**

```
Could not resolve dependencies
```

Possible causes:

- Repository unavailable.
- Incorrect dependency version.
- Network issue.
- Authentication failure.

Solution:

```
mvn clean install -U
```

Check Maven settings and repository availability.

**Java version mismatch**

```
Unsupported class file major version
```

Possible cause: Incompatible JDK version.

Solution:

```
java -version
mvn -version
```

Configure the correct JDK.

**Docker build failure**

Possible causes:

- Invalid Dockerfile.
- Missing files.
- Incorrect build context.
- Base image unavailable.

Solution:

```
docker build -t app:v1 .
```

Inspect the failing build step.

## **12.4 Deployment Failures**

Common deployment issues:

- Incorrect image tag.
- Image pull failure.
- Kubernetes pod crash.
- Incorrect environment variables.
- Missing secrets.
- Resource limits.
- Service configuration errors.
- Network connectivity issues.

Useful commands:

```
kubectl get pods
```

```
kubectl describe pod POD_NAME
```

```
kubectl logs POD_NAME
```

```
kubectl get events --sort-by=.metadata.creationTimestamp
```

```
kubectl rollout status deployment APP_NAME
```

For a pod that repeatedly restarts, check:

- Container logs.
- Previous container logs.
- Events.
- Liveness probes.
- Readiness probes.
- Resource limits.
- Configuration and secrets.

## **12.5 Azure Monitor**

Azure Monitor provides a centralized monitoring solution for Azure infrastructure and applications.

It collects:

- Metrics.
- Logs.
- Traces.
- Activity data.

Example monitoring:

- VM CPU utilization.
- Memory usage where guest monitoring is configured.
- Storage performance.
- Network traffic.
- Application failures.

## **12.6 Application Insights**

Application Insights monitors application behavior.

It helps troubleshoot:

- Slow API responses.
- Failed requests.
- Exceptions.
- Dependency failures.
- Availability issues.

Example scenario:

A banking application API is taking 10 seconds to respond.

Using Application Insights:

1. Open application performance monitoring.
2. Identify slow requests.
3. Check dependency calls.
4. Inspect exceptions.
5. Identify the bottleneck.
6. Fix the application or dependency issue.
7. Verify response time after deployment.

## **12.7 Log Analytics**

Log Analytics is used to analyze logs with KQL.

Example:

Find recent Azure activity:

```
AzureActivity
| where TimeGenerated > ago(1h)
| order by TimeGenerated desc
```

Find application exceptions:

```
AppExceptions
| where TimeGenerated > ago(24h)
| project TimeGenerated, ExceptionType, ProblemId
```

Find failed requests:

```
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs
```

## **12.8 Notifications and Alerts**

Alerts notify engineers when specific conditions occur.

Examples:

- CPU usage exceeds 80%.
- Application returns repeated HTTP 500 errors.
- VM becomes unavailable.
- Kubernetes pods enter CrashLoopBackOff.
- Pipeline fails.
- API response time increases.

Azure Monitor supports:

- Metric alerts.
- Log search alerts.
- Activity log alerts.
- Service Health alerts.

Notifications can be sent through:

- Email.
- SMS.
- Webhooks.
- Action Groups.
- Integrated incident management tools.

### **Example alert workflow**

```
Application
     |
     v
Azure Monitor
     |
     v
Alert Condition
     |
     v
Action Group
     |
     v
Email / SMS / Webhook
     |
     v
DevOps Engineer
     |
     v
Troubleshooting
```

### **Interview questions**

**Q1. How do you troubleshoot a failed Azure Pipeline?**

I first identify the failed stage and job, inspect the task logs, check the error message and determine whether the issue is related to source code, dependencies, agents, authentication or infrastructure. After fixing the root cause, I rerun the pipeline and verify the result.

**Q2. What is Azure Monitor?**

Azure Monitor is Microsoft's monitoring service for collecting, analyzing and acting on telemetry from Azure resources and applications.

**Q3. What is Application Insights?**

Application Insights is an application performance monitoring service used to monitor requests, dependencies, exceptions and application response times.

**Q4. What is Log Analytics?**

Log Analytics is a tool for querying and analyzing log data using KQL.

**Q5. What is an alert in Azure Monitor?**

An alert is a notification generated when a configured metric, log query or activity condition is satisfied.

**Q6. How do you troubleshoot a slow application?**

I check application response times, failed requests, dependency calls, exceptions, CPU and memory utilization, database performance and network connectivity to identify the bottleneck.

# **13. Practical End-to-End Projects**

These three projects are especially important because interviewers often ask you to explain your practical CI/CD experience.

## **Project 1: Java Application CI/CD**

[Implementing Security on Azure DevOps Pipelines | by DevOps Diva/o | Medium](https://images.openai.com/static-rsc-4/VZvR92RMk46FAMt8R7SYJpVXJIyr9V2tcGx3GpIuLapR1tDeSnKVkoJ8N0KHglm_zQ1dX8LpV40hHgADxHN3udO_3Cg-rjJOoRUJh8gF-K97Grm3hZSzq1kWDsTMNUajJuNPeJ7--gageAvWGlxoe_Qxrm8esLREDJyLDkk1TGg?purpose=inline)

[medium.com](https://medium.com/%40DevOps-Diva.o/implementing-security-on-azure-devops-pipelines-a653da4862a9?utm_source=chatgpt.com)

**Objective:** Automate Java application build, testing, code analysis and Docker image creation.

### **Architecture**

```
Developer
    |
    v
Azure Repos
    |
    v
Azure Pipeline
    |
    v
Maven Build
    |
    v
Unit Testing
    |
    v
SonarQube
    |
    v
Docker Build
    |
    v
Trivy Scan
    |
    v
Push Image to ACR
```

### **Implementation steps**

1. Create an Azure DevOps organization.
2. Create a project.
3. Create Azure Repos repository.
4. Push Java application source code.
5. Create a Dockerfile.
6. Configure Azure Pipeline.
7. Configure Maven build.
8. Configure unit tests.
9. Integrate SonarQube.
10. Build Docker image.
11. Scan Docker image using Trivy.
12. Push image to ACR.

## **Project 2: Deploy Application to AKS**

[🚀 Building a Production-Grade CI/CD Pipeline on AKS Using Azure DevOps (End to End) | by Tinijmercy | Medium](https://images.openai.com/static-rsc-4/YIKeDlrf89hyR4h9mXDgvazShsEFfXqSQzOfotRuo2lMslPZCLKgZeSxNsREQMTFfmt0sCg_NC5m5BkkQhVtTa3uVIBioxVfiETVpVnGMIjOlQbCrrGcMhq6Mw4RS2SPkjjQxLMhg0iUyk3XgnEpWyVaFyw55yLox-g1bfBJe4Q?purpose=inline)

[medium.com](https://medium.com/%40tinijmercy2001/building-a-production-grade-ci-cd-pipeline-on-aks-using-azure-devops-end-to-end-3b7bf57df5ca?utm_source=chatgpt.com)

**Objective:** Deploy a containerized application to Kubernetes using Helm.

### **Architecture**

```
Azure Repos
     |
     v
Azure Pipeline
     |
     v
Docker Build
     |
     v
ACR
     |
     v
AKS Cluster
     |
     v
Helm Chart
     |
     v
Kubernetes Deployment
     |
     v
Application Pods
     |
     v
Kubernetes Service
```

### **Implementation steps**

1. Create AKS cluster.
2. Create ACR.
3. Configure ACR access for AKS.
4. Create Kubernetes manifests.
5. Create Helm chart.
6. Configure Azure DevOps service connection.
7. Build Docker image.
8. Push image to ACR.
9. Deploy using Helm.
10. Verify pods and services.
11. Configure rolling deployment.
12. Test rollback.

## **Project 3: Terraform Infrastructure Automation**

**Objective:** Automate cloud infrastructure provisioning using Terraform and Azure Pipelines.

### **Architecture**

```
Developer
    |
    v
Azure Repos
    |
    v
Azure Pipeline
    |
    v
Terraform Init
    |
    v
Terraform Validate
    |
    v
Terraform Plan
    |
    v
Approval
    |
    v
Terraform Apply
    |
    v
Azure Infrastructure
```

### **Implementation steps**

1. Create Terraform configuration files.
2. Configure Azure provider.
3. Configure remote state.
4. Create service connection.
5. Create YAML pipeline.
6. Execute Terraform init.
7. Execute Terraform validate.
8. Execute Terraform plan.
9. Review the proposed changes.
10. Approve deployment.
11. Execute Terraform apply.
12. Verify resources in Azure Portal.

# **14. Most Important Azure DevOps Interview Scenarios**

These are practical scenario-based questions that can be asked for a DevOps Engineer with 3+ years of experience.

## **Scenario 1: Pipeline is not triggering after code push.**

**Answer:**

I would check:

1. Whether the correct branch is configured in the trigger.
2. Whether path filters are excluding the modified files.
3. Whether the pipeline is enabled.
4. Whether the repository integration is correct.
5. Whether the user has permission to queue the pipeline.

## **Scenario 2: Pipeline is stuck in queued status.**

**Answer:**

I would check agent availability, agent pool configuration, agent demands and parallel-job capacity. If a self-hosted agent is offline, I would restart the agent service and verify connectivity.

## **Scenario 3: Maven build succeeds locally but fails in Azure Pipeline.**

**Answer:**

I would compare local and pipeline environments, especially Java version, Maven version, environment variables, dependency repositories and network access. I would also inspect the detailed Maven logs.

## **Scenario 4: Docker image is created but cannot be pushed to ACR.**

**Answer:**

I would verify:

1. Registry URL.
2. Image tag.
3. Docker authentication.
4. Service connection permissions.
5. ACR authorization configuration.
6. Network connectivity.

## **Scenario 5: Kubernetes deployment fails.**

**Answer:**

I would execute:

```
kubectl get pods
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl get events
```

I would check image availability, configuration, secrets, probes, resource limits and cluster connectivity.

## **Scenario 6: How do you deploy to multiple environments?**

**Answer:**

I use separate deployment stages for Dev, QA, UAT and Production. Each stage uses environment-specific variables and configurations. I configure approvals and checks before production deployment.

## **Scenario 7: How do you prevent developers from directly pushing to main?**

**Answer:**

I configure branch policies that require Pull Requests, mandatory reviewers, build validation and comment resolution. I restrict direct push permissions.

## **Scenario 8: How do you manage secrets in CI/CD?**

**Answer:**

I use Azure Key Vault and secure pipeline variables. I configure restricted service connections and follow least-privilege access. I never hardcode credentials in YAML or source code.

## **Scenario 9: How do you rollback an application deployment?**

**Answer:**

For Kubernetes deployments, I check rollout history and use `kubectl rollout undo`. For Helm deployments, I use `helm rollback`. I then verify pod health and application availability.

## **Scenario 10: How do you reduce pipeline execution time?**

**Answer:**

I use dependency caching, parallel jobs, optimized Docker builds, reusable templates, appropriate agent selection and avoid unnecessary pipeline steps.

# **15. Important Differences – Quick Interview Revision**

| Concepts                      | Key difference                                                             |
| ----------------------------- | -------------------------------------------------------------------------- |
| Azure DevOps vs GitHub        | Complete DevOps platform vs developer collaboration platform               |
| Azure Repos vs Git            | Repository hosting service vs version control system                       |
| CI vs CD                      | Integration and testing vs delivery/deployment                             |
| YAML vs Classic               | Pipeline as Code vs UI configuration                                       |
| Stage vs Job                  | Logical pipeline phase vs executable work unit                             |
| Job vs Step                   | Collection of steps vs individual operation                                |
| Variable vs Parameter         | Runtime/configuration value vs pipeline input/template control             |
| Hosted vs Self-hosted agent   | Microsoft-managed vs organization-managed                                  |
| Artifact vs Package           | General build output vs versioned dependency/distribution                  |
| Terraform vs ARM              | Multi-cloud IaC vs Azure-native deployment templates                       |
| ARM vs Bicep                  | JSON templates vs simplified declarative language                          |
| Azure Monitor vs App Insights | Broad monitoring vs application performance monitoring                     |
| Merge vs Rebase               | Combines branch histories vs replays commits                               |
| Docker Image vs Container     | Template vs instance                                                       |
| Deployment vs Service         | Manages pods vs provides network access to pods                            |
| ConfigMap vs Secret           | Non-sensitive configuration vs sensitive configuration                     |
| Rolling vs Recreate           | Gradual replacement vs termination and recreation                          |
| SonarQube vs Trivy            | Code quality/security analysis vs vulnerability and configuration scanning |

# **16. Final Interview Preparation Checklist**

Use this checklist to track your preparation.

**Your preparation progress**

# **0%**

0 of 72 topics completed

**1. Azure DevOps Fundamentals**

Azure DevOps architecture and components

Services vs Server

Organization, Projects and Teams

Agile, Scrum and Kanban

**2. Azure Boards**

Work Items and hierarchy

Bug tracking

Sprint planning and backlogs

Queries, dashboards and boards

**3. Azure Repos**

Git fundamentals and commands

Branching strategies

Pull Requests and code reviews

Merge conflicts

Branch policies

Merge vs Rebase vs Squash

Git permissions

**4. Azure Pipelines**

CI/CD concepts

Build and release pipelines

YAML and Classic pipelines

Triggers and variables

Variable groups and parameters

Templates

Stages, Jobs, Steps and Tasks

Conditions and approvals

Artifacts and caching

**5. Pipeline Agents**

Microsoft-hosted and self-hosted agents

Agent pools and configuration

Capabilities and demands

Parallel jobs

Troubleshooting agents

**6. Azure Artifacts**

Package feeds

Maven, npm, NuGet and Python

Package versioning

Publishing and downloading

**7. Azure Test Plans**

Manual testing and test cases

Test suites and test runs

Exploratory testing

Automated testing integration

**8. Infrastructure as Code**

Terraform integration

ARM templates and Bicep

Pipeline-based provisioning

Terraform init, plan and apply

Remote state

Service connections

**9. Azure Cloud Integration**

Resource Groups and VMs

AKS and ACR

App Services and Storage

Key Vault

Azure Monitor and Application Insights

Log Analytics and KQL

Azure CLI and PowerShell

**10. Docker and Kubernetes**

Docker image creation

Push images to ACR

Kubernetes manifests

Helm charts

AKS deployment

Kubernetes service connections

Rolling deployments and rollback

**11. Security**

Service connections and managed identities

Key Vault and secret management

Secure pipeline variables

RBAC and branch protection

Pipeline permissions

SonarQube and Trivy

**12. Monitoring and Troubleshooting**

Pipeline logs and failed pipelines

Build and deployment failures

Azure Monitor

Application Insights

Log Analytics

Notifications and alerts

**13. Practical Projects**

Java application CI/CD

Deploy application to AKS

Terraform infrastructure automation

Reset progress

# **17. Recommended Study Priority for AWS DevOps Interviews**

Although you should understand all the topics, prioritize them as follows:

| Priority | Topics                         | Importance |
| -------- | ------------------------------ | ---------- |
| 1        | Git and Azure Repos            | Very high  |
| 2        | CI/CD and YAML pipelines       | Very high  |
| 3        | Pipeline agents                | High       |
| 4        | Terraform and IaC              | Very high  |
| 5        | Docker and Kubernetes          | Very high  |
| 6        | Security and secrets           | High       |
| 7        | Monitoring and troubleshooting | Very high  |
| 8        | Azure cloud integration        | High       |
| 9        | Azure Artifacts                | Medium     |
| 10       | Azure Boards                   | Medium     |
| 11       | Azure Test Plans               | Medium     |
| 12       | Azure DevOps fundamentals      | High       |

**My recommendation:** Don't just memorize definitions. Be prepared to explain how you would implement each feature in a real project, what commands you would use, what could fail and how you would troubleshoot it.

For your AWS DevOps interviews, also practice translating the Azure concepts into AWS equivalents:

| Azure                    | AWS equivalent                                                             |
| ------------------------ | -------------------------------------------------------------------------- |
| Azure Repos              | CodeCommit (legacy service; no longer available to new customers) / GitHub |
| Azure Pipelines          | CodePipeline + CodeBuild / Jenkins / GitHub Actions                        |
| Azure Artifacts          | CodeArtifact                                                               |
| Azure Container Registry | Amazon ECR                                                                 |
| AKS                      | Amazon EKS                                                                 |
| Azure Key Vault          | AWS Secrets Manager / Systems Manager Parameter Store                      |
| Azure Monitor            | Amazon CloudWatch                                                          |
| Azure Resource Manager   | AWS CloudFormation                                                         |
| Azure RBAC               | AWS IAM                                                                    |
| Azure Blob Storage       | Amazon S3                                                                  |
| Application Insights     | CloudWatch Application Signals / AWS X-Ray                                 |

**Final interview tip:** Your strongest preparation will come from being able to explain one complete project from Git commit to CI pipeline, code quality, Docker image, container registry, Kubernetes deployment, Terraform provisioning, security and monitoring. That demonstrates practical DevOps understanding rather than just tool knowledge.
