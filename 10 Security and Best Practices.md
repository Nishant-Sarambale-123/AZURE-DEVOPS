11. Security and Best Practices – Azure DevOps Interview Notes

High-priority interview topic
 Azure DevOps + DevSecOps

Security is one of the most important responsibilities of an Azure DevOps Engineer. In real-world projects, we work with source code, cloud infrastructure, CI/CD pipelines, container images, deployment credentials, API tokens, certificates, and production environments.

If these resources are not properly secured, attackers or unauthorized users may:
- Access production environments.
- Steal application credentials and secrets.
- Modify source code or pipeline configurations.
- Deploy malicious container images.
- Access sensitive customer information.
- Exploit vulnerabilities in application dependencies.
- Gain unauthorized access to Azure resources.
The main objective of Azure DevOps security is to implement security at every stage of the software development lifecycle (SDLC).

This approach is called DevSecOps.
11.1 What is DevSecOps?
DevSecOps stands for:
- Dev – Development
- Sec – Security
- Ops – Operations
DevSecOps integrates security practices into the entire DevOps lifecycle instead of performing security checks only before production deployment.
Traditional DevOps vs DevSecOps
Traditional DevOps	DevSecOps
Focuses on CI/CD automation	Focuses on CI/CD with security
Security may happen at the end	Security is integrated throughout
Vulnerabilities found late	Vulnerabilities found early
Manual security testing	Automated security testing
Secrets may be handled separately	Centralized secret management
Limited security gates	Automated security gates

DevSecOps lifecycle
Secure DevOps lifecycle
1. Plan
   
   Define security requirements and access policies.
2. Code
   
   Secure coding practices, Git permissions and branch protection.
3. Build
   
   Compile code, scan dependencies and run SonarQube analysis.
4. Test
   
   Run automated tests and security checks.
5. Package
   
   Build Docker images and scan them using Trivy.
6. Release
   
   Use secure service connections and approvals.
7. Deploy
   
   Deploy through authorized identities and RBAC.
8. Monitor
   
   Monitor application security, logs and suspicious activity.

Interview question: What is DevSecOps?

DevSecOps is an approach that integrates security into every phase of the DevOps lifecycle. It helps identify vulnerabilities early by automating code scanning, dependency scanning, container image scanning, secret management and access control within CI/CD pipelines.

11.2 Service Connections
1. What is a Service Connection in Azure DevOps?
A Service Connection is a secure connection between Azure DevOps and an external service or platform.

It allows Azure DevOps pipelines to authenticate and communicate with external resources without manually entering credentials in every pipeline.

For example, suppose we have an Azure DevOps pipeline that needs to deploy an application to Azure Kubernetes Service (AKS).

The pipeline needs permission to access Azure resources.

Instead of storing Azure username and password inside the YAML pipeline, we create a Service Connection.

The pipeline uses that Service Connection to authenticate with Azure.
2. Why do we need Service Connections?
Consider the following scenario:

You have an application in Azure Repos and an Azure DevOps pipeline.

Your pipeline needs to:
1. Build a Docker image.
2. Push the image to Azure Container Registry (ACR).
3. Deploy the image to AKS.
4. Access Azure Key Vault to retrieve secrets.
The pipeline needs authentication to access these resources.

Service Connections provide a controlled authentication mechanism.
3. Types of Service Connections
Common service connection types include:
Service connection	Purpose
Azure Resource Manager	Connect Azure DevOps to Azure resources
Docker Registry	Connect to Docker Hub or container registries
Kubernetes	Connect to Kubernetes clusters
GitHub	Connect to GitHub repositories
Generic	Connect to external services using supported authentication
SonarQube	Connect pipelines to SonarQube

4. Azure Resource Manager Service Connection
This is one of the most commonly used service connections.

It allows Azure DevOps pipelines to access Azure resources such as:
- Azure Virtual Machines
- Azure Kubernetes Service
- Azure Container Registry
- Azure Storage Accounts
- Azure Key Vault
- Azure App Services
- Azure Resource Groups
5. Authentication methods
Azure Resource Manager service connections can use different authentication methods.

A. Workload Identity Federation (WIF)

This is a recommended passwordless authentication approach.

It uses OpenID Connect (OIDC) to establish trust between Azure DevOps and Microsoft Entra ID.

Working:
1. Azure DevOps pipeline requests an OIDC token.
2. Azure DevOps generates a signed identity token.
3. Microsoft Entra ID validates the token.
4. Entra ID checks the configured federated identity credential.
5. Azure issues an access token.
6. Pipeline accesses authorized Azure resources.
Advantages:
- No client secret required.
- No password storage.
- No manual secret rotation.
- Reduced credential leakage risk.
- Supports short-lived access tokens.
B. Service Principal with Client Secret

A Service Principal is an application identity in Microsoft Entra ID.

It can authenticate to Azure using:
- Tenant ID
- Client ID
- Client secret
Example:
steps:
- task: AzureCLI@2
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az account show
      az group list -o table


Here, azureSubscription refers to the Azure Resource Manager service connection.

The service connection handles authentication.

Client-secret-based authentication requires secure storage and rotation of the secret. Prefer workload identity federation where supported.

C. Managed Identity

Managed identities provide Azure resources with identities managed by Microsoft Entra ID.

They avoid manually managing credentials.

For example, an Azure VM can use its managed identity to access Key Vault.

Important distinction: Managed Identity is not the same as an Azure DevOps service connection. A pipeline running on a self-hosted Azure VM may use that VM's managed identity, but Microsoft-hosted agents do not automatically have your Azure subscription's managed identity.
6. How to create an Azure Service Connection
Steps:
1. Open Azure DevOps.
2. Select your organization.
3. Open your project.
4. Go to Project Settings.
5. Select Service Connections.
6. Click New Service Connection.
7. Select Azure Resource Manager.
8. Select the appropriate authentication method.
9. Select subscription and resource scope.
10. Configure the service connection.
11. Save and verify the connection.








learn.microsoft.com


7. Service Connection security best practices
- Prefer Workload Identity Federation over client secrets.
- Grant minimum required permissions.
- Avoid giving subscription-wide Contributor access unnecessarily.
- Restrict which pipelines can use the connection.
- Do not enable access to all pipelines unless required.
- Use separate connections for development, QA and production.
- Configure approvals and checks for production service connections.
- Regularly audit service connection permissions.
8. Practical YAML example
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureCLI@2
  displayName: 'Authenticate with Azure'
  inputs:
    azureSubscription: 'Azure-Dev-Connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      echo "Azure authentication successful"
      az account show


Interview question: What is a Service Connection?

A Service Connection is a secure authentication mechanism used by Azure DevOps to connect pipelines with external services such as Azure, Docker Registry, Kubernetes, GitHub and SonarQube. It avoids hardcoding credentials in pipeline YAML files and supports secure authentication methods such as Workload Identity Federation and service principals.

11.3 Managed Identities
1. What is a Managed Identity?
A Managed Identity is an automatically managed identity provided by Microsoft Entra ID for Azure resources.

It allows Azure services to authenticate with other Azure services without storing usernames, passwords or client secrets.

For example:

Suppose you have an Azure Virtual Machine that needs to download a configuration file from Azure Blob Storage.

Without managed identity, you might store a storage account key inside the VM.

This is risky because someone could access the key.

Instead, assign a Managed Identity to the VM and grant it the required Storage Blob Data Reader role.

Now the VM can access Blob Storage without storing credentials.
2. Why do we use Managed Identity?
- Eliminates hardcoded credentials.
- Avoids manual password rotation.
- Reduces credential leakage.
- Supports secure Azure-to-Azure authentication.
- Integrates with Microsoft Entra ID.
- Supports Azure RBAC.
3. Types of Managed Identity
There are two types.

A. System-assigned Managed Identity

A system-assigned identity is directly associated with one Azure resource.

Example:
- Create an Azure VM.
- Enable system-assigned identity.
- Azure creates an identity in Microsoft Entra ID.
- Grant that identity access to Key Vault.
- The VM can now access Key Vault.
Characteristics:
- Lifecycle is linked to the Azure resource.
- Deleting the resource deletes its identity.
- One system-assigned identity belongs to one resource.
B. User-assigned Managed Identity

A user-assigned identity is created as an independent Azure resource.

It can be attached to multiple Azure resources.

Example:

Suppose you have:
- VM 1
- VM 2
- Azure Function
- Azure App Service
All four resources need to access the same Key Vault.

Instead of creating four separate identities, you can create one user-assigned managed identity and attach it to all four resources.

Characteristics:
- Independent lifecycle.
- Can be reused by multiple resources.
- Can exist even if an attached resource is deleted.
- Useful when multiple applications need the same identity.
4. System-assigned vs User-assigned Managed Identity
Feature	System-assigned	User-assigned
Creation	Enabled on Azure resource	Created separately
Lifecycle	Resource dependent	Independent
Reusable	No	Yes
Multiple resources	No	Yes
Management	Simple	More flexible
Common usage	One resource	Multiple resources

5. How Managed Identity works
Azure VM / App Service / Function
Managed Identity enabled
Requests an access token

Microsoft Entra ID
Validates identity and issues token
Access token

Azure Key Vault / Storage
Checks assigned permissions
Authorized access granted


6. Example: Enable Managed Identity using Azure CLI
Enable system-assigned identity on a VM:
az vm identity assign \
  --resource-group my-rg \
  --name my-vm


Check identity:
az vm show \
  --resource-group my-rg \
  --name my-vm \
  --query identity


Assign Key Vault permissions using Azure RBAC:
az role assignment create \
  --assignee <managed-identity-principal-id> \
  --role "Key Vault Secrets User" \
  --scope <key-vault-resource-id>


7. Managed Identity with Key Vault
Suppose an Azure application requires a database password.

Instead of storing the password in application configuration:
1. Enable Managed Identity on the application.
2. Create an Azure Key Vault.
3. Store the database password in Key Vault.
4. Assign Key Vault Secrets User to the identity.
5. Configure the application to request the secret using the Azure SDK.
6. The application retrieves the password securely.
8. Managed Identity vs Service Principal
Managed Identity	Service Principal
Managed by Azure	Application identity managed in Entra ID
No manually stored credentials	May use secret or certificate
Mainly for Azure-hosted workloads	Used for many application integrations
Automatic credential lifecycle	Credentials require management
Supports system/user assignment	Supports application registration and federation

Interview question: What is Managed Identity?

Managed Identity is an identity provided by Microsoft Entra ID to Azure resources. It allows services such as VMs, App Services and Azure Functions to securely access resources like Key Vault and Storage without storing credentials. There are two types: system-assigned and user-assigned managed identities.

11.4 Azure Key Vault Integration
1. What is Azure Key Vault?
Azure Key Vault is a cloud service used to securely store and manage sensitive information.

It protects:
1. Secrets
2. Encryption keys
3. Certificates
Examples of information stored in Key Vault:
- Database passwords
- API keys
- Application passwords
- Connection strings
- TLS/SSL certificates
- Encryption keys
- Third-party application tokens
2. Why do we need Key Vault?
Consider a real-world project.

Your application connects to:
- MySQL database
- External payment gateway
- Third-party REST API
- Azure Storage
Each service requires credentials.

If you store these credentials directly inside source code or YAML files, there is a risk of exposing them.

For example:
database:
  username: admin
  password: MyPassword123


This is insecure because anyone with repository access may see the password.

Instead, store the password in Azure Key Vault and retrieve it securely when required.
3. Key Vault components
Component	Purpose
Secrets	Store passwords, API keys and connection strings
Keys	Store cryptographic keys
Certificates	Manage SSL/TLS certificates
Access policies	Older permissions model
Azure RBAC	Recommended role-based authorization model
Soft delete	Recover deleted vault objects during retention
Purge protection	Prevent permanent deletion during retention
Firewall/network rules	Restrict network access

4. How Key Vault works
Azure DevOps Pipeline / Application

Authenticates using an authorized identity
Microsoft Entra ID

Issues access token
Azure Key Vault
Checks RBAC permissions and network access
Returns authorized secret value
Application / Pipeline
Uses the secret without committing it to source code

5. How to create Azure Key Vault
1. Open Azure Portal.
2. Search for Key Vault.
3. Click Create.
4. Select subscription.
5. Select resource group.
6. Enter Key Vault name.
7. Select region.
8. Configure permissions model.
9. Configure networking.
10. Review and create.








medium.com


6. How to store a secret
Using Azure CLI:
az keyvault secret set \
  --vault-name my-keyvault \
  --name DBPassword \
  --value "MySecurePassword"


To retrieve a secret:
az keyvault secret show \
  --vault-name my-keyvault \
  --name DBPassword \
  --query value \
  -o tsv


In production, avoid putting literal passwords in shell history or pipeline scripts. Use secure input or a trusted secret provisioning mechanism.
7. Integrating Key Vault with Azure DevOps
Azure DevOps supports Azure Key Vault integration through the AzureKeyVault@2 task.

This task retrieves secrets from Azure Key Vault and makes them available as pipeline variables.

Example:
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    KeyVaultName: 'my-keyvault'
    SecretsFilter: 'DBPassword,APIKey'
    RunAsPreJob: true

- script: |
    echo "Application deployment started"
    ./deploy.sh
  displayName: 'Deploy application'


Important:
- azureSubscription is the service connection.
- KeyVaultName is the Key Vault name.
- SecretsFilter specifies the secrets to retrieve.
- RunAsPreJob controls whether secrets are retrieved before the job's regular steps.
The task exposes retrieved secrets as pipeline variables. Treat them as sensitive and avoid printing them.
8. Key Vault integration best practices
- Use Managed Identity or Workload Identity Federation.
- Never hardcode secrets in source code.
- Grant minimum required permissions.
- Use RBAC for Key Vault authorization.
- Enable soft delete.
- Enable purge protection where appropriate.
- Configure firewall and private endpoints where required.
- Enable diagnostic logging.
- Rotate credentials regularly.
- Avoid exposing secret values in pipeline logs.
Interview question: How do you integrate Azure Key Vault with Azure DevOps?

First, I create an Azure Key Vault and store application secrets such as database passwords and API keys. Then I create an Azure Resource Manager service connection using secure authentication. I grant that identity permission to read the required secrets. In the YAML pipeline, I use the AzureKeyVault@2 task to retrieve the secrets. These secrets are exposed as protected pipeline variables and used during deployment without hardcoding them in the repository.

11.5 Secret Management
1. What is Secret Management?
Secret Management is the process of securely storing, accessing, distributing, rotating and monitoring sensitive credentials used by applications and CI/CD pipelines.

Secrets include:
- Passwords
- API tokens
- Database credentials
- SSH private keys
- Access tokens
- Client secrets
- Certificates
- Cloud credentials
- Kubernetes secrets
2. Why is Secret Management important?
Imagine a developer writes this in a pipeline:
steps:
- script: |
    docker login myregistry.azurecr.io \
      -u admin \
      -p MyPassword123


Problems:
- Password is visible in the YAML.
- Anyone with repository access can read it.
- Password may appear in logs.
- Password may be copied into another location.
- Attackers could use the credential to access the registry.
This is called hardcoding secrets.

It is a major security vulnerability.
3. Where should we store secrets?
Tool	Purpose
Azure Key Vault	Centralized secret management
Azure DevOps secret variables	Store pipeline-specific secrets
Variable Groups	Share variables across pipelines
Kubernetes Secrets	Provide sensitive configuration to Kubernetes workloads
GitHub Secrets	Store GitHub Actions credentials
HashiCorp Vault	Centralized secrets management across environments

For Azure-based enterprise projects, Azure Key Vault is a common choice.
4. Secret Management in Azure DevOps
Azure DevOps provides several ways to manage secrets.

A. Secret Pipeline Variables

You can create secret variables in Azure DevOps.

Steps:
1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select your pipeline.
4. Open Edit.
5. Select Variables.
6. Add a variable.
7. Enter the variable name.
8. Enter the secret value.
9. Enable the Keep this value secret option.
10. Save.








marketplace.visualstudio.com


Example:
steps:
- script: |
    echo "Deploying application"
    ./deploy.sh
  env:
    DB_PASSWORD: $(DB_PASSWORD)


Here:
- DB_PASSWORD is a secret pipeline variable.
- The value is passed through an environment variable.
- The secret should never be printed.
B. Variable Groups

Variable Groups allow you to share variables across multiple pipelines.

For example:

You have three pipelines:
- Application CI pipeline
- Application CD pipeline
- Infrastructure pipeline
All three pipelines need the same configuration values.

Instead of creating variables separately in every pipeline, you can create a Variable Group.

Example:

Variable Group: Production-Config
Variable	Value
DB_HOST	prod-db.example.com
DB_USER	app_user
DB_PASSWORD	Secret
ENVIRONMENT	Production

You can also link a Variable Group to Azure Key Vault so that pipeline variables are populated from Key Vault secrets.

Example:
variables:
- group: Production-Config

steps:
- script: |
    echo "Deploying to $(ENVIRONMENT)"
    ./deploy.sh


Note: If DB_PASSWORD is secret, do not print it. Use secret variables through environment mappings where possible.

C. Azure Key Vault

For enterprise projects, storing secrets centrally in Key Vault is generally preferable to maintaining separate copies of credentials across multiple pipelines.
5. Secret Rotation
Secret rotation means periodically changing credentials to reduce the impact of credential exposure.

Example:

Suppose an application uses a database password.

A secure rotation process:
1. Generate a new database password.
2. Update the database credential.
3. Store the new password in Key Vault.
4. Ensure the application retrieves the updated secret.
5. Verify application connectivity.
6. Revoke the old credential when safe.
Benefits:
- Reduces long-term credential exposure.
- Limits the impact of compromised credentials.
- Supports compliance requirements.
- Improves security posture.
6. What is Secret Leakage?
Secret leakage occurs when sensitive credentials are exposed to unauthorized people.

Common causes:
- Hardcoding credentials in Git.
- Printing secrets in pipeline logs.
- Uploading .env files to repositories.
- Sharing credentials through email or chat.
- Storing passwords in Dockerfiles.
- Exposing tokens in command-line arguments.
- Keeping credentials in plain-text configuration files.
7. How to prevent secret leakage
1. Use Azure Key Vault.
2. Enable secret variables.
3. Use Managed Identity and Workload Identity Federation.
4. Add .env and credential files to .gitignore.
5. Enable secret scanning.
6. Never print secrets using echo.
7. Restrict pipeline permissions.
8. Rotate compromised credentials immediately.
9. Avoid storing credentials in Docker image layers.
10. Use short-lived tokens wherever possible.
8. Example: Insecure vs Secure implementation
Insecure:
steps:
- script: |
    mysql -u admin -pMyPassword123


Secure:
steps:
- script: |
    mysql -h "$(DB_HOST)" \
      -u "$(DB_USER)" \
      -p"$DB_PASSWORD" \
      -e "SELECT 1;"
  env:
    DB_PASSWORD: $(DB_PASSWORD)
    DB_HOST: $(DB_HOST)
    DB_USER: $(DB_USER)


The secure example assumes the variables are configured as protected secrets or retrieved from Key Vault.

Interview question: How do you manage secrets in Azure DevOps?

I prefer Azure Key Vault for centralized secret management. I store database passwords, API keys and application credentials in Key Vault and integrate it with Azure DevOps using the AzureKeyVault@2 task or a linked Variable Group. I use secure service connections, secret variables and RBAC to restrict access. I also ensure that secrets are not hardcoded, printed in logs or committed to Git repositories.

11.6 Secure Pipeline Variables
1. What are Pipeline Variables?
Pipeline variables are key-value pairs used to store configuration values and pass information between pipeline tasks, jobs and stages.

Examples:
variables:
  environment: 'dev'
  appName: 'myapp'
  imageTag: '1.0.0'
  region: 'centralindia'


Access them using:
$(environment)
$(appName)
$(imageTag)
$(region)


2. Types of Pipeline Variables
A. User-defined variables

Created manually by developers.
variables:
  environment: 'dev'
  application: 'payment-service'


B. System variables

Provided automatically by Azure DevOps.

Examples:
Variable	Purpose
Build.BuildId	Unique build ID
Build.BuildNumber	Build number
Build.SourceBranch	Source branch
Build.Repository.Name	Repository name
Build.ArtifactStagingDirectory	Artifact staging directory
System.TeamProject	Project name
Agent.Name	Agent name

C. Secret variables

Used for sensitive information.

Examples:
- Database passwords
- API tokens
- Registry passwords
- Client secrets
D. Output variables

Used to transfer values between jobs or stages.

Example:
jobs:
- job: Build
  steps:
  - bash: |
      echo "##vso[task.setvariable variable=imageTag;isOutput=true]1.0.0"
    name: SetTag

- job: Deploy
  dependsOn: Build
  variables:
    imageTag: $[ dependencies.Build.outputs['SetTag.imageTag'] ]
  steps:
  - script: echo "Deploying image $(imageTag)"


3. Macro, Template Expression and Runtime Expression
Azure DevOps has three important variable expression formats.
Syntax	Evaluation
$(variable)	Macro expression, before task execution
${{ variables.variable }}	Compile-time template expression
$[variables.variable]	Runtime expression

Example:
variables:
  environment: dev

steps:
- script: |
    echo "$(environment)"
    echo "${{ variables.environment }}"


Understanding these expressions is useful when debugging pipeline variables.
4. Secure variable best practices
- Mark sensitive variables as secret.
- Use Key Vault for sensitive credentials.
- Never store passwords as plain-text variables.
- Restrict Variable Group permissions.
- Avoid printing secrets in logs.
- Use environment variables to pass credentials to scripts.
- Do not pass secrets as command-line arguments when safer alternatives exist.
- Limit access to production variables.
- Use separate variable groups for Dev, QA and Production.
- Never commit secrets into YAML files.
5. Example: Environment-based variable groups
parameters:
- name: environment
  type: string
  default: dev
  values:
  - dev
  - qa
  - prod

variables:
- ${{ if eq(parameters.environment, 'dev') }}:
  - group: Dev-Variables

- ${{ if eq(parameters.environment, 'qa') }}:
  - group: QA-Variables

- ${{ if eq(parameters.environment, 'prod') }}:
  - group: Prod-Variables

steps:
- script: |
    echo "Deployment environment: ${{ parameters.environment }}"
    ./deploy.sh


Each environment can have different credentials and configuration.

Interview question: What is the difference between normal and secret pipeline variables?

Normal variables store non-sensitive configuration information such as environment names, application names and image tags. Secret variables store sensitive values such as passwords, tokens and API keys. Azure DevOps masks secret variables in logs where possible, and they should be accessed through protected variable mechanisms rather than hardcoded into YAML files.

11.7 Role-Based Access Control (RBAC)
1. What is RBAC?
RBAC stands for Role-Based Access Control.

It is an authorization mechanism that allows administrators to assign permissions to users, groups or identities based on predefined roles.

Instead of giving every developer full access to Azure resources, we assign permissions according to their job responsibilities.

Example:
- Developer: Read application resources.
- DevOps Engineer: Deploy applications.
- Security Administrator: Manage security policies.
- Administrator: Manage all required resources.
2. Why do we use RBAC?
Suppose your company has a production Azure subscription.

It contains:
- Virtual Machines
- AKS clusters
- Storage Accounts
- Key Vault
- Databases
- Networking resources
If every developer has Owner access, anyone could delete production infrastructure or modify security settings.

RBAC prevents this by granting only the permissions required for each responsibility.

This is called the Principle of Least Privilege.
3. Common Azure RBAC roles
Role	Permissions
Owner	Full resource management and role assignment
Contributor	Create and manage resources, but cannot assign Azure RBAC roles
Reader	View resources only
User Access Administrator	Manage access to Azure resources
Key Vault Secrets User	Read secret contents
Key Vault Secrets Officer	Manage secrets
AcrPull	Pull images from Azure Container Registry
AcrPush	Push and pull images from Azure Container Registry

Important: Azure RBAC roles are different from Azure DevOps organization and project permissions.
4. RBAC scope levels
Azure RBAC permissions can be assigned at different scopes.
Management Group
Can contain multiple subscriptions

Subscription
Contains resource groups

Resource Group
Contains related Azure resources

Individual Resource
For example, one VM or Key Vault

Example:

If you assign Contributor at the resource group level, the identity receives Contributor permissions on the resources within that resource group, subject to applicable restrictions.
5. How to assign RBAC permissions
Using Azure Portal:
1. Open Azure Portal.
2. Select the resource.
3. Open Access Control (IAM).
4. Click Add.
5. Select Add role assignment.
6. Select the required role.
7. Select user, group, service principal or managed identity.
8. Review and assign.








learn.microsoft.com


6. Example: Assign Reader role using Azure CLI
az role assignment create \
  --assignee user@example.com \
  --role Reader \
  --scope /subscriptions/<subscription-id>/resourceGroups/my-rg


7. RBAC in Azure DevOps pipelines
Suppose an Azure DevOps pipeline needs to deploy an application to Azure.

The pipeline uses a Service Connection.

The identity behind that service connection needs the appropriate Azure permissions.

For example:
Operation	Possible permission
Read Azure resources	Reader
Deploy resources	Contributor or more narrowly scoped custom role
Pull container image	AcrPull
Push container image	AcrPush
Retrieve Key Vault secrets	Key Vault Secrets User
Assign Azure roles	Appropriate role-assignment permissions

Do not automatically grant Owner permissions to deployment pipelines.
8. RBAC best practices
- Follow least privilege.
- Assign permissions to groups where practical.
- Avoid giving everyone Owner access.
- Use separate roles for development and production.
- Review role assignments periodically.
- Remove unnecessary access.
- Use managed identities where possible.
- Avoid assigning permissions at subscription scope when resource-group scope is sufficient.
- Use Privileged Identity Management (PIM) for eligible privileged roles.
Interview question: What is RBAC in Azure?

RBAC is an authorization mechanism used to control who can access Azure resources and what actions they can perform. It works using role assignments consisting of a security principal, role definition and scope. In my projects, I follow least privilege by giving developers read access, deployment identities only the required deployment permissions, and administrators controlled privileged access.

11.8 Branch Protection
1. What is Branch Protection?
Branch Protection is a security mechanism used to prevent unauthorized or unreviewed changes from being pushed directly to important Git branches.

In Azure Repos, this is primarily implemented using Branch Policies and repository permissions.

Important branches commonly protected include:
- main
- master
- production
- release
- develop
2. Why do we need Branch Protection?
Imagine a project with ten developers.

All developers are working on the same application.

One developer accidentally pushes incomplete code directly to the main branch.

This can cause:
- Build failures.
- Production deployment issues.
- Application bugs.
- Configuration problems.
- Security vulnerabilities.
Branch protection ensures that code changes follow a review and approval process.
3. Common Branch Protection policies
A. Require Pull Requests

Developers cannot directly push changes to protected branches.

They must create Pull Requests.

Example workflow:
main
 |
 | Create feature branch
 |
feature/login
 |
 | Code changes
 |
 | Push changes
 |
Pull Request
 |
 | Code Review
 |
 | Build Validation
 |
 | Approval
 |
Merge into main


B. Minimum number of reviewers

Require one or more reviewers before a PR can be merged.

For example:
- Minimum reviewers: 2
- Request approval from a team lead.
- Require approval from a code owner.
C. Build Validation

Automatically execute a pipeline when a PR is created or updated.

For example:
- Compile the application.
- Run unit tests.
- Run SonarQube analysis.
- Run security checks.
- Verify build success.
The PR should not be completed if required build validation fails.

D. Comment resolution

All active PR comments must be resolved before merging.

E. Limit merge types

Administrators can control which merge strategies are permitted.

For example:
- Squash merge
- Merge commit
- Rebase
- Rebase with fast-forward
F. Work item linking

Require PRs to be associated with Azure Boards work items.

This improves traceability.
4. How to configure Branch Protection in Azure DevOps
Steps:
1. Open Azure DevOps.
2. Go to Repos.
3. Select Branches.
4. Locate the main branch.
5. Click the three-dot menu.
6. Select Branch Policies.
7. Enable minimum reviewers.
8. Enable build validation.
9. Enable comment resolution.
10. Configure work item linking if required.
11. Save the policies.








learn.microsoft.com


5. Example: Real-world branching strategy
Consider a banking application.
main
 |
 |---- release/1.0
 |
 |---- develop
        |
        |---- feature/login
        |
        |---- feature/payment
        |
        |---- bugfix/transaction


Typical workflow:
1. Developer creates a feature branch from develop.
2. Developer implements changes.
3. Developer commits and pushes code.
4. Developer raises PR into develop.
5. Reviewer checks the changes.
6. CI pipeline runs.
7. PR gets approved.
8. Changes are merged.
9. Release branch is prepared.
10. Final release is merged into main according to the release process.
6. Branch Protection best practices
- Protect main and release branches.
- Disable direct pushes for normal developers.
- Require PR approvals.
- Require successful build validation.
- Require comments to be resolved.
- Use code-owner approvals for critical areas.
- Prevent unauthorized force pushes.
- Restrict branch deletion.
- Review branch policies periodically.
Interview question: What is Branch Protection?

Branch Protection is a mechanism used to protect critical Git branches from unauthorized changes. In Azure DevOps, we configure branch policies such as mandatory pull requests, minimum reviewers, build validation, comment resolution and work item linking. This ensures that only reviewed and validated code is merged into important branches.

11.9 Pipeline Permissions
1. What are Pipeline Permissions?
Pipeline Permissions control which users, groups and pipelines can access or execute specific Azure DevOps resources.

These resources include:
- Pipelines
- Service Connections
- Variable Groups
- Secure Files
- Agent Pools
- Environments
- Repositories
- Deployment resources
The objective is to ensure that only authorized users and pipelines can access sensitive resources.
2. Why are Pipeline Permissions important?
Consider a real-world scenario.

Your organization has three pipelines:
1. Development pipeline
2. QA pipeline
3. Production pipeline
The production pipeline has access to:
- Production service connection.
- Production database credentials.
- Production Key Vault.
- Production Kubernetes cluster.
If every developer can execute the production pipeline, they may accidentally deploy untested code to production.

Pipeline permissions help restrict access.
3. Important permission types
A. Pipeline permissions for Service Connections

A service connection can be restricted to specific pipelines.

Example:
- Dev pipeline → Dev service connection.
- QA pipeline → QA service connection.
- Production pipeline → Production service connection.
This prevents an unauthorized pipeline from using production credentials.

B. Variable Group permissions

Variable Groups may contain sensitive configuration values.

For example:

Production-Variables
- DB_PASSWORD
- API_TOKEN
- DB_CONNECTION_STRING
You should restrict access to the pipelines and users that actually require these variables.

C. Agent Pool permissions

Agent Pools control which pipelines can use specific build agents.

For example:
- Development pool.
- QA pool.
- Production deployment pool.
You can restrict production agent pool access to authorized deployment pipelines.

D. Environment permissions

Azure DevOps Environments can be used to manage deployment targets and deployment controls.

Example:
- Development
- QA
- UAT
- Production
You can configure:
- Approvals.
- Branch control checks.
- Exclusive lock checks.
- Pipeline permissions.
- Deployment history.
E. Secure Files permissions

Secure Files are used to store sensitive files such as:
- Signing certificates.
- Private keys.
- Provisioning profiles.
- Configuration files.
Access should be restricted to authorized pipelines.
4. Approvals and Checks
Approvals and Checks allow organizations to control when a pipeline can access a protected resource.

For example, before production deployment:
1. Build completes.
2. Security scanning completes.
3. Deployment approval is requested.
4. Authorized manager reviews the release.
5. Manager approves.
6. Pipeline deploys the application.
Common checks include:
Check	Purpose
Manual approval	Requires human approval
Branch control	Restricts allowed source branches
Business hours	Allows execution during specified hours
Required template	Enforces approved pipeline templates
Exclusive lock	Prevents conflicting deployments
REST API check	Validates external conditions
Azure Function check	Calls an Azure Function for validation

Important: Approvals and checks are configured on protected resources such as environments and service connections, rather than being ordinary YAML steps that the pipeline author can simply remove.
5. Example: Production approval in YAML
trigger:
- main

stages:

- stage: Build
  jobs:
  - job: BuildApplication
    steps:
    - script: echo "Building application"

- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: ProductionDeployment
    environment: Production
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to production"


Here, Production is an Azure DevOps Environment.

An administrator can configure manual approval and other checks on that environment.

The pipeline will wait for the required checks before deployment.
6. Pipeline Permission Best Practices
- Restrict service connection access.
- Restrict production environment access.
- Protect production variable groups.
- Use dedicated agent pools for sensitive workloads.
- Require approval before production deployment.
- Use branch control checks.
- Avoid granting all users administrator permissions.
- Audit pipeline execution history.
- Use separate service connections for each environment.
Interview question: How do you secure Azure DevOps pipelines?

I secure pipelines by restricting service connection permissions, protecting secret variable groups, controlling agent pool access, implementing branch policies and configuring environment approvals. For production deployments, I ensure that only authorized pipelines can use production service connections and that the deployment goes through the required approval process.

11.10 SonarQube Integration
Important DevSecOps interview topic
1. What is SonarQube?
SonarQube is a static code analysis tool used to identify bugs, vulnerabilities, security hotspots and code quality issues in application source code.

It helps developers maintain clean, secure and maintainable code.

SonarQube supports several programming languages, including:
- Java
- Python
- JavaScript
- TypeScript
- C#
- C++
- Go
- PHP
2. Why do we use SonarQube?
Suppose developers write Java code for a banking application.

The code may contain:
- Hardcoded passwords.
- SQL injection vulnerabilities.
- Duplicate code.
- Unused variables.
- Improper exception handling.
- Potential bugs.
- Poor coding practices.
If these issues reach production, they may create application vulnerabilities and maintenance problems.

SonarQube analyzes the code and reports these issues before deployment.
3. Important SonarQube concepts
A. Static Application Security Testing (SAST)

SAST analyzes source code without executing the application.

It identifies potentially insecure coding patterns.

Example:
String query =
    "SELECT * FROM users WHERE username = '"
    + username + "'";


This can introduce SQL injection vulnerabilities.

SonarQube can identify potentially dangerous code patterns and provide remediation guidance.

B. Bugs

Bugs are coding issues that may cause incorrect application behavior.

Example:
String name = null;
System.out.println(name.length());


This may cause a NullPointerException.

C. Vulnerabilities

Vulnerabilities are security weaknesses that may be exploited by attackers.

Examples include:
- SQL injection.
- Weak cryptography.
- Insecure authentication.
- Unsafe data handling.
D. Code Smells

Code smells are coding practices that make code difficult to maintain.

Examples:
- Duplicate code.
- Very long methods.
- Complex conditional statements.
- Unused variables.
- Poor naming conventions.
E. Security Hotspots

Security Hotspots are code sections requiring manual security review.

They are not necessarily confirmed vulnerabilities.

For example, using a cryptographic API may require checking whether it has been implemented securely.

F. Quality Gate

A Quality Gate is a set of conditions that determines whether the analyzed code meets predefined quality standards.

Example conditions:
Condition	Example
New code coverage	At least 80%
New code bugs	0
New code vulnerabilities	0
New code duplication	Below 3%
Security rating	A

These are example project-specific thresholds, not universal defaults.

If the Quality Gate fails, the pipeline can be configured to fail.
4. How SonarQube works
Developer pushes code to Git


Azure DevOps CI Pipeline
Checkout and compile source code

SonarQube Scanner
Analyzes source code and generates analysis report

SonarQube Server
Processes and evaluates analysis

Quality Gate
Pass or Fail

Continue or Stop Pipeline


5. SonarQube architecture
Important components:

SonarQube Server

Responsible for:
- Managing projects.
- Processing analysis reports.
- Managing quality profiles.
- Managing quality gates.
- Displaying analysis results.
- Managing users and permissions.
SonarScanner

The scanner runs during the CI pipeline and analyzes the source code.

SonarQube Database

Stores analysis-related information and configuration data.

SonarQube Web Interface

Used by developers and administrators to view reports, vulnerabilities, code smells and quality gates.
6. How to integrate SonarQube with Azure DevOps
Step 1: Install or access SonarQube Server.

Step 2: Open Azure DevOps.

Step 3: Navigate to Organization Settings or Project Settings as applicable.

Step 4: Install the SonarQube extension from the Visual Studio Marketplace if required by your integration.

Step 5: Open Project Settings → Service Connections.

Step 6: Create a SonarQube service connection.

Step 7: Configure the SonarQube server URL and authentication token.

Step 8: Create a SonarQube project.

Step 9: Configure the analysis in your pipeline.








docs.sonarsource.com


7. Azure DevOps YAML pipeline with SonarQube
Example Java Maven project:
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- task: SonarQubePrepare@7
  inputs:
    SonarQube: 'SonarQube-Service-Connection'
    scannerMode: 'cli'
    configMode: 'manual'
    cliProjectKey: 'payment-service'
    cliProjectName: 'Payment Service'
    cliSources: 'src'

- task: Maven@4
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean verify'
    publishJUnitResults: true

- task: SonarQubeAnalyze@7

- task: SonarQubePublish@7
  inputs:
    pollingTimeoutSec: '300'


Note: The example uses CLI scanner mode to illustrate the workflow. For Maven-specific projects, you can also use the Maven scanner mode and its corresponding preparation configuration. The SonarQube extension and server version must support the selected task versions.
8. What happens if the Quality Gate fails?
Suppose your Quality Gate has the following conditions:
- New vulnerabilities must be zero.
- New bugs must be zero.
- Code coverage must be above 80%.
The developer pushes code.

SonarQube identifies:
- Two new bugs.
- One security vulnerability.
- Coverage of 65%.
The Quality Gate fails.

The pipeline should not proceed to the deployment stage if you have configured the Quality Gate as a mandatory gate.

This prevents poor-quality or insecure code from reaching production.
9. SonarQube best practices
- Run analysis during CI.
- Configure Quality Gates.
- Analyze pull requests.
- Monitor new code rather than only historical issues.
- Fix critical vulnerabilities first.
- Maintain appropriate code coverage.
- Secure SonarQube authentication tokens.
- Restrict project administration.
- Integrate SonarQube with PR validation.
- Avoid allowing deployments when mandatory security gates fail.
10. SonarQube vs SonarLint
SonarQube	SonarLint
Centralized code analysis platform	IDE-based code analysis
Used by teams	Used by individual developers
Provides project dashboards	Provides feedback in IDE
Integrates with CI/CD	Integrates with development environment
Quality Gates	Helps identify issues while coding

Interview question: How do you integrate SonarQube into Azure DevOps?

I create a SonarQube project and configure a SonarQube service connection in Azure DevOps. Then I add SonarQube preparation, analysis and publishing tasks to the CI pipeline. When developers push code, the scanner analyzes the source code and identifies bugs, vulnerabilities, code smells and coverage issues. SonarQube evaluates the analysis against the configured Quality Gate. If the Quality Gate fails, I configure the pipeline to block further deployment.

11.11 Trivy Image Scanning
Very important for Docker and Kubernetes interviews
1. What is Trivy?
Trivy is an open-source security scanner developed by Aqua Security.

It is used to scan:
- Docker images.
- Container images.
- Filesystems.
- Git repositories.
- Kubernetes configurations.
- Infrastructure as Code files.
- Application dependencies.
It identifies security vulnerabilities and misconfigurations.
2. Why do we use Trivy?
Suppose your development team creates a Docker image for a Java application.

The image contains:
- Ubuntu base image.
- OpenJDK.
- Maven dependencies.
- Application JAR file.
One of the underlying operating system packages may contain a known security vulnerability.

If you deploy this image directly to Kubernetes, your application environment may be exposed to security risks.

Trivy scans the image and identifies vulnerabilities before deployment.
3. What does Trivy scan?
A. Container Image Scanning

Scans Docker images for known vulnerabilities in:
- OS packages.
- Application libraries.
- Dependencies.
- Installed packages.
Example:
trivy image nginx:latest


B. Filesystem Scanning

Scans application files and dependencies.
trivy fs .


C. Repository Scanning

Scans a Git repository for vulnerabilities and misconfigurations.
trivy repo .


D. Configuration Scanning

Scans configuration files such as:
- Dockerfile.
- Kubernetes YAML.
- Terraform files.
- Kubernetes manifests.
Example:
trivy config .


E. Secret Scanning

Identifies exposed secrets in supported scanned content.

Example:
trivy fs --scanners secret .


4. What are CVE and CVSS?
These are very important concepts in vulnerability scanning interviews.

CVE – Common Vulnerabilities and Exposures

CVE is a standardized identifier assigned to publicly known cybersecurity vulnerabilities.

Example:

CVE-2024-12345

It identifies a particular vulnerability.

CVSS – Common Vulnerability Scoring System

CVSS is a system for measuring the severity of security vulnerabilities.

Typical severity levels:
Severity	Meaning
Critical	Extremely serious vulnerability
High	Serious vulnerability
Medium	Moderate vulnerability
Low	Lower-severity vulnerability
Unknown	Severity information unavailable

A CVSS score can range from 0.0 to 10.0.
CVSS score	Severity
0.0	None
0.1–3.9	Low
4.0–6.9	Medium
7.0–8.9	High
9.0–10.0	Critical

5. How Trivy works
Docker Image
Application + OS packages + dependencies

Trivy Scanner
Analyzes installed packages and configuration

Vulnerability Database
Checks known vulnerability information

Security Report
Lists CVEs and severity levels

PASS
Continue pipeline

FAIL
Block deployment



6. How to install Trivy
For Ubuntu-based Linux:
sudo apt-get update

sudo apt-get install -y wget apt-transport-https gnupg

wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list

sudo apt-get update

sudo apt-get install -y trivy


Verify installation:
trivy --version


7. Scan a Docker image
Example:
trivy image nginx:latest


This command scans the image and displays vulnerability information.

To scan only high and critical vulnerabilities:
trivy image \
  --severity HIGH,CRITICAL \
  nginx:latest


To generate a JSON report:
trivy image \
  --format json \
  --output trivy-report.json \
  nginx:latest


To fail the pipeline if high or critical vulnerabilities are found:
trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  myapp:1.0


The --exit-code 1 option returns a failure exit code when matching vulnerabilities are detected.
8. Trivy integration in Azure DevOps CI/CD
Consider this application deployment workflow:
1. Developer pushes code to Azure Repos.
2. Azure DevOps triggers CI pipeline.
3. Maven builds the Java application.
4. SonarQube analyzes source code.
5. Docker image is created.
6. Trivy scans the Docker image.
7. If scanning passes, image is pushed to ACR.
8. CD pipeline deploys the image to AKS.
DevSecOps CI/CD workflow
1. Git push to Azure Repos
2. Azure DevOps CI pipeline
3. Maven build and unit tests
4. SonarQube source code scanning
5. Docker image build
6. Trivy container image scanning
7. Push image to Azure Container Registry
8. Deploy to Azure Kubernetes Service
9. Monitor application

9. Complete Azure DevOps YAML example with Trivy
The following example illustrates a Docker build and security scan before pushing the image to ACR.
trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
  imageName: 'myapp'
  imageTag: '$(Build.BuildId)'
  registry: 'myacr.azurecr.io'

steps:

# Checkout source code
- checkout: self

# Build Docker image
- script: |
    docker build \
      -t $(registry)/$(imageName):$(imageTag) .
  displayName: 'Build Docker Image'

# Install Trivy
- script: |
    sudo apt-get update
    sudo apt-get install -y wget gnupg
    wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
      | gpg --dearmor \
      | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

    echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" \
      | sudo tee /etc/apt/sources.list.d/trivy.list

    sudo apt-get update
    sudo apt-get install -y trivy
  displayName: 'Install Trivy'

# Scan Docker image
- script: |
    trivy image \
      --exit-code 1 \
      --severity HIGH,CRITICAL \
      $(registry)/$(imageName):$(imageTag)
  displayName: 'Trivy Security Scan'

# Push only after successful scan
- task: Docker@2
  displayName: 'Push Image to ACR'
  inputs:
    command: 'push'
    containerRegistry: 'ACR-Service-Connection'
    repository: '$(imageName)'
    tags: |
      $(imageTag)


Important:
- The Docker image is built first.
- Trivy scans the locally built image.
- The scanner returns a non-zero exit code for high or critical vulnerabilities.
- If the scan fails, subsequent pipeline steps are skipped by default.
- Only a successfully scanned image proceeds to the ACR push step.
For a production implementation, pin the Trivy version, use a controlled vulnerability database update process, publish scan reports, and use an approved exception process for accepted risks.
10. Trivy vs SonarQube
This is a very common interview question.
SonarQube	Trivy
Primarily source code analysis	Primarily image, filesystem and configuration scanning
Identifies bugs and code smells	Identifies known dependency and OS vulnerabilities
Performs static code analysis	Performs vulnerability and misconfiguration scanning
Quality Gate	Severity-based scan policies
Used during source code validation	Used during image and infrastructure validation
Detects insecure coding patterns	Detects vulnerable packages and exposed secrets in supported content

Example:

Suppose you have a Java application.

SonarQube checks:
- Java coding quality.
- Bugs.
- Security vulnerabilities in source code.
- Code duplication.
- Code coverage.
Trivy checks:
- Vulnerable Ubuntu packages.
- Vulnerable OpenJDK packages.
- Vulnerable Maven dependencies.
- Docker image vulnerabilities.
- Kubernetes configuration issues.
- Exposed secrets in supported scanned files.
11. Trivy best practices
- Scan every Docker image before pushing to the registry.
- Scan base images.
- Scan application dependencies.
- Block images with unacceptable vulnerabilities.
- Prefer patched and supported base images.
- Keep Trivy and its vulnerability database updated.
- Generate JSON or other machine-readable reports.
- Scan Kubernetes and Terraform configurations.
- Avoid ignoring vulnerabilities without approval.
- Use immutable image tags or image digests for deployment.
- Rescan existing images periodically.
Interview question: How do you integrate Trivy into Azure DevOps?

I integrate Trivy into the CI pipeline after building the Docker image and before pushing it to Azure Container Registry. Trivy scans the image for operating system and application dependency vulnerabilities. I configure severity thresholds, for example HIGH and CRITICAL, and use the --exit-code 1 option to fail the pipeline if unacceptable vulnerabilities are found. Only approved images are pushed to ACR and deployed to AKS.

11.12 Complete Security Implementation in a Real-Time DevOps Project
This is one of the most important sections for an experienced Azure DevOps Engineer interview.

Let's understand how all the above security concepts work together in a real-world banking application.
Project scenario
Suppose you are working on a Java-based banking application.

Your architecture contains:
- Azure Repos – Source code management.
- Azure Pipelines – CI/CD automation.
- SonarQube – Source code security and quality analysis.
- Trivy – Container vulnerability scanning.
- Azure Container Registry – Docker image storage.
- Azure Key Vault – Secrets management.
- AKS – Application deployment.
- Azure RBAC – Access control.
- Service Connections – Secure pipeline authentication.
Complete architecture
Secure Azure DevOps architecture
Developer
Writes Java application code

Azure Repos
Git, PR reviews and branch protection

Azure DevOps CI Pipeline
Build and unit testing
SonarQube
Source code analysis

Trivy
Image vulnerability scan



Azure Container Registry
Stores approved Docker images

Azure DevOps CD Pipeline
Secure service connection and approval checks

Azure Kubernetes Service
Application deployment
Security services across the pipeline
Azure Key Vault – Stores secrets

Azure RBAC – Controls access

Managed Identity / WIF – Authentication

Pipeline permissions – Resource protection



Step-by-step project explanation
Step 1: Source code security

Developers push code to Azure Repos.

We configure branch policies on the main branch:
- Mandatory Pull Requests.
- Minimum two reviewers.
- Build validation.
- Comment resolution.
- Restricted direct pushes.
Step 2: CI pipeline security

Azure DevOps triggers the CI pipeline.

The pipeline:
- Checks out source code.
- Compiles the Java application.
- Executes unit tests.
- Runs SonarQube analysis.
- Checks the Quality Gate.
If the mandatory Quality Gate fails, the pipeline stops.

Step 3: Container image security

After successful code validation:
- Docker image is created.
- Trivy scans the image.
- Critical and high vulnerabilities are checked.
- The pipeline fails if unacceptable vulnerabilities are detected.
Step 4: Secure image storage

After successful scanning, the image is pushed to Azure Container Registry.

The pipeline uses a dedicated service connection with only the required registry permissions.

Step 5: Secret management

Database credentials and API keys are stored in Azure Key Vault.

The pipeline retrieves secrets using an authorized identity.

Secrets are not hardcoded in the repository or Dockerfile.

Step 6: CD pipeline security

The CD pipeline uses a secure service connection.

It retrieves deployment credentials and accesses the AKS cluster.

Step 7: Production deployment

Before deploying to production:
- Branch policies are validated.
- Production approvals are checked.
- Service connection permissions are verified.
- RBAC permissions are enforced.
After successful approval, the application is deployed to AKS.

Step 8: Monitoring

Monitor application logs, deployment activities, security alerts and infrastructure events.

11.13 Important Interview Questions and Answers
These are practical questions that interviewers commonly ask Azure DevOps and DevSecOps engineers.
Q1. How do you secure an Azure DevOps pipeline?
Answer:

I follow multiple security practices:
1. Use secure service connections.
2. Prefer Workload Identity Federation.
3. Store credentials in Azure Key Vault.
4. Use secret pipeline variables.
5. Implement branch protection.
6. Restrict pipeline permissions.
7. Apply RBAC.
8. Integrate SonarQube for source code analysis.
9. Integrate Trivy for container scanning.
10. Configure approvals before production deployment.
Q2. What is the difference between authentication and authorization?
Answer:

Authentication verifies who you are, whereas authorization determines what you are allowed to do.

Example:
- Authentication: Microsoft Entra ID verifies the identity of a pipeline.
- Authorization: Azure RBAC determines whether that pipeline can deploy resources.
Q3. What happens if a secret is accidentally committed to Git?
Answer:

First, I immediately revoke or rotate the exposed credential because deleting it from the latest commit does not guarantee that it is no longer accessible.

Then:
1. Identify the exposed secret.
2. Revoke or rotate it.
3. Check access logs for suspicious activity.
4. Remove the secret from the repository history if appropriate.
5. Store the replacement in Azure Key Vault.
6. Enable secret scanning to prevent recurrence.
Q4. What is the difference between Azure Key Vault and Azure DevOps Variable Groups?
Answer:

Azure Key Vault is a centralized service for storing and managing secrets, keys and certificates.

Azure DevOps Variable Groups are used to share configuration variables across multiple pipelines.

Variable Groups can also be linked to Azure Key Vault to retrieve secrets dynamically.
Q5. What is the difference between Service Connection and Managed Identity?
Answer:

A Service Connection is an Azure DevOps resource that allows pipelines to authenticate with external services.

Managed Identity is an identity provided by Microsoft Entra ID to Azure resources for passwordless authentication.

For example, an Azure DevOps pipeline can use a federated service connection to deploy to Azure, while an application running on an Azure VM can use its Managed Identity to access Key Vault.
Q6. What is the difference between Azure RBAC and Azure DevOps permissions?
Answer:

Azure RBAC controls access to Azure resources such as VMs, AKS, Storage and Key Vault.

Azure DevOps permissions control access to DevOps resources such as repositories, pipelines, agent pools, service connections and environments.
Q7. What is the difference between SonarQube and Trivy?
Answer:

SonarQube primarily analyzes source code to identify bugs, code smells and security vulnerabilities.

Trivy scans container images, operating system packages, application dependencies and infrastructure configurations to identify known vulnerabilities and misconfigurations.

I use both in the CI pipeline to implement DevSecOps.
Q8. How do you prevent unauthorized production deployments?
Answer:

I protect the production branch using branch policies, restrict production service connection permissions, configure environment approvals and checks, and assign only the required RBAC permissions to the deployment identity.
Q9. What is the principle of least privilege?
Answer:

The principle of least privilege means giving users, applications and pipelines only the permissions necessary to perform their assigned tasks.

For example, if a pipeline only needs to pull Docker images, I assign AcrPull instead of granting full Contributor or Owner access.
Q10. What is Workload Identity Federation?
Answer:

Workload Identity Federation allows Azure DevOps to authenticate with Microsoft Entra ID using OIDC tokens instead of storing long-lived client secrets.

Azure DevOps requests an identity token, Microsoft Entra ID validates the federated identity configuration, and an access token is issued for authorized Azure resources.

It improves security by eliminating the need to store and rotate client secrets.
Q11. What is the difference between a vulnerability and a security hotspot in SonarQube?
Answer:

A vulnerability is a security weakness that may be exploitable.

A security hotspot is a piece of code that requires manual review to determine whether it introduces a security risk.
Q12. How do you handle vulnerabilities detected by Trivy?
Answer:

I check the CVE details, severity, affected package and available fixes. Then I update the vulnerable package or base image, rebuild the Docker image and run Trivy again. If the vulnerability cannot be fixed immediately, I follow the organization's risk acceptance and exception process.
Q13. What happens if Trivy detects a critical vulnerability?
Answer:

If the project security policy blocks critical vulnerabilities, the pipeline fails and the image is not pushed to the production registry. The development team fixes the vulnerability, rebuilds the image and runs the security scan again.
Q14. What are Azure DevOps approvals and checks?
Answer:

Approvals and Checks are controls used to protect pipeline resources and deployments. They can require manual approvals, restrict allowed branches, enforce templates, validate external conditions and prevent conflicting deployments.
Q15. How do you secure production and development environments separately?
Answer:

I use separate service connections, Key Vaults or appropriately isolated secrets, variable groups, RBAC assignments and deployment environments. Development pipelines receive development permissions, while production pipelines have restricted access and require additional approvals.

11.14 Quick Revision – Important Commands and YAML
Topic	Important command/task
Managed Identity	az vm identity assign
RBAC	az role assignment create
Key Vault – Store secret	az keyvault secret set
Key Vault – Retrieve secret	az keyvault secret show
Key Vault pipeline integration	AzureKeyVault@2
SonarQube preparation	SonarQubePrepare@7
SonarQube analysis	SonarQubeAnalyze@7
SonarQube publishing	SonarQubePublish@7
Trivy image scan	trivy image nginx:latest
Trivy filesystem scan	trivy fs .
Trivy configuration scan	trivy config .
Trivy severity filter	'--severity HIGH,CRITICAL
Trivy pipeline failure	'--exit-code 1
Azure service connection	Azure Resource Manager
Branch protection	Branch Policies
Production deployment security	Approvals and Checks

11.15 Most Important Topics to Prepare
For an Azure DevOps Engineer interview, prioritize these topics:
Priority	Topic	What you must explain
Very high	Azure Key Vault	Secret storage and pipeline integration
Very high	Service Connections	Authentication and WIF
Very high	RBAC	Roles, scopes and least privilege
Very high	SonarQube	CI integration and Quality Gate
Very high	Trivy	Docker image scanning and CVEs
High	Managed Identity	System vs user assigned
High	Branch Protection	PR policies and build validation
High	Pipeline Permissions	Resource access and approvals
High	Secret Management	Rotation and secret leakage
High	Secure Variables	Secret variables and variable groups

Final interview preparation tip
Do not just memorize definitions. Be prepared to explain one complete scenario:

"A developer pushes code to Azure Repos. How do you make sure that only secure and approved code reaches AKS production?"

Your answer should cover:
1. Branch protection and PR approvals.
2. SonarQube source code scanning.
3. Trivy Docker image scanning.
4. Secure image publishing to ACR.
5. Azure Key Vault secret management.
6. Service Connection authentication using WIF.
7. Azure RBAC permissions.
8. Production approvals and checks.
9. Secure deployment to AKS.
If you can explain this complete workflow confidently, you will be able to answer many scenario-based DevSecOps interview questions.
