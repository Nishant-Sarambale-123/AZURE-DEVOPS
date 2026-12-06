# **Infrastructure as Code (IaC) – Complete Azure DevOps Interview Notes**

These notes cover **Infrastructure as Code (IaC) in Azure DevOps**, from basic concepts to advanced implementation, practical YAML pipelines, Terraform commands, ARM templates, Bicep, remote state management, service connections, troubleshooting, and scenario-based interview questions.

The explanations are structured for an AWS DevOps Engineer learning Azure DevOps, so you can understand the concepts and explain them confidently in interviews.

# **1. Infrastructure as Code (IaC)**

## **1.1 What is Infrastructure as Code?**

Infrastructure as Code (IaC) is the practice of creating, configuring, managing, and provisioning infrastructure using code instead of manually creating resources through cloud provider portals.

Traditionally, administrators create infrastructure manually through cloud consoles.

For example, if we need to create:

- Virtual Machines
- Virtual Networks
- Subnets
- Network Security Groups
- Storage Accounts
- Load Balancers
- Kubernetes Clusters
- Databases

We can create each resource manually through the Azure Portal.

However, with IaC, we define the required infrastructure in configuration files and execute those files using tools such as Terraform, ARM templates, or Bicep.

**Example:**

Instead of manually creating an Azure Virtual Machine, we write Terraform code:

```
resource "azurerm_linux_virtual_machine" "vm" {
  name                = "dev-linux-vm"
  resource_group_name = "dev-rg"
  location            = "Central India"
  size                = "Standard_B2s"

  admin_username = "azureuser"

  network_interface_ids = [
    azurerm_network_interface.nic.id
  ]

  admin_ssh_key {
    username   = "azureuser"
    public_key = file("~/.ssh/id_rsa.pub")
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
}
```

Terraform reads this configuration and provisions the required Azure infrastructure through Azure APIs.

## **1.2 Why do we need IaC?**

IaC solves several infrastructure management problems.

| Traditional approach                | IaC approach               |
| ----------------------------------- | -------------------------- |
| Manual infrastructure creation      | Automated provisioning     |
| Time-consuming                      | Faster deployment          |
| Human errors possible               | Consistent deployment      |
| Difficult to reproduce environments | Repeatable infrastructure  |
| Configuration differences           | Standardized configuration |
| Manual tracking                     | Version-controlled code    |
| Difficult rollback                  | Version-controlled changes |
| Limited automation                  | CI/CD integration          |

### **Benefits of IaC**

**1. Automation**

Infrastructure can be provisioned automatically without manual intervention.

**2. Consistency**

The same infrastructure configuration can be deployed across Development, QA, UAT, and Production.

**3. Version control**

IaC files can be stored in Git repositories such as Azure Repos or GitHub.

**4. Reusability**

We can create reusable Terraform modules, ARM templates, and Bicep modules.

**5. Faster provisioning**

Multiple infrastructure resources can be provisioned together.

**6. Disaster recovery**

Infrastructure can be recreated from code if the existing infrastructure is lost.

**7. Reduced configuration drift**

IaC helps identify differences between the infrastructure defined in code and the actual deployed infrastructure.

**8. Auditability**

Every infrastructure change can be tracked through Git commits and Pull Requests.

## **1.3 Declarative vs Imperative IaC**

There are two major approaches to defining infrastructure.

### **Declarative approach**

In declarative IaC, we specify the desired final state of the infrastructure.

The tool determines the actions required to reach that state.

Example:

```
resource "azurerm_resource_group" "rg" {
  name     = "dev-rg"
  location = "Central India"
}
```

We tell Terraform what infrastructure we want.

Terraform determines how to create or update it.

### **Imperative approach**

In imperative IaC, we specify the exact sequence of commands or actions required to create infrastructure.

Example:

```
az group create \
  --name dev-rg \
  --location centralindia
```

Here, we explicitly tell Azure CLI to create the resource group.

### **Comparison**

| Declarative                               | Imperative                        |
| ----------------------------------------- | --------------------------------- |
| Defines desired state                     | Defines execution steps           |
| Tool determines required actions          | User specifies actions            |
| Easier to maintain complex infrastructure | Requires managing execution logic |
| Terraform, Bicep, ARM                     | Azure CLI scripts, shell scripts  |

**Interview question: Is Terraform declarative or imperative?**

Answer: Terraform is primarily a declarative Infrastructure as Code tool. We define the desired infrastructure state, and Terraform calculates the actions required to achieve that state.

# **2. Terraform Integration with Azure DevOps**

## **2.1 What is Terraform?**

Terraform is an open-source Infrastructure as Code tool developed by HashiCorp.

It allows DevOps engineers to provision and manage infrastructure across multiple cloud providers using configuration files written in HashiCorp Configuration Language (HCL).

Terraform supports:

- Microsoft Azure
- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)
- Kubernetes
- VMware
- GitHub
- Many other providers

Official website: [Terraform Documentation](https://developer.hashicorp.com/terraform?utm_source=chatgpt.com)

## **2.2 Why do we use Terraform with Azure DevOps?**

Terraform can be integrated with Azure DevOps to automate infrastructure provisioning through CI/CD pipelines.

For example, suppose we need to create infrastructure for an application.

Required Azure resources:

- Resource Group
- Virtual Network
- Subnet
- Network Security Group
- Virtual Machine
- Storage Account

We write Terraform configuration files and store them in Azure Repos.

Then Azure Pipelines automatically execute Terraform commands.

The pipeline can perform:

1. Terraform initialization.
2. Terraform validation.
3. Terraform formatting check.
4. Terraform plan.
5. Manual approval.
6. Terraform apply.
7. Infrastructure deployment verification.

## **2.3 Terraform architecture**

[Terraform Workflow Process Explained | Build5Nines](https://images.openai.com/static-rsc-4/-hIjd4NPu1BOmT9yCYEqMD7dSczAH0ekS8ufhNZETtTrO0aJpZ6fpfmgHQGxQXeNnufildwiD1cDUVrFCo0siQ7vyHX5spwwO2n8chhTlKXeRNpexzn0bGRIhxK0R9_ZeFgYKMTq6MnBMdFFEcw4kE6Bgq6VARwCh6aWYIIYh84?purpose=inline)

[build5nines.com](https://build5nines.com/terraform-workflow-process-explained/?utm_source=chatgpt.com)

Important Terraform components:

**1. Terraform Configuration Files**

These files define the desired infrastructure.

Common file extensions:

- `.tf`
- `.tfvars`

Example:

```
main.tf
variables.tf
outputs.tf
providers.tf
terraform.tfvars
```

**2. Terraform Core**

Terraform Core reads configuration files and determines the actions required to create, modify, or destroy infrastructure.

**3. Terraform Providers**

Providers allow Terraform to communicate with external platforms.

Examples:

- AzureRM provider
- AWS provider
- Kubernetes provider
- GitHub provider

Example:

```
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

**4. Terraform State File**

Terraform maintains information about the infrastructure it manages.

By default, the state file is named:

```
terraform.tfstate
```

It stores resource information, IDs, attributes, and relationships.

**5. Cloud APIs**

Terraform communicates with Azure through Azure Resource Manager APIs using the AzureRM provider.

## **2.4 Important Terraform files**

| File                  | Purpose                                         |
| --------------------- | ----------------------------------------------- |
| `main.tf`             | Defines infrastructure resources                |
| `variables.tf`        | Declares input variables                        |
| `terraform.tfvars`    | Provides variable values                        |
| `outputs.tf`          | Defines output values                           |
| `providers.tf`        | Defines cloud providers                         |
| `versions.tf`         | Defines Terraform/provider version requirements |
| `backend.tf`          | Defines remote state backend                    |
| `.terraform.lock.hcl` | Locks provider dependency selections            |

### **Example project structure**

```
terraform-project/
│
├── main.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
├── providers.tf
├── backend.tf
│
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── virtual-machine/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## **2.5 Terraform integration workflow**

[Hello World CI/CD Pipeline for Infrastructure As Code in Azure DevOps | by Syed Saad Ahmed | Medium](https://images.openai.com/static-rsc-4/F6mbPeGxmNflF5NUzj0z2h3jB6FQx7vvlm00WSN7knvcs3ICsS3-6VkLDt7MpFsfIh5vpgRHd0jeArC1_lUQWADMTpOuUj6kxAkbGrjHJBf56taGTrNRXysSo_8QqP8d7aVSRu9FeNTR0MUQKaoFKNkpwIgqD87Dw6VBvhVJKHQ?purpose=inline)

[thesaadahmed.medium.com](https://thesaadahmed.medium.com/a-basic-ci-cd-pipeline-for-infrastructure-as-a-code-in-azure-devops-84393a57137c?utm_source=chatgpt.com)

Step-by-step workflow:

1. Developer writes Terraform configuration.
2. Developer commits the code to Azure Repos.
3. Developer creates a Pull Request.
4. Code review is performed.
5. After merging, Azure Pipeline is triggered.
6. Pipeline downloads the Terraform code.
7. Terraform initializes providers and backend.
8. Terraform validates configuration.
9. Terraform generates an execution plan.
10. The plan is reviewed.
11. An approval is obtained if required.
12. Terraform applies the approved changes.
13. Azure resources are provisioned.
14. Pipeline verifies the deployment.

**Interview question: How do you integrate Terraform with Azure DevOps?**

Answer:

I integrate Terraform with Azure DevOps by maintaining Terraform configuration files in Azure Repos and creating YAML pipelines to automate infrastructure provisioning.

The pipeline uses an Azure Resource Manager service connection to authenticate with Azure. It executes Terraform init, validate, plan, and apply commands.

For production environments, I implement Pull Request reviews, plan review, approvals, and remote state management using Azure Storage Account.

# **3. Terraform Commands – Important for Interviews**

Terraform commands are extremely important for practical DevOps interviews.

## **3.1 terraform init**

Initializes the Terraform working directory.

It performs the following operations:

- Downloads required providers.
- Initializes the backend.
- Downloads modules.
- Prepares the working directory.

Command:

```
terraform init
```

When do we use it?

- When starting a new Terraform project.
- When adding a new provider.
- When modifying backend configuration.
- When adding or changing modules.

## **3.2 terraform fmt**

Formats Terraform configuration files according to standard formatting conventions.

```
terraform fmt
```

To check formatting without modifying files:

```
terraform fmt -check
```

## **3.3 terraform validate**

Checks whether Terraform configuration files are syntactically valid and internally consistent.

```
terraform validate
```

Important: `terraform validate` does not verify whether Azure resources can actually be created or whether permissions are sufficient.

## **3.4 terraform plan**

Generates an execution plan.

It identifies which infrastructure resources need to be:

- Created
- Updated
- Replaced
- Destroyed

Command:

```
terraform plan
```

Save the plan:

```
terraform plan -out=tfplan
```

The saved plan can later be applied:

```
terraform apply tfplan
```

## **3.5 terraform apply**

Executes the planned changes and provisions the infrastructure.

```
terraform apply
```

Terraform normally asks for confirmation before proceeding.

For automated pipelines:

```
terraform apply -auto-approve
```

Important: Use `-auto-approve` only when the pipeline has appropriate controls, such as reviewing a saved plan and enforcing production approvals.

## **3.6 terraform destroy**

Destroys infrastructure managed by the Terraform configuration.

```
terraform destroy
```

For automation:

```
terraform destroy -auto-approve
```

This should be protected with strict permissions and approvals.

## **3.7 terraform output**

Displays output values defined in Terraform.

```
terraform output
```

To display a specific output:

```
terraform output resource_group_name
```

## **3.8 terraform state**

Used to inspect and manage Terraform state.

Examples:

```
terraform state list
```

Lists resources tracked in the state file.

```
terraform state show azurerm_resource_group.rg
```

Displays details of a particular resource.

```
terraform state pull
```

Retrieves the current remote state.

Be careful when modifying state manually.

## **3.9 Terraform command summary**

| Command                    | Purpose                                                 |
| -------------------------- | ------------------------------------------------------- |
| `terraform init`           | Initialize Terraform                                    |
| `terraform fmt`            | Format configuration                                    |
| `terraform validate`       | Validate configuration                                  |
| `terraform plan`           | Preview infrastructure changes                          |
| `terraform apply`          | Apply infrastructure changes                            |
| `terraform destroy`        | Destroy infrastructure                                  |
| `terraform output`         | Display output values                                   |
| `terraform state list`     | List managed resources                                  |
| `terraform state show`     | Show resource details                                   |
| `terraform refresh`        | Refresh state from real infrastructure (legacy command) |
| `terraform providers`      | Display provider requirements                           |
| `terraform workspace list` | List workspaces                                         |
| `terraform workspace new`  | Create workspace                                        |
| `terraform graph`          | Generate dependency graph                               |

# **4. Terraform Plan and Apply – Detailed Explanation**

This is one of the most important IaC interview topics.

## **4.1 What is Terraform Plan?**

Terraform Plan is used to preview infrastructure changes before actually implementing them.

It compares:

1. Terraform configuration files.
2. Current Terraform state.
3. Actual infrastructure information retrieved through the provider.

Based on this information, Terraform generates an execution plan.

Example:

Initially, we have:

```
resource "azurerm_resource_group" "rg" {
  name     = "dev-rg"
  location = "Central India"
}
```

When we execute:

```
terraform plan
```

Terraform may show:

```
Plan: 1 to add, 0 to change, 0 to destroy.
```

This means Terraform plans to create one resource group.

Now suppose we update the configuration:

```
resource "azurerm_resource_group" "rg" {
  name     = "dev-rg"
  location = "West India"
}
```

Terraform calculates whether the change can be updated in place or requires replacement.

## **4.2 Terraform Plan symbols**

During Terraform Plan, you will see these symbols:

| Symbol | Meaning                                                               |
| ------ | --------------------------------------------------------------------- |
| `+`    | Create resource                                                       |
| `-`    | Destroy resource                                                      |
| `~`    | Update resource in place                                              |
| `-/+`  | Destroy and recreate resource                                         |
| `+/-`  | Create replacement before destroying the old resource, when supported |
| `<=`   | Read data source                                                      |

Example:

```
+ azurerm_resource_group.rg
```

A new resource will be created.

```
~ azurerm_virtual_machine.vm
```

An existing resource will be updated.

```
-/+ azurerm_network_interface.nic
```

An existing resource will be destroyed and recreated.

## **4.3 What is Terraform Apply?**

Terraform Apply executes the changes generated by the Terraform plan.

Command:

```
terraform apply
```

Terraform displays the planned changes and requests confirmation.

After approval, Terraform:

1. Calls Azure APIs.
2. Creates or updates resources.
3. Deletes resources when required.
4. Updates the state file.

## **4.4 Difference between Plan and Apply**

| Terraform Plan                                   | Terraform Apply                 |
| ------------------------------------------------ | ------------------------------- |
| Previews changes                                 | Executes changes                |
| Does not intentionally provision planned changes | Provisions planned changes      |
| Helps identify errors                            | Performs infrastructure changes |
| Used before deployment                           | Used for deployment             |
| Safer for review                                 | Requires appropriate controls   |

## **4.5 How do you use Plan and Apply in Azure DevOps?**

Recommended production workflow:

**Azure Repos**

Terraform configuration committed

**Terraform Init + Validate**

**Terraform Plan**

Generate and review execution plan

**Manual Approval**

Production change authorization

**Terraform Apply**

Execute the reviewed plan

**Azure Infrastructure Provisioned**

### **Important interview question: Why do we separate Terraform Plan and Apply?**

Answer:

We separate Plan and Apply to introduce a review mechanism before making infrastructure changes.

The Plan stage identifies what Terraform intends to create, modify, or delete. The team reviews the changes and obtains the necessary approval.

After approval, the Apply stage executes the changes.

This reduces accidental infrastructure modifications, particularly in production environments.

# **5. Remote State Management**

## **5.1 What is Terraform State?**

Terraform State is a file that maintains information about infrastructure resources managed by Terraform.

Default state filename:

```
terraform.tfstate
```

Example state information:

- Resource names
- Azure resource IDs
- Resource attributes
- Dependencies
- Provider information
- Resource relationships

Terraform uses state to understand which real-world infrastructure resources correspond to the resources declared in configuration files.

## **5.2 What is Local State?**

By default, Terraform stores state locally in the working directory.

Example:

```
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfstate
```

Problems with local state:

1. Difficult for multiple team members to collaborate.
2. State may be lost if the machine crashes.
3. State is not automatically shared between pipeline agents.
4. Multiple people may work with different state versions.
5. State may contain sensitive information.

Therefore, local state is generally unsuitable for shared production infrastructure.

## **5.3 What is Remote State?**

Remote State means storing Terraform state in a centralized remote storage system instead of storing it locally.

For Azure environments, a commonly used solution is:

**Azure Storage Account with Blob Storage.**

[Medium](https://images.openai.com/static-rsc-4/ebucOfvjFp2gPIV4NriJNLHSko1Z70P1e8I1iVRo6a2FV5Q6xfQVhjyoS1ZMwC25M04p50RxzMBChZGso47TgwEv3hK_xLJIhy2wW4CKv6ht8-ju6hivU3NS2i_bTH0u_Cb52CTuDiJ78LhRHztjkpWlQycVyNmElUUujqws2Hk?purpose=inline)

[medium.com](https://medium.com/%40abishen/designing-a-production-ready-terraform-bootstrap-and-remote-backend-strategy-in-azure-186662d99234?utm_source=chatgpt.com)

Example architecture:

```
Azure DevOps Pipeline
        |
        v
Terraform Commands
        |
        v
AzureRM Provider
        |
        v
Azure Infrastructure

Terraform State
        |
        v
Azure Storage Account
        |
        v
Blob Container
        |
        v
terraform.tfstate
```

## **5.4 Why do we use Remote State?**

**1. Centralized storage**

All team members and pipelines access the same state.

**2. Collaboration**

Multiple engineers can work on the same Terraform infrastructure.

**3. State locking**

Azure Blob Storage supports locking and consistency mechanisms through blob leases.

This helps prevent concurrent state modifications.

**4. Data protection**

Azure Storage provides encryption at rest and access control.

**5. Backup and recovery**

Storage redundancy and blob versioning can help recover previous state versions when configured.

**6. CI/CD integration**

Azure Pipelines can access the same remote state across different pipeline runs.

## **5.5 How to configure Azure Storage for Terraform Remote State?**

First, create an Azure Resource Group.

```
az group create \
  --name terraform-state-rg \
  --location centralindia
```

Create a Storage Account.

```
az storage account create \
  --name tfstatestorage123 \
  --resource-group terraform-state-rg \
  --location centralindia \
  --sku Standard_LRS
```

Create a Blob Container.

```
az storage container create \
  --name tfstate \
  --account-name tfstatestorage123 \
  --auth-mode login
```

Note: The storage account name must be globally unique and meet Azure naming requirements.

## **5.6 Configure Terraform Backend**

Create a `backend.tf` file.

```
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "tfstatestorage123"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"
    use_azuread_auth     = true
  }
}
```

Now execute:

```
terraform init
```

Terraform initializes the Azure Storage backend.

The state file is stored in the Blob Container.

Example:

```
Storage Account
    |
    └── tfstate
          |
          ├── dev.terraform.tfstate
          ├── qa.terraform.tfstate
          └── prod.terraform.tfstate
```

Each environment can have a separate state file.

### **Important: What is State Locking?**

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

For example:

- Engineer A starts Terraform Apply.
- Engineer B starts Terraform Apply against the same state.
- The backend prevents conflicting concurrent state operations.

Azure Blob Storage uses blob leases for state locking.

When the first operation completes, the lock is released.

If a lock gets stuck because of an interrupted process, investigate the active lease and operation before attempting to break it.

### **What is terraform force-unlock?**

It removes a state lock when Terraform cannot automatically release it.

```
terraform force-unlock LOCK_ID
```

Important: Use it only after confirming that no active Terraform operation is using that state. Incorrect use can lead to state corruption.

## **5.7 Important Remote State Interview Questions**

**Q1. Why should we not store Terraform state in GitHub or Azure Repos?**

Answer:

Terraform state can contain sensitive information such as passwords, resource identifiers, and other infrastructure details.

Storing it directly in source control increases the risk of exposing sensitive information.

Instead, we use a secure remote backend such as Azure Blob Storage with proper access control.

**Q2. What happens if the Terraform state file is deleted?**

Answer:

Terraform may lose its mapping between configuration and existing infrastructure. It might attempt to recreate resources or report that resources need to be created.

We should restore the state from a secure backup or use resource import and state recovery procedures.

We should never immediately run Terraform Apply without investigating the state situation.

**Q3. Can multiple developers use the same Terraform state?**

Answer:

Yes. By using remote state management, multiple developers and CI/CD pipelines can work with the same centralized state. State locking prevents conflicting operations.

# **6. ARM Templates**

## **6.1 What are ARM Templates?**

ARM stands for Azure Resource Manager.

ARM Templates are JSON-based Infrastructure as Code templates used to deploy and manage Azure resources.

ARM is the Azure-native deployment and management layer.

Instead of manually creating Azure resources, we define the required resources in a JSON template and deploy it through Azure Resource Manager.

Example resources:

- Virtual Machines
- Virtual Networks
- Storage Accounts
- App Services
- Azure Kubernetes Service
- SQL Databases

Official documentation: [ARM Templates Documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview?utm_source=chatgpt.com)

## **6.2 Why do we use ARM Templates?**

1. Automate Azure resource provisioning.
2. Define infrastructure as JSON code.
3. Maintain consistent infrastructure.
4. Deploy multiple resources together.
5. Integrate with Azure DevOps pipelines.
6. Use parameters for environment-specific configurations.
7. Track infrastructure changes in Git.

## **6.3 ARM Template structure**

An ARM template typically contains the following sections:

| Section          | Purpose                          |
| ---------------- | -------------------------------- |
| `$schema`        | Defines template schema          |
| `contentVersion` | Template version                 |
| `parameters`     | External input values            |
| `variables`      | Internal reusable values         |
| `functions`      | User-defined template functions  |
| `resources`      | Azure resources to deploy        |
| `outputs`        | Values returned after deployment |

## **6.4 ARM Template example**

Let's create an ARM template to deploy an Azure Storage Account.

File: `azuredeploy.json`

```
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",

  "parameters": {
    "storageAccountName": {
      "type": "string"
    }
  },

  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[resourceGroup().location]",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "StorageV2",
      "properties": {
        "supportsHttpsTrafficOnly": true,
        "minimumTlsVersion": "TLS1_2"
      }
    }
  ],

  "outputs": {
    "storageAccountName": {
      "type": "string",
      "value": "[parameters('storageAccountName')]"
    }
  }
}
```

### **Explanation**

**Parameters**

Allow users to provide values during deployment.

```
"parameters": {
  "storageAccountName": {
    "type": "string"
  }
}
```

**Resources**

Defines the actual Azure resources to deploy.

```
"resources": []
```

**Variables**

Stores reusable values inside the template.

**Outputs**

Returns values after deployment.

## **6.5 How to deploy ARM templates?**

Using Azure CLI:

```
az deployment group create \
  --resource-group dev-rg \
  --template-file azuredeploy.json \
  --parameters storageAccountName=mystorageaccount123
```

Using Azure PowerShell:

```
New-AzResourceGroupDeployment `
  -ResourceGroupName "dev-rg" `
  -TemplateFile "azuredeploy.json" `
  -storageAccountName "mystorageaccount123"
```

## **6.6 ARM Template deployment modes**

There are two important deployment modes at resource group scope.

**1. Incremental mode**

This is the default deployment mode.

It creates or updates resources defined in the template but does not delete unrelated existing resources.

**2. Complete mode**

Historically, this mode could delete resources in the resource group that were not included in the template.

Important: Complete mode at resource group scope is deprecated in favor of deployment stacks for deletion management. Understand its historical behavior, but do not treat it as the preferred modern deletion mechanism.

## **6.7 ARM Template functions**

Common ARM functions:

| Function          | Purpose                              |
| ----------------- | ------------------------------------ |
| `parameters()`    | Retrieve parameter value             |
| `variables()`     | Retrieve variable value              |
| `concat()`        | Combine strings                      |
| `resourceGroup()` | Retrieve resource group details      |
| `subscription()`  | Retrieve subscription details        |
| `uniqueString()`  | Generate deterministic unique string |
| `resourceId()`    | Generate resource ID                 |
| `reference()`     | Retrieve resource properties         |
| `if()`            | Conditional expression               |
| `length()`        | Return length of an array or string  |

# **7. Bicep**

## **7.1 What is Bicep?**

Bicep is a domain-specific language developed by Microsoft for deploying Azure resources using Infrastructure as Code.

It provides a simpler and more readable alternative to writing ARM templates directly in JSON.

Bicep files use the `.bicep` extension.

Example:

```
main.bicep
```

Bicep is declarative and Azure-specific.

It is compiled into an ARM JSON template before deployment.

Official documentation: [Bicep Documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview?utm_source=chatgpt.com)

## **7.2 Why do we use Bicep?**

ARM templates use JSON, which can become lengthy and difficult to maintain.

Bicep provides:

- Cleaner syntax.
- Easier readability.
- Less code.
- Strong typing.
- Modules for reusable infrastructure.
- Parameterization.
- Dependency management.
- Native integration with Azure Resource Manager.

## **7.3 ARM vs Bicep example**

Let's create a Storage Account.

**ARM Template JSON:**

```
{
  "type": "Microsoft.Storage/storageAccounts",
  "apiVersion": "2023-01-01",
  "name": "mystorageaccount123",
  "location": "centralindia",
  "sku": {
    "name": "Standard_LRS"
  },
  "kind": "StorageV2"
}
```

**Bicep:**

```
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'mystorageaccount123'
  location: 'centralindia'
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

Bicep is much easier to read and maintain.

## **7.4 Bicep file structure**

```
bicep-project/
│
├── main.bicep
├── parameters.bicepparam
│
└── modules/
    ├── network.bicep
    ├── storage.bicep
    └── virtual-machine.bicep
```

## **7.5 Bicep example with parameters**

File: `main.bicep`

```
param location string = 'centralindia'
param storageAccountName string

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
  }
}

output storageName string = storageAccount.name
```

Here:

- `param` defines input parameters.
- `resource` defines Azure resources.
- `output` returns deployment information.

## **7.6 Deploy Bicep templates**

Using Azure CLI:

```
az deployment group create \
  --resource-group dev-rg \
  --template-file main.bicep \
  --parameters storageAccountName=mystorageaccount123
```

## **7.7 Bicep modules**

Modules help divide infrastructure into reusable components.

Example:

```
main.bicep
modules/
    network.bicep
    storage.bicep
```

In `main.bicep`:

```
module networkModule './modules/network.bicep' = {
  name: 'networkDeployment'
  params: {
    location: 'centralindia'
  }
}
```

Advantages:

- Reusability.
- Better organization.
- Easier maintenance.
- Standardized infrastructure.
- Separation of responsibilities.

# **8. Terraform vs ARM Templates vs Bicep**

This is a very common interview question.

[AWS Network Firewall Partners](https://images.openai.com/static-rsc-4/8Pozld55f7XmFAGAVTiFq-UIVBkCaDLYyr8A7OXFTyfWd9gFmsKs72i_tdAN0shEnc-wluyS4YWcbBwxfiRzPBxzJUAcGUUxkDxWM_uzAbbSkziFMyYhpV3jo1nFeVE54aOkPFxlclq9QmgOKiGc-4nthDcVmOAHCSe0RQdo7X4?purpose=inline)

**Terraform**

Multi-cloud Infrastructure as Code tool. Uses HCL and maintains state to manage infrastructure.

[Best Infrastructure as Code Tools (IaC): The Top 18 for 2026](https://images.openai.com/static-rsc-4/QhscwOcKQXTavjvFFcJfbGNWym6ZVkLhvJj_NbfDFooGw5o-3Q6zJvfq5sUab7dh6HVmcU_jNx_Mu_wqdkmBum-NjfP8rq4vPR22DKLeLFDhWVIfTw9G85WCSu4dnmp30BymKQMABOWSyiYEQWwy0e0WwEn0Vz8PA8Bbg5aQwyk?purpose=inline)

**ARM Templates**

Azure-native IaC using JSON templates and Azure Resource Manager deployments.

[Azure Bicep Icon | Dashboard Icons](https://images.openai.com/static-rsc-4/38Cd4B2Wfifa0cjxgCbPfKqzUhdTJ3xNIZL-2GXF730FraO4wQjhT1qvK_l1hv4EttkKnB2Fe0J0wemREoiASYctIkJqb3R78MIcz2KzuSweYdxHkv28eDsyu39g_kGcZNGV_j_LURUfgjp4Z-aZRy_u2Q8-gZSOlEw79-cUr1w?purpose=inline)

**Bicep**

Azure-native declarative IaC language with simpler syntax that compiles into ARM JSON.

| Feature          | Terraform                  | ARM                                        | Bicep                                      |
| ---------------- | -------------------------- | ------------------------------------------ | ------------------------------------------ |
| Developer        | HashiCorp                  | Microsoft                                  | Microsoft                                  |
| Language         | HCL                        | JSON                                       | Bicep DSL                                  |
| Cloud support    | Multi-cloud                | Azure                                      | Azure                                      |
| State management | Terraform state            | ARM deployment history/resource management | ARM deployment history/resource management |
| Readability      | Good                       | Verbose                                    | Very good                                  |
| Modularity       | Terraform modules          | Linked/nested templates                    | Bicep modules                              |
| Provisioning     | Providers                  | Azure Resource Manager                     | Azure Resource Manager                     |
| Best suited for  | Multi-cloud infrastructure | Azure-native JSON deployments              | Modern Azure-native IaC                    |

### **Which one would you choose?**

**Scenario 1: Organization manages AWS, Azure, and GCP.**

Terraform is a strong choice because it supports multiple cloud providers.

**Scenario 2: Organization only uses Azure and wants Microsoft-native infrastructure provisioning.**

Bicep is a good choice.

**Scenario 3: Existing organization has ARM JSON templates.**

Continue maintaining them where appropriate or gradually migrate to Bicep if modernization is required.

**Scenario 4: Organization wants a common IaC tool across AWS and Azure.**

Terraform is generally suitable.

# **9. Infrastructure Provisioning Through Azure DevOps Pipelines**

## **9.1 What is Infrastructure Provisioning?**

Infrastructure provisioning is the process of creating and configuring infrastructure resources required by an application.

For example, before deploying an application, we may need:

- Resource Group
- Virtual Network
- Subnets
- Virtual Machines
- Storage Account
- Azure Kubernetes Service
- Azure Container Registry
- Load Balancer

Instead of creating these resources manually, we automate their creation using IaC and Azure Pipelines.

## **9.2 How does infrastructure provisioning work through Azure Pipelines?**

[Smooth Sailing with DevOps: Deploying Azure Storage Account using Terraform and Azure YAML Pipelines | AJTech](https://images.openai.com/static-rsc-4/YloXqxJen81rZD2BPe3poOD3M5Yx8iJWipMMbF0vsZGDkGSs4wTksmMg1DmLx6AYnMYPG4HAC2YXDBsqTMcWop-ZF5zq9duNCWzpbquXJaF0W-DqRIf5HpsHf2G2CZRl1gvBqS5Umt4hfPRyPj8aJH5sz-RqtevZ6aU_4QfFvyw?purpose=inline)

[ajtech.nl](https://ajtech.nl/blog/smooth-sailing-with-devops-deploying-azure-storage-account-using-terraform-and-azure-yaml-pipelines/?utm_source=chatgpt.com)

Step-by-step:

**Step 1: Create IaC code**

Write Terraform, ARM, or Bicep configuration.

**Step 2: Push code to Azure Repos**

Store infrastructure code in a Git repository.

**Step 3: Create Azure Pipeline**

Create a YAML pipeline to execute the infrastructure deployment.

**Step 4: Configure authentication**

Create an Azure Resource Manager service connection.

**Step 5: Run validation**

Validate the infrastructure configuration.

**Step 6: Generate deployment plan**

Terraform Plan or the equivalent preview mechanism for ARM/Bicep.

**Step 7: Approval**

Obtain approval before deploying infrastructure to production.

**Step 8: Deploy**

Terraform Apply or ARM/Bicep deployment.

**Step 9: Verify**

Check whether the required infrastructure was successfully provisioned.

## **9.3 Sample Azure DevOps Terraform YAML pipeline**

This is an important practical example for interviews.

File: `azure-pipelines.yml`

```
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  azureServiceConnection: 'azure-service-connection'
  terraformWorkingDirectory: 'terraform'
  terraformVersion: '1.9.8'

stages:

- stage: Validate
  displayName: Terraform Validation

  jobs:
  - job: ValidateTerraform

    steps:
    - checkout: self

    - task: TerraformInstaller@1
      inputs:
        terraformVersion: $(terraformVersion)

    - script: |
        terraform init -backend=false
        terraform fmt -check
        terraform validate
      workingDirectory: $(terraformWorkingDirectory)
      displayName: Terraform Init and Validate

- stage: Plan
  displayName: Terraform Plan
  dependsOn: Validate

  jobs:
  - job: TerraformPlan

    steps:
    - checkout: self

    - task: TerraformInstaller@1
      inputs:
        terraformVersion: $(terraformVersion)

    - task: AzureCLI@2
      inputs:
        azureSubscription: $(azureServiceConnection)
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          export ARM_USE_OIDC=true
          terraform init
          terraform plan -out=tfplan
      workingDirectory: $(terraformWorkingDirectory)

    - publish: $(terraformWorkingDirectory)/tfplan
      artifact: terraform-plan

- stage: Apply
  displayName: Terraform Apply
  dependsOn: Plan

  jobs:
  - deployment: TerraformApply
    environment: production

    strategy:
      runOnce:
        deploy:
          steps:
          - checkout: self

          - download: current
            artifact: terraform-plan

          - task: TerraformInstaller@1
            inputs:
              terraformVersion: $(terraformVersion)

          - task: AzureCLI@2
            inputs:
              azureSubscription: $(azureServiceConnection)
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                export ARM_USE_OIDC=true
                terraform init
                terraform apply \
                  "$(Pipeline.Workspace)/terraform-plan/tfplan"
            workingDirectory: $(terraformWorkingDirectory)
```

**Important production considerations for this example:**

- Configure the backend to use Azure Blob Storage and Microsoft Entra ID authentication.
- Configure workload identity federation for the service connection, and ensure Terraform uses compatible authentication settings.
- Configure the `production` environment with approval and checks before deployment.
- Ensure the Apply job uses the same Terraform configuration, backend, provider versions, and variable inputs as the Plan job.
- In a real pipeline, make sure the downloaded plan is used from the correct path and that it was generated for the same environment and state.
- The `terraform init -backend=false` validation stage does not validate the actual remote backend connection.
- The Terraform installer task requires the appropriate Azure DevOps task extension to be available.

## **9.4 How do you create a pipeline for ARM templates?**

Example:

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- task: AzureResourceManagerTemplateDeployment@3
  displayName: Deploy ARM Template

  inputs:
    deploymentScope: 'Resource Group'
    azureResourceManagerConnection: 'azure-service-connection'
    subscriptionId: '$(subscriptionId)'
    action: 'Create Or Update Resource Group'
    resourceGroupName: 'dev-rg'
    location: 'Central India'
    templateLocation: 'Linked artifact'
    csmFile: '$(System.DefaultWorkingDirectory)/arm/azuredeploy.json'
    deploymentMode: 'Incremental'
```

This task deploys an ARM template to an Azure Resource Group.

## **9.5 How do you create a pipeline for Bicep?**

Bicep files can be deployed using Azure CLI.

Example:

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- task: AzureCLI@2
  displayName: Deploy Bicep Template

  inputs:
    azureSubscription: 'azure-service-connection'
    scriptType: bash
    scriptLocation: inlineScript

    inlineScript: |
      az deployment group create \
        --resource-group dev-rg \
        --template-file main.bicep \
        --parameters storageAccountName=mystorageaccount123
```

# **10. Azure DevOps Service Connections**

## **10.1 What is a Service Connection?**

A Service Connection in Azure DevOps is a mechanism used to establish a secure connection between Azure DevOps and an external service or platform.

It allows pipelines to authenticate and access external resources.

For example:

- Azure Subscription
- Azure Container Registry
- Kubernetes Cluster
- GitHub
- Docker Registry
- AWS
- Other external services

For Azure infrastructure provisioning, we commonly use an **Azure Resource Manager service connection**.

## **10.2 Why do we need Service Connections?**

Suppose we have an Azure DevOps pipeline that needs to create a Virtual Machine in Azure.

The pipeline needs permission to access the Azure subscription.

Without authentication, Azure will reject the resource creation request.

A service connection provides the identity and authentication mechanism required by the pipeline.

## **10.3 Service Connection architecture**

[【How-to Guides】Azure DevOps Service — 使用 Workload Identity Federation 與 Azure Cloud 進行認證 | by Kellen | Medium](https://images.openai.com/static-rsc-4/DPRVSeUAat_CIGTtyq29ekXYd8TXLIE-eoT_aPICyJFv2vDsJjdCyux-C8YrzDys1UcPH9pKR-ixxCYvbnCc_Apd9FwqbE3oFl1VXyr8E51IrT9vLNlSzRlpj1ImMlVOjlL9iyGTq1gnHo3unRNfuIy-tdk9k7C2aVrsdjqPQjA?purpose=inline)

[medium.com](https://medium.com/%40kellenjohn175/how-to-guides-azure-devops-service-%E4%BD%BF%E7%94%A8-workload-identity-federation-%E8%88%87-azure-cloud-%E9%80%B2%E8%A1%8C%E8%AA%8D%E8%AD%89-3c5ee463f19f?utm_source=chatgpt.com)

Workflow:

1. Create an Azure Resource Manager service connection.
2. Establish the identity and authentication configuration.
3. Grant the identity required Azure RBAC permissions.
4. Authorize the pipeline to use the service connection.
5. Pipeline authenticates to Azure.
6. Pipeline accesses Azure resources.
7. Pipeline provisions infrastructure.

## **10.4 Types of Azure Resource Manager Service Connections**

Common authentication approaches include:

**1. Workload Identity Federation**

Uses federated identity credentials between Azure DevOps and Microsoft Entra ID.

It avoids storing long-lived client secrets in Azure DevOps.

This is generally the preferred modern approach.

**2. Service Principal with Secret**

Uses:

- Application/Client ID
- Client Secret
- Tenant ID
- Subscription ID

The secret must be securely managed and rotated.

**3. Managed Identity**

Uses an Azure managed identity where supported by the execution environment and service connection configuration.

It avoids managing passwords or client secrets.

## **10.5 How to create Azure Resource Manager Service Connection?**

Follow these steps:

1. Open Azure DevOps.
2. Select your organization.
3. Open the required project.
4. Navigate to Project Settings.
5. Select Service Connections.
6. Click New Service Connection.
7. Select Azure Resource Manager.
8. Choose the authentication method.
9. Configure subscription and identity details.
10. Provide the service connection name.
11. Grant access to the required pipelines or authorize selected pipelines.
12. Save the service connection.

Example service connection name:

```
azure-service-connection
```

## **10.6 What permissions should a Service Connection have?**

Azure RBAC permissions determine what the pipeline identity can do.

Examples:

| Role                      | Purpose                                      |
| ------------------------- | -------------------------------------------- |
| Reader                    | View Azure resources                         |
| Contributor               | Create and manage most resources             |
| Owner                     | Manage resources and assign RBAC permissions |
| User Access Administrator | Manage access assignments                    |

For Terraform provisioning, Contributor may be sufficient for many resource deployments.

However, if Terraform needs to create role assignments, additional permissions such as Role Based Access Control Administrator may be required.

**Best practice:** Follow the principle of least privilege. Grant only the permissions needed at the narrowest suitable scope.

## **10.7 Service Connection vs Variable Group**

| Service Connection                        | Variable Group                               |
| ----------------------------------------- | -------------------------------------------- |
| Connects to external platforms            | Stores pipeline variables                    |
| Used for authentication                   | Used for configuration                       |
| Can provide identity-based authentication | Can store ordinary or secret variables       |
| Example: Azure subscription               | Example: environment name, resource group    |
| Controls access to external services      | Controls access to shared pipeline variables |

# **11. Terraform Modules and Reusability**

Although not explicitly mentioned in your list, Terraform Modules are an important IaC interview topic.

## **What is a Terraform Module?**

A Terraform Module is a collection of Terraform configuration files grouped together to create reusable infrastructure components.

Example:

Suppose an organization deploys the same network infrastructure in Development, QA, UAT, and Production.

Instead of writing the same VNet and subnet code four times, we create a reusable network module.

Example structure:

```
terraform/
│
├── main.tf
│
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

In the root `main.tf`:

```
module "network" {
  source = "./modules/network"

  vnet_name     = "dev-vnet"
  address_space = ["10.0.0.0/16"]
}
```

Benefits:

- Code reusability.
- Reduced duplication.
- Standardized infrastructure.
- Easier maintenance.
- Faster provisioning.

## **Types of Terraform Modules**

1. Root Module – The main working directory containing Terraform configurations.
2. Child Module – A module called by another module.
3. Registry Module – A reusable module downloaded from a Terraform module registry.

# **12. Terraform Workspaces and Multiple Environments**

## **What is a Terraform Workspace?**

Terraform Workspaces allow us to maintain multiple state instances for the same Terraform configuration.

For example:

```
terraform workspace new dev
terraform workspace new qa
terraform workspace new prod
```

List workspaces:

```
terraform workspace list
```

Select a workspace:

```
terraform workspace select dev
```

Each workspace has a separate state.

### **Workspace vs Separate Configuration Directories**

| Workspaces                          | Separate directories                            |
| ----------------------------------- | ----------------------------------------------- |
| Same configuration                  | Can use different configurations                |
| Separate state per workspace        | Separate state per directory/backend key        |
| Convenient for similar environments | Better for substantially different environments |
| Shared code structure               | More explicit environment isolation             |

For production systems, separate backend keys or separate configurations are often preferred when stronger environment isolation and access control are needed.

# **13. Infrastructure as Code Best Practices**

These are important practical interview points.

## **13.1 Use Version Control**

Store Terraform, ARM, and Bicep files in Azure Repos or GitHub.

Never manage production infrastructure code without version control.

## **13.2 Use Remote State**

Use Azure Blob Storage as the remote backend for Terraform.

Enable appropriate security, access control, and backup mechanisms.

## **13.3 Use Separate Environments**

Maintain separate configurations or state for:

- Development
- QA
- UAT
- Production

## **13.4 Use Variables**

Avoid hardcoding environment-specific values.

Example:

```
variable "environment" {
  type    = string
  default = "dev"
}
```

## **13.5 Use Modules**

Create reusable Terraform modules for:

- Networking
- Virtual Machines
- Storage
- AKS
- Security Groups

## **13.6 Use Pull Requests**

Require code reviews before merging infrastructure changes into the main branch.

## **13.7 Use Pipeline Approvals**

Require manual approval before production Terraform Apply.

## **13.8 Secure Credentials**

Avoid storing passwords, secrets, and access keys directly in Terraform files.

Use:

- Azure Key Vault
- Azure DevOps secret variables
- Workload Identity Federation
- Managed Identities

## **13.9 Use Least Privilege**

Grant only the required permissions to pipeline identities.

## **13.10 Pin Versions**

Specify Terraform and provider version constraints and commit `.terraform.lock.hcl`.

This ensures consistent behavior across pipeline executions.

# **14. Terraform Troubleshooting – Real-Time Scenarios**

These scenarios are particularly useful for DevOps interviews.

### **Scenario 1: Terraform Init is failing.**

**Possible reasons:**

- Incorrect backend configuration.
- Storage Account does not exist.
- Incorrect authentication.
- Insufficient permissions.
- Network connectivity issue.

**Troubleshooting:**

```
terraform init -reconfigure
```

Check:

- Backend configuration.
- Service connection.
- Storage Account access.
- Authentication settings.

Note: `-reconfigure` changes backend initialization settings. If migrating existing state, use the appropriate state migration procedure instead.

### **Scenario 2: Terraform Plan shows resources need to be recreated.**

Possible reasons:

- A property requires replacement.
- Resource name changed.
- Immutable property changed.
- Resource configuration differs from existing infrastructure.

Check the Terraform Plan carefully.

Look for:

```
-/+
```

This indicates replacement.

### **Scenario 3: Terraform State Lock Error**

Possible reasons:

- Another Terraform process is running.
- Previous pipeline execution failed.
- State lock was not released.

Solution:

1. Check whether another Terraform process is running.
2. Identify the lock owner.
3. Wait for active operations to complete.
4. Only use force-unlock if the lock is stale.

### **Scenario 4: Azure DevOps pipeline cannot authenticate to Azure.**

Possible reasons:

- Service connection configuration is incorrect.
- Federated credentials are incorrectly configured.
- Service connection is not authorized for the pipeline.
- Required RBAC permissions are missing.
- Incorrect tenant or subscription.

Solution:

Verify the service connection, federation configuration, and Azure RBAC assignments.

### **Scenario 5: Terraform Apply failed halfway.**

What happens?

Some resources may already have been created successfully, while others may have failed.

Terraform updates state for successfully completed operations.

Solution:

1. Check pipeline logs.
2. Inspect Terraform state.
3. Verify actual Azure resources.
4. Correct the root cause.
5. Run Terraform Plan again.
6. Apply the required remaining changes.

Do not immediately destroy and recreate all resources.

### **Scenario 6: Someone manually changes an Azure resource through the portal.**

What happens?

This may cause configuration drift.

Terraform can detect differences during a subsequent plan by refreshing information about managed resources.

Solution:

```
terraform plan
```

Review the proposed changes and determine whether the manual change should be reverted or incorporated into the Terraform configuration.

### **Scenario 7: Two developers run Terraform Apply simultaneously.**

If both operate on the same remote state, the backend locking mechanism helps prevent conflicting state modifications.

One operation may wait or fail until the lock is released.

### **Scenario 8: Terraform is creating duplicate resources.**

Possible reasons:

- Incorrect state file.
- Wrong backend key.
- Resource not tracked in state.
- Resource created manually outside Terraform.
- Different workspaces or environments.

Solution:

Verify the backend configuration, workspace, state file, and existing resource mapping.

Use `terraform import` when an existing resource needs to be brought under Terraform management.

# **15. Real-Time DevOps Project Scenario**

This is a useful project-based answer for an Azure DevOps interview.

## **Scenario: Automating Azure Infrastructure Deployment Using Terraform and Azure DevOps**

**Project requirement:**

Our application team needs separate Azure infrastructure for Development, QA, and Production environments.

The infrastructure includes:

- Azure Resource Group
- Virtual Network
- Subnets
- Network Security Groups
- Virtual Machines
- Storage Account

Previously, the team was creating these resources manually through the Azure Portal.

This created inconsistencies between environments and required additional manual effort.

**Solution implemented:**

We used Terraform for Infrastructure as Code and Azure DevOps for CI/CD automation.

### **Architecture**

[Building Your First Azure DevOps CI CD Pipeline: A Step-by-Step Guide | by Vitorgithub | Medium](https://images.openai.com/static-rsc-4/YMGsjqLDrePbG4KizYC-iw1D4WpOw5g5-IYQIjyRWL-c4mb8ls9XYxHT---fFZ5SDGkgXyVpHcgZOdFUoxUZUeeE2aXuBI7bTd1jwh1fVKU_Gu6qmQl_H7-RjNVNeStnBEj0-fyxAPYRM__Wxd8tqQCJziMlKxJ0-9omlxHKKpc?purpose=inline)

[medium.com](https://medium.com/%40vitorgithub/building-your-first-azure-devops-ci-cd-pipeline-a-step-by-step-guide-308bb6b898d5?utm_source=chatgpt.com)

### **Implementation steps**

**Step 1: Terraform Code**

We created Terraform files such as:

```
main.tf
variables.tf
outputs.tf
providers.tf
backend.tf
```

**Step 2: Azure Repos**

We stored all Terraform configuration files in Azure Repos.

**Step 3: Remote Backend**

We configured an Azure Storage Account and Blob Container to store Terraform state.

**Step 4: Service Connection**

We created an Azure Resource Manager service connection to authenticate with Azure.

**Step 5: Azure Pipeline**

We created a YAML pipeline with the following stages:

- Terraform Init
- Terraform Validate
- Terraform Plan
- Approval
- Terraform Apply

**Step 6: Environment Management**

We maintained separate configuration and state for Development, QA, and Production.

**Step 7: Deployment Verification**

After Terraform Apply completed, we verified the resources in the Azure Portal and through Azure CLI.

### **Interview-ready answer**

"I have an understanding of implementing Infrastructure as Code using Terraform and Azure DevOps. We maintain Terraform configuration files in Azure Repos and integrate them with YAML pipelines. The pipeline performs initialization, validation, and planning. After reviewing the plan and obtaining the required approval, it executes Terraform Apply to provision the infrastructure in Azure. We use Azure Blob Storage for remote state management and an Azure Resource Manager service connection for secure authentication."

Only describe this as hands-on project experience if you have actually performed these activities; otherwise present it as your understanding of the implementation.

# **16. Important IaC Interview Questions and Answers**

## **Basic-level questions**

**Q1. What is Infrastructure as Code?**

Infrastructure as Code is the practice of managing and provisioning infrastructure through machine-readable configuration files instead of manually creating resources through cloud portals.

**Q2. What are the benefits of IaC?**

- Automation
- Consistency
- Reusability
- Version control
- Faster provisioning
- Reduced human errors
- Disaster recovery
- Better auditability

**Q3. What are popular IaC tools?**

- Terraform
- ARM Templates
- Bicep
- AWS CloudFormation
- Pulumi
- Ansible (primarily configuration management, with some infrastructure provisioning capabilities)

**Q4. What is Terraform?**

Terraform is an open-source, declarative Infrastructure as Code tool used to provision and manage infrastructure across multiple cloud platforms.

**Q5. What is HCL?**

HCL stands for HashiCorp Configuration Language. It is the language used to write Terraform configuration files.

**Q6. What is a Terraform Provider?**

A provider is a plugin that allows Terraform to interact with external platforms such as Azure, AWS, Kubernetes, and GitHub.

**Q7. What is Terraform State?**

Terraform State maintains information about infrastructure resources managed by Terraform and maps the configuration to real-world resources.

**Q8. What is the difference between Terraform Plan and Apply?**

Plan previews infrastructure changes, while Apply executes the planned changes.

**Q9. What is a Terraform Module?**

A Terraform Module is a reusable collection of Terraform configuration files used to provision infrastructure.

**Q10. What is Remote State?**

Remote State stores Terraform state in a centralized backend such as Azure Blob Storage instead of storing it locally.

## **Intermediate-level questions**

**Q11. Why do we use Azure Blob Storage for Terraform State?**

It provides centralized state storage, access control, encryption, blob locking through leases, and support for team collaboration.

**Q12. What is State Locking?**

State locking prevents multiple Terraform operations from simultaneously modifying the same state.

**Q13. What is Configuration Drift?**

Configuration Drift occurs when actual infrastructure differs from the desired infrastructure defined in IaC configuration.

**Q14. What is terraform import?**

It brings an existing infrastructure resource under Terraform management by associating it with a Terraform resource address in the state.

Example:

```
terraform import \
  azurerm_resource_group.rg \
  /subscriptions/SUBSCRIPTION_ID/resourceGroups/dev-rg
```

Importing a resource does not automatically generate a complete Terraform configuration. You must also write the corresponding resource configuration.

**Q15. What is the difference between Terraform and ARM Templates?**

Terraform supports multiple cloud providers and uses HCL with state management. ARM Templates are Azure-specific JSON templates deployed through Azure Resource Manager.

**Q16. What is Bicep?**

Bicep is a Microsoft-developed declarative IaC language that simplifies Azure infrastructure provisioning and compiles into ARM JSON templates.

**Q17. What is the difference between ARM and Bicep?**

ARM uses JSON, whereas Bicep uses a simpler, more readable domain-specific language. Bicep compiles to ARM JSON.

**Q18. What is a Service Connection?**

A Service Connection is a secure authentication connection that allows Azure DevOps pipelines to access external services such as Azure subscriptions.

**Q19. How do you secure Terraform State?**

- Use remote backend storage.
- Enable encryption.
- Restrict access through Azure RBAC.
- Avoid exposing state files in pipeline logs.
- Enable appropriate backup and versioning.
- Protect secrets and sensitive outputs.

**Q20. What is the purpose of&#x20;**`terraform fmt`**?**

It formats Terraform configuration files according to standard formatting conventions.

## **Advanced-level questions**

**Q21. What happens if someone manually modifies an Azure resource?**

Terraform may identify configuration drift during a subsequent plan. We review the difference and decide whether to revert the manual change or update the IaC configuration.

**Q22. How do you deploy Terraform through Azure DevOps?**

We maintain Terraform files in Azure Repos, configure an Azure Resource Manager service connection, and create YAML pipelines to run Terraform Init, Validate, Plan, and Apply.

**Q23. How do you manage different environments using Terraform?**

We use separate variable files, modules, and remote state keys or separate configurations for Development, QA, UAT, and Production.

**Q24. What is the difference between&#x20;**`terraform destroy`**&#x20;and deleting a resource manually?**

Terraform Destroy removes resources managed by the selected Terraform configuration and state. Manual deletion happens outside Terraform and may create configuration drift.

**Q25. What happens if Terraform State is corrupted?**

We investigate the issue, recover from backups or previous blob versions if available, and verify resource mappings. If necessary, we repair the state or import existing resources. We avoid blindly running Apply.

**Q26. How do you handle production infrastructure changes?**

We use Pull Requests, branch policies, Terraform Plan, plan review, approval gates, restricted service connection permissions, and Terraform Apply.

**Q27. Why is Terraform preferred over manually creating resources?**

Terraform provides repeatable, automated, version-controlled, and consistent infrastructure provisioning.

**Q28. Can Terraform manage Azure and AWS together?**

Yes. Terraform supports multiple providers, allowing us to manage Azure and AWS infrastructure through the same Terraform project, although separating states and access boundaries is often preferable.

**Q29. Can Terraform be used without Azure DevOps?**

Yes. Terraform can be executed locally, through GitHub Actions, Jenkins, GitLab CI/CD, or other automation platforms.

**Q30. Can ARM Templates and Bicep be integrated with Azure DevOps?**

Yes. Azure Pipelines can deploy ARM templates using Azure Resource Manager deployment tasks and Bicep templates through Azure CLI or suitable deployment tasks.

# **17. Most Important Practical Commands – Quick Revision**

| Task                 | Command                          |
| -------------------- | -------------------------------- |
| Initialize Terraform | `terraform init`                 |
| Format files         | `terraform fmt`                  |
| Validate files       | `terraform validate`             |
| Generate plan        | `terraform plan`                 |
| Save plan            | `terraform plan -out=tfplan`     |
| Apply changes        | `terraform apply`                |
| Apply saved plan     | `terraform apply tfplan`         |
| Destroy resources    | `terraform destroy`              |
| List resources       | `terraform state list`           |
| Inspect resource     | `terraform state show RESOURCE`  |
| List workspaces      | `terraform workspace list`       |
| Create workspace     | `terraform workspace new dev`    |
| Select workspace     | `terraform workspace select dev` |
| Show outputs         | `terraform output`               |
| Import resource      | `terraform import ADDRESS ID`    |

# **18. Important Topics to Prioritize for Interviews**

For an Azure DevOps / AWS DevOps Engineer interview, I recommend preparing these topics in this order.

## **IaC interview preparation checklist**

0 of 31 completed

**0%**

**1. IaC Fundamentals**

What is IaC?

Declarative vs Imperative

Benefits of IaC

Terraform vs ARM vs Bicep

**2. Terraform**

Terraform architecture

Providers and configuration files

Terraform init, fmt and validate

Terraform Plan vs Apply

Terraform modules

Terraform workspaces

**3. Remote State**

Local vs Remote State

Azure Blob Storage backend

State locking

State backup and recovery

Configuration drift

**4. Azure DevOps Integration**

Azure Repos integration

Terraform YAML pipeline

Service connections

Workload Identity Federation

Pipeline approvals and checks

**5. ARM and Bicep**

ARM template structure

Parameters and variables

ARM deployment modes

Bicep syntax

Bicep modules

ARM vs Bicep

**6. Real-time Scenarios**

Terraform pipeline failure

State lock issue

Authentication failure

Infrastructure drift

Production deployment approval

Reset checklist

## **19. Official Documentation and Learning Resources**

Use these resources for practical learning and interview preparation.

1. [Terraform Official Documentation](https://developer.hashicorp.com/terraform/docs?utm_source=chatgpt.com)
2. [Terraform Configuration Language](https://developer.hashicorp.com/terraform/language?utm_source=chatgpt.com)
3. [Terraform AzureRM Backend](https://developer.hashicorp.com/terraform/language/backend/azurerm?utm_source=chatgpt.com)
4. [Azure ARM Templates](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview?utm_source=chatgpt.com)
5. [Azure Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview?utm_source=chatgpt.com)
6. [Azure DevOps Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/?utm_source=chatgpt.com)
7. [Azure DevOps Service Connections](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints?utm_source=chatgpt.com)

## **Final Interview Preparation – 5 Questions You Must Be Able to Answer**

These five questions cover the majority of the practical concepts in this section:

1. Explain how you provision Azure infrastructure using Terraform through an Azure DevOps YAML pipeline.
2. Explain Terraform Init, Validate, Plan, and Apply with a real-time example.
3. What is Terraform Remote State, why do we use Azure Blob Storage, and how does state locking work?
4. What is the difference between Terraform, ARM Templates, and Bicep?
5. How does an Azure DevOps Service Connection authenticate a pipeline with Azure, and how do you secure it?

**My recommendation:** Give maximum attention to Terraform Plan/Apply, Remote State, Azure Blob Storage, YAML pipeline implementation, and Service Connections. These are especially important practical topics for DevOps interviews.
