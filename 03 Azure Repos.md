# **Azure Repos (Git) – Complete Interview Preparation Notes**



Beginner to Advanced

Practical DevOps Scenarios



This guide covers all 11 topics in detail, including Git fundamentals, Azure DevOps UI, Git commands, real-time project workflows, troubleshooting scenarios, and interview questions.

The explanations are designed for an AWS DevOps / Azure DevOps Engineer with practical CI/CD experience.

## **Complete topic roadmap**

1. Git fundamentals
2. Create repositories
3. Clone, Fetch and Pull
4. Branching strategies
5. Feature and Release branches
6. Pull Requests (PR)
7. Code Reviews
8. Merge Conflicts
9. Branch Policies
10. Merge vs Rebase vs Squash
11. Git Permissions

# **1. Git Fundamentals**

## **1.1 What is Git?**

Git is a distributed version control system (DVCS) used to track changes in source code and collaborate with multiple developers.

It helps developers:

- Track changes in source code.
- Maintain different versions of code.
- Work on different features simultaneously.
- Collaborate with other developers.
- Revert changes if something goes wrong.
- Maintain code history.
- Merge code changes from multiple developers.

**Interview definition:**

"Git is a distributed version control system that helps developers manage and track source code changes. It maintains the complete version history of a project and allows multiple developers to work on the same project using branches and merging."

## **1.2 What is Version Control?**

Version control is a system that tracks modifications made to files over time.

For example:

Suppose five developers are working on the same Java application.

- Developer 1 works on Login functionality.
- Developer 2 works on Payment functionality.
- Developer 3 works on User Management.
- Developer 4 works on API integration.
- Developer 5 works on Database integration.

Without version control, managing everyone's changes becomes difficult.

With Git, every developer can work on a separate branch and merge their changes into the main branch through Pull Requests.

## **1.3 Types of Version Control Systems**

There are three major types.

**1. Local Version Control System**

- Maintains version history on a local machine.
- Does not provide centralized collaboration by itself.
- Example: Local file versioning.

**2. Centralized Version Control System (CVCS)**

- Maintains a central repository on a server.
- Developers connect to the central server to access and commit changes.
- Example: SVN (Subversion), CVS.

**3. Distributed Version Control System (DVCS)**

- Every developer has a complete copy of the repository and its history.
- Developers can commit changes locally.
- Changes can later be pushed to a remote repository.
- Example: Git.

[Git for Windows Tutorial](https://images.openai.com/static-rsc-4/VbKiuTROq4qztwM8s2JOcesTpW4ImndVde0rvsIy58bVw7JRWV8Pqo8uAqgXNzXrK-_bIR5DXzWcAa5mqFUL99NPUektTw2kXmtGrPpVNB9TONqMv8_kkaGxQTyZFnhlSN0lcjX4Fru0-ISW8cxTDI-Qte3q0E1AeMB1Kqt8j70?purpose=inline)

[tmatijevich.github.io](https://tmatijevich.github.io/gfw-tutorial/background/?utm_source=chatgpt.com)

## **1.4 Git vs GitHub vs Azure Repos**

This is a very common interview question.

| Feature       | Git                    | GitHub                | Azure Repos           |
| ------------- | ---------------------- | --------------------- | --------------------- |
| Type          | Version control tool   | Git hosting platform  | Git hosting platform  |
| Developed by  | Linus Torvalds         | GitHub/Microsoft      | Microsoft             |
| Main purpose  | Track code changes     | Host Git repositories | Host Git repositories |
| Pull Requests | Not built into Git     | Supported             | Supported             |
| Code reviews  | Through external tools | Built-in              | Built-in              |
| CI/CD         | External integration   | GitHub Actions        | Azure Pipelines       |

**Important:** Git is the underlying version control technology. GitHub and Azure Repos provide cloud-based platforms to host and collaborate on Git repositories.

## **1.5 Git Architecture**

Git has four important areas:

1. Working Directory
2. Staging Area (Index)
3. Local Repository
4. Remote Repository

[Overview of Git and Project Management Tools | by Tarreq Maulana | Medium](https://images.openai.com/static-rsc-4/fswA1_QDc_XgLuTI2_LCcNr853bw-1-vyEQsQgOAKo3xml-xE0CaKuIR0Izb-MrnpO4NMkAoytEMik7_cf-lfuA8-sT_L9Ih5NPgaeytTCzprfuKg60SMbsJiGnxwTWZ3n-srf5QhnrjKmy4FmaYz_VpsU3HF68ITnAUlt-E86M?purpose=inline)

[medium.com](https://medium.com/%40tarreq.maulana/overview-of-git-and-project-management-tools-6816d274e024?utm_source=chatgpt.com)

### **A. Working Directory**

Working directory is where you create, modify, and delete files.

Example:

You clone a Java application repository and modify `application.properties`.

The modified file exists in your working directory.

### **B. Staging Area**

Staging area is an intermediate area where you select which changes should be included in the next commit.

Command:

```
git add application.properties
```

This moves the selected changes into the staging area.

### **C. Local Repository**

The local repository stores committed changes and their history.

Command:

```
git commit -m "Updated application configuration"
```

The commit is saved in your local Git repository.

### **D. Remote Repository**

The remote repository is hosted on a server or cloud platform such as Azure Repos.

Command:

```
git push origin feature/login
```

This uploads your local commits to the remote repository.

## **1.6 Important Git Terminologies**

| Terminology  | Explanation                                                 |
| ------------ | ----------------------------------------------------------- |
| Repository   | Location where project files and Git history are maintained |
| Commit       | Snapshot of changes saved in Git history                    |
| Branch       | Independent line of development                             |
| HEAD         | Pointer to the currently checked-out commit                 |
| Staging      | Selecting changes for the next commit                       |
| Remote       | Reference to another repository                             |
| Origin       | Default name commonly assigned to the remote repository     |
| Merge        | Combining changes from different branches                   |
| Rebase       | Replaying commits on top of another commit                  |
| Conflict     | Situation where Git cannot automatically combine changes    |
| Tag          | Named reference to a particular commit                      |
| Fork         | Independent copy of a repository                            |
| Pull Request | Request to review and integrate changes into another branch |

## **1.7 Important Git Commands**

### **Check Git version**

```
git --version
```

### **Configure username**

```
git config --global user.name "Nishant"
```

### **Configure email**

```
git config --global user.email "nishant@example.com"
```

### **Check configuration**

```
git config --list
```

### **Initialize repository**

```
git init
```

Creates a new Git repository in the current directory.

### **Check repository status**

```
git status
```

Displays:

- Modified files.
- Untracked files.
- Staged files.
- Current branch.
- Changes ready for commit.

### **Add files**

```
git add filename
```

Add all files:

```
git add .
```

### **Commit changes**

```
git commit -m "Initial commit"
```

### **View commit history**

```
git log
```

Compact history:

```
git log --oneline
```

### **View differences**

```
git diff
```

Compare staged changes:

```
git diff --staged
```

### **Check branches**

```
git branch
```

### **Create a branch**

```
git branch feature/login
```

### **Switch branch**

```
git switch feature/login
```

Create and switch simultaneously:

```
git switch -c feature/login
```

### **Delete branch**

```
git branch -d feature/login
```

Force delete a local branch:

```
git branch -D feature/login
```

### **Push changes**

```
git push origin feature/login
```

### **Delete remote branch**

```
git push origin --delete feature/login
```

## **1.8 What is a Commit?**

A commit is a snapshot of the changes made to the repository at a particular point in time.

Every commit contains:

- Commit ID (SHA hash).
- Author information.
- Commit message.
- Timestamp.
- Parent commit reference.
- Snapshot of the tracked project content.

Example:

```
git add .
git commit -m "Implemented payment API"
```

A good commit message should clearly describe the purpose of the change.

Examples:

```
Added payment API integration
Fixed login authentication issue
Updated Docker configuration
Modified Jenkins pipeline
```

## **1.9 What is HEAD in Git?**

HEAD is a pointer that indicates the currently checked-out commit.

Normally, HEAD points to the current branch.

For example:

```
main
 |
 C1
 |
 C2
 |
 C3  <-- HEAD
```

If you switch to another branch, HEAD moves to that branch's current commit.

```
git switch feature/login
```

You can inspect HEAD using:

```
git log --oneline -1
```

## **1.10 What is .gitignore?**

`.gitignore` is a file used to specify files and directories that Git should not track.

For example, in a Java project, we don't generally want to commit:

- Compiled `.class` files.
- Maven `target/` directory.
- IDE-specific files.
- Temporary logs.
- Environment-specific secrets.

Example `.gitignore`:

```
target/
*.class
*.log
.env
.idea/
.vscode/
```

**Important interview point:** `.gitignore` does not automatically stop tracking files that are already committed. To stop tracking an existing file:

```
git rm --cached filename
git commit -m "Stop tracking generated file"
```

# **2. Create Repositories in Azure Repos**

## **2.1 What is a Repository?**

A repository is a storage location where source code, configuration files, scripts, and version history are maintained.

In Azure Repos, repositories are created inside an Azure DevOps project.

Example structure:

```
Azure DevOps Organization
       |
       |---- Project: BankingApplication
                  |
                  |---- Repository: frontend
                  |
                  |---- Repository: backend
                  |
                  |---- Repository: database
                  |
                  |---- Repository: infrastructure
```

Each repository can have its own:

- Source code.
- Branches.
- Pull Requests.
- Commit history.
- Permissions.
- Branch policies.

## **2.2 How to Create a Repository in Azure DevOps**

[Create a new Git repo in your project - Azure Repos | Microsoft Learn](https://images.openai.com/static-rsc-4/Jk-Z_WhnhyxTM5O8LttO_UYK7JLAw8lxHNk8dRuSD4_MjpOidQeLz4K3yGRdMivoP8wAidOCC2oDEjjDEV3krr8wYkG_cL7psu_DBUMFiz7d7GrZPh1kAzGuBDzEX-0VD0hEPzf8ma8Tn8xurrPLw-zKvRuJwf4URqTBfbRAfH8?purpose=inline)

[Code with Git - Azure DevOps | Microsoft Learn](https://images.openai.com/static-rsc-4/csM84mOFtnbJzZ74jk0QKK8ZB38T5_6nBMdeNLVYGkNvNGnth7MgGIphJaGkMaciuejnUNVnPYjblL2EkeqAGzGXP3EbAOcyng1RF2KH6I2PRiqF2k4SeiuA307ADQT74Z4INd8WDjNKXL2qywVEK0U7hTbeieyM0BozIvlkaNA?purpose=inline)

[Azure DevOps](https://images.openai.com/static-rsc-4/19K4Xkw-T9m_iyEz-Dy2E1ZXtsMnOKeaAn6xPnWrmcfrEeai3RC90AsJRZ7iwI2EXBI6pthfHONXwCFo5rP_G4ffwa8qWAAx22kupJpXnwiViSCChgOoMI3weNRXC1ihXHjfcsso4wHQhxUDg5C3IdxExIRU9abWkecESoFJT70?purpose=inline)

Follow these steps:

1. Log in to Azure DevOps.
2. Open your organization.
3. Select the required project.
4. Navigate to Repos.
5. Select Files.
6. Click the repository dropdown.
7. Select New Repository.
8. Enter the repository name.
9. Select Git as the repository type.
10. Select whether to initialize with a README.
11. Click Create.

Your repository is now created.

## **2.3 How to Create a Repository Using Git Commands**

First, create a local project directory.

```
mkdir banking-app
cd banking-app
```

Initialize Git:

```
git init
```

Create a file:

```
echo "Banking Application" > README.md
```

Add and commit:

```
git add .
git commit -m "Initial commit"
```

Add Azure Repos as the remote repository:

```
git remote add origin https://dev.azure.com/organization/project/_git/banking-app
```

Push the code:

```
git push -u origin main
```

Here:

- `origin` is the remote repository name.
- `main` is the branch being pushed.
- `-u` sets the upstream tracking relationship.

## **2.4 How to Check Remote Repository**

```
git remote -v
```

Output:

```
origin https://dev.azure.com/org/project/_git/banking-app (fetch)
origin https://dev.azure.com/org/project/_git/banking-app (push)
```

Change remote URL:

```
git remote set-url origin <new-repository-url>
```

Remove remote:

```
git remote remove origin
```

## **2.5 Single Repository vs Multiple Repositories**

**Single repository (Monorepo):**

Multiple applications or services are maintained in one repository.

Example:

```
banking-platform/
   |
   |---- frontend/
   |---- payment-service/
   |---- login-service/
   |---- user-service/
   |---- infrastructure/
```

Advantages:

- Centralized source code.
- Easier cross-service changes.
- Shared configuration.

Disadvantages:

- Repository can become large.
- Access control at individual service level is harder.
- Build pipelines may need path filters.

**Multiple repositories (Polyrepo):**

Each application or service has its own repository.

Example:

```
frontend-repo
payment-service-repo
login-service-repo
user-service-repo
infrastructure-repo
```

Advantages:

- Independent development.
- Separate permissions.
- Independent CI/CD pipelines.
- Easier service-level ownership.

Disadvantages:

- Cross-repository changes are more difficult.
- Shared libraries require version management.

**Interview question: When would you use multiple repositories?**

Answer:

"In a microservices architecture, I prefer separate repositories for independently deployed services. This provides independent versioning, access management, CI/CD pipelines, and deployment cycles."

# **3. Clone, Fetch and Pull**

These three commands are extremely important in day-to-day DevOps work.

## **3.1 What is Git Clone?**

`git clone` is used to download an existing remote repository to your local machine.

When you clone a repository, Git downloads:

- Repository files.
- Commit history.
- Branch information.
- Remote configuration.
- Default branch.

Command:

```
git clone <repository-url>
```

Example:

```
git clone https://dev.azure.com/myorg/Banking/_git/payment-service
```

This creates a local directory named `payment-service`.

### **How to clone a particular branch?**

```
git clone -b develop <repository-url>
```

This checks out the `develop` branch after cloning.

### **How to clone into a custom directory?**

```
git clone <repository-url> payment-project
```

### **What happens internally during clone?**

1. Git connects to the remote repository.
2. Downloads repository objects and commit history.
3. Creates a local repository.
4. Configures the remote as `origin`.
5. Checks out the default branch.

## **3.2 What is Git Fetch?**

`git fetch` downloads the latest changes and references from the remote repository without merging them into your current local branch.

Example:

```
git fetch origin
```

Suppose another developer pushes a new commit to the main branch.

Your local main branch does not automatically receive that commit.

When you execute:

```
git fetch origin
```

Git downloads the latest commit information and updates your remote-tracking branch, such as:

```
origin/main
```

But your local `main` branch remains unchanged.

### **Why do we use Git Fetch?**

- To check remote changes before integrating them.
- To review new commits.
- To avoid automatically merging changes.
- To understand how far your local branch is behind the remote branch.

### **Fetch a specific branch**

```
git fetch origin main
```

### **Fetch all remotes**

```
git fetch --all
```

### **Remove deleted remote branch references**

```
git fetch --prune
```

## **3.3 What is Git Pull?**

`git pull` downloads changes from the remote repository and integrates them into your current local branch.

Generally, it performs:

```
git fetch
git merge
```

For example:

```
git switch main
git pull origin main
```

This fetches the latest main branch changes and integrates them into your local main branch.

You can also use:

```
git pull --rebase origin main
```

This fetches remote changes and rebases your local commits on top of them instead of creating a merge commit.

## **3.4 Difference Between Clone, Fetch and Pull**

| Feature                            | Clone               | Fetch                   | Pull                           |
| ---------------------------------- | ------------------- | ----------------------- | ------------------------------ |
| Purpose                            | Download repository | Download remote changes | Download and integrate changes |
| First-time setup                   | Yes                 | No                      | No                             |
| Downloads files                    | Yes                 | Git objects as needed   | Git objects as needed          |
| Updates remote tracking references | Yes                 | Yes                     | Yes                            |
| Updates current local branch       | Initial checkout    | No                      | Yes                            |
| Merges changes                     | Initial checkout    | No                      | Usually yes                    |
| Common usage                       | First-time setup    | Check remote updates    | Update local branch            |

## **3.5 Real-Time Project Scenario**

Suppose you are working on a banking application.

You created a feature branch from main:

```
git switch main
git pull origin main
git switch -c feature/payment-api
```

Meanwhile, another developer merges changes into main.

You want to get the latest changes into your feature branch.

Follow these steps:

**Step 1: Fetch latest changes**

```
git fetch origin
```

**Step 2: Switch to your feature branch**

```
git switch feature/payment-api
```

**Step 3: Merge latest main into feature branch**

```
git merge origin/main
```

Now your feature branch contains the latest main changes along with your feature work.

Alternatively:

```
git rebase origin/main
```

This rebases your feature commits on top of the latest main.

[Git Commands & Concepts – Demystified (part 3)](https://images.openai.com/static-rsc-4/fnIt4F54H_KQKNu5wrUa9HGVg1P3HX85PIs1DH7PqUl2GnhBWIRRYY-OL-QIED7treHNhh2K0gOV-cZrE8s_Q0kSPZsXmDi8et520WmrOXBaGZ0h6wwN3CBAdqyD7vo1XbIg_QbfAKvpTD_97nErB5JhgG1dtKcLbNnQx1dBAOU?purpose=inline)

[blog.git-init.com](https://blog.git-init.com/git-commands-demystified-part3/?utm_source=chatgpt.com)

## **3.6 Common Interview Questions**

**Q1. What is the difference between fetch and pull?**

Answer:

"Fetch only downloads changes from the remote repository and updates remote-tracking branches. It does not modify my current working branch. Pull downloads the changes and integrates them into my current branch using merge or rebase."

**Q2. Does Git Fetch modify local files?**

Answer:

"Normally, Git Fetch does not modify my checked-out files or current local branch. It updates remote-tracking references and downloads the required Git objects."

**Q3. When do you prefer fetch over pull?**

Answer:

"When I want to inspect remote changes before integrating them, I use fetch. It gives me control over when and how I integrate those changes."

# **4. Branching Strategies**

## **4.1 What is a Branch in Git?**

A branch is an independent line of development that allows developers to work on different features or bug fixes without directly modifying the main codebase.

For example:

Suppose you have an application running in production.

You want to develop:

- Login functionality.
- Payment functionality.
- User management functionality.

Instead of directly changing the main branch, you create separate branches.

```
                  feature/login
                 /
main ------------ 
                 \
                  feature/payment
```

Each developer works independently and later integrates changes through Pull Requests.

## **4.2 Why Do We Need Branching?**

Branching helps with:

1. Parallel development.
2. Code isolation.
3. Safer development.
4. Independent feature development.
5. Bug fixing without disturbing ongoing development.
6. Release management.
7. Code review before merging.
8. Controlled production deployments.

## **4.3 Common Branching Strategies**

There are several branching strategies used in software development.

### **A. GitFlow Strategy**

GitFlow is a structured branching strategy commonly used in projects with scheduled releases.

It uses five main branch types:

1. Main
2. Develop
3. Feature
4. Release
5. Hotfix

[Branching strategy](https://images.openai.com/static-rsc-4/P3GeCLo_GKl2agVT4ATz39J64l83jiG8w1gobLnVS5AebyKb8wMjFOtnTjeYuq0Qomoc3PLbCCC9zTNBvTNU1vwv7KzTx5hTQM_FcmLRj8quhxL4ID7pMm_B5pDwAXFbZrIW4pmsT5IyYZc1Ri25V4XEsga7Cmkwa7AYs-qpKVk?purpose=inline)

[devopsdoc.osb.group](https://devopsdoc.osb.group/dotnet/branchingstrategy.html?utm_source=chatgpt.com)

**1. Main branch**

- Contains production-ready code.
- Represents the production release history.
- Only approved and tested changes are merged.

**2. Develop branch**

- Contains the latest integrated development code.
- Developers merge completed features into develop.
- Used as the starting point for future features.

**3. Feature branch**

Created from develop.

Example:

```
git switch develop
git pull origin develop
git switch -c feature/login
```

Once development is completed, the feature branch is merged into develop through a PR.

**4. Release branch**

Created from develop when a release is ready for testing.

Example:

```
git switch develop
git switch -c release/1.0.0
```

The release branch is used for:

- Final testing.
- Bug fixing.
- Version updates.
- Release preparation.

After successful testing, it is merged into main and usually back into develop.

**5. Hotfix branch**

Created from main to fix urgent production issues.

Example:

```
git switch main
git switch -c hotfix/payment-failure
```

After fixing the issue, the hotfix is merged into main and develop.

### **GitFlow workflow example**

```
main
  |
  |------ develop
             |
             |------ feature/login
             |
             |------ feature/payment
             |
             |------ release/1.0
             |
             |------ hotfix/payment-error (from main)
```

### **B. GitHub Flow / Feature Branch Workflow**

This is a simpler branching strategy.

It generally uses:

- Main branch.
- Feature branches.

Workflow:

1. Developer creates a feature branch from main.
2. Developer makes code changes.
3. Developer pushes the feature branch.
4. Developer creates a Pull Request.
5. Team reviews the code.
6. PR is approved and merged into main.
7. CI/CD pipeline runs and deployment takes place.

Example:

```
git switch main
git pull origin main

git switch -c feature/user-login

git add .
git commit -m "Added user login"

git push -u origin feature/user-login
```

This strategy is widely used in modern CI/CD environments.

### **C. Trunk-Based Development**

In trunk-based development, developers integrate small changes frequently into a shared mainline branch, usually called `main` or `trunk`.

Characteristics:

- Short-lived feature branches.
- Frequent integration.
- Small Pull Requests.
- Automated testing.
- Continuous Integration.
- Feature flags for incomplete functionality.

Example:

```
             feature/A
            /
main -------+---------- main
            \
             feature/B
```

The branches are short-lived and merged back quickly.

Advantages:

- Reduces long-running branch conflicts.
- Supports continuous integration.
- Speeds up delivery.
- Keeps code close to production-ready.

## **4.4 Comparison of Branching Strategies**

| Strategy    | Branches                                | Best suited for           |
| ----------- | --------------------------------------- | ------------------------- |
| GitFlow     | Main, develop, feature, release, hotfix | Scheduled releases        |
| GitHub Flow | Main and feature branches               | Continuous deployment     |
| Trunk-Based | Main with short-lived branches          | Mature CI/CD environments |

## **4.5 Which Branching Strategy Would You Use?**

**Interview answer:**

"It depends on the project requirements. For projects with scheduled releases and separate release stabilization phases, GitFlow can be useful. For modern CI/CD applications where we deploy frequently, I prefer feature branch workflows or trunk-based development because they support faster integration and reduce merge conflicts."

# **5. Feature and Release Branches**

This is one of the most important practical topics for DevOps engineers.

## **5.1 What is a Feature Branch?**

A feature branch is created to develop a particular feature without affecting the main or shared development branch.

Example:

Your banking application requires:

- Login API.
- Payment API.
- Transaction API.

You create:

```
feature/login-api
feature/payment-api
feature/transaction-api
```

Each developer works on a separate feature branch.

### **Creating a feature branch**

First, update the main branch:

```
git switch main
git pull origin main
```

Create a feature branch:

```
git switch -c feature/login-api
```

Make changes:

```
git add .
git commit -m "Implemented login API"
```

Push branch:

```
git push -u origin feature/login-api
```

Now the feature branch is available in Azure Repos.

## **5.2 What is a Release Branch?**

A release branch is created to prepare a particular version of the application for release.

Example:

Your team has completed version 2.0 development.

You create:

```
git switch develop
git switch -c release/2.0.0
```

The release branch is used for:

- QA testing.
- Regression testing.
- Release-specific bug fixes.
- Version updates.
- Final validation.

Once approved, the release branch is merged into the production branch.

## **5.3 Difference Between Feature and Release Branch**

| Feature Branch                                  | Release Branch                         |
| ----------------------------------------------- | -------------------------------------- |
| Used for new functionality                      | Used to prepare a release              |
| Created from main/develop depending on strategy | Commonly created from develop          |
| Usually short-lived                             | Exists during release preparation      |
| Contains feature development                    | Contains release stabilization changes |
| Merged after feature completion                 | Merged after release approval          |

## **5.4 Real-Time Scenario: Your Feature Branch Is Behind Main**

This is a very common DevOps interview and real-project question.

**Scenario:**

You created a feature branch from main.

```
git switch main
git switch -c feature/payment
```

You made some changes and pushed the branch.

Meanwhile, another developer merged one commit into main.

Now your feature branch is behind main.

How will you update it?

**Step 1: Fetch the latest remote changes**

```
git fetch origin
```

**Step 2: Switch to your feature branch**

```
git switch feature/payment
```

**Step 3: Merge main into your feature branch**

```
git merge origin/main
```

**Step 4: Resolve conflicts if any.**

**Step 5: Push the updated branch**

```
git push origin feature/payment
```

Your existing Pull Request will automatically reflect the new commits and changes.

[How to Successfully Merge the Main Branch into Your Feature Branch: A Complete Guide | Dheeraj Jha](https://images.openai.com/static-rsc-4/aR_2LME4VWV4oCl-SmL5k6QsdxE03pK6We8QBoxbn6t86VXd7Az33zmlV83lja7gnR1jKxinzgD28cwohRGBe3D_9KPU54_R1skZWdb_-tm4jX9mGKtLqKpgSkwVCHpKcZynVSMRXZVFtaLk4fFTuvrLyKJxSG2f26H0UXUzQjw?purpose=inline)

[dheerajjha.com](https://www.dheerajjha.com/blog/git-merge-feature-guide?utm_source=chatgpt.com)

## **5.5 Real-Time Scenario: You Want One Commit in Your PR**

Suppose you made five commits in your feature branch:

```
Commit 1: Added login API
Commit 2: Fixed validation
Commit 3: Updated properties
Commit 4: Fixed test cases
Commit 5: Updated comments
```

Your team wants a single clean commit before merging.

You can use interactive rebase:

```
git rebase -i HEAD~5
```

Change the first commit to `pick` and the remaining commits to `squash` or `fixup`.

Save and exit.

Then push the rewritten branch:

```
git push --force-with-lease origin feature/login
```

**Important:** Coordinate before rewriting a shared branch. Prefer `--force-with-lease` over `--force`, because it checks whether the remote branch has changed unexpectedly.

## **5.6 Real-Time Scenario: Release Branch Cannot Be Pushed Directly**

Suppose your release branch is protected and direct pushes are restricted.

You need to fix a bug.

Create a new branch from release:

```
git fetch origin

git switch -c bugfix/release-login origin/release/2.0
```

Make changes:

```
git add .
git commit -m "Fixed release login issue"
git push -u origin bugfix/release-login
```

Create a Pull Request:

```
Source: bugfix/release-login
Target: release/2.0
```

After approval, merge the PR.

This is a standard enterprise Git workflow.

# **6. Pull Requests (PR)**

## **6.1 What is a Pull Request?**

A Pull Request is a request to merge code changes from one branch into another branch after review and validation.

For example:

```
Source branch: feature/payment
Target branch: main
```

The developer requests the team to review and integrate the payment functionality into main.

**Interview definition:**

"A Pull Request is a collaboration mechanism used in Azure Repos to propose code changes from a source branch into a target branch. It allows developers to review changes, provide comments, run build validations, and approve the changes before merging."

## **6.2 Why Do We Need Pull Requests?**

Pull Requests help organizations maintain code quality.

Main benefits:

1. Code review.
2. Peer validation.
3. Automated build validation.
4. Security checks.
5. Merge conflict detection.
6. Approval workflow.
7. Audit history.
8. Controlled integration into protected branches.

## **6.3 Pull Request Workflow in Azure Repos**

[pull request をレビューしてコメントする - Azure Repos | Microsoft Learn](https://images.openai.com/static-rsc-4/aVmV61DBWcTZIQ3W9XKPB_JzzZJQGK3K7n09Kt9GuSxrcY8Yhfi5R3OhEXgjWz3WzXD1DukkcGcNpboQfsbGVedr2Zq7JPZMp5fzEFdXoA4RoPQ7bsj5wRZbuv1QfDOeIlXubUgVwLu-BzDjJxYaFfTqAN3HSgAAK_bqhO3HhE4?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ja-jp/azure/devops/repos/git/review-pull-requests?view=azure-devops\&utm_source=chatgpt.com)

Follow these steps:

**Step 1: Create a feature branch**

```
git switch main
git pull origin main
git switch -c feature/payment-api
```

**Step 2: Make changes**

```
git add .
git commit -m "Implemented payment API"
```

**Step 3: Push the branch**

```
git push -u origin feature/payment-api
```

**Step 4: Open Azure DevOps**

Navigate to:

```
Azure DevOps
   |
   |---- Project
          |
          |---- Repos
                 |
                 |---- Pull Requests
```

**Step 5: Create a new Pull Request**

Select:

```
Source Branch: feature/payment-api
Target Branch: main
```

**Step 6: Add PR details**

Enter:

- Title.
- Description.
- Linked work item.
- Reviewers.
- Optional tags.

**Step 7: Review and validation**

The team reviews:

- Code changes.
- Coding standards.
- Security.
- Test results.
- Build pipeline status.

**Step 8: Complete the Pull Request**

After all required approvals and policies are satisfied, complete the PR using the configured merge strategy.

## **6.4 Important Pull Request Fields**

| Field            | Purpose                              |
| ---------------- | ------------------------------------ |
| Source branch    | Branch containing your changes       |
| Target branch    | Branch receiving your changes        |
| Title            | Summary of changes                   |
| Description      | Detailed explanation                 |
| Reviewers        | Developers who review the code       |
| Work items       | Related user stories or bugs         |
| Build validation | Automatically checks pipeline status |
| Status           | Active, completed, abandoned, etc.   |

## **6.5 What Happens If You Make Changes After Creating a PR?**

This is a very common interview question.

Suppose:

1. You created a feature branch.
2. You pushed the changes.
3. You created a PR to main.
4. The reviewer requested some modifications.
5. You updated the same feature branch.

What happens?

You don't need to create another PR.

Simply commit and push your additional changes:

```
git add .
git commit -m "Addressed PR review comments"
git push origin feature/payment-api
```

The existing PR automatically updates because it tracks the source branch.

## **6.6 What is Auto Complete in Azure Repos?**

Auto Complete allows a PR to complete automatically once all required policies and conditions are satisfied.

For example:

- Required reviewers approve.
- Build validation succeeds.
- No blocking policy remains.
- Required comments are resolved, if configured.

Instead of manually completing the PR, Azure DevOps completes it when the conditions are met.

## **6.7 What is Abandon Pull Request?**

Abandoning a PR means cancelling the PR without merging its changes.

Example:

You created a PR but later decided the feature is no longer required.

You can abandon the PR.

The source branch is not automatically deleted.

## **6.8 What is Cherry-Pick?**

Cherry-pick is used to apply a specific commit from one branch onto another branch.

Example:

A production bug is fixed in the develop branch, but you only want that particular fix in release.

Command:

```
git switch release/2.0
git cherry-pick <commit-id>
```

This applies that commit to the release branch.

**Interview scenario:** If you want to move only one bug fix from develop to release without merging all develop changes, use cherry-pick.

# **7. Code Reviews**

## **7.1 What is Code Review?**

Code review is the process of examining source code changes before integrating them into the target branch.

It ensures that code follows:

- Coding standards.
- Security requirements.
- Performance requirements.
- Application architecture.
- Business requirements.
- Testing standards.

In Azure Repos, code reviews are commonly performed through Pull Requests.

## **7.2 Why Are Code Reviews Important?**

- Identify coding mistakes.
- Find security vulnerabilities.
- Improve code quality.
- Avoid duplicate code.
- Ensure proper documentation.
- Identify performance issues.
- Maintain coding standards.
- Share knowledge between developers.

## **7.3 What Do You Check During Code Review?**

As a DevOps engineer or reviewer, consider these areas:

| Area          | What to check                         |
| ------------- | ------------------------------------- |
| Code quality  | Proper naming and readable code       |
| Security      | No hardcoded passwords or secrets     |
| Configuration | Correct environment configuration     |
| Docker        | Correct Dockerfile and base image     |
| Kubernetes    | Valid YAML manifests                  |
| CI/CD         | Correct pipeline modifications        |
| Terraform     | Infrastructure changes and validation |
| Testing       | Unit and integration test coverage    |
| Documentation | README and configuration updates      |

## **7.4 What is a Reviewer in Azure Repos?**

A reviewer is a team member responsible for reviewing the changes proposed in a Pull Request.

Azure Repos supports:

- Required reviewers.
- Optional reviewers.
- Individual reviewers.
- Team reviewers.

Required reviewers must approve the PR if the branch policy requires their approval.

## **7.5 What is a PR Comment?**

A reviewer can add comments to specific lines of code or provide general comments.

Example:

Developer adds:

```
password = "admin123"
```

Reviewer comments:

"Please don't hardcode credentials. Use Azure Key Vault or a secure pipeline variable."

The developer modifies the code and pushes the update.

## **7.6 What is Resolve Comment?**

When the developer addresses a review comment, the thread can be marked as resolved.

This indicates that the discussion has been addressed.

However, resolving a comment is not the same as approving a PR.

## **7.7 Code Review vs Build Validation**

| Code Review                 | Build Validation              |
| --------------------------- | ----------------------------- |
| Human review                | Automated validation          |
| Checks logic and quality    | Checks whether code builds    |
| Checks standards and design | Runs tests and pipeline tasks |
| Reviewer approval           | Pipeline success              |
| Finds logical issues        | Finds build/test failures     |

**Interview answer:**

"During a Pull Request, reviewers manually inspect the code while build validation automatically executes CI pipelines. Both are important because successful compilation does not guarantee good code quality."

# **8. Merge Conflicts**

## **8.1 What is a Merge Conflict?**

A merge conflict occurs when Git cannot automatically combine changes from different branches.

This commonly happens when two developers modify the same lines of the same file.

Example:

Developer A modifies:

```
String environment = "DEV";
```

Developer B modifies:

```
String environment = "QA";
```

Both changes are made to the same line.

Git cannot decide which version should be retained.

Therefore, it generates a merge conflict.

## **8.2 Why Do Merge Conflicts Occur?**

Common reasons:

1. Two developers modify the same line.
2. One developer deletes a file while another modifies it.
3. Changes are made to the same section of a configuration file.
4. Long-running feature branches become outdated.
5. Multiple branches modify the same YAML file.
6. Developers frequently merge changes from different branches.

## **8.3 How to Identify Merge Conflicts?**

When you execute:

```
git merge origin/main
```

Git might display:

```
Auto-merging application.yml
CONFLICT (content): Merge conflict in application.yml
Automatic merge failed; fix conflicts and then commit the result.
```

Check the status:

```
git status
```

Output:

```
both modified: application.yml
```

## **8.4 How to Resolve Merge Conflicts?**

Suppose you have a conflict in:

```
application.yml
```

Open the file.

Git may show:

```
<<<<<<< HEAD
environment: DEV
=======
environment: QA
>>>>>>> origin/main
```

Explanation:

- `<<<<<<< HEAD`: Start of your current branch's version.
- `=======`: Separates the two versions.
- `>>>>>>> origin/main`: End of the incoming branch's version.

Suppose you want to keep the QA configuration.

Modify the file:

```
environment: QA
```

Remove all conflict markers.

Now execute:

```
git add application.yml
git commit -m "Resolved merge conflict"
```

If you were rebasing rather than merging, the next command would be:

```
git rebase --continue
```

Push your updated branch:

```
git push origin feature/payment
```

## **8.5 Merge Conflict Resolution Using Azure DevOps**

[Complete, abandon, or revert pull requests - Azure Repos | Microsoft Learn](https://images.openai.com/static-rsc-4/-EZDDO0V-eq-8zeAzmORhQaeeO8SGsNBr8sst4Crf51fck67cdwDLWc0v_LwrMEAXb3Lw1PQnVP_Jqfj0UWOPaK87yeRO3RrewKg14m-iryQqOhCi1FAlKpyzovtlG9l6mlMXs_tJkIfagPP5NRqATagJZMc_rnYAUL17uuwqXo?purpose=inline)

[How to Resolve Merge Conflicts in an Azure DevOps Services Repository – andrewhalil.com](https://images.openai.com/static-rsc-4/4njyHPT-e-0QFy3Pdy5XENVl8_VQ-95oj9Ff0I7gHQYbpj-JIifTgTCr3zG9wT2Pykt9UJ5FSlQC2vpDvudIsnNQaLZn4piyNSeRE2H5or8nx3sDRYkSKLSyFR8risLE6jkePl--hI3s3R48BYjsH70JimJ-V0DTR1oTlSf_TK4?purpose=inline)

[Resolve Git merge conflicts - Azure Repos | Microsoft Learn](https://images.openai.com/static-rsc-4/Hg6oOQkHHZRSKAZrgLBKjXHGgtpVG3RMqKwc1QGrKwxoG718Aoh6_KheC0a5AGvkJSzpU0Zn5VOmAXO9XHFVO7VccXfdwkQAGNWioDA7rkgUp0vI_roH-GLCKTEZ9Z14DteG-yRwQEJgCIsU7E3Im2hpneYxW4ddQ9ctAS0aRgM?purpose=inline)

7

In Azure Repos:

1. Open the Pull Request.
2. Check the merge conflict notification.
3. Select Resolve conflicts if the UI supports the conflict.
4. Review the conflicting files.
5. Choose the correct changes or manually edit.
6. Mark conflicts as resolved.
7. Complete the PR when all other requirements are satisfied.

For complex conflicts, resolve locally using Git.

## **8.6 How to Abort a Merge?**

Suppose you started merging and encountered complicated conflicts.

If you want to cancel the merge:

```
git merge --abort
```

This attempts to return the working tree to its state before the merge.

## **8.7 How to Abort a Rebase?**

```
git rebase --abort
```

This cancels the current rebase and returns to the original branch state.

## **8.8 Real-Time DevOps Scenario**

**Question: Two developers modified the same Kubernetes deployment YAML. How will you resolve the conflict?**

Answer:

"First, I will identify the conflicting file using `git status`. Then I will open the YAML file and compare both changes. I will understand which configuration is required, combine the necessary changes, remove the conflict markers, validate the YAML, and stage the file. After that, I will complete the merge or rebase and push the updated branch. Finally, I will ensure the PR build validation passes."

Example:

Developer A:

```
replicas: 2
```

Developer B:

```
replicas: 3
```

If the correct production requirement is three replicas, retain:

```
replicas: 3
```

Then validate the manifest:

```
kubectl apply --dry-run=client -f deployment.yaml
```

This is an example of resolving a Git conflict while also validating the resulting Kubernetes configuration.

# **9. Branch Policies**

## **9.1 What are Branch Policies?**

Branch policies are rules configured on specific branches in Azure Repos to control how code changes are integrated.

They prevent developers from directly introducing unreviewed or unvalidated code into important branches.

For example, you can configure policies on the main branch so that:

- Developers cannot directly push changes.
- At least two reviewers must approve a PR.
- Build validation must succeed.
- Required comments must be resolved.
- Specific teams must review the changes.

**Interview definition:**

"Branch policies are governance rules configured on protected branches in Azure Repos. They enforce code review, build validation, reviewer approval, and other quality requirements before allowing Pull Requests to be completed."

## **9.2 Why Are Branch Policies Required?**

Consider a production application.

If every developer can directly push changes to main:

- Unreviewed code can enter production.
- Broken code can affect other developers.
- Security issues can be introduced.
- Deployment pipelines can fail.

Branch policies help prevent these problems.

## **9.3 Types of Branch Policies in Azure Repos**

[Set and manage branch policies - Azure Repos | Microsoft Learn](https://images.openai.com/static-rsc-4/5JBy9tXv5r6yf0vAROrVvDdtd7y8MQ3Ep2R1XSKU_GdIvl_zNflZMmGfCVvZaUiZpIt2aQ9p4HYJV8dLb9sgFU76KJAf0SL2BiO1zfrQYLlTqFbBS_irY06K2sqiG6oCVW9pe-KPVGiZFryaRL0zf-5cL8QUcFS2HK2PNZFul9I?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies?view=azure-devops\&utm_source=chatgpt.com)

### **A. Minimum Number of Reviewers**

This policy defines how many reviewers must approve a PR.

Example:

```
Minimum reviewers: 2
```

A PR cannot be completed until the required approvals are obtained.

### **B. Check for Linked Work Items**

This policy requires a Pull Request to be linked with a work item.

Examples:

- User Story.
- Bug.
- Task.
- Feature.

This provides traceability between code changes and business requirements.

### **C. Check for Comment Resolution**

This policy requires PR comment threads to be resolved before merging.

Example:

A reviewer asks the developer to remove hardcoded credentials.

The developer updates the code and resolves the comment.

The PR can proceed after other policies are satisfied.

### **D. Build Validation**

This policy automatically triggers a pipeline when a PR is created or updated.

Example:

```
Pull Request Created
       |
       v
CI Pipeline Triggered
       |
       v
Maven Build
       |
       v
Unit Tests
       |
       v
SonarQube Analysis
       |
       v
Build Success / Failure
```

If the build fails and the policy requires success, the PR cannot be completed.

### **E. Required Reviewers**

Specific users or teams can be configured as required reviewers.

Example:

- DevOps team.
- Security team.
- Application owner.

### **F. Limit Merge Types**

Azure Repos can restrict which merge strategies are allowed for a protected branch.

For example, an organization may allow only squash merging.

### **G. Automatically Included Reviewers**

You can configure reviewer requirements based on specific file paths.

Example:

```
/infrastructure/*
```

Changes under this path may require a DevOps or infrastructure team reviewer.

This is useful when different teams own different parts of a repository.

## **9.4 How to Configure Branch Policies?**

Follow these steps:

1. Open Azure DevOps.
2. Navigate to the project.
3. Select Repos.
4. Select Branches.
5. Find the main branch.
6. Click the three-dot menu.
7. Select Branch policies.
8. Configure the required policies.
9. Save changes.

## **9.5 Branch Policies vs Branch Permissions**

These are different concepts.

| Branch Policies            | Branch Permissions            |
| -------------------------- | ----------------------------- |
| Control code integration   | Control user access           |
| Require reviewers          | Allow or deny direct pushes   |
| Require build validation   | Allow or deny branch creation |
| Require linked work items  | Allow or deny force pushes    |
| Enforce merge requirements | Control who can contribute    |

## **9.6 Real-Time Scenario**

**Question: How do you ensure developers cannot directly push to the main branch?**

Answer:

"I configure branch-level permissions and policies in Azure Repos. I deny direct contribution to main for regular developers and require changes to come through Pull Requests. I configure minimum reviewer approvals and build validation. This ensures that only reviewed and validated code can be merged into main."

Important distinction: Branch policies enforce PR requirements, while permissions control who can push or bypass those requirements. Both should be configured together.

# **10. Merge vs Rebase vs Squash**

This is one of the most frequently asked Git interview topics.

## **10.1 What is Merge?**

Merge combines changes from one branch into another branch.

Example:

```
git switch main
git merge feature/login
```

This integrates the changes from `feature/login` into main.

A merge can create a merge commit when the histories have diverged.

### **Example**

Before merge:

```
       A---B  feature
      /
C---D---E    main
```

After merge:

```
       A---B
      /     \
C---D---E----M  main
```

Here:

- A and B are feature commits.
- M is the merge commit.

Advantages:

- Preserves branch history.
- Maintains the original commit relationships.
- Does not rewrite existing commits.

Disadvantages:

- Can create many merge commits.
- History can become complex.

## **10.2 What is Rebase?**

Rebase moves or replays commits from one branch on top of another branch.

Example:

```
git switch feature/login
git rebase main
```

Suppose:

Before rebase:

```
       A---B  feature
      /
C---D---E    main
```

After rebase:

```
C---D---E---A'---B'  feature
```

Here, A' and B' are new commits with new commit IDs.

Advantages:

- Creates a linear history.
- Makes commit history easier to understand.
- Avoids unnecessary merge commits.

Disadvantages:

- Rewrites commit history.
- Can create conflicts during replay.
- Dangerous when used carelessly on shared branches.

**Important:** Avoid rebasing commits that other developers are already depending on unless the team has coordinated the operation.

## **10.3 What is Squash?**

Squash combines multiple commits into one commit.

Suppose you made five commits:

```
Commit 1: Added login
Commit 2: Fixed validation
Commit 3: Updated API
Commit 4: Fixed test
Commit 5: Updated comments
```

After squash:

```
Commit 1: Implemented login functionality
```

All five commits are represented by one consolidated commit in the target branch.

### **Interactive Squash**

```
git rebase -i HEAD~5
```

Select the commits to squash or fix up.

Then save and complete the rebase.

### **Squash using Azure Repos PR**

When completing a Pull Request, select:

```
Squash commit
```

Azure Repos creates a single commit containing the PR changes in the target branch.

[Merge strategies and squash merge - Azure Repos | Microsoft Learn](https://images.openai.com/static-rsc-4/MzS7M7ZbvDXa7kOj2OvPi45zYS3bRsIb2Wqq_pRLxgaB_7RA7Q3g9C8yh8wwRq1ctvFNzSKMprgxwZAeZivpXQEgwDj_t4b-1pqsxSHxe03hFcxcSBO-8IR3xjERz0JiaTPOU2kda-gDKmu3pQTXDo8Cbch_rp_MTvNOxuD3Q44?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/devops/repos/git/merging-with-squash?view=azure-devops\&utm_source=chatgpt.com)

## **10.4 Difference Between Merge, Rebase and Squash**

| Feature                   | Merge                    | Rebase                 | Squash                          |
| ------------------------- | ------------------------ | ---------------------- | ------------------------------- |
| Purpose                   | Combine branches         | Replay commits         | Combine commits                 |
| History                   | Preserves branch history | Linearizes history     | Consolidates commits            |
| Creates new commit        | Often                    | Rewrites commits       | Creates one consolidated commit |
| Rewrites existing history | No                       | Yes                    | Depends on method               |
| Conflict handling         | Possible                 | Possible during replay | Possible                        |
| Best suited for           | Preserving full history  | Clean linear history   | Clean PR history                |

## **10.5 When Should You Use Each?**

**Use Merge when:**

- You want to preserve complete branch history.
- You want to integrate changes without rewriting commits.
- The team wants to retain merge relationships.

**Use Rebase when:**

- You want to update a feature branch with the latest main changes.
- You want a clean, linear history.
- You are working on your own feature branch.

**Use Squash when:**

- A feature branch contains multiple small commits.
- You want one meaningful commit in main.
- You want cleaner repository history.

## **10.6 Real-Time Interview Scenario**

**Question: Your feature branch contains 10 commits, but your manager wants only one commit in main. What will you do?**

Answer:

"I will use the squash merge strategy while completing the Pull Request. This combines all the feature branch changes into one commit in main. It keeps the main branch history clean while preserving the PR discussion and review history in Azure DevOps."

## **10.7 What is the Difference Between Squash and Rebase?**

Answer:

"Rebase replays commits on top of another branch and changes their commit IDs. Squash combines multiple commits into one consolidated commit. Rebase is mainly used to maintain a linear history, whereas squash is used to simplify commit history."

# **11. Git Permissions in Azure Repos**

## **11.1 What are Git Permissions?**

Git permissions control what actions users and groups can perform on repositories and branches in Azure Repos.

In an enterprise environment, not every developer should have unrestricted access to the source code.

For example:

- Developers can contribute to feature branches.
- Team leads can review and approve Pull Requests.
- DevOps engineers can manage repository configurations.
- Administrators can manage permissions and policies.

## **11.2 Types of Git Permissions**

Azure Repos provides different permissions for repository and branch operations.

Important permissions include:

| Permission                          | Purpose                                            |
| ----------------------------------- | -------------------------------------------------- |
| Read                                | View and clone repositories                        |
| Contribute                          | Push changes to permitted branches                 |
| Create branch                       | Create new branches                                |
| Create tag                          | Create Git tags                                    |
| Contribute to pull requests         | Contribute to PR discussions and operations        |
| Complete pull requests              | Complete or merge PRs                              |
| Approve pull requests               | Approve PRs                                        |
| Bypass policies when pushing        | Push without satisfying applicable branch policies |
| Bypass policies when completing PRs | Complete PRs while bypassing applicable policies   |
| Force push                          | Rewrite branch history or delete branches          |
| Manage permissions                  | Change repository permissions                      |

The actual available permissions and their scope depend on the repository or branch security configuration.

## **11.3 Important Permission Levels**

Azure DevOps provides built-in security groups.

### **A. Readers**

Readers generally have read-only access.

They can:

- View repositories.
- Browse source code.
- View commit history.
- Clone repositories.

They cannot normally push changes.

### **B. Contributors**

Contributors generally have permission to contribute code.

They can:

- Create branches.
- Push code where permitted.
- Create Pull Requests.
- Work on application source code.

They may not have permission to bypass branch policies or complete restricted PRs.

### **C. Project Administrators**

Project Administrators have broad administrative access within the project.

They can:

- Manage project settings.
- Configure repository permissions.
- Manage teams.
- Configure project-level security.

### **D. Build Service Accounts**

Build service identities are used by Azure Pipelines to interact with repositories and other Azure DevOps resources.

Depending on configuration, they may require permissions to:

- Read source code.
- Access repositories.
- Push generated changes.
- Update Git references.

## **11.4 How to Configure Repository Permissions?**

[Shift Left and Increase your Code Quality with Azure DevOps Branch Policies | Chris Reddington](https://images.openai.com/static-rsc-4/MaqoKjTwZNml_fgWWxcudjZBbvj81-vxjgPrcdsZqdsA7hBNO6YjQMLpGhZV4S0k5kmoM706Gs3e8UYIzwmAte62kNub1mIofy32eTnIyunmX-YxnW1YT5B8-3OV4ozvi_FWekExYiIA4sso7usKgZCwEg1q26h1sSYSKFPDDwE?purpose=inline)

[cloudwithchris.com](https://cloudwithchris.com/blog/use-branch-policies-azure-devops/?utm_source=chatgpt.com)

Steps:

1. Open Azure DevOps.
2. Select your project.
3. Navigate to Project Settings.
4. Open Repositories under Repos.
5. Select the required repository.
6. Open Security.
7. Select a user or group.
8. Configure the required permissions.
9. Save the changes.

Permission values generally include:

- Allow.
- Deny.
- Not set.

**Allow:** Grants the permission, subject to Azure DevOps permission inheritance and applicable security evaluation.

**Deny:** Explicitly denies the permission.

**Not set:** Does not explicitly grant or deny the permission at that level; inherited permissions may still apply.

## **11.5 Repository Permissions vs Branch Permissions**

This is an important interview question.

| Repository Permissions            | Branch Permissions                       |
| --------------------------------- | ---------------------------------------- |
| Applied at repository level       | Applied to a specific branch             |
| Control general repository access | Control access to particular branches    |
| Read repository                   | Prevent direct pushes to main            |
| Create branches                   | Restrict contributions to release        |
| Manage repository permissions     | Control force push on a protected branch |

Example:

Suppose you want a developer to push code to feature branches but not directly to main.

You can:

1. Grant appropriate repository-level access.
2. Configure branch-level permissions on main.
3. Restrict direct contributions.
4. Allow changes through Pull Requests.
5. Configure branch policies for review and validation.

## **11.6 What is Force Push?**

Force push overwrites the remote branch reference with your local branch history.

Command:

```
git push --force origin feature/login
```

This can overwrite commits already present on the remote branch.

Safer alternative:

```
git push --force-with-lease origin feature/login
```

This checks whether the remote branch has changed since your last known remote-tracking state.

**Interview question: Why should force push be restricted on main?**

Answer:

"Force push can rewrite the branch history and potentially remove commits that other developers are depending on. Therefore, in enterprise projects, we restrict force push on protected branches like main and release."

# **12. Complete Real-Time Azure Repos Workflow**

Now let's understand how all these concepts work together in a real DevOps project.

Consider a banking application deployed on Amazon EKS.

Your team uses:

- Azure Repos for Git.
- Jenkins for CI.
- Docker for containerization.
- Amazon ECR for image storage.
- Argo CD for continuous deployment.
- Amazon EKS for Kubernetes orchestration.

[Header-Based traffic routing using Argo Rollouts - Infraspec](https://images.openai.com/static-rsc-4/1GIxf89qkaeuUUNHBYWMR14YHEDu7dK-aaqvXwR0v9dY4pHVt-sIISNMJWCCgnxN3y2H3b9-00z6rw-BIljHkUjyZE3jkIPC4JXwIgqRrRlotoUJdGoAc8kQFTs_3ZL9gmfLpURzWNtLnZP-iJyK6uBTn-T4Oa2SicnXiT2vN98?purpose=inline)

[infraspec.dev](https://www.infraspec.dev/blog/header-based-traffic-routing-using-argo-rollouts/?utm_source=chatgpt.com)

## **12.1 Project Repository Structure**

```
banking-application/
       |
       |---- src/
       |---- Dockerfile
       |---- pom.xml
       |---- Jenkinsfile
       |---- k8s/
       |       |---- deployment.yaml
       |       |---- service.yaml
       |
       |---- README.md
       |
       |---- .gitignore
```

## **12.2 Step-by-Step Development Workflow**

**Step 1: Developer clones the repository**

```
git clone <azure-repos-url>
cd banking-application
```

**Step 2: Developer creates a feature branch**

```
git switch main
git pull origin main

git switch -c feature/payment-service
```

**Step 3: Developer modifies the application**

For example:

- Adds payment API.
- Modifies Java code.
- Updates Dockerfile.
- Updates Kubernetes deployment YAML.

**Step 4: Developer stages and commits changes**

```
git status

git add .

git commit -m "Implemented payment service"
```

**Step 5: Developer pushes the feature branch**

```
git push -u origin feature/payment-service
```

**Step 6: Developer creates a Pull Request**

```
Source: feature/payment-service
Target: main
```

**Step 7: Code Review**

The reviewer checks:

- Java code.
- Dockerfile.
- Kubernetes manifests.
- Security configuration.
- Application functionality.

**Step 8: Build Validation**

The PR triggers a CI pipeline.

Example:

```
Azure Repos PR
      |
      v
Jenkins Pipeline
      |
      v
Maven Build
      |
      v
Unit Tests
      |
      v
SonarQube
      |
      v
Docker Build
      |
      v
Validation Result
```

**Step 9: PR Approval**

After the required approvals and successful validations, the PR is completed.

**Step 10: Merge into Main**

The feature changes are integrated into main using the team's selected merge strategy.

**Step 11: Deployment**

A main-branch pipeline can build and publish the application image to ECR and update the deployment process for EKS.

For GitOps-based deployments, Argo CD can detect changes in the deployment configuration repository and synchronize the desired state to the EKS cluster.

## **12.3 Complete Git Command Workflow**

Here is the command sequence worth practicing.

```
# Clone repository
git clone <repository-url>

# Enter project
cd banking-application

# Check current branch
git branch

# Update main
git switch main
git pull origin main

# Create feature branch
git switch -c feature/payment

# Make changes and check status
git status

# Stage changes
git add .

# Commit changes
git commit -m "Implemented payment API"

# Push feature branch
git push -u origin feature/payment

# Fetch latest remote changes
git fetch origin

# Update feature branch with latest main
git switch feature/payment
git merge origin/main

# Push updated feature branch
git push origin feature/payment

# Create PR in Azure DevOps UI
# Complete PR after required approvals
```

# **13. Important Real-Time Git Troubleshooting Scenarios**

These are particularly useful for DevOps interviews because interviewers often ask practical questions rather than only definitions.

## **Scenario 1: You accidentally committed changes to the wrong branch. What will you do?**

If the commit is not pushed, you can move it to the correct branch.

```
git branch feature/fix
git reset --hard HEAD~1
git switch feature/fix
```

The new branch retains the commit, while the original branch moves back one commit.

Be careful: `--hard` discards uncommitted changes.

## **Scenario 2: You pushed incorrect code to your feature branch. How will you revert it?**

If the commit has already been pushed and you want a safe, history-preserving undo:

```
git revert <commit-id>
git push origin feature/login
```

This creates a new commit that reverses the selected commit.

## **Scenario 3: You want to undo the latest commit but keep the changes.**

```
git reset --soft HEAD~1
```

This removes the latest commit but keeps its changes staged.

To keep changes unstaged:

```
git reset HEAD~1
```

## **Scenario 4: Your local branch is behind the remote branch.**

```
git fetch origin
git pull origin main
```

If you have local commits and want a linear history:

```
git pull --rebase origin main
```

## **Scenario 5: You want to delete a remote feature branch.**

```
git push origin --delete feature/login
```

After merging the PR, Azure Repos may also offer an option to automatically delete the source branch.

## **Scenario 6: You created a branch from main, but another commit was merged into main. How do you update your branch?**

```
git fetch origin

git switch feature/login

git merge origin/main
```

Alternatively:

```
git rebase origin/main
```

## **Scenario 7: Your PR has conflicts. What will you do?**

1. Fetch the latest target branch.
2. Switch to the feature branch.
3. Merge the target branch into the feature branch.
4. Resolve conflicting files.
5. Stage the resolved files.
6. Complete the merge.
7. Push the updated feature branch.
8. Verify PR status.

```
git fetch origin
git switch feature/login
git merge origin/main

# Resolve conflicts

git add .
git commit -m "Resolved merge conflicts"
git push origin feature/login
```

## **Scenario 8: Your main branch does not allow direct push.**

This is normally expected in an enterprise environment.

Solution:

```
git switch main
git pull origin main

git switch -c feature/my-change

# Make changes

git add .
git commit -m "Updated configuration"

git push -u origin feature/my-change
```

Create a PR from the feature branch to main.

## **Scenario 9: You want to rename a branch.**

Rename the current local branch:

```
git branch -m new-branch-name
```

Push the renamed branch:

```
git push -u origin new-branch-name
```

Delete the old remote branch if appropriate:

```
git push origin --delete old-branch-name
```

## **Scenario 10: You want to compare two branches.**

```
git diff main..feature/login
```

To see commits present in the feature branch but not main:

```
git log main..feature/login --oneline
```

## **Scenario 11: A developer deleted a branch accidentally. Can you recover it?**

Usually yes, if the commit objects are still available locally or remotely.

Use:

```
git reflog
```

Identify the previous commit SHA and recreate the branch:

```
git switch -c recovered-feature <commit-id>
```

If the branch was deleted remotely, you can push the recovered branch again if you have the required permissions.

## **Scenario 12: You want to check who made a particular code change.**

Use:

```
git blame filename
```

It displays the commit and author associated with individual lines.

For example:

```
git blame application.yml
```

This is useful when investigating configuration changes.

# **14. Most Important Azure Repos Interview Questions and Answers**

These questions cover beginner, intermediate, advanced, and scenario-based interviews.

## **A. Basic Git Questions**

**Q1. What is Git?**

Git is a distributed version control system used to track source code changes, maintain version history, and collaborate with multiple developers.

**Q2. What is Azure Repos?**

Azure Repos is a source control service in Azure DevOps that provides Git repositories, Pull Requests, code reviews, branching, and repository permission management.

**Q3. What is the difference between Git and Azure Repos?**

Git is a version control tool, whereas Azure Repos is a platform that hosts Git repositories and provides collaboration features.

**Q4. What is the difference between Git and SVN?**

Git is distributed, meaning each developer has a local repository containing project history. SVN is centralized and relies on a central repository.

**Q5. What is the difference between a local and remote repository?**

A local repository exists on a developer's machine, whereas a remote repository is hosted on a server or cloud platform such as Azure Repos.

**Q6. What is a commit?**

A commit is a snapshot of the tracked project changes saved in Git history.

**Q7. What is staging?**

Staging is the process of selecting changes that should be included in the next commit.

**Q8. What is the difference between git add and git commit?**

`git add` stages changes, while `git commit` saves the staged changes in the local repository.

**Q9. What is HEAD?**

HEAD is a pointer to the currently checked-out commit, usually through the current branch.

**Q10. What is origin?**

Origin is the default remote repository name commonly created when cloning a repository.

## **B. Repository and Git Commands**

**Q11. How do you clone a repository?**

```
git clone <repository-url>
```

**Q12. How do you check remote URLs?**

```
git remote -v
```

**Q13. How do you create a new branch?**

```
git switch -c feature/login
```

**Q14. How do you delete a local branch?**

```
git branch -d feature/login
```

**Q15. How do you delete a remote branch?**

```
git push origin --delete feature/login
```

**Q16. What is the difference between fetch and pull?**

Fetch downloads remote changes without integrating them into the current branch. Pull downloads and integrates them.

**Q17. How do you check the commit history?**

```
git log --oneline
```

**Q18. How do you check modified files?**

```
git status
```

**Q19. How do you check differences between files?**

```
git diff
```

**Q20. How do you undo the latest commit but retain changes?**

```
git reset --soft HEAD~1
```

## **C. Branching and Pull Request Questions**

**Q21. What is a feature branch?**

A feature branch is created to develop a particular feature independently without directly affecting the main branch.

**Q22. What is a release branch?**

A release branch is used to prepare a particular application version for release, including final testing and bug fixes.

**Q23. What is a hotfix branch?**

A hotfix branch is created to fix an urgent production issue, generally starting from the production branch.

**Q24. What is GitFlow?**

GitFlow is a branching model that uses main, develop, feature, release, and hotfix branches to manage development and releases.

**Q25. What is a Pull Request?**

A Pull Request is a request to review and merge code changes from a source branch into a target branch.

**Q26. Does an existing PR update automatically if you push more commits?**

Yes. If you push additional commits to the same source branch, the existing PR automatically reflects those changes.

**Q27. Can we create a PR without pushing the branch?**

No. The source branch must be available in the remote repository for Azure Repos to create a PR against it.

**Q28. What happens after a PR is completed?**

The changes are integrated into the target branch using the selected merge strategy. Azure DevOps records the PR and its associated review history.

**Q29. What is Cherry-Pick?**

Cherry-pick applies a specific commit from one branch to another.

**Q30. What is Auto Complete?**

It automatically completes a PR once all required policies and conditions are satisfied.

## **D. Merge Conflict Questions**

**Q31. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically combine changes from different branches.

**Q32. How do you resolve a merge conflict?**

```
git status
```

Identify conflicting files, manually resolve the changes, and then:

```
git add .
git commit -m "Resolved merge conflict"
```

**Q33. How do you abort a merge?**

```
git merge --abort
```

**Q34. How do you abort a rebase?**

```
git rebase --abort
```

**Q35. How do you avoid merge conflicts?**

- Keep feature branches short-lived.
- Frequently fetch and integrate main changes.
- Communicate with team members.
- Avoid modifying the same files unnecessarily.
- Make smaller, frequent commits.

## **E. Branch Policy and Permissions Questions**

**Q36. What are branch policies?**

Branch policies are rules that enforce PR approvals, build validation, comment resolution, and other requirements before changes can be merged.

**Q37. How do you prevent direct pushes to main?**

Configure branch permissions to restrict direct contributions and enforce Pull Request policies.

**Q38. What is minimum reviewer policy?**

It specifies the minimum number of approvals required before a PR can be completed.

**Q39. What is build validation?**

Build validation automatically triggers a CI pipeline when a PR is created or updated and checks whether the changes pass the required validation.

**Q40. What is the difference between Allow and Deny permissions?**

Allow grants a permission, while Deny explicitly blocks it. Permission inheritance and applicable security rules must also be considered.

**Q41. What is force push?**

Force push overwrites the remote branch reference with local branch history and can remove existing remote commits.

**Q42. Why should force push be restricted?**

It can rewrite shared history and remove commits that other developers depend on.

## **F. Advanced Git Questions**

**Q43. What is the difference between merge and rebase?**

Merge combines branch histories while preserving their relationships. Rebase replays commits on top of another branch to create a more linear history.

**Q44. What is squash merge?**

Squash merge combines all changes from a PR into one commit in the target branch.

**Q45. What is the difference between reset and revert?**

`git reset` moves the branch pointer and can rewrite local history. `git revert` creates a new commit that reverses the changes of an earlier commit.

**Q46. What is git stash?**

Git stash temporarily stores uncommitted changes so you can work on another task without committing the current changes.

Example:

```
git stash
```

Restore changes:

```
git stash pop
```

List stashes:

```
git stash list
```

**Q47. What is git reflog?**

It records updates to local Git references and helps recover commits or branch positions that are no longer easily accessible.

```
git reflog
```

**Q48. What is git cherry-pick used for?**

It is used when we need a particular commit from another branch without merging the entire branch.

**Q49. What is git tag?**

A tag is a named reference to a particular commit, commonly used to identify releases.

Example:

```
git tag v1.0.0
git push origin v1.0.0
```

**Q50. What is a detached HEAD state?**

It occurs when HEAD points directly to a commit rather than a branch. Commits created in this state are not automatically associated with a named branch.

# **15. Top 10 Scenario-Based Interview Questions**

These are particularly important for someone working in an enterprise DevOps environment.

| Scenario                                            | Expected solution                                                             |
| --------------------------------------------------- | ----------------------------------------------------------------------------- |
| Main has a new commit after feature branch creation | Fetch and merge/rebase main into feature                                      |
| PR already exists and new changes are required      | Commit and push to the same source branch                                     |
| Direct push to main is restricted                   | Create feature branch and submit PR                                           |
| Two developers modified the same YAML file          | Resolve merge conflict                                                        |
| Five commits should become one in main              | Squash merge                                                                  |
| One production fix is required from develop         | Cherry-pick or create an appropriate backport PR                              |
| Incorrect code was already pushed                   | Use git revert                                                                |
| Feature branch is no longer required                | Delete local and remote branches                                              |
| Release branch does not allow direct push           | Create a bugfix branch from release and submit PR                             |
| PR build validation fails                           | Investigate pipeline logs, fix source code, push changes and rerun validation |

# **16. Important Git Commands – Quick Revision Sheet**

Keep this section handy for interview preparation and practical work.

| Operation             | Git command                              |
| --------------------- | ---------------------------------------- |
| Check version         | `git --version`                          |
| Configure username    | `git config --global user.name "Name"`   |
| Configure email       | `git config --global user.email "email"` |
| Initialize repository | `git init`                               |
| Clone repository      | `git clone URL`                          |
| Check status          | `git status`                             |
| Add files             | `git add .`                              |
| Commit                | `git commit -m "message"`                |
| Push                  | `git push origin branch`                 |
| Pull                  | `git pull origin main`                   |
| Fetch                 | `git fetch origin`                       |
| List branches         | `git branch`                             |
| Create branch         | `git branch branch-name`                 |
| Create and switch     | `git switch -c branch-name`              |
| Switch branch         | `git switch branch-name`                 |
| Merge                 | `git merge branch-name`                  |
| Rebase                | `git rebase main`                        |
| Squash                | `git rebase -i HEAD~N`                   |
| Revert commit         | `git revert commit-id`                   |
| Reset commit          | `git reset --soft HEAD~1`                |
| Stash                 | `git stash`                              |
| Restore stash         | `git stash pop`                          |
| Cherry-pick           | `git cherry-pick commit-id`              |
| View history          | `git log --oneline`                      |
| View remote           | `git remote -v`                          |
| Delete local branch   | `git branch -d branch-name`              |
| Delete remote branch  | `git push origin --delete branch-name`   |
| Abort merge           | `git merge --abort`                      |
| Abort rebase          | `git rebase --abort`                     |
| Check blame           | `git blame filename`                     |
| Check reflog          | `git reflog`                             |
| Compare branches      | `git diff main..feature`                 |

# **17. Practical Interview Preparation – What You Must Be Able to Explain**

For an Azure Repos interview, concentrate on these practical workflows rather than memorizing definitions alone.

**Priority 1 – Must know**

- Git clone, fetch, pull and push.
- Create and switch branches.
- Feature branch to main PR workflow.
- Update an existing PR.
- Merge latest main into feature.
- Resolve merge conflicts.\

  **Priority 2 – Very important**
- GitFlow and trunk-based development.
- Merge vs rebase vs squash.
- Branch policies.
- Repository and branch permissions.
- Revert vs reset.\

  **Priority 3 – Advanced**
- Cherry-pick.
- Interactive rebase.
- Git stash.
- Git reflog.
- Force push vs force-with-lease.
- PR build validation and auto-complete.

## **18. How to Explain Azure Repos in an Interview – Sample Answer**

**Question: Explain how you use Azure Repos in your project.**

You can use this answer:

"In my project, we use Azure Repos for source code management and version control. Developers work on individual feature branches instead of directly modifying the main branch.

Whenever I start working on a task, I first fetch the latest changes from the remote repository and create a feature branch from the required base branch.

I make the necessary code or configuration changes, stage them, commit them with meaningful messages, and push the feature branch to Azure Repos.

After pushing, I create a Pull Request targeting the appropriate branch. The PR goes through peer code review and automated build validation.

If reviewers suggest modifications, I update the same feature branch and push additional commits. The existing PR automatically gets updated.

Once all required approvals and validations are successful, the PR is merged using the team's configured merge strategy, such as squash merge.

We also use branch policies to prevent unauthorized direct pushes and enforce code quality requirements."

**My recommendation:** Practise the entire Git workflow using an actual Azure DevOps project. Interviewers frequently give scenarios involving feature branches, PR updates, protected main branches, release branches, and merge conflicts.

Your next topic after Azure Repos should be **Azure Pipelines (CI/CD)**, where you can connect repository events, PR validation, YAML pipelines, build stages, artifacts, and deployments.
