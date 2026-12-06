# **Azure Pipelines – CI/CD: Complete Interview Preparation Notes**



High Priority

DevOps Interview Preparation



These notes cover all 17 Azure Pipelines topics from beginner to advanced level, with practical examples, YAML syntax, real-world DevOps scenarios, important differences, and interview questions.

The explanations are focused on an **AWS DevOps Engineer / Azure DevOps Engineer** interview perspective, so you can understand the concepts and explain how they work in actual projects.

# **1. What is CI/CD?**

## **1.1 What is CI/CD?**

CI/CD stands for:

- CI – Continuous Integration
- CD – Continuous Delivery
- CD – Continuous Deployment

CI/CD is a DevOps practice that automates the process of building, testing, packaging, and deploying application code.

The main objective is to deliver software faster, more reliably, and with fewer manual errors.

Traditionally, developers write code, manually build the application, test it, create deployment packages, and deploy it to servers.

With CI/CD, most of these activities are automated through pipelines.

## **1.2 Why do we need CI/CD?**

Consider a real-world scenario.

Suppose five developers are working on a Java application.

Without CI/CD:

1. Developers write code independently.
2. They manually merge code.
3. Someone manually builds the application.
4. The QA team tests it.
5. Developers fix issues.
6. The operations team manually deploys the application.
7. Deployment errors may occur because of manual mistakes.

With CI/CD:

1. Developers push code to Git.
2. The pipeline automatically triggers.
3. Source code is checked out.
4. Maven builds the application.
5. Unit tests are executed.
6. SonarQube performs code-quality analysis.
7. Docker image is created.
8. Image is pushed to a container registry.
9. The application is deployed to the target environment.
10. Automated validation is performed.

## **1.3 CI/CD architecture**

[Breaking the "Box" Myth: Why CI/CD is a Pipeline, Not a Single Tool](https://images.openai.com/static-rsc-4/aRFyY2bfmwYmE0S2q015wR-Dsn38IOu4epfo8RKyNjXUnrIAnno_WLi_SMU0HtmndMD9pE8_cCFDnV3yX9Kh89XdTx0eS31JkDynHVkU5GTeQtWknMq2ZG7FsLJ3lk_lA4n0OyRHngeIFA_YXsHBY15PKDICEAxsepHdacBZwAw?purpose=inline)

[cloudqubes.com](https://cloudqubes.com/blog/breaking-the-box-myth-why-ci-cd-is-a-pipeline-not-a-single-tool?utm_source=chatgpt.com)

A typical CI/CD flow:

```
Developer
    |
    v
Git Repository
(Azure Repos / GitHub)
    |
    v
CI Pipeline
    |
    +---- Source Checkout
    |
    +---- Compile / Build
    |
    +---- Unit Testing
    |
    +---- SonarQube Analysis
    |
    +---- Package Application
    |
    v
Build Artifact / Docker Image
    |
    v
Container Registry
(Azure ACR / AWS ECR)
    |
    v
CD Pipeline
    |
    +---- Deploy to DEV
    |
    +---- Deploy to QA
    |
    +---- Approval
    |
    +---- Deploy to PROD
    |
    v
Monitoring
(Prometheus / Grafana / CloudWatch)
```

## **1.4 Benefits of CI/CD**

1. Faster software delivery.
2. Reduced manual intervention.
3. Early detection of bugs.
4. Consistent deployment process.
5. Improved collaboration between development and operations teams.
6. Easy rollback and recovery.
7. Better code quality.
8. Reduced deployment failures.
9. Repeatable and auditable releases.

## **1.5 What is Azure Pipelines?**

Azure Pipelines is a CI/CD service provided by Microsoft Azure DevOps.

It helps automate:

- Building source code.
- Running automated tests.
- Performing code-quality checks.
- Publishing build artifacts.
- Creating and pushing Docker images.
- Deploying applications to cloud platforms and on-premises infrastructure.

It supports multiple programming languages and platforms, including:

- Java
- .NET
- Python
- Node.js
- Docker
- Kubernetes
- Azure
- AWS

**Interview answer:**

Azure Pipelines is a CI/CD service in Azure DevOps that automates application build, testing, packaging, and deployment. We can configure pipelines using YAML or the Classic UI. It supports multiple environments, approval mechanisms, parallel execution, and integrations with services such as GitHub, Azure Repos, Docker, and Kubernetes.

# **2. Continuous Integration (CI)**

## **2.1 What is Continuous Integration?**

Continuous Integration is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever developers commit or push code, an automated pipeline can trigger to:

1. Download the latest source code.
2. Compile the application.
3. Execute unit tests.
4. Perform code-quality analysis.
5. Identify compilation and testing failures.
6. Generate build outputs.

The objective is to identify integration problems as early as possible.

## **2.2 How does CI work?**

Example: A Java application using Maven.

```
Developer 1 ----\
                 \
Developer 2 ------> Git Repository
                 /        |
Developer 3 ----/         |
                           v
                     CI Pipeline
                           |
                      Checkout Code
                           |
                      Maven Build
                           |
                       Unit Tests
                           |
                      SonarQube
                           |
                    Package Application
                           |
                    Publish Artifact
```

## **2.3 Practical example**

Suppose you have a Java application.

Your developer makes a change to the application and pushes the code to the `develop` branch.

Azure Pipeline automatically executes:

```
trigger:
  branches:
    include:
      - develop

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - task: Maven@4
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
      mavenVersionOption: 'Default'

  - task: PublishBuildArtifacts@1
    inputs:
      PathtoPublish: 'target'
      ArtifactName: 'application'
      publishLocation: 'Container'
```

Here:

- `trigger` defines when the pipeline executes.
- `pool` defines which agent runs the pipeline.
- `checkout` downloads repository code.
- `Maven@4` executes the Maven build.
- `PublishBuildArtifacts@1` publishes the build output.

## **2.4 Advantages of CI**

- Detects bugs early.
- Reduces integration conflicts.
- Ensures code is buildable.
- Provides immediate feedback.
- Improves code quality.
- Makes development predictable.

## **2.5 Interview question: What happens if a CI pipeline fails?**

**Answer:**

When a CI pipeline fails, the development team checks the pipeline logs to identify the failure.

Common reasons include:

- Compilation errors.
- Unit test failures.
- Dependency issues.
- Incorrect configurations.
- Code-quality gate failures.
- Build agent issues.

After fixing the issue, the developer pushes the changes again, and the pipeline executes again.

# **3. Continuous Delivery**

## **3.1 What is Continuous Delivery?**

Continuous Delivery is a software development practice where every successfully validated code change is automatically prepared for release.

The application can be deployed to production whenever the business or release team decides.

However, production deployment generally requires manual approval or a deliberate release action.

### **Example**

```
Code Push
   |
   v
CI Pipeline
   |
   v
Build and Test
   |
   v
Create Artifact
   |
   v
Deploy to DEV
   |
   v
Deploy to QA
   |
   v
Manual Approval
   |
   v
Production Deployment
```

In Continuous Delivery, the application is always maintained in a deployable state.

## **3.2 Real-world example**

Suppose a company releases a banking application.

Whenever developers merge code into the main branch:

1. CI pipeline builds the application.
2. Unit and integration tests execute.
3. Docker image is generated.
4. Image is pushed to Amazon ECR.
5. Application is deployed to the development environment.
6. QA validation is performed.
7. Production deployment waits for approval.
8. The authorized person approves the release.
9. The application is deployed to production.

This is Continuous Delivery.

## **3.3 Important point**

Continuous Delivery does not mean that every successful code change must automatically go to production.

The application is ready for production, but the production release is controlled.

# **4. Continuous Deployment**

## **4.1 What is Continuous Deployment?**

Continuous Deployment is an advanced CI/CD practice where every code change that successfully passes the required automated checks is automatically deployed to production.

There is no routine manual production approval step.

### **Workflow**

```
Developer Pushes Code
        |
        v
    CI Pipeline
        |
        v
    Build Code
        |
        v
    Unit Tests
        |
        v
  Integration Tests
        |
        v
   Security Scanning
        |
        v
   Create Artifact
        |
        v
   Deploy to DEV
        |
        v
   Automated QA Tests
        |
        v
   Deploy to PROD
```

## **4.2 Real-world example**

Suppose an e-commerce application has an automated deployment process.

A developer fixes a product search issue and pushes the code.

The pipeline:

1. Builds the application.
2. Runs unit tests.
3. Performs security scanning.
4. Builds a Docker image.
5. Pushes it to ECR.
6. Deploys it to Kubernetes.
7. Performs automated smoke tests.
8. Automatically promotes the validated release to production.

No routine manual production approval is required.

## **4.3 CI vs Continuous Delivery vs Continuous Deployment**

| Feature                    | CI                        | Continuous Delivery    | Continuous Deployment |
| -------------------------- | ------------------------- | ---------------------- | --------------------- |
| Code integration           | Automated                 | Automated              | Automated             |
| Build                      | Automated                 | Automated              | Automated             |
| Testing                    | Automated                 | Automated              | Automated             |
| Artifact creation          | Yes                       | Yes                    | Yes                   |
| Production deployment      | Not included in CI itself | Usually approval-based | Automated             |
| Manual production approval | Not applicable            | Usually required       | Not normally required |

**Important interview question: What is the difference between Continuous Delivery and Continuous Deployment?**

Answer:

In Continuous Delivery, code changes are automatically built, tested, and prepared for production, but production deployment generally requires manual approval.

In Continuous Deployment, every change that passes all required automated checks is automatically deployed to production without routine manual approval.

# **5. Build Pipelines**

## **5.1 What is a Build Pipeline?**

A build pipeline is an automated workflow that takes source code from a repository and converts it into a deployable package or artifact.

It is primarily associated with Continuous Integration.

A build pipeline performs activities such as:

1. Source code checkout.
2. Dependency installation.
3. Compilation.
4. Unit testing.
5. Code-quality analysis.
6. Security scanning.
7. Application packaging.
8. Artifact publishing.

## **5.2 Build pipeline architecture**

[CI/CD Pipeline using Azure DevOps — Azure Build pipeline using YAML | by SoumyaAmte | Medium](https://images.openai.com/static-rsc-4/boxWCHyOXRlVFaDBrwCDmWUy0VRcd0_BMwWGFnFHrhmlB8ZZTBxPKd_YWmkr1N4r7ONqHZH9u-veqM435U1mFwqaSTCUQa9ji5ftfnA8gx3V5K30vrtq-OE34e-J6cLxBFg8SAC4e8Xscdoq_7oKXMDgYZS3jgzqT5VhYPlyouU?purpose=inline)

[medium.com](https://medium.com/%40soumyaamte07/ci-cd-pipeline-using-azure-devops-10461af6ab61?utm_source=chatgpt.com)

Example: Java application with Maven.

```
Azure Repos
     |
     v
Source Checkout
     |
     v
Install Dependencies
     |
     v
Maven Clean
     |
     v
Maven Compile
     |
     v
Unit Testing
     |
     v
SonarQube Analysis
     |
     v
Package Application
     |
     v
Generate JAR / WAR
     |
     v
Publish Build Artifact
```

## **5.3 Example YAML build pipeline**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - task: Maven@4
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'

  - task: PublishBuildArtifacts@1
    inputs:
      PathtoPublish: 'target'
      ArtifactName: 'drop'
      publishLocation: 'Container'
```

## **5.4 What is a build artifact?**

A build artifact is the output generated by the build process.

Examples:

- JAR files.
- WAR files.
- ZIP files.
- Compiled binaries.
- Deployment packages.
- Test reports.
- Container images (stored in a container registry).

Example:

```
target/
   |
   |--- application.jar
   |
   |--- test-reports/
```

The generated artifact can be used by the release or deployment pipeline.

## **5.5 Why do we publish artifacts?**

Because we don't want to rebuild the application separately for every environment.

For example:

```
Build Once
    |
    v
application.jar
    |
    +---- DEV
    |
    +---- QA
    |
    +---- UAT
    |
    +---- PROD
```

The same tested application artifact is promoted across environments, while environment-specific configuration is supplied separately.

This improves consistency.

# **6. Release Pipelines**

## **6.1 What is a Release Pipeline?**

A release pipeline automates the deployment of an application to different environments.

It generally consumes an artifact produced by a build pipeline.

Typical environments:

- Development
- QA
- UAT
- Staging
- Production

## **6.2 Release pipeline workflow**

[Devops Pipeline Template](https://images.openai.com/static-rsc-4/V1RiA8hhfpZtpFk0kwPcLBI5KiTFy2uoSReLav66KkVUVGgHSllq5hz5RcvW85CjFxAL7pAU1C5pWfmejSqtono38IBSPN2IWeFrKYFseyQWGiiTjTkP-_NBU2YGoqJItkzX5w1zbUINJhCqzodpMQwvP_KjuJDcpdboJjqJ-Bc?purpose=inline)

[old.sermitsiaq.ag](https://old.sermitsiaq.ag/en/devops-pipeline-template.html?utm_source=chatgpt.com)

```
Build Pipeline
      |
      v
Build Artifact
      |
      v
Release Pipeline
      |
      v
DEV Deployment
      |
      v
QA Deployment
      |
      v
UAT Deployment
      |
      v
Manual Approval
      |
      v
PROD Deployment
```

## **6.3 Example real-world scenario**

Suppose you have an application named `payment-service`.

The build pipeline generates:

```
payment-service.jar
```

The release pipeline takes this artifact and deploys it to different environments.

DEV:

```
java -jar payment-service.jar
```

QA:

```
java -jar payment-service.jar
```

PROD:

```
java -jar payment-service.jar
```

The application binary can remain the same, but configuration such as database URLs, credentials, and environment properties differs.

## **6.4 Build pipeline vs Release pipeline**

| Build Pipeline                    | Release Pipeline                                      |
| --------------------------------- | ----------------------------------------------------- |
| Focuses on CI                     | Focuses on deployment                                 |
| Builds source code                | Deploys build output                                  |
| Runs unit tests                   | Runs deployment and validation steps                  |
| Generates artifacts               | Consumes artifacts                                    |
| Usually triggered by code changes | Triggered by artifact availability or release actions |
| Example: Maven build              | Example: Deploy to EKS                                |

**Interview answer:**

A build pipeline compiles, tests, and packages application code to generate an artifact. A release pipeline takes that artifact and deploys it across environments such as DEV, QA, UAT, and PROD. This separation helps us build once and promote the same artifact across environments.

Note: In modern Azure DevOps YAML pipelines, CI and CD can be defined together in a single multi-stage YAML pipeline. Classic Release pipelines are a separate UI-based deployment mechanism.

# **7. YAML Pipelines**

## **7.1 What is a YAML Pipeline?**

A YAML pipeline is a pipeline configuration written in YAML (YAML Ain't Markup Language).

Instead of creating pipelines manually using the Azure DevOps graphical interface, we define the entire pipeline as code.

The YAML file is generally stored in the source repository with the name:

```
azure-pipelines.yml
```

## **7.2 Advantages of YAML pipelines**

1. Pipeline as Code.
2. Version control.
3. Easy code reviews.
4. Reusability through templates.
5. Supports multiple stages and jobs.
6. Easy to replicate between projects.
7. Supports CI/CD in one file.
8. Easy collaboration between developers and DevOps engineers.

## **7.3 Basic YAML pipeline structure**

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
          - checkout: self

          - script: echo "Building Application"

          - script: echo "Running Unit Tests"
```

## **7.4 Important YAML keywords**

| Keyword      | Purpose                          |
| ------------ | -------------------------------- |
| `trigger`    | Defines CI triggers              |
| `pr`         | Defines pull request triggers    |
| `pool`       | Defines agent pool               |
| `stages`     | Defines pipeline stages          |
| `jobs`       | Defines jobs inside stages       |
| `steps`      | Defines execution steps          |
| `task`       | Executes a predefined Azure task |
| `script`     | Executes shell commands          |
| `variables`  | Defines pipeline variables       |
| `parameters` | Defines runtime parameters       |
| `condition`  | Controls execution               |
| `dependsOn`  | Defines dependencies             |
| `template`   | Reuses pipeline configuration    |

## **7.5 Complete practical YAML example**

```
trigger:
  branches:
    include:
      - main
      - develop

pool:
  vmImage: ubuntu-latest

variables:
  buildConfiguration: 'Release'

stages:

  - stage: Build
    displayName: Build Application

    jobs:
      - job: BuildJob

        steps:
          - checkout: self

          - script: |
              echo "Starting Maven Build"
              mvn clean package
            displayName: Maven Build

          - script: |
              echo "Build Completed"
            displayName: Build Status

  - stage: Deploy
    displayName: Deploy Application
    dependsOn: Build

    jobs:
      - job: DeployJob

        steps:
          - script: |
              echo "Deploying Application"
            displayName: Deployment
```

This is a simplified example. A real deployment pipeline would also download or consume the build artifact and use deployment tasks or scripts.

## **7.6 What is Pipeline as Code?**

Pipeline as Code means storing pipeline configuration in a version-controlled repository.

For example:

```
Java-Application/
    |
    |--- src/
    |
    |--- pom.xml
    |
    |--- Dockerfile
    |
    |--- azure-pipelines.yml
```

If someone changes the pipeline YAML, that change can be reviewed through a pull request like application code.

**Interview answer:**

YAML pipelines are used to define CI/CD workflows as code. We store the YAML file in the repository, which provides version control, reusability, reviewability, and consistency. We can define triggers, variables, stages, jobs, tasks, and deployment conditions in the YAML file.

# **8. Classic Pipelines**

## **8.1 What is a Classic Pipeline?**

A Classic Pipeline is a graphical user interface-based pipeline configuration available in Azure DevOps.

We create and configure pipelines using the Azure DevOps portal instead of writing YAML.

It provides a drag-and-drop or task-based configuration experience.

There are two commonly discussed Classic pipeline types:

1. Classic Build Pipeline.
2. Classic Release Pipeline.

## **8.2 Classic Build Pipeline**

Used for:

- Source code checkout.
- Build execution.
- Unit testing.
- Artifact generation.
- Artifact publishing.

Example:

```
Azure DevOps
     |
     v
Pipelines
     |
     v
New Pipeline
     |
     v
Classic Editor
     |
     v
Select Repository
     |
     v
Add Build Tasks
     |
     v
Save and Run
```

## **8.3 Classic Release Pipeline**

Used for deployment to multiple environments.

Example:

```
Artifacts
    |
    v
Release Pipeline
    |
    v
DEV Stage
    |
    v
QA Stage
    |
    v
UAT Stage
    |
    v
PROD Stage
```

You can configure approvals before deployment to production.

## **8.4 YAML vs Classic Pipelines**

| Feature                          | YAML Pipeline           | Classic Pipeline                           |
| -------------------------------- | ----------------------- | ------------------------------------------ |
| Configuration                    | Code-based              | GUI-based                                  |
| Configuration file               | YAML                    | Stored in Azure DevOps UI                  |
| Version control                  | Native Git versioning   | Not native YAML versioning                 |
| Code review                      | PR-based                | UI-based management                        |
| Reusability                      | Templates               | Task groups and shared tasks               |
| Learning curve                   | Requires YAML knowledge | Easier initially                           |
| Multi-stage pipeline             | Supported               | Build and Release are separate definitions |
| Modern pipeline-as-code approach | Yes                     | No                                         |

**Interview question: Which one do you prefer, YAML or Classic?**

Answer:

I prefer YAML pipelines because they support pipeline as code. We can maintain pipeline configurations in Git, review changes through pull requests, reuse templates, and manage CI/CD workflows more consistently. However, Classic pipelines are still useful in organizations that have existing UI-based pipeline configurations.

# **9. Pipeline Triggers**

## **9.1 What is a Pipeline Trigger?**

A pipeline trigger defines **when an Azure Pipeline should automatically execute**.

Instead of manually running the pipeline every time, we configure triggers based on specific events.

Azure Pipelines supports different types of triggers.

Important types:

1. CI triggers.
2. Pull Request (PR) triggers.
3. Scheduled triggers.
4. Pipeline completion triggers.
5. Repository resource triggers.

## **9.2 CI Trigger**

CI stands for Continuous Integration.

A CI trigger automatically starts a pipeline whenever code changes are pushed to specified branches.

Example:

```
trigger:
  branches:
    include:
      - main
      - develop
```

Explanation:

- Whenever a developer pushes code to `main`, the pipeline runs.
- Whenever a developer pushes code to `develop`, the pipeline runs.
- Changes to other branches do not trigger this pipeline.

### **Excluding branches**

```
trigger:
  branches:
    include:
      - main
      - develop
    exclude:
      - feature/*
```

This configuration excludes feature branches.

### **Path-based triggers**

Sometimes we want the pipeline to execute only when particular files or directories change.

```
trigger:
  paths:
    include:
      - src/*
      - pom.xml
    exclude:
      - README.md
```

This helps avoid unnecessary pipeline execution for documentation-only changes.

## **9.3 Pull Request Trigger**

A PR trigger executes validation when a developer creates or updates a pull request.

Example:

```
pr:
  branches:
    include:
      - main
      - develop
```

Scenario:

1. Developer creates a feature branch.
2. Developer modifies application code.
3. Developer creates a PR from feature to main.
4. PR validation pipeline executes.
5. Pipeline builds the application.
6. Unit tests execute.
7. If successful, the PR can satisfy the build-validation branch policy.

**Important:** For Azure Repos Git, YAML `pr` triggers are not used in the same way as GitHub PR triggers. PR validation is generally configured using branch policies and build validation. For GitHub, YAML PR triggers are supported.

## **9.4 Scheduled Trigger**

A scheduled trigger runs a pipeline at a specific time.

Example:

```
schedules:
  - cron: "0 2 * * *"
    displayName: Daily Nightly Build
    branches:
      include:
        - main
    always: true
```

Explanation:

- `cron` defines the schedule.
- `0 2 * * *` means 2:00 AM UTC every day.
- `branches` specifies the branch.
- `always: true` runs even when there are no changes since the previous successful scheduled run.

Remember that Azure Pipelines cron schedules use UTC.

## **9.5 Pipeline Completion Trigger**

Suppose you have two pipelines:

- Pipeline A: Build application.
- Pipeline B: Deploy application.

You want Pipeline B to start after Pipeline A completes successfully.

Example:

```
resources:
  pipelines:
    - pipeline: BuildPipeline
      source: Java-Build
      trigger: true
```

Here, `Java-Build` is the name of the source pipeline.

When the configured upstream pipeline completes, the downstream pipeline can trigger.

This is useful when CI and CD are maintained separately.

## **9.6 Trigger comparison**

| Trigger             | When it executes                          |
| ------------------- | ----------------------------------------- |
| CI                  | When code is pushed                       |
| PR                  | When a pull request is created or updated |
| Scheduled           | At a configured time                      |
| Pipeline completion | When another pipeline completes           |
| Manual              | When a user manually starts the pipeline  |

## **9.7 Interview scenario**

**Question: You want to run a pipeline only when code is pushed to the main branch. How will you configure it?**

Answer:

I will configure a CI trigger in the YAML file and include only the main branch.

```
trigger:
  branches:
    include:
      - main
```

**Question: How do you trigger a pipeline every night?**

Answer:

I will use a scheduled trigger with a cron expression. For example:

```
schedules:
  - cron: "0 1 * * *"
    branches:
      include:
        - main
    always: true
```

This executes daily at 1:00 AM UTC.

# **10. Pipeline Variables**

## **10.1 What are Pipeline Variables?**

Pipeline variables are used to store reusable values that can be accessed at different locations within a pipeline.

Instead of hardcoding values repeatedly, we define variables once and reuse them.

Examples:

- Application name.
- Environment name.
- Docker image name.
- Build version.
- Kubernetes namespace.
- Resource group name.
- AWS region.

## **10.2 Why do we need variables?**

Suppose you are deploying an application to three environments.

Without variables:

```
deploy --environment dev
deploy --environment qa
deploy --environment prod
```

We may have to modify several pipeline steps when configurations change.

With variables, we can define:

```
variables:
  environment: 'dev'
  applicationName: 'payment-service'
  imageTag: '1.0.0'
```

And reuse them:

```
steps:
  - script: |
      echo "Application: $(applicationName)"
      echo "Environment: $(environment)"
      echo "Image Tag: $(imageTag)"
```

## **10.3 Types of variables**

### **A. YAML-defined variables**

Variables defined directly inside the YAML file.

```
variables:
  environment: 'dev'
  application: 'payment-service'
```

### **B. UI-defined variables**

Variables created through Azure DevOps portal.

Navigation:

```
Azure DevOps
    |
    v
Pipelines
    |
    v
Select Pipeline
    |
    v
Edit
    |
    v
Variables
    |
    v
Add Variable
```

Example:

```
Variable Name: environment
Value: dev
```

### **C. Runtime variables**

Variables can be passed or set while executing the pipeline.

For example, a script can create a variable using a logging command:

```
steps:
  - script: |
      echo "##vso[task.setvariable variable=buildVersion]1.2.0"

  - script: |
      echo "Build Version: $(buildVersion)"
```

The second step can access the variable set by the first step.

### **D. Environment variables**

Pipeline variables can be exposed as environment variables to scripts.

Example:

```
variables:
  appName: 'payment-service'

steps:
  - script: echo "$APP_NAME"
    env:
      APP_NAME: $(appName)
```

## **10.4 Variable syntax in Azure Pipelines**

This is a very important interview topic.

Azure Pipelines supports three major variable syntaxes.

| Syntax              | Example                         | Purpose                                    |
| ------------------- | ------------------------------- | ------------------------------------------ |
| Macro               | `$(variableName)`               | Runtime task and script input substitution |
| Template expression | `${{ variables.variableName }}` | Compile-time expansion                     |
| Runtime expression  | `$[variables.variableName]`     | Runtime expression evaluation              |

### **1. Macro syntax**

```
variables:
  appName: 'payment-service'

steps:
  - script: echo "$(appName)"
```

Macro syntax is commonly used in tasks and scripts.

### **2. Template expression syntax**

```
variables:
  environment: 'dev'

steps:
  - script: echo "${{ variables.environment }}"
```

Template expressions are evaluated during pipeline initialization.

They are useful for template expansion and compile-time decisions.

### **3. Runtime expression syntax**

```
variables:
  environment: 'dev'

steps:
  - script: |
      echo "Deploying application"
    condition: eq(variables['environment'], 'dev')
```

You can also use runtime expressions when defining variables:

```
variables:
  isMain: $[eq(variables['Build.SourceBranch'], 'refs/heads/main')]
```

Runtime expressions are evaluated at runtime and must occupy the complete right-hand side when used as a variable definition.

## **10.5 Secret Variables**

Secret variables store sensitive information.

Examples:

- Passwords.
- API tokens.
- Access keys.
- Database credentials.
- Deployment credentials.

Example:

```
steps:
  - script: |
      echo "Connecting to database"
    env:
      DB_PASSWORD: $(dbPassword)
```

The `dbPassword` variable should be configured as secret in Azure DevOps.

Important points:

- Secret variables are encrypted at rest.
- Their values are masked in pipeline logs where recognized.
- Secret values should not be printed.
- Secret variables are not automatically exposed as environment variables to scripts.
- Use the `env` mapping to pass them explicitly.
- Prefer Azure Key Vault and secure service connections for sensitive credentials.

## **10.6 Interview question: What is the difference between a variable and a parameter?**

A variable stores values used during pipeline execution, while a parameter is used to customize pipeline structure or behavior when the pipeline is initialized.

We will discuss parameters in the next section.

# **11. Variable Groups**

## **11.1 What is a Variable Group?**

A Variable Group is a collection of variables stored centrally in Azure DevOps Library.

Instead of defining the same variables in multiple pipelines, we can create a variable group and reuse it.

For example, suppose five pipelines need the following details:

```
Application Name
Docker Registry
AWS Region
Kubernetes Namespace
Environment Name
```

Instead of defining these variables in every pipeline, we create a single variable group.

## **11.2 Where do we create Variable Groups?**

Navigation:

```
Azure DevOps
     |
     v
Pipelines
     |
     v
Library
     |
     v
Variable Groups
     |
     v
New Variable Group
```

Example variable group:

**Variable Group: DEV-Configuration**

| Variable        | Value           |
| --------------- | --------------- |
| environment     | dev             |
| applicationName | payment-service |
| awsRegion       | ap-south-1      |
| namespace       | dev-namespace   |
| imageTag        | 1.0.0           |

Example configuration; sensitive values should be stored as secrets.

## **11.3 How to use a Variable Group in YAML?**

```
variables:
  - group: DEV-Configuration

steps:
  - script: |
      echo "Environment: $(environment)"
      echo "Application: $(applicationName)"
      echo "AWS Region: $(awsRegion)"
```

Here:

`group: DEV-Configuration`

imports all variables from the specified variable group.

## **11.4 Using multiple Variable Groups**

```
variables:
  - group: Common-Configuration
  - group: DEV-Configuration
```

You can import multiple groups into a pipeline.

Be careful when multiple groups contain variables with the same name because precedence and variable scope determine which value is used.

## **11.5 Variable Groups with Azure Key Vault**

Azure DevOps can link a variable group to Azure Key Vault.

This allows pipelines to retrieve secrets from Key Vault instead of storing sensitive credentials directly in pipeline configuration.

Example:

```
Azure Key Vault
      |
      v
Secret Variables
      |
      v
Azure DevOps Variable Group
      |
      v
CI/CD Pipeline
      |
      v
Application Deployment
```

For example, a database password is stored in Key Vault and retrieved by the pipeline when required.

## **11.6 Interview question: What is the difference between pipeline variables and variable groups?**

| Pipeline Variables                | Variable Groups                           |
| --------------------------------- | ----------------------------------------- |
| Defined within a pipeline or YAML | Stored centrally in Library               |
| Often pipeline-specific           | Reusable across pipelines                 |
| Can be defined in YAML or UI      | Defined in Azure DevOps Library           |
| Suitable for local configuration  | Suitable for shared configuration         |
| Can contain secrets               | Can contain secrets and link to Key Vault |

**Interview answer:**

Variable groups are used to centrally manage reusable variables across multiple pipelines. For example, we can maintain DEV, QA, and PROD configurations in separate variable groups and import the appropriate group into the pipeline.

# **12. Pipeline Parameters**

## **12.1 What are Pipeline Parameters?**

Parameters are used to pass values into a pipeline when it starts.

They help make pipelines flexible and reusable.

Unlike variables, parameters are evaluated during template expansion and are immutable after the pipeline starts.

Common parameter types:

- String.
- Number.
- Boolean.
- Object.
- Step.
- StepList.
- Job.
- JobList.
- Deployment.
- DeploymentList.

## **12.2 Basic parameter example**

```
parameters:
  - name: environment
    displayName: Select Environment
    type: string
    default: dev
    values:
      - dev
      - qa
      - prod

steps:
  - script: |
      echo "Deploying to ${{ parameters.environment }}"
```

When the user manually runs the pipeline, they can select the environment.

For example:

```
Select Environment:
   dev
   qa
   prod
```

The selected value is inserted during template expansion.

## **12.3 Boolean parameter example**

```
parameters:
  - name: runTests
    type: boolean
    default: true

steps:
  - script: echo "Running Unit Tests"
    condition: eq('${{ parameters.runTests }}', 'true')
```

The pipeline can be configured to execute or skip the test step based on the parameter.

## **12.4 Parameters vs Variables**

This is one of the most frequently asked interview questions.

| Feature         | Parameters                                | Variables                                  |
| --------------- | ----------------------------------------- | ------------------------------------------ |
| Evaluation      | Compile time                              | Depends on syntax; runtime or compile time |
| Mutability      | Immutable after initialization            | Can be changed during execution            |
| Data types      | Strongly typed                            | Primarily string-based                     |
| Default values  | Supported                                 | Supported                                  |
| Secret values   | Not designed for secrets                  | Supports secret variables                  |
| Main purpose    | Customize pipeline structure and behavior | Store configuration and runtime values     |
| Runtime updates | Not supported                             | Supported in appropriate scopes            |

**Real-world example:**

Suppose you want a pipeline that can deploy to DEV, QA, or PROD.

Use a parameter to select the target environment.

Use variables to store the corresponding namespace, image tag, or configuration values.

**Interview answer:**

Parameters are useful when we want to customize the pipeline at queue time or control its structure during template expansion. Variables are useful for storing values that are accessed and sometimes updated during pipeline execution.

# **13. Templates**

## **13.1 What are Pipeline Templates?**

Templates are reusable YAML files that allow us to avoid writing the same pipeline configuration repeatedly.

Suppose an organization has 20 microservices.

Every application requires:

- Source checkout.
- Maven build.
- Unit tests.
- SonarQube analysis.
- Docker build.
- Artifact publishing.

Instead of maintaining 20 separate copies of the same pipeline logic, we create reusable templates.

## **13.2 Why do we need templates?**

1. Code reusability.
2. Reduced duplication.
3. Standardization.
4. Easier maintenance.
5. Centralized pipeline management.
6. Consistent CI/CD implementation.

## **13.3 Types of templates**

### **A. Step Templates**

Used to reuse steps.

Example folder structure:

```
Project/
   |
   |--- azure-pipelines.yml
   |
   |--- templates/
          |
          |--- build-steps.yml
```

`templates/build-steps.yml`

```
steps:
  - script: mvn clean compile
    displayName: Compile Application

  - script: mvn test
    displayName: Run Unit Tests
```

Main pipeline:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - template: templates/build-steps.yml
```

### **B. Job Templates**

Used to reuse complete jobs.

`templates/build-job.yml`

```
jobs:
  - job: BuildApplication
    steps:
      - script: mvn clean package
        displayName: Maven Build
```

Main pipeline:

```
stages:
  - stage: Build
    jobs:
      - template: templates/build-job.yml
```

### **C. Stage Templates**

Used to reuse entire stages.

`templates/deploy-stage.yml`

```
stages:
  - stage: Deploy
    jobs:
      - job: Deployment
        steps:
          - script: echo "Deploying Application"
```

### **D. Variable Templates**

Used to maintain reusable variable definitions.

`templates/variables.yml`

```
variables:
  applicationName: 'payment-service'
  environment: 'dev'
```

Main pipeline:

```
variables:
  - template: templates/variables.yml
```

## **13.4 Template parameters**

We can pass parameters to templates to make them flexible.

Template:

```
# templates/build.yml

parameters:
  - name: buildCommand
    type: string
    default: 'mvn clean package'

steps:
  - script: ${{ parameters.buildCommand }}
    displayName: Build Application
```

Main pipeline:

```
steps:
  - template: templates/build.yml
    parameters:
      buildCommand: 'mvn clean install'
```

## **13.5 Real-world project example**

Suppose your company maintains these applications:

```
Payment-Service
Customer-Service
Order-Service
Account-Service
```

All applications use Maven and Docker.

We create common templates:

```
templates/
    |
    |--- maven-build.yml
    |
    |--- unit-test.yml
    |
    |--- sonar-analysis.yml
    |
    |--- docker-build.yml
    |
    |--- deploy-eks.yml
```

Each application's pipeline references the required templates.

If the organization wants to change its Maven build standard, we can update the shared template instead of changing every pipeline.

## **13.6 Templates vs Variable Groups**

| Templates                               | Variable Groups                            |
| --------------------------------------- | ------------------------------------------ |
| Reuse YAML structure and logic          | Reuse configuration values                 |
| Store pipeline code                     | Store variables                            |
| Support parameters                      | Support variable values and secrets        |
| Used for common stages, jobs, and steps | Used for common environment configurations |

**Interview answer:**

Templates help us create reusable pipeline logic. For example, if multiple microservices use the same Maven build and Docker deployment process, we can create common YAML templates and reference them from different pipelines.

# **14. Stages, Jobs and Steps**

This is one of the most important Azure Pipelines interview topics.

## **14.1 What are Stages?**

A stage is a logical division of a pipeline.

Stages are used to separate major activities in a CI/CD process.

Examples:

- Build.
- Test.
- Security Scan.
- Deploy DEV.
- Deploy QA.
- Deploy PROD.

Example:

```
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo "Building Application"

  - stage: Test
    jobs:
      - job: TestJob
        steps:
          - script: echo "Running Tests"

  - stage: Deploy
    jobs:
      - job: DeployJob
        steps:
          - script: echo "Deploying Application"
```

By default, stages execute sequentially according to their dependency relationships.

## **14.2 What are Jobs?**

A job is a collection of steps that execute on an agent.

A stage can contain multiple jobs.

Jobs can execute sequentially or in parallel depending on dependencies and available agents.

Example:

```
stages:
  - stage: Build

    jobs:

      - job: JavaBuild
        steps:
          - script: mvn clean package

      - job: DockerBuild
        steps:
          - script: docker build -t payment-service .
```

Here, JavaBuild and DockerBuild can run in parallel because no dependency is specified.

However, this is only a structural example. In a real pipeline, DockerBuild would need access to the correct application files and build output.

## **14.3 What are Steps?**

Steps are individual actions inside a job.

Examples:

- Checkout code.
- Execute shell commands.
- Run Maven.
- Build Docker images.
- Publish artifacts.
- Deploy applications.

Example:

```
steps:
  - checkout: self

  - script: echo "Step 1"

  - script: echo "Step 2"

  - script: echo "Step 3"
```

Steps normally execute sequentially within a job.

## **14.4 Stages vs Jobs vs Steps**

| Feature   | Stage                   | Job                    | Step              |
| --------- | ----------------------- | ---------------------- | ----------------- |
| Purpose   | Major pipeline division | Group of tasks         | Individual action |
| Contains  | Jobs                    | Steps                  | Task/script       |
| Execution | Sequential by default   | Sequential or parallel | Sequential        |
| Example   | Build, Deploy           | BuildJob               | Maven Build       |

## **14.5 Complete practical example**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:

  - stage: Build
    displayName: Build Stage

    jobs:

      - job: BuildApplication

        steps:
          - checkout: self

          - script: echo "Checkout completed"

          - script: mvn clean package
            displayName: Maven Build

  - stage: Test
    displayName: Test Stage
    dependsOn: Build

    jobs:

      - job: UnitTest

        steps:
          - script: mvn test
            displayName: Run Unit Tests

  - stage: Deploy
    displayName: Deploy Stage
    dependsOn: Test

    jobs:

      - job: DeployApplication

        steps:
          - script: echo "Deploying Application"
```

## **14.6 What is dependsOn?**

`dependsOn` defines the dependency between stages or jobs.

Example:

```
- stage: Deploy
  dependsOn: Build
```

This means the Deploy stage depends on the Build stage.

By default, a dependent stage runs only after its dependency completes successfully.

To run independent jobs in parallel, do not add unnecessary dependencies.

## **14.7 What is an Agent?**

An agent is the computing environment that executes pipeline jobs.

It performs tasks such as:

- Downloading source code.
- Running scripts.
- Compiling applications.
- Executing tests.
- Creating Docker images.
- Deploying applications.

Two main types:

**1. Microsoft-hosted agents**

Microsoft provides and manages the build machine.

Example:

```
pool:
  vmImage: ubuntu-latest
```

Other examples:

```
pool:
  vmImage: windows-latest
```

```
pool:
  vmImage: macOS-latest
```

**2. Self-hosted agents**

Organizations maintain their own build machines.

Example:

```
pool:
  name: My-Self-Hosted-Pool
```

Self-hosted agents are useful when:

- The build requires internal network access.
- Specific software must be preinstalled.
- The organization needs custom machine configurations.
- The pipeline needs access to internal systems.

**Interview question: What is the difference between an agent and an agent pool?**

An agent is an individual machine that runs pipeline jobs. An agent pool is a collection of agents from which Azure Pipelines selects an available agent.

# **15. Tasks**

## **15.1 What are Tasks in Azure Pipelines?**

Tasks are predefined units of work that perform specific operations in a pipeline.

Instead of writing every command manually, we can use built-in Azure Pipeline tasks.

Examples:

- Maven build.
- Docker build.
- Docker push.
- Publish artifacts.
- Download artifacts.
- Kubernetes deployment.
- Azure CLI execution.
- PowerShell execution.

## **15.2 Common Azure Pipeline Tasks**

| Task                       | Purpose                                   |
| -------------------------- | ----------------------------------------- |
| `Maven@4`                  | Execute Maven build                       |
| `Docker@2`                 | Build, push, or log in to Docker registry |
| `NodeTool@0`               | Install/select Node.js version            |
| `PublishBuildArtifacts@1`  | Publish build artifacts                   |
| `DownloadBuildArtifacts@1` | Download build artifacts                  |
| `PublishTestResults@2`     | Publish test results                      |
| `CopyFiles@2`              | Copy files                                |
| `ArchiveFiles@2`           | Create ZIP archives                       |
| `Bash@3`                   | Execute Bash scripts                      |
| `PowerShell@2`             | Execute PowerShell scripts                |
| `KubernetesManifest@1`     | Deploy Kubernetes manifests               |
| `AzureCLI@2`               | Execute Azure CLI commands                |

Task versions can change, so always check the task documentation and the version available in your organization.

## **15.3 Example: Maven Task**

```
steps:
  - task: Maven@4
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
```

Explanation:

- `task` specifies the task name and major version.
- `mavenPomFile` specifies the Maven POM file.
- `goals` defines Maven commands.
- `publishJUnitResults` publishes test results.
- `testResultsFiles` specifies test report locations.

## **15.4 Example: Docker Task**

```
steps:
  - task: Docker@2
    inputs:
      containerRegistry: 'Docker-Service-Connection'
      repository: 'payment-service'
      command: 'buildAndPush'
      Dockerfile: '**/Dockerfile'
      tags: |
        $(Build.BuildId)
```

This task:

1. Connects to the configured container registry.
2. Builds the Docker image.
3. Tags the image using the build ID.
4. Pushes the image to the registry.

For AWS ECR, the service connection or authentication setup must be configured appropriately.

## **15.5 Task vs Script**

| Task                          | Script                        |
| ----------------------------- | ----------------------------- |
| Predefined functionality      | Custom commands               |
| Easy configuration            | Requires command knowledge    |
| Usually has structured inputs | Commands are written manually |
| Example: Docker\@2            | Example: docker build         |
| Maintained as an Azure task   | Maintained by your team       |

**Interview answer:**

Tasks are predefined actions available in Azure Pipelines that simplify common operations such as Maven builds, Docker image creation, artifact publishing, and Kubernetes deployments. Scripts allow us to execute custom commands when built-in tasks do not meet our requirements.

# **16. Conditions**

## **16.1 What are Conditions?**

Conditions determine whether a stage, job, or step should execute.

By default, Azure Pipeline stages and jobs generally run when their dependencies have succeeded.

However, we can customize this behavior using the `condition` keyword.

## **16.2 Common conditions**

| Condition             | Meaning                                             |
| --------------------- | --------------------------------------------------- |
| `succeeded()`         | Run if dependencies succeeded                       |
| `failed()`            | Run if a dependency failed                          |
| `succeededOrFailed()` | Run if dependencies succeeded or failed             |
| `always()`            | Run regardless of success, failure, or cancellation |
| `canceled()`          | Run when the pipeline or dependency is canceled     |

## **16.3 Example: Run only on successful execution**

```
steps:
  - script: echo "Deploying Application"
    condition: succeeded()
```

This step runs only when previous required execution is successful.

## **16.4 Example: Run only when pipeline fails**

```
steps:
  - script: echo "Sending Failure Notification"
    condition: failed()
```

This is useful for failure notifications.

## **16.5 Example: Always execute cleanup**

```
steps:
  - script: echo "Cleaning Temporary Files"
    condition: always()
```

This is useful for cleanup operations.

Note: Cancellation and job termination can affect whether a cleanup action actually gets time to execute.

## **16.6 Example: Run only on main branch**

```
steps:
  - script: echo "Deploying Production"

    condition: eq(
      variables['Build.SourceBranch'],
      'refs/heads/main'
    )
```

This step executes only when the source branch is main.

## **16.7 Example: Run only for DEV environment**

```
variables:
  environment: 'dev'

steps:
  - script: echo "Deploying to DEV"

    condition: eq(
      variables['environment'],
      'dev'
    )
```

## **16.8 Conditions with multiple expressions**

You can combine conditions using:

- `and()`
- `or()`
- `not()`
- `eq()`
- `ne()`
- `in()`

Example:

```
steps:
  - script: echo "Production Deployment"

    condition: and(
      succeeded(),
      eq(variables['Build.SourceBranch'], 'refs/heads/main')
    )
```

Here:

- The previous execution must be successful.
- The branch must be main.

Both conditions must be satisfied.

## **16.9 Interview scenario**

**Question: You want to send an email notification only when the deployment fails. What will you do?**

Answer:

I will configure a notification step with `condition: failed()` so that it executes only when the previous required execution fails.

**Question: You want cleanup to execute whether the pipeline succeeds or fails.**

Answer:

I will use `condition: always()` on the cleanup step.

# **17. Approvals and Checks**

## **17.1 What are Approvals and Checks?**

Approvals and checks are mechanisms used to control when a pipeline can access a protected resource or proceed with a deployment.

They help ensure that only authorized and validated deployments reach critical environments such as production.

For example, before deploying an application to PROD, the pipeline may require approval from a release manager.

## **17.2 Why do we need approvals?**

Imagine a banking application.

A developer makes changes and the CI pipeline completes successfully.

The application is deployed to DEV and QA.

Before deploying to production, the organization wants:

- QA approval.
- Release manager approval.
- Security validation.
- Change-management approval.

Approvals and checks help enforce these controls.

## **17.3 Types of Approvals and Checks**

### **A. Manual Approval**

A designated person reviews and approves a deployment.

Example:

```
Build
  |
  v
DEV
  |
  v
QA
  |
  v
Approval Required
  |
  v
PROD
```

### **B. Branch Control**

Ensures that only approved branches can access a protected resource.

For example, production deployments may be allowed only from the main branch.

### **C. Required Template**

Ensures that a pipeline uses an approved YAML template.

This helps enforce organizational standards.

### **D. Business Hours**

Allows deployment only during specified working hours.

For example, production deployments may be restricted to approved maintenance windows.

### **E. Invoke REST API**

A REST API check can be used to validate an external system before allowing pipeline execution.

### **F. Azure Function**

An Azure Function can execute custom validation logic.

### **G. Exclusive Lock**

Prevents multiple pipeline runs from accessing a protected resource simultaneously when exclusive access is required.

### **H. Evaluate Artifact**

Can be used to evaluate artifact-related policies before deployment.

## **17.4 Where do we configure Approvals and Checks?**

Approvals and checks are generally configured on protected resources.

Navigation:

```
Azure DevOps
     |
     v
Pipelines
     |
     v
Environments
     |
     v
Select PROD Environment
     |
     v
Approvals and Checks
     |
     v
Add Check
```

You can also configure checks on other protected resources, such as service connections, variable groups, repositories, and agent pools, depending on resource support.

## **17.5 Example: Environment approval in YAML**

First, create a production environment in Azure DevOps and configure an approval check on it.

Then reference it in YAML:

```
stages:

  - stage: Deploy
    jobs:

      - deployment: ProductionDeployment

        environment: 'PROD'

        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying Application to PROD"
```

The environment's configured approval check is evaluated before the deployment job proceeds.

## **17.6 Interview question: What is the difference between a condition and an approval?**

| Condition                                  | Approval                                                |
| ------------------------------------------ | ------------------------------------------------------- |
| Controls execution based on an expression  | Controls execution based on authorization or validation |
| Defined in YAML                            | Generally configured on a protected resource            |
| Can evaluate variables and pipeline status | Can require a human or external check                   |
| Example: Run only on main                  | Example: Release manager approves PROD                  |

**Interview answer:**

Approvals and checks are used to control access to critical deployment resources. For example, before deploying an application to production, we can configure an approval check that requires authorization from the release manager. This helps enforce security, compliance, and change-management processes.

# **18. Artifacts**

## **18.1 What are Artifacts?**

Artifacts are files or packages generated during the build process and used by later pipeline stages or deployment processes.

Examples:

- JAR files.
- WAR files.
- ZIP packages.
- Compiled binaries.
- Test reports.
- Deployment manifests.
- Helm charts.

## **18.2 Why do we need Artifacts?**

Suppose you have a Java application.

The build pipeline executes:

```
mvn clean package
```

It generates:

```
target/
   |
   |--- payment-service.jar
```

This JAR file is the build output.

We publish the artifact so that another stage or pipeline can download and deploy it.

## **18.3 Azure Pipeline Artifact vs Build Artifact**

Azure DevOps has two important artifact publishing approaches.

**1. Pipeline Artifacts**

Use:

```
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: 'target'
    artifact: 'application'
    publishLocation: 'pipeline'
```

Pipeline Artifacts are commonly used in modern YAML pipelines.

Download example:

```
- task: DownloadPipelineArtifact@2
  inputs:
    artifact: 'application'
    path: '$(Pipeline.Workspace)/application'
```

**2. Build Artifacts**

Use:

```
- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: 'target'
    ArtifactName: 'drop'
    publishLocation: 'Container'
```

Download example:

```
- task: DownloadBuildArtifacts@1
  inputs:
    buildType: 'current'
    downloadType: 'single'
    artifactName: 'drop'
    downloadPath: '$(Pipeline.Workspace)'
```

## **18.4 Pipeline Artifacts vs Build Artifacts**

| Feature       | Pipeline Artifacts                                 | Build Artifacts                        |
| ------------- | -------------------------------------------------- | -------------------------------------- |
| Task          | PublishPipelineArtifact                            | PublishBuildArtifacts                  |
| Download task | DownloadPipelineArtifact                           | DownloadBuildArtifacts                 |
| Typical use   | Modern YAML pipelines                              | Older build pipeline workflows         |
| Storage       | Azure Pipelines artifact service                   | Build artifact container or file share |
| Performance   | Generally optimized for pipeline artifact transfer | Different publishing mechanism         |

For modern Azure DevOps YAML pipelines, Pipeline Artifacts are generally preferred.

## **18.5 What is an Artifact Feed?**

Azure Artifacts is a package management service in Azure DevOps.

It can store and share packages such as:

- NuGet.
- npm.
- Maven.
- Python packages.
- Universal Packages.

Do not confuse these with pipeline artifacts.

**Pipeline artifacts** are usually outputs of a pipeline run.

**Azure Artifacts feeds** are package repositories for sharing and managing packages.

## **18.6 Real-world deployment example**

```
Source Code
    |
    v
Maven Build
    |
    v
payment-service.jar
    |
    v
Publish Pipeline Artifact
    |
    v
Download Artifact
    |
    v
Docker Build
    |
    v
Docker Image
    |
    v
Amazon ECR
    |
    v
Amazon EKS
```

**Interview answer:**

Artifacts are the output generated by a build pipeline. For example, when we build a Java application using Maven, it generates a JAR or WAR file. We publish that output as an artifact and consume it in subsequent deployment stages. This allows us to build the application once and promote the same artifact across environments.

# **19. Pipeline Caching**

## **19.1 What is Pipeline Caching?**

Pipeline caching is a feature in Azure Pipelines that helps reduce pipeline execution time by reusing previously downloaded dependencies or generated files.

Instead of downloading dependencies every time a pipeline executes, we cache them and reuse them in subsequent pipeline runs.

For example, suppose you are building a Java application using Maven.

Every time Maven executes, it may download dependencies from remote repositories.

Some dependencies are large, and downloading them repeatedly increases build time.

Using pipeline caching, we can store Maven dependencies and reuse them in future builds.

## **19.2 Why do we need Pipeline Caching?**

Without caching:

```
Pipeline Run 1
      |
      v
Download Maven Dependencies
      |
      v
Build Application
      |
      v
Complete

Pipeline Run 2
      |
      v
Download Maven Dependencies Again
      |
      v
Build Application
      |
      v
Complete
```

With caching:

```
Pipeline Run 1
      |
      v
Download Maven Dependencies
      |
      v
Build Application
      |
      v
Save Dependencies in Cache

Pipeline Run 2
      |
      v
Restore Dependencies from Cache
      |
      v
Build Application
      |
      v
Complete
```

## **19.3 Benefits of Pipeline Caching**

1. Reduces build time.
2. Avoids repeated dependency downloads.
3. Improves pipeline performance.
4. Reduces network usage.
5. Improves developer productivity.
6. Useful for large applications and microservices.

## **19.4 How to configure caching in YAML?**

Azure Pipelines provides the `Cache@2` task.

Example for Maven:

```
steps:

  - task: Cache@2
    inputs:
      key: 'maven | "$(Agent.OS)" | pom.xml'
      restoreKeys: |
        maven | "$(Agent.OS)"
      path: $(HOME)/.m2/repository

  - task: Maven@4
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
```

Explanation:

| Property                 | Purpose                         |
| ------------------------ | ------------------------------- |
| `Cache@2`                | Enables caching                 |
| `key`                    | Unique identifier for the cache |
| `restoreKeys`            | Fallback cache keys             |
| `path`                   | Directory to cache              |
| `$(HOME)/.m2/repository` | Maven dependency repository     |

### **How does it work?**

**First pipeline execution:**

1. Pipeline checks whether a matching cache exists.
2. No cache is found.
3. Maven downloads the dependencies.
4. Maven builds the application.
5. Cache is saved at the end of the job if the job completes successfully.

**Second pipeline execution:**

1. Pipeline checks for the existing cache.
2. Matching cache is restored.
3. Maven uses the downloaded dependencies.
4. Build execution becomes faster.

## **19.5 What is a Cache Key?**

A cache key identifies a particular cache.

Example:

```
key: 'maven | "$(Agent.OS)" | pom.xml'
```

The cache key depends on:

- Package manager.
- Operating system.
- Dependency configuration file.

If the `pom.xml` changes, the cache key can change, allowing a new cache to be generated.

## **19.6 What is Restore Key?**

A restore key is used when an exact cache key is unavailable.

Example:

```
restoreKeys: |
  maven | "$(Agent.OS)"
  maven
```

Azure Pipelines attempts to find a matching cache using the supplied fallback prefixes.

## **19.7 What can we cache?**

| Technology | Common cache directory   |
| ---------- | ------------------------ |
| Maven      | `~/.m2/repository`       |
| npm        | `~/.npm`                 |
| Yarn       | Yarn cache directory     |
| Gradle     | `~/.gradle/caches`       |
| pip        | pip cache directory      |
| NuGet      | NuGet packages directory |

## **19.8 Cache vs Artifact**

Very important interview question.

| Cache                                     | Artifact                                           |
| ----------------------------------------- | -------------------------------------------------- |
| Improves pipeline performance             | Stores build outputs                               |
| Reuses dependencies or intermediate files | Stores deployable files                            |
| Optional optimization                     | Used for passing build outputs                     |
| Can be recreated if lost                  | Must be retained according to release requirements |
| Example: Maven dependencies               | Example: application.jar                           |

**Interview answer:**

Pipeline caching is used to improve build performance by reusing previously downloaded dependencies. For example, in a Maven project, we can cache the `.m2/repository` directory so that subsequent builds don't need to download all dependencies again.

# **20. Complete Real-World Azure CI/CD Project**

Now let's connect all the topics with one practical DevOps project.

This is particularly important for scenario-based interviews.

## **Project: Java Microservice Deployment to AWS EKS using Azure Pipelines**

**Scenario:**

Suppose an organization develops a Java-based banking application with multiple microservices.

The source code is maintained in Azure Repos, and the application is deployed to Amazon EKS.

The organization wants to automate the complete CI/CD process using Azure Pipelines.

## **20.1 Architecture**

[GitHub - Ashor11/3-tier-note-app-DevSecOps: This CI/CD pipeline validates code quality through linting, testing, and SonarQube analysis before building and pushing Docker images to the registry. It then deploys to the development environment for validation, requiring manual approval before production deployment. · GitHub](https://images.openai.com/static-rsc-4/wf7NDttOzWhEUlsacFaOv1G-oTGIgVnHnr9Ite-gIi7bwk7l-oMuDZ961aq4S_E1U8LETTHI3l8VeOrjBDKSTVVvMkk7kEpJBN_kAN7gZHDkvje6GplmgjskV84HFvVDPc7n1roTKlmmJBRznh8P3yJS6lj3m5_6H57FXeeVEq8?purpose=inline)

[github.com](https://github.com/Ashor11/3-tier-note-app-DevSecOps?utm_source=chatgpt.com)

Architecture:

```
Developer
    |
    v
Azure Repos
    |
    v
Azure CI Pipeline
    |
    +---- Checkout Code
    |
    +---- Maven Build
    |
    +---- Unit Testing
    |
    +---- SonarQube Analysis
    |
    +---- Docker Build
    |
    +---- Docker Push
    |
    v
Amazon ECR
    |
    v
Azure CD Pipeline
    |
    +---- Download Artifact / Image
    |
    +---- Deploy to DEV
    |
    +---- Deploy to QA
    |
    +---- Approval
    |
    +---- Deploy to PROD
    |
    v
Amazon EKS
    |
    v
Monitoring
(Prometheus / Grafana / CloudWatch)
```

## **20.2 Step-by-step execution**

**Step 1: Developer pushes code**

Developer commits application changes and pushes them to Azure Repos.

**Step 2: CI trigger**

The Azure Pipeline automatically starts because the main branch has a configured CI trigger.

**Step 3: Source checkout**

The pipeline downloads the source code from Azure Repos.

**Step 4: Maven build**

Maven compiles the Java application.

```
mvn clean package
```

**Step 5: Unit testing**

The pipeline executes automated unit tests.

```
mvn test
```

**Step 6: SonarQube analysis**

SonarQube checks:

- Code quality.
- Code coverage.
- Bugs.
- Vulnerabilities.
- Code smells.

**Step 7: Docker image creation**

Docker builds the application image.

```
docker build -t payment-service:1.0 .
```

**Step 8: Push image to ECR**

The image is pushed to Amazon Elastic Container Registry.

```
docker push <ecr-repository-uri>:1.0
```

**Step 9: Deploy to DEV**

The deployment pipeline updates the Kubernetes deployment in the DEV environment.

**Step 10: QA validation**

QA engineers perform functional and integration testing.

**Step 11: Production approval**

The release manager approves the production deployment through Azure DevOps approvals and checks.

**Step 12: Deploy to PROD**

The pipeline deploys the validated image to Amazon EKS.

**Step 13: Monitoring**

The application is monitored using Prometheus, Grafana, and CloudWatch.

# **21. Important Azure Pipelines Predefined Variables**

These are frequently asked in interviews.

Azure DevOps provides predefined variables that contain information about the current pipeline execution.

| Variable                            | Purpose                                             |
| ----------------------------------- | --------------------------------------------------- |
| `$(Build.BuildId)`                  | Unique build ID                                     |
| `$(Build.BuildNumber)`              | Build number                                        |
| `$(Build.SourceBranch)`             | Source branch reference                             |
| `$(Build.SourceVersion)`            | Source commit ID                                    |
| `$(Build.Repository.Name)`          | Repository name                                     |
| `$(Build.ArtifactStagingDirectory)` | Artifact staging directory                          |
| `$(Pipeline.Workspace)`             | Pipeline workspace                                  |
| `$(Agent.Name)`                     | Agent name                                          |
| `$(Agent.OS)`                       | Agent operating system                              |
| `$(System.DefaultWorkingDirectory)` | Default working directory                           |
| `$(System.AccessToken)`             | Job access token, subject to authorization settings |

Example:

```
steps:
  - script: |
      echo "Build ID: $(Build.BuildId)"
      echo "Build Number: $(Build.BuildNumber)"
      echo "Branch: $(Build.SourceBranch)"
      echo "Commit: $(Build.SourceVersion)"
```

**Interview question: How do you generate a unique Docker image tag?**

Answer:

We can use the predefined variable `Build.BuildId` to generate a unique image tag for each pipeline execution.

Example:

```
variables:
  imageTag: '$(Build.BuildId)'
```

Then:

```
docker build -t payment-service:$(Build.BuildId) .
```

This helps us identify which pipeline execution generated a particular image.

# **22. Important Azure Pipelines Interview Questions and Answers**

These questions are particularly useful for DevOps Engineer interviews.

## **Basic and Intermediate Questions**

**Q1. What is Azure Pipelines?**

Azure Pipelines is a CI/CD service in Azure DevOps used to automate application building, testing, packaging, and deployment.

**Q2. What is the difference between CI and CD?**

CI focuses on integrating code changes and automatically building and testing them. CD focuses on delivering or deploying the validated application to different environments.

**Q3. What is the difference between Continuous Delivery and Continuous Deployment?**

Continuous Delivery prepares every validated change for production, generally with a manual production approval. Continuous Deployment automatically deploys validated changes to production.

**Q4. What is the difference between YAML and Classic pipelines?**

YAML pipelines are configured through code stored in Git, whereas Classic pipelines are configured through the Azure DevOps graphical interface.

**Q5. What is an Azure DevOps agent?**

An agent is a machine that executes pipeline jobs, including build, testing, and deployment operations.

**Q6. What is the difference between Microsoft-hosted and self-hosted agents?**

Microsoft-hosted agents are maintained by Microsoft. Self-hosted agents are maintained by the organization and can be customized according to project requirements.

**Q7. What is a pipeline trigger?**

A trigger defines when a pipeline should automatically execute, such as code push, pull request validation, scheduled execution, or completion of another pipeline.

**Q8. What is a variable group?**

A variable group is a centralized collection of reusable pipeline variables maintained in Azure DevOps Library.

**Q9. What is a pipeline parameter?**

A parameter allows users to customize pipeline execution or structure by passing values during pipeline initialization.

**Q10. What is a template?**

A template is a reusable YAML file that helps maintain common pipeline logic across multiple pipelines.

## **Advanced Questions**

**Q11. Can multiple stages run in parallel?**

Yes. We can configure independent stages without dependencies or use `dependsOn` to control execution. Stages with no dependency on one another can run in parallel, subject to available resources and other checks.

**Q12. Can multiple jobs run in parallel?**

Yes. Multiple jobs can execute in parallel if sufficient agents are available and no dependency prevents parallel execution.

**Q13. What happens if one stage fails?**

By default, dependent stages that require successful completion will not execute. We can customize behavior using conditions.

**Q14. How do you deploy an application only when code is merged into main?**

We can use the `Build.SourceBranch` predefined variable and a branch-based condition.

```
condition: eq(
  variables['Build.SourceBranch'],
  'refs/heads/main'
)
```

**Q15. How do you manage secrets in Azure Pipelines?**

We can use secret pipeline variables, secure variable groups, Azure Key Vault integration, and service connections. We should avoid hardcoding credentials in YAML.

**Q16. What is the difference between a task and a job?**

A task is an individual operation, whereas a job is a collection of steps executed on an agent.

**Q17. Can we use multiple agent pools in a single pipeline?**

Yes. Different jobs can use different agent pools based on their execution requirements.

**Q18. What is a deployment job?**

A deployment job is a special type of job used for deployment activities. It supports environments, deployment strategies, and deployment history.

**Q19. How do you skip a stage based on a condition?**

We can use the `condition` keyword.

```
- stage: Production
  condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
```

**Q20. What is the difference between artifacts and caching?**

Artifacts store build outputs for consumption by other stages or pipelines. Caching reuses dependencies and intermediate files to improve build performance.

## **Scenario-Based Questions**

**Q21. Your pipeline is running very slowly. How will you troubleshoot it?**

Answer:

I will check the pipeline execution logs and identify which stage or task consumes the most time.

Then I will:

1. Enable dependency caching.
2. Optimize build commands.
3. Remove unnecessary pipeline steps.
4. Use parallel jobs where appropriate.
5. Review agent performance.
6. Avoid unnecessary dependency downloads.
7. Optimize Docker builds using multi-stage builds and layer caching.

**Q22. Your pipeline is successful, but deployment to production fails. What will you check?**

Answer:

I will check:

1. Deployment task logs.
2. Production environment configuration.
3. Service connection permissions.
4. Kubernetes cluster connectivity.
5. Container image availability.
6. Kubernetes manifests.
7. Environment variables and secrets.
8. Deployment approvals and checks.

**Q23. How do you prevent direct production deployment by developers?**

Answer:

I will configure appropriate permissions on production environments and protected resources, configure approvals and checks, and restrict who can authorize or execute production deployments.

**Q24. How do you deploy the same application to DEV, QA, and PROD?**

Answer:

I will create a multi-stage pipeline and use environment-specific variable groups or configuration files. I will build the application once and promote the same artifact or container image across environments.

**Q25. What will you do if the build succeeds but unit tests fail?**

Answer:

I will ensure that the pipeline treats test failures as failures, inspect the test reports, identify the failing test cases, and fix the application or test issues. Deployment should not proceed when required tests fail.

# **23. Important YAML Syntax Cheat Sheet**

Keep this section for quick revision before interviews.

| Requirement                              | YAML keyword                 |
| ---------------------------------------- | ---------------------------- |
| CI trigger                               | `trigger`                    |
| PR validation for supported repositories | `pr`                         |
| Scheduled execution                      | `schedules`                  |
| Agent selection                          | `pool`                       |
| Variables                                | `variables`                  |
| Runtime parameters                       | `parameters`                 |
| Pipeline stages                          | `stages`                     |
| Jobs                                     | `jobs`                       |
| Execution steps                          | `steps`                      |
| Predefined task                          | `task`                       |
| Shell command                            | `script`                     |
| PowerShell                               | `powershell`                 |
| Dependencies                             | `dependsOn`                  |
| Execution condition                      | `condition`                  |
| Reusable YAML                            | `template`                   |
| Environment deployment                   | `deployment`                 |
| Pipeline resources                       | `resources`                  |
| Publish artifacts                        | `PublishPipelineArtifact@1`  |
| Download artifacts                       | `DownloadPipelineArtifact@2` |
| Cache dependencies                       | `Cache@2`                    |

# **24. Final Revision: Most Important Topics**

For DevOps interviews, I recommend giving special attention to these topics:

## **Azure Pipelines priority checklist**

0 of 11 completed

**0%**

CI vs Continuous Delivery vs Continuous Deployment

Very high

Build Pipeline vs Release Pipeline

Very high

YAML vs Classic Pipeline

Very high

Stages, Jobs, Steps and Agents

Very high

Triggers (CI, PR, Schedule)

Very high

Variables vs Variable Groups vs Parameters

Very high

Templates and reusability

High

Conditions and dependencies

High

Approvals and Checks

Very high

Artifacts and Pipeline Caching

High

Real-world CI/CD project architecture

Very high

## **My recommendation for interview preparation**

Don't just memorize the definitions. Be prepared to explain the complete flow:

**Developer pushes code → Azure Repos → CI trigger → Agent → Build → Test → SonarQube → Docker Build → ECR → Artifact/Image → CD → DEV → QA → Approval → PROD → Monitoring.**

If you can explain this architecture, write basic YAML pipelines, understand variables, templates, conditions, and troubleshoot common pipeline failures, you will be well prepared for Azure Pipelines interview questions.

**Next topic in your Azure DevOps preparation:** Azure Test Plans, followed by Azure DevOps end-to-end project implementation and scenario-based CI/CD troubleshooting.
