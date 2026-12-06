# **Azure Boards – Complete Interview Preparation Notes**



DevOps Interview Preparation

Beginner to Advanced



Azure Boards is one of the most important components of Microsoft Azure DevOps. As an Azure DevOps Engineer, you should understand how development teams use Azure Boards to manage requirements, plan sprints, track bugs, assign tasks, monitor progress, and manage the complete software development lifecycle.

These notes cover all the topics you listed, with practical examples, real-world scenarios, technical explanations, and interview questions.

# **1. Introduction to Azure Boards**

## **1.1 What is Azure Boards?**

**Azure Boards** is a work management service within Microsoft Azure DevOps that helps software development teams plan, track, organize, and manage their work throughout the Software Development Life Cycle (SDLC).

It provides tools to manage:

- Project requirements.
- Development activities.
- User stories.
- Tasks.
- Bugs and defects.
- Sprint planning.
- Backlog management.
- Work assignment.
- Project progress.
- Team collaboration.

Azure Boards follows Agile project management methodologies such as Scrum, Kanban, and other customizable workflows.

**Simple interview definition:**

"Azure Boards is a project management and work tracking service provided by Azure DevOps. It allows development teams to manage work items such as Epics, Features, User Stories, Tasks, and Bugs. It also provides sprint planning, backlogs, Kanban boards, queries, and dashboards to track project progress."

## **1.2 Why do we use Azure Boards?**

Consider a real-world example.

Suppose your organization is developing an e-commerce application.

The application contains:

- User registration.
- Login functionality.
- Product catalog.
- Shopping cart.
- Payment gateway.
- Order tracking.

A development team consists of:

- Project Manager.
- Scrum Master.
- Developers.
- DevOps Engineers.
- QA Engineers.
- Business Analysts.

Without a work management tool, it becomes difficult to understand:

- Who is working on which functionality?
- Which tasks are pending?
- Which bugs are unresolved?
- What should be delivered in the current sprint?
- Which features are completed?
- What is blocking the release?

Azure Boards solves these problems by providing centralized work tracking.

## **1.3 Key features of Azure Boards**

| Feature      | Purpose                              |
| ------------ | ------------------------------------ |
| Work Items   | Track individual pieces of work      |
| Backlogs     | Manage and prioritize requirements   |
| Boards       | Visualize work using Kanban          |
| Sprints      | Plan and execute time-bound work     |
| Queries      | Search and filter work items         |
| Dashboards   | Monitor project progress             |
| Bug Tracking | Track software defects               |
| Analytics    | Analyze team and project performance |
| Workflows    | Manage work item states              |

## **1.4 Azure Boards in the DevOps lifecycle**

**Azure Boards**

Plan requirements, create stories and assign tasks

**Azure Repos**

Store application source code and manage Git repositories

**Azure Pipelines**

Build, test and deploy the application

**Azure Test Plans**

Test application functionality and validate releases

**Azure Artifacts**

Store and share packages and dependencies

Note: These services integrate with each other. Azure Boards can link work items to commits, pull requests, builds, and deployments.

# **2. Work Items in Azure Boards**

## **2.1 What is a Work Item?**

A **Work Item** is an individual record used to track a specific piece of work in Azure Boards.

Every requirement, feature, development task, bug, or other tracked activity can be represented as a work item.

For example:

Suppose you are developing a login functionality.

You can create the following work items:

| Work item  | Example                            |
| ---------- | ---------------------------------- |
| Epic       | E-commerce Application             |
| Feature    | User Authentication                |
| User Story | User should be able to log in      |
| Task       | Develop login REST API             |
| Task       | Create login UI                    |
| Bug        | Login fails with valid credentials |

Each work item contains information such as:

1. Work Item ID.
2. Title.
3. Description.
4. Assigned To.
5. State.
6. Priority.
7. Area Path.
8. Iteration Path.
9. Tags.
10. Acceptance Criteria (where applicable).

## **2.2 Important fields in a Work Item**

Let's understand the important fields.

**1. ID**

Every work item receives a unique numerical identifier.

Example:

- Epic ID: 100
- Feature ID: 101
- User Story ID: 102
- Task ID: 103

You can use the ID to search for and reference a particular work item.

**2. Title**

A short description of the work.

Example:

`Implement user login functionality`

**3. Description**

Provides detailed information about the requirement or activity.

Example:

"Develop a login API that accepts a username and password, validates user credentials, and generates an authentication token."

**4. Assigned To**

Specifies the team member responsible for completing the work.

Example:

- Developer: Nishant
- QA Engineer: Rahul
- DevOps Engineer: Amit

**5. State**

Represents the current status of the work item.

Common states include:

- New
- Active
- Resolved
- Closed
- Removed

The available states depend on the selected process template and work item type.

**6. Priority**

Defines the importance of the work.

Example:

| Priority | Meaning  |
| -------- | -------- |
| 1        | Critical |
| 2        | High     |
| 3        | Medium   |
| 4        | Low      |

**7. Area Path**

Used to organize work items according to product areas, teams, or components.

Example:

```
Ecommerce
 ├── Frontend
 ├── Backend
 ├── Database
 └── DevOps
```

If a task belongs to the DevOps team, you can assign the DevOps Area Path.

**8. Iteration Path**

Specifies the sprint or iteration in which the work should be completed.

Example:

```
Ecommerce
 ├── Sprint 1
 ├── Sprint 2
 ├── Sprint 3
 └── Sprint 4
```

**9. Tags**

Tags help categorize and filter work items.

Examples:

- AWS
- Kubernetes
- Production
- Critical
- Backend
- Automation

**10. Acceptance Criteria**

Defines the conditions that must be satisfied before a user story can be considered complete.

Example:

For a login feature:

- User should enter a valid username.
- User should enter a valid password.
- The system should authenticate the user.
- Invalid credentials should display an error message.
- Successful login should redirect the user to the dashboard.

## **2.3 Types of Work Items**

Azure Boards supports several types of work items depending on the selected process.

| Work Item                  | Purpose                        |
| -------------------------- | ------------------------------ |
| Epic                       | Large business objective       |
| Feature                    | Major functionality            |
| User Story                 | User requirement               |
| Product Backlog Item (PBI) | Requirement in Scrum           |
| Task                       | Individual activity            |
| Bug                        | Software defect                |
| Issue                      | General issue in Basic process |
| Test Case                  | Testing requirement            |
| Impediment                 | Blocker in Scrum               |

**Important interview point:** The work item terminology changes depending on the process template. For example, Agile uses User Stories, Scrum uses Product Backlog Items, and Basic uses Issues.

# **3. Epics, Features, User Stories and Tasks**

This is one of the most important Azure Boards interview topics.

Azure Boards provides a hierarchical structure to organize large business requirements into smaller, manageable pieces of work.

## **3.1 Understanding the hierarchy**

**EPIC**

Large business objective

E-commerce Application

**FEATURE**

Major functionality

User Authentication

**USER STORY**

Specific user requirement

User should be able to log in

**TASK 1**

Develop login API

**TASK 2**

Create login UI

**TASK 3**

Write unit tests

**TASK 4**

Deploy to test environment

Let's understand each level.

## **3.2 Epic**

An Epic represents a large business requirement or strategic objective that may require multiple features and multiple sprints to complete.

Example:

`Develop an E-commerce Application`

This Epic may contain:

- User Authentication.
- Product Management.
- Shopping Cart.
- Payment Integration.
- Order Management.

Characteristics:

- Represents high-level business goals.
- Usually requires multiple teams.
- Can span multiple sprints.
- Contains multiple Features.
- Helps management track overall progress.

**Interview answer:**

"An Epic is a high-level business requirement that represents a large amount of work. It is divided into multiple Features, which are further divided into User Stories or Product Backlog Items."

## **3.3 Feature**

A Feature represents a specific functionality or capability within an Epic.

Example:

Epic: E-commerce Application

Features:

- User Registration.
- User Login.
- Password Reset.
- Multi-factor Authentication.

Characteristics:

- More specific than an Epic.
- Usually contains multiple User Stories.
- Helps organize product functionality.
- Can span one or more sprints.

## **3.4 User Story**

A User Story describes a requirement from the end user's perspective.

It explains what the user wants and why the functionality is needed.

A commonly used format is:

```
As a <type of user>,
I want <some functionality>,
So that <business benefit>.
```

Example:

```
As an e-commerce customer,
I want to log in using my email and password,
So that I can access my account.
```

A good User Story should follow the INVEST principle:

| Letter | Meaning     |
| ------ | ----------- |
| I      | Independent |
| N      | Negotiable  |
| V      | Valuable    |
| E      | Estimable   |
| S      | Small       |
| T      | Testable    |

Characteristics:

- Describes a user requirement.
- Includes acceptance criteria.
- Can be estimated using Story Points.
- Can be assigned to a sprint.
- Can be broken down into Tasks.

## **3.5 Task**

A Task represents a smaller technical activity required to complete a User Story or other work item.

Example:

User Story: Implement login functionality.

Tasks:

1. Develop login API.
2. Create login page.
3. Integrate frontend with backend.
4. Write unit test cases.
5. Perform integration testing.

Characteristics:

- Represents specific work.
- Assigned to an individual team member.
- Can include Remaining Work and Completed Work.
- Can be tracked during a sprint.

## **3.6 Difference between Epic, Feature, User Story and Task**

| Parameter  | Epic               | Feature       | User Story       | Task               |
| ---------- | ------------------ | ------------- | ---------------- | ------------------ |
| Level      | Highest            | High          | Detailed         | Lowest             |
| Purpose    | Business objective | Functionality | User requirement | Technical activity |
| Scope      | Large              | Medium        | Small            | Very small         |
| Contains   | Features           | Stories/PBIs  | Tasks            | Activities         |
| Estimation | High-level         | High-level    | Story Points     | Hours              |
| Example    | E-commerce app     | Login         | User login       | Develop login API  |

**Important:** Azure Boards has different backlog hierarchy levels depending on the process. In the Agile process, the standard hierarchy is Epic → Feature → User Story → Task. In Scrum, the corresponding requirement-level item is Product Backlog Item.

## **3.7 Real-world DevOps example**

Suppose your team is migrating application deployment from Jenkins to Azure Pipelines.

You can create:

| Level      | Work Item                                              |
| ---------- | ------------------------------------------------------ |
| Epic       | CI/CD Pipeline Modernization                           |
| Feature    | Jenkins to Azure Pipelines Migration                   |
| User Story | As a DevOps Engineer, I want automated CI/CD pipelines |
| Task 1     | Create Azure DevOps YAML pipeline                      |
| Task 2     | Configure service connection                           |
| Task 3     | Integrate Docker build                                 |
| Task 4     | Push image to container registry                       |
| Task 5     | Configure Kubernetes deployment                        |
| Bug        | Pipeline fails during Docker image push                |

This is a very good example to explain in a DevOps interview.

# **4. Bug Tracking in Azure Boards**

## **4.1 What is Bug Tracking?**

Bug Tracking is the process of identifying, recording, assigning, prioritizing, monitoring, and resolving defects found in an application.

Azure Boards provides a dedicated Bug work item type to manage software defects throughout the development lifecycle.

For example:

Suppose your development team releases an e-commerce application. During testing, the QA team identifies the following problems:

- Login fails with valid credentials.
- Payment gateway returns an error.
- Product images are not loading.
- Application crashes after clicking Checkout.
- API response takes more than 10 seconds.

Each issue can be recorded as a Bug in Azure Boards.

## **4.2 Important fields in a Bug work item**

When creating a bug, you typically provide:

| Field          | Description                  | Example                            |
| -------------- | ---------------------------- | ---------------------------------- |
| Title          | Short bug description        | Login API returns 500              |
| Description    | Detailed problem             | Login fails with valid credentials |
| Repro Steps    | Steps to reproduce the issue | Enter credentials and click Login  |
| Severity       | Impact of the defect         | Critical                           |
| Priority       | Urgency of fixing it         | 1                                  |
| Assigned To    | Responsible developer        | Developer A                        |
| State          | Current status               | New                                |
| Area Path      | Component or team            | Backend                            |
| Iteration Path | Sprint assignment            | Sprint 2                           |
| Tags           | Classification               | Production, API                    |

### **Severity vs Priority**

This is a common interview question.

**Severity:** Defines how seriously the bug affects application functionality.

**Priority:** Defines how urgently the bug needs to be fixed.

Example:

| Scenario                        | Severity | Priority     |
| ------------------------------- | -------- | ------------ |
| Payment gateway completely down | Critical | 1 – Critical |
| Application crashes on login    | Critical | 1 – Critical |
| Minor spelling mistake          | Low      | 4 – Low      |
| Logo slightly misaligned        | Low      | 3 – Medium   |

Remember:

- Severity is generally assessed based on technical and business impact.
- Priority is generally decided based on urgency and business requirements.

## **4.3 Bug lifecycle in Azure Boards**

A typical bug lifecycle looks like this:

1. **New**

   QA identifies a defect and creates a Bug work item.
2. **Active**

   The developer starts investigating and fixing the issue.
3. **Resolved**

   The developer completes the fix and marks the bug resolved.
4. **Closed**

   QA validates the fix and closes the bug.

This is a common simplified lifecycle. Actual states depend on the selected Azure DevOps process and customized workflow.

Some teams also use states such as Reopened, Ready for QA, or Testing.

## **4.4 How to create a Bug in Azure Boards**

Practical steps:

1. Log in to your Azure DevOps organization.
2. Open your project.
3. Navigate to **Boards**.
4. Select **Work Items**.
5. Click **New Work Item**.
6. Select **Bug**.
7. Enter the bug title.
8. Add a detailed description.
9. Add reproduction steps.
10. Set priority and severity.
11. Assign the bug to a developer.
12. Select the Area Path.
13. Select the Iteration Path.
14. Save the work item.

Example:

```
Title:
Payment API returning HTTP 500

Description:
Payment API fails when the customer
submits valid payment information.

Steps to Reproduce:
1. Login to the application.
2. Add a product to the cart.
3. Navigate to checkout.
4. Enter payment details.
5. Click Pay.

Expected Result:
Payment should be processed successfully.

Actual Result:
API returns HTTP 500 Internal Server Error.

Priority: 1
Severity: Critical
Assigned To: Backend Developer
State: New
```

## **4.5 How do developers and QA collaborate?**

A typical workflow:

1. QA identifies a defect.
2. QA creates a Bug in Azure Boards.
3. The bug is assigned to a developer.
4. Developer investigates the issue.
5. Developer fixes the code.
6. Developer commits the changes to Azure Repos.
7. Developer links the commit or pull request to the Bug.
8. The fix is deployed to the testing environment.
9. QA performs retesting.
10. QA closes the bug if the issue is resolved.

**Interview question: What happens if a bug is not fixed?**

The developer can leave it active, add investigation comments, reassign it, or move it to a future iteration depending on the team's process.

# **5. Sprint Planning in Azure Boards**

## **5.1 What is a Sprint?**

A Sprint is a fixed time period during which an Agile development team completes a selected set of work items.

A sprint is also called an iteration.

Typical sprint durations are:

- 1 week.
- 2 weeks.
- 3 weeks.
- 4 weeks.

Many software development teams follow a two-week sprint.

Example:

Suppose your team is developing a banking application.

Your team has decided to use two-week sprints.

| Sprint   | Duration               | Goal                |
| -------- | ---------------------- | ------------------- |
| Sprint 1 | 1–14 December          | User login          |
| Sprint 2 | 15–28 December         | Account management  |
| Sprint 3 | 29 December–11 January | Fund transfer       |
| Sprint 4 | 12–25 January          | Transaction history |

The dates are illustrative.

## **5.2 What is Sprint Planning?**

Sprint Planning is a meeting in which the development team decides:

- What work should be completed in the upcoming sprint?
- Which User Stories should be selected?
- How much work can the team complete?
- Who will work on which tasks?
- What is the sprint goal?

The Product Owner prioritizes requirements, while the development team discusses capacity and decides how much work it can realistically take on.

## **5.3 Important Sprint Planning concepts**

**1. Product Backlog**

The Product Backlog contains all identified product requirements, features, improvements, and bugs.

**2. Sprint Backlog**

The Sprint Backlog contains the selected backlog items and associated work for a particular sprint.

**3. Sprint Goal**

A Sprint Goal describes the main objective that the team wants to achieve during that sprint.

Example:

"Complete the user authentication functionality, including login, logout, and password reset."

**4. Capacity**

Capacity represents the amount of work the team members can perform during a sprint.

Example:

Suppose a sprint has 10 working days.

| Team Member     | Available hours per day | Total hours |
| --------------- | ----------------------- | ----------- |
| Developer A     | 6                       | 60          |
| Developer B     | 6                       | 60          |
| QA Engineer     | 5                       | 50          |
| DevOps Engineer | 4                       | 40          |
| **Total**       |                         | **210**     |

The total available capacity is 210 hours.

This is an illustrative calculation. Actual capacity should account for leave, meetings, support work, and other commitments.

**5. Story Points**

Story Points are used to estimate the relative effort, complexity, and uncertainty of User Stories.

Common estimation values:

`1, 2, 3, 5, 8, 13, 21`

Example:

| User Story          | Story Points |
| ------------------- | ------------ |
| Login functionality | 3            |
| Password reset      | 5            |
| Payment integration | 8            |
| Order management    | 13           |

Story Points are not equivalent to hours.

## **5.4 How to plan a Sprint in Azure Boards**

Practical steps:

1. Open Azure DevOps.
2. Select your project.
3. Navigate to **Boards → Sprints**.
4. Select the required team.
5. Select the sprint.
6. Open the Backlog or Planning view.
7. Drag and drop User Stories into the sprint, or assign their Iteration Path.
8. Expand the User Stories.
9. Create individual Tasks.
10. Assign tasks to team members.
11. Set estimates such as Remaining Work.
12. Review team capacity.
13. Finalize the Sprint Goal.

[Agile planning and portfolio management with Azure Boards |                           AZ400-DesigningandImplementingMicrosoftDevOpsSolutions](https://images.openai.com/static-rsc-4/R0awt3ue_AZnFHai6A2Pk79AWgLTuwEUa5pvEScMXaQ7f_UZjYFLBDcE3vIowZCNpnTNAv_fPYC42VdaCyK-iSdo_KOC6IzAY9YlgTGFGrLFc2KIynSs4Sry_qG8BgGSrVo2qlAP-xn3ZPcln2506IJpaN5WMWcS0jF10jqW9LQ?purpose=inline)

[microsoftlearning.github.io](https://microsoftlearning.github.io/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions/Instructions/Labs/AZ400_M01_L01_Agile_Plan_and_Portfolio_Management_with_Azure_Boards.html?utm_source=chatgpt.com)

## **5.5 What happens during a Sprint?**

A typical Agile sprint includes:

| Activity             | Purpose                       |
| -------------------- | ----------------------------- |
| Sprint Planning      | Select sprint work            |
| Daily Stand-up       | Discuss progress and blockers |
| Development          | Implement requirements        |
| Testing              | Validate functionality        |
| Sprint Review        | Demonstrate completed work    |
| Sprint Retrospective | Identify improvements         |

### **Daily Stand-up**

A daily stand-up is a short meeting in which team members typically discuss:

1. What did I complete yesterday?
2. What will I work on today?
3. Are there any blockers?

Example:

"As a DevOps Engineer, yesterday I configured the CI pipeline. Today I will integrate the deployment stage. I am currently blocked because the Kubernetes service connection is not configured."

This is a practical interview example.

## **5.6 What is Velocity?**

Velocity is the amount of work a team completes during a sprint, usually measured in Story Points.

Example:

| Sprint   | Planned Story Points | Completed Story Points |
| -------- | -------------------- | ---------------------- |
| Sprint 1 | 30                   | 25                     |
| Sprint 2 | 30                   | 28                     |
| Sprint 3 | 32                   | 30                     |
| Sprint 4 | 30                   | 27                     |

Average velocity:

\\[ \frac{25+28+30+27}{4}=27.5 \\]

The team's average velocity is 27.5 Story Points per sprint.

Velocity helps teams estimate future sprint capacity. It should not be used as an individual performance metric.

## **5.7 What happens when a task is not completed in a sprint?**

Suppose a team selected 10 User Stories for Sprint 1, but only 8 were completed.

The remaining two stories can be:

- Reprioritized by the Product Owner.
- Moved to the next sprint.
- Split into smaller work items if appropriate.
- Removed if no longer required.

They are not automatically considered completed just because the sprint ends.

# **6. Backlogs in Azure Boards**

## **6.1 What is a Backlog?**

A Backlog is an ordered list of work items that need to be completed by the development team.

It helps the team organize, prioritize, estimate, and plan future work.

A backlog can contain:

- Features.
- User Stories.
- Product Backlog Items.
- Bugs, depending on team settings.
- Other backlog-level requirements.

Example:

Suppose your team is building a banking application.

Your Product Backlog could look like this:

| Priority | Requirement         | Story Points |
| -------- | ------------------- | ------------ |
| 1        | User login          | 3            |
| 2        | Account balance     | 5            |
| 3        | Fund transfer       | 8            |
| 4        | Transaction history | 5            |
| 5        | Download statement  | 3            |
| 6        | Update profile      | 2            |

The Product Owner decides which requirements are most important.

## **6.2 Types of Backlogs**

Azure Boards provides different backlog levels depending on the process.

**1. Portfolio Backlog**

Used for high-level planning and tracking.

It includes:

- Epics.
- Features.

It helps management understand overall product progress.

**2. Requirements Backlog**

Contains the main requirements that the team needs to deliver.

Examples:

- User Stories in the Agile process.
- Product Backlog Items in the Scrum process.
- Issues in the Basic process.

**3. Iteration Backlog / Sprint Backlog**

Contains the requirements selected for a specific sprint.

Example:

```
Sprint 1
  ├── User Login
  ├── Account Balance
  ├── Password Reset
  └── Transaction History
```

## **6.3 Product Backlog vs Sprint Backlog**

| Product Backlog                             | Sprint Backlog                            |
| ------------------------------------------- | ----------------------------------------- |
| Contains all planned product work           | Contains work selected for one sprint     |
| Maintained and prioritized by Product Owner | Managed collaboratively by the Scrum team |
| Can contain future requirements             | Contains current sprint work              |
| Continuously updated                        | Updated as the sprint progresses          |
| Covers the overall product                  | Covers a specific iteration               |

## **6.4 Backlog prioritization**

Prioritization determines which work items should be completed first.

Common prioritization approaches:

**Business Value**

Complete the requirements that provide the highest business value.

**MoSCoW**

| Category    | Meaning                           |
| ----------- | --------------------------------- |
| Must Have   | Essential requirement             |
| Should Have | Important requirement             |
| Could Have  | Useful but optional               |
| Won't Have  | Not planned for the current scope |

**Customer Impact**

Prioritize issues that affect the largest number of customers.

**Risk-Based Prioritization**

Prioritize work that addresses major technical or business risks.

## **6.5 Backlog refinement**

Backlog Refinement, also called Backlog Grooming, is the process of reviewing and improving backlog items.

Activities include:

- Adding missing requirements.
- Splitting large User Stories.
- Updating descriptions.
- Defining acceptance criteria.
- Estimating Story Points.
- Reordering priorities.
- Removing obsolete items.

**Interview answer:**

"Backlog refinement is an ongoing activity where the team reviews upcoming backlog items, clarifies requirements, estimates effort, and prioritizes work so that items are ready for future sprint planning."

## **6.6 How to manage Backlogs in Azure Boards**

1. Open your Azure DevOps project.
2. Navigate to **Boards → Backlogs**.
3. Select the team.
4. Select the backlog level.
5. View available work items.
6. Create new backlog items.
7. Drag and drop to change priority.
8. Expand parent work items.
9. Add child User Stories or Tasks.
10. Assign Iteration Paths when scheduling the work.

[Exclude & Include Work Item Types in Azure DevOps Projects](https://images.openai.com/static-rsc-4/LBa7FDsWqGu09bOzEAv4_qUAWMhfRmjzd9KUSj63k9ThoU4Yai8Djf1-WAoLAu0zEkq9XN1aYgEYA4rfndAvcKLxGwvR8IlGnEciqblC8QTU5pzAI3uRlYVENtjwr9EFyBQ1rap4Y7nzD9RGsGMHQeY4r79YB074uTuOJ3KlhtY?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/healthcareandlifesciencesblog/exclude--include-work-item-types-in-azure-devops-projects/3745723?utm_source=chatgpt.com)

# **7. Queries in Azure Boards**

## **7.1 What is a Query?**

A Query in Azure Boards is used to search, filter, and retrieve work items based on specific conditions.

Queries help developers, testers, project managers, and DevOps Engineers quickly identify relevant work.

For example:

- Find all active bugs.
- Find all tasks assigned to a particular developer.
- Find all high-priority work items.
- Find all incomplete tasks in the current sprint.
- Find all work items related to production deployment.

## **7.2 Types of Queries**

Azure Boards primarily supports two query types.

**1. Flat List of Work Items**

Returns work items in a simple list based on filter conditions.

Example:

Find all active bugs.

Conditions:

```
Work Item Type = Bug
AND
State = Active
```

**2. Work Items and Direct Links**

Returns work items and their direct relationships.

Useful for finding:

- Parent and child relationships.
- Related work items.
- Dependencies.
- Linked bugs and requirements.

There is also a Tree of Work Items query type for displaying hierarchical relationships.

## **7.3 Query operators**

Common operators include:

| Operator | Purpose     |
| -------- | ----------- |
| =        | Exact match |

\|&#x20;

\| Not equal |\
\| Contains | Contains specified text |\
\| Does Not Contain | Excludes specified text |\
\| In | Matches any listed value |\
\| Not In | Excludes listed values |\
\| Under | Matches a hierarchical path and its descendants |\
\| Ever | Matches a value that occurred historically, where supported |

## **7.4 Practical query examples**

**Example 1: Find all active bugs**

```
Work Item Type = Bug
AND
State = Active
```

**Example 2: Find tasks assigned to a developer**

```
Work Item Type = Task
AND
Assigned To = Developer A
```

**Example 3: Find high-priority bugs**

```
Work Item Type = Bug
AND
Priority = 1
```

**Example 4: Find incomplete tasks in the current sprint**

```
Work Item Type = Task
AND
State <> Closed
AND
Iteration Path = Project\Sprint 1
```

Note: Replace the example sprint path with your actual project iteration path. Your team's process may use different terminal states.

**Example 5: Find all work items related to DevOps**

```
Tags Contains DevOps
```

## **7.5 How to create a Query**

1. Open Azure DevOps.
2. Select your project.
3. Navigate to **Boards → Queries**.
4. Select **New Query**.
5. Choose the query type.
6. Add filter conditions.
7. Use AND/OR to combine conditions.
8. Click Run Query.
9. Review the results.
10. Save the query with a meaningful name.

Example query names:

- Active Production Bugs.
- My Assigned Tasks.
- Sprint 1 Pending Work.
- High Priority Defects.
- DevOps Team Work Items.

## **7.6 AND vs OR in Queries**

**AND:** All conditions must match.

Example:

```
Work Item Type = Bug
AND
Priority = 1
```

Returns only bugs having priority 1.

**OR:** At least one condition must match.

Example:

```
Assigned To = Developer A
OR
Assigned To = Developer B
```

Returns work items assigned to either developer.

# **8. Dashboards in Azure Boards**

## **8.1 What is a Dashboard?**

A Dashboard is a visual representation of project information that helps teams monitor progress, workload, bugs, sprint status, and overall project health.

Dashboards display information through configurable widgets.

They help project managers and team members understand project status without manually checking every work item.

## **8.2 Important Dashboard Widgets**

| Widget                  | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| Query Results           | Displays results from a saved query          |
| Query Tile              | Displays a count of matching work items      |
| Sprint Burndown         | Tracks remaining sprint work                 |
| Sprint Capacity         | Displays available team capacity             |
| Velocity                | Displays completed Story Points over sprints |
| Cumulative Flow Diagram | Shows work distribution across states        |
| Chart for Work Items    | Displays work item data visually             |
| Build History           | Shows pipeline build history                 |
| Deployment Status       | Shows deployment-related information         |

Widget availability depends on your project configuration and installed extensions.

## **8.3 Sprint Burndown Chart**

A Sprint Burndown Chart displays how much work remains during a sprint.

Example:

Suppose the team starts a sprint with 100 hours of remaining work.

| Day   | Remaining Work |
| ----- | -------------- |
| Day 1 | 100            |
| Day 2 | 90             |
| Day 3 | 80             |
| Day 4 | 75             |
| Day 5 | 60             |
| Day 6 | 50             |
| Day 7 | 40             |
| Day 8 | 25             |
| Day 9 | 10             |

\| Day 10 | 0 |

Illustrative sprint example. Lower remaining work indicates progress toward completion.

0 hours30 hours60 hours90 hours120 hoursDay 1Day 2Day 3Day 4Day 5Day 6Day 7Day 8Day 9Day 10

The main purpose is to understand whether the team is progressing at a rate that will allow it to complete the sprint goal.

**Important interview question: What is the difference between Burndown and Velocity?**

- Burndown shows the remaining work over time.
- Velocity shows the amount of work completed across sprints.

## **8.4 Cumulative Flow Diagram (CFD)**

A Cumulative Flow Diagram shows the number of work items in different workflow states over time.

Example states:

- New.
- Active.
- Resolved.
- Closed.

It helps identify:

- Bottlenecks.
- Work accumulation.
- Workflow delays.
- Whether work is flowing smoothly.

Suppose many tasks are stuck in Active for several days. This may indicate that developers are working on too many items simultaneously or are facing technical blockers.

## **8.5 How to create a Dashboard**

1. Open your Azure DevOps project.
2. Navigate to Overview → Dashboards.
3. Select New Dashboard.
4. Enter a dashboard name.
5. Select the dashboard type and team scope as appropriate.
6. Add required widgets.
7. Configure widget settings.
8. Save the dashboard.

   [Effectieve dashboards ontwerpen - Azure DevOps | Microsoft Learn](https://images.openai.com/static-rsc-4/nXk7-a3NjSpv1l_qaXZsYMeQ-WZ3yMeEpc3nsXyOVEBlJiqlB7InBap14VbYNvqw1417JlGSWBN5zI4btdklzUBm99HXUjPnjqlyObvHn-R3opRw21F3MmIWyYFB0A8I8drLOfE-DZp-XXcDQ9NcBvRFUvdrpCh42btB6poH0Y4?purpose=inline)

   [learn.microsoft.com](https://learn.microsoft.com/nl-nl/azure/devops/report/dashboards/dashboard-focus?view=azure-devops\&utm_source=chatgpt.com)

## **8.6 Real-world DevOps Dashboard example**

As a DevOps Engineer, you might create a dashboard showing:

| Widget            | What you monitor              |
| ----------------- | ----------------------------- |
| Active Bugs       | Current unresolved defects    |
| My Work Items     | Tasks assigned to you         |
| Sprint Burndown   | Remaining sprint work         |
| Query Results     | Pending DevOps tasks          |
| Build History     | Pipeline build status         |
| Deployment Status | Application deployment status |

This provides a quick view of the development and delivery workflow.

# **9. Boards and Workflow Management**

## **9.1 What is a Board in Azure Boards?**

A Board is a visual tool used to manage and track work items through different stages of a workflow.

It follows the Kanban methodology.

A typical Kanban board contains columns such as:

- New.
- Approved.
- Committed.
- Active.
- Resolved.
- Closed.

Each work item is represented as a card.

Team members move cards between columns as work progresses.

## **9.2 Example of a Kanban Board**

**Sample Azure Boards Kanban workflow**

**To Do**

3 items

\#101

Create login API

\#102

Configure database

**Doing**

2 items

\#103

Configure CI pipeline

\#104

Build Docker image

**Done**

1 item

\#105

Create Git repository

Illustrative Kanban board. Cards are examples, not live work items.

## **9.3 What is Kanban?**

Kanban is an Agile methodology that focuses on visualizing work, limiting work in progress, and improving workflow efficiency.

Its main principles are:

1. Visualize the workflow.
2. Limit Work in Progress (WIP).
3. Manage work flow.
4. Make workflow policies explicit.
5. Continuously improve the process.

## **9.4 What is Work in Progress (WIP)?**

WIP represents the number of work items currently being worked on but not yet completed.

Example:

Suppose the development team has a WIP limit of 3 for the Active column.

This means the team should not have more than three items actively being worked on in that column.

Why is WIP important?

- Prevents excessive multitasking.
- Helps identify bottlenecks.
- Improves delivery efficiency.
- Encourages teams to finish existing work before starting new work.

## **9.5 Board vs Backlog vs Sprint**

| Feature       | Board                    | Backlog                | Sprint                   |
| ------------- | ------------------------ | ---------------------- | ------------------------ |
| Main purpose  | Visual workflow tracking | Requirement management | Time-bound work planning |
| View          | Kanban columns           | Ordered list           | Sprint taskboard         |
| Focus         | Work status              | Work prioritization    | Sprint execution         |
| Used for      | Daily tracking           | Planning future work   | Completing selected work |
| Typical users | Entire team              | Product Owner and team | Scrum team               |

## **9.6 What is Workflow Management?**

Workflow Management is the process of defining and controlling how work items move from one state to another.

For example:

```
New
  |
  v
Approved
  |
  v
Active
  |
  v
Resolved
  |
  v
Closed
```

The exact workflow depends on the work item type and selected process template.

### **Work Item States**

| State    | Meaning                                |
| -------- | -------------------------------------- |
| New      | Work item has been created             |
| Approved | Work is approved for implementation    |
| Active   | Work is in progress                    |
| Resolved | Work has been implemented or addressed |
| Closed   | Work is completed                      |
| Removed  | Work is no longer required             |

Not all these states are available in every process.

## **9.7 What is a Process Template?**

A Process Template defines how work is organized and tracked in Azure Boards.

Azure DevOps offers four built-in process models:

| Process | Work item terminology                      | Suitable for              |
| ------- | ------------------------------------------ | ------------------------- |
| Basic   | Issues, Tasks, Epics                       | Simple work tracking      |
| Agile   | User Stories, Features, Epics              | Agile teams               |
| Scrum   | Product Backlog Items, Tasks, Epics        | Scrum teams               |
| CMMI    | Requirements, Tasks, Bugs, Change Requests | Formal process management |

### **Agile vs Scrum vs Basic**

**Basic Process**

- Simple project tracking.
- Uses Issues to track work.
- Suitable for smaller teams.

**Agile Process**

- Uses User Stories.
- Supports Features and Epics.
- Suitable for teams following Agile methodologies.

**Scrum Process**

- Uses Product Backlog Items.
- Supports Sprints.
- Supports Scrum-specific planning concepts.

**CMMI Process**

- Suitable for organizations requiring formal project management.
- Provides additional work item types for change requests, requirements, and risks.

**Interview point:** The process template is generally selected when creating a project. Azure DevOps also supports customizing inherited processes, subject to the platform's customization rules.

## **9.8 How to customize a Board**

You can customize a Board by:

- Adding new columns.
- Renaming columns.
- Configuring WIP limits.
- Defining card fields.
- Adding swimlanes.
- Configuring card styles.
- Setting up work item rules through process customization.

Example:

A DevOps team might use:

```
Backlog
   |
Ready for Development
   |
In Progress
   |
Code Review
   |
Testing
   |
Ready for Deployment
   |
Done
```

This helps track DevOps activities from initial planning through deployment.

# **10. Important Additional Azure Boards Concepts**

These concepts are useful for advanced interviews.

## **10.1 Area Path vs Iteration Path**

One of the most frequently asked questions.

**Area Path**

Used to organize work according to teams, products, or functional areas.

Example:

```
Banking Application
 ├── Frontend
 ├── Backend
 ├── Database
 └── DevOps
```

**Iteration Path**

Used to organize work according to sprint or time period.

Example:

```
Banking Application
 ├── Sprint 1
 ├── Sprint 2
 ├── Sprint 3
 └── Sprint 4
```

| Area Path                            | Iteration Path                      |
| ------------------------------------ | ----------------------------------- |
| Represents where the work belongs    | Represents when the work is planned |
| Used for team/component organization | Used for sprint organization        |
| Defines work ownership or scope      | Defines scheduling                  |
| Can have hierarchical structure      | Can have hierarchical structure     |

Remember:

**Area Path = Where does the work belong?**

**Iteration Path = When should the work be completed?**

## **10.2 Parent and Child Relationships**

Azure Boards allows you to establish relationships between work items.

Example:

```
Epic
  |
  └── Feature
       |
       └── User Story
            |
            ├── Task
            ├── Task
            └── Task
```

These relationships help teams understand dependencies and work breakdown.

## **10.3 Linking Work Items to Code**

Azure Boards integrates with Azure Repos.

You can link work items to:

- Git commits.
- Pull requests.
- Branches.
- Builds.
- Releases or deployments, depending on pipeline integration.

Example:

Suppose you have Bug ID 125.

A developer fixes the bug and creates a commit with a reference to that work item.

```
git commit -m "Fix payment API error AB#125"
```

The `AB#125` reference can link the commit to Azure Boards work item 125 when the Azure Repos integration and linking configuration support it.

This gives traceability between requirements, code changes, and delivery.

## **10.4 What are Tags?**

Tags are keywords used to categorize work items.

Examples:

```
AWS
DevOps
Kubernetes
Production
Critical
Security
Automation
```

Tags help users quickly filter and identify related work items.

## **10.5 What are Swimlanes?**

Swimlanes are horizontal sections on a Kanban board used to group work items by category.

For example:

- Expedite.
- Business as Usual.
- Technical Debt.
- Production Support.

A DevOps team might create a Production Support swimlane to separate urgent incidents from regular development activities.

## **10.6 What is a Shared Query?**

A Shared Query is a saved query that can be accessed by other authorized team members.

Example:

```
Shared Queries
  ├── Active Production Bugs
  ├── Pending DevOps Tasks
  ├── Current Sprint Work
  └── High Priority Issues
```

Private queries are accessible to their creator, while shared queries can be made available to other project members according to permissions.

# **11. Real-World Azure Boards Scenario for a DevOps Engineer**

Let's consider an actual DevOps project scenario.

Your organization is migrating an application from a traditional deployment process to a Kubernetes-based CI/CD platform.

The team uses Azure Boards to manage the migration.

## **11.1 Creating the project hierarchy**

| Level      | Example                                       |
| ---------- | --------------------------------------------- |
| Epic       | Application CI/CD Modernization               |
| Feature    | Kubernetes Deployment Automation              |
| User Story | Automate application deployment to Kubernetes |
| Task 1     | Create Dockerfile                             |
| Task 2     | Configure CI pipeline                         |
| Task 3     | Push image to container registry              |
| Task 4     | Create Kubernetes manifests                   |
| Task 5     | Configure deployment pipeline                 |
| Task 6     | Validate application deployment               |

## **11.2 Assigning responsibilities**

| Team Member     | Responsibility             |
| --------------- | -------------------------- |
| Developer       | Application changes        |
| DevOps Engineer | CI/CD pipeline             |
| Cloud Engineer  | Infrastructure             |
| QA Engineer     | Application testing        |
| Scrum Master    | Sprint coordination        |
| Product Owner   | Requirement prioritization |

## **11.3 Sprint execution**

Suppose the team plans a two-week sprint.

Sprint Goal:

"Automate the CI pipeline and deploy the application to the development Kubernetes environment."

The team selects the required User Stories and creates Tasks.

Each team member updates their assigned work items daily.

Example:

- New → Active when work starts.
- Active → Resolved when implementation is complete.
- Resolved → Closed after required validation.

## **11.4 Tracking bugs**

During deployment, QA identifies a problem:

`Application pod enters CrashLoopBackOff after deployment.`

A Bug is created with:

- Title: Kubernetes pod entering CrashLoopBackOff.
- Priority: 1.
- Assigned To: DevOps Engineer.
- Description: Pod restarts repeatedly after deployment.
- Tags: Kubernetes, Deployment.
- State: New.

The DevOps Engineer investigates:

```
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

After resolving the issue, the work item is updated and QA validates the deployment.

## **11.5 Monitoring the project**

The team uses an Azure Boards Dashboard to track:

- Sprint Burndown.
- Active Bugs.
- Completed Tasks.
- Pending Work Items.
- Velocity.
- Build and Deployment Status.

This is how Azure Boards supports the complete project management workflow.

# **12. Important Azure Boards Interview Questions and Answers**

These are important questions to prepare for Azure DevOps Engineer interviews.

## **Basic-level questions**

**Q1. What is Azure Boards?**

Azure Boards is a work management service in Azure DevOps used to plan, track, and manage development activities. It provides work items, backlogs, Kanban boards, sprint planning, queries, and dashboards.

**Q2. What is a Work Item?**

A Work Item is an individual record used to track a requirement, feature, task, bug, or other project activity.

**Q3. What is the difference between an Epic and a Feature?**

An Epic represents a large business objective, whereas a Feature represents a specific functionality within that objective.

**Q4. What is a User Story?**

A User Story describes a requirement from the end user's perspective. It generally follows the format:

"As a user, I want a particular functionality so that I can achieve a business objective."

**Q5. What is a Task?**

A Task is an individual activity created to complete a User Story or other requirement. It can be assigned to a team member and tracked using Remaining Work.

**Q6. What is a Bug in Azure Boards?**

A Bug is a work item used to track defects identified during development, testing, or production.

**Q7. What is a Backlog?**

A Backlog is a prioritized list of work items that a development team plans to complete.

**Q8. What is a Sprint?**

A Sprint is a fixed time period during which an Agile team works toward completing selected backlog items.

**Q9. What is a Kanban Board?**

A Kanban Board visually represents work items across different workflow stages, such as To Do, In Progress, and Done.

**Q10. What is a Query?**

A Query is used to filter and retrieve work items based on conditions such as work item type, state, priority, assigned user, and iteration.

## **Intermediate-level questions**

**Q11. What is the difference between a Product Backlog and a Sprint Backlog?**

The Product Backlog contains all prioritized product requirements, whereas the Sprint Backlog contains the work selected for a particular sprint.

**Q12. What is the difference between Area Path and Iteration Path?**

Area Path organizes work according to teams or functional areas. Iteration Path organizes work according to sprints or time periods.

**Q13. What is the difference between Story Points and Remaining Work?**

Story Points estimate the relative size, complexity, and uncertainty of a User Story.

Remaining Work estimates the amount of work still required to complete a Task, often measured in hours.

**Q14. What is Sprint Velocity?**

Velocity measures the amount of work completed by a team during a sprint, generally using Story Points.

**Q15. What is a Sprint Burndown Chart?**

A Sprint Burndown Chart displays the remaining work during a sprint and helps determine whether the team is progressing toward its sprint goal.

**Q16. What is a Cumulative Flow Diagram?**

A Cumulative Flow Diagram displays how work items are distributed across workflow states over time. It helps identify bottlenecks.

**Q17. What is Backlog Refinement?**

Backlog Refinement is an ongoing process of reviewing, clarifying, estimating, and prioritizing backlog items before sprint planning.

**Q18. What is a WIP Limit?**

A Work in Progress limit restricts the number of work items that can be in a particular workflow stage simultaneously.

**Q19. Can we assign multiple people to one Task?**

The standard Assigned To field represents one assigned identity. Teams can use additional fields, separate tasks, or other tracking approaches when multiple people need to collaborate.

**Q20. Can we move an incomplete User Story to another sprint?**

Yes. The team can change its Iteration Path and move the incomplete work into a future sprint after reviewing priorities and capacity.

## **Advanced-level questions**

**Q21. Can we customize Azure Boards workflows?**

Yes. Azure Boards supports process customization, including adding custom work item types, fields, states, and workflow rules, depending on the process model and permissions.

**Q22. Can we integrate Azure Boards with Azure Repos?**

Yes. Azure Boards integrates with Azure Repos to connect work items with branches, commits, and pull requests.

**Q23. Can we integrate Azure Boards with Azure Pipelines?**

Yes. Azure Boards integrates with Azure Pipelines to provide traceability between work items and builds or deployments.

**Q24. What happens when a developer creates a commit referencing a Work Item ID?**

Azure DevOps can automatically link the commit to the corresponding work item when the repository integration and reference format support it.

**Q25. Can we create a dashboard using Queries?**

Yes. You can create a saved query and use Query Results or Query Tile widgets to display the matching work items or their count on a dashboard.

**Q26. What is the difference between a Board and a Taskboard?**

- Board: Primarily visualizes work through Kanban workflow columns.
- Taskboard: Used to track Tasks associated with work items during a sprint.

**Q27. What is the difference between Agile and Scrum processes?**

Agile uses User Stories to represent requirements, whereas Scrum uses Product Backlog Items. Scrum also includes process-specific workflow states and terminology.

**Q28. Can we track bugs in a backlog?**

Yes. Azure Boards allows teams to configure whether bugs appear alongside requirements on the product backlog and board, are tracked with tasks, or are excluded from those views.

**Q29. What is a Parent-Child relationship?**

A Parent-Child relationship connects higher-level work items to smaller work items.

Example:

```
Epic
  └── Feature
       └── User Story
            └── Task
```

**Q30. What is the purpose of Delivery Plans?**

Delivery Plans provide a calendar-based view of work planned across multiple teams and iterations. They help visualize schedules, dependencies, and delivery progress.

# **13. Practical Scenario-Based Interview Questions**

These questions are particularly important for someone applying for a DevOps Engineer position.

**Q1. Your team has 20 User Stories, but only 8 can be completed in the upcoming sprint. How will you select them?**

Answer:

First, I will review the Product Backlog and discuss priorities with the Product Owner. Then I will consider business value, dependencies, team capacity, complexity, and previous sprint velocity. Based on these factors, the team will select the appropriate User Stories for the Sprint Backlog.

**Q2. A developer has completed a task, but QA has identified a bug. How will you manage it?**

Answer:

I will ask the QA Engineer to create a Bug work item with detailed reproduction steps, expected results, actual results, and priority. The bug will be assigned to the responsible developer. After fixing it, the developer will update the work item, and QA will retest the functionality before closing the bug.

**Q3. Your team has many tasks in the Active state. What will you do?**

Answer:

I will review the Kanban Board and identify why tasks are accumulating in the Active state. I will check for technical blockers, dependencies, resource availability, and excessive work in progress. If necessary, the team can introduce WIP limits and prioritize completing existing work.

**Q4. How will you track your daily activities as a DevOps Engineer using Azure Boards?**

Answer:

I will create or work on assigned Tasks under the relevant User Stories. I will update the task state, Remaining Work, comments, and blockers regularly. I will also link relevant commits and pull requests to the work items so that the team has complete traceability.

**Q5. Suppose your CI/CD pipeline fails. How will you track the issue?**

Answer:

I will investigate the pipeline failure and identify whether it is related to source code, build configuration, credentials, infrastructure, or deployment.

If it represents a defect, I will create a Bug work item or update an existing one. I will assign it to the responsible engineer, set its priority, track the fix, and update the work item after successful validation.

**Q6. What will you do if a production issue occurs during an ongoing sprint?**

Answer:

I will create a high-priority production Bug or incident work item, depending on the team's process. I will coordinate with the responsible engineers, investigate the issue, and prioritize remediation based on business impact. If the team needs to take on additional work, the sprint scope should be reviewed with the Product Owner.

**Q7. How do you monitor sprint progress?**

Answer:

I use the Sprint Taskboard, Sprint Burndown Chart, work item states, and team capacity. These help me understand completed work, remaining work, and possible blockers.

**Q8. How do you manage work across multiple teams?**

Answer:

I use Area Paths to organize work by team or component, Iteration Paths to organize work by sprint, and Delivery Plans to visualize planned work across teams. Parent-child relationships help maintain visibility into larger deliverables.

# **14. Important Azure Boards Practical Commands and Navigation**

Azure Boards is primarily GUI-based, unlike Azure Repos, where you frequently use Git commands.

Remember these navigation paths:

| Activity             | Navigation                                            |
| -------------------- | ----------------------------------------------------- |
| View Work Items      | Boards → Work Items                                   |
| Create User Story    | Boards → Work Items → New Work Item                   |
| View Kanban Board    | Boards → Boards                                       |
| View Backlog         | Boards → Backlogs                                     |
| Sprint Planning      | Boards → Sprints                                      |
| Create Query         | Boards → Queries                                      |
| View Dashboard       | Overview → Dashboards                                 |
| Configure Team       | Project Settings → Teams                              |
| Check Process        | Organization Settings → Process                       |
| Configure Iterations | Project Settings → Project Configuration → Iterations |

The exact menu labels can vary slightly depending on the Azure DevOps interface and permissions.

# **15. Quick Revision – Important Concepts**

Use this table for last-minute interview preparation.

| Topic           | Remember this                      |
| --------------- | ---------------------------------- |
| Azure Boards    | Work management and tracking       |
| Work Item       | Individual unit of work            |
| Epic            | Large business objective           |
| Feature         | Major functionality                |
| User Story      | User requirement                   |
| PBI             | Scrum requirement                  |
| Task            | Technical activity                 |
| Bug             | Software defect                    |
| Backlog         | Prioritized list of work           |
| Sprint          | Fixed development period           |
| Sprint Planning | Selecting work for a sprint        |
| Story Points    | Relative effort estimation         |
| Remaining Work  | Estimated work still pending       |
| Velocity        | Work completed per sprint          |
| Burndown        | Remaining work over time           |
| CFD             | Work distribution across states    |
| Query           | Filter and retrieve work items     |
| Dashboard       | Visual project monitoring          |
| Board           | Kanban workflow visualization      |
| Taskboard       | Sprint task tracking               |
| WIP             | Work currently in progress         |
| Area Path       | Team or functional organization    |
| Iteration Path  | Sprint or time-period organization |
| Swimlane        | Groups cards on a board            |
| Delivery Plans  | Cross-team delivery schedule       |

# **16. Official Microsoft Documentation**

For interview preparation and hands-on learning, refer to these Microsoft resources.

1. [What is Azure Boards?](https://learn.microsoft.com/en-us/azure/devops/boards/get-started/what-is-azure-boards?tabs=basic-process\&view=azure-devops\&utm_source=chatgpt.com) – Introduction and features.
2. [Work Items and Work Item Types](https://learn.microsoft.com/en-us/azure/devops/boards/work-items/about-work-items?tabs=agile-process\&view=azure-devops\&utm_source=chatgpt.com) – Work item hierarchy and types.
3. [Use Backlogs to Manage Projects](https://learn.microsoft.com/en-us/azure/devops/boards/backlogs/backlogs-overview?utm_source=chatgpt.com) – Product and portfolio backlogs.
4. [Azure Boards Process Templates](https://learn.microsoft.com/azure/devops/boards/work-items/guidance/choose-process?utm_source=chatgpt.com) – Agile, Scrum, Basic, and CMMI.
5. [Scrum Workflow and Work Item Management](https://learn.microsoft.com/en-us/azure/devops/boards/work-items/guidance/scrum-process-workflow?utm_source=chatgpt.com) – Sprint tasks and Scrum workflow.
6. [Azure Boards Frequently Asked Questions](https://learn.microsoft.com/en-us/azure/devops/boards/faqs?utm_source=chatgpt.com) – Common practical questions.

# **17. Recommended Hands-on Practice**

Theory alone is not enough for a DevOps interview. Practice the following in an Azure DevOps organization.

**Azure Boards practical checklist**

0/10 completed

**1. Create an Azure DevOps organization and project**

Explore the Azure Boards interface and project settings.

**2. Create an Epic and Features**

Create an E-commerce Application Epic with multiple Features.

**3. Create User Stories and Tasks**

Add acceptance criteria and break stories into technical tasks.

**4. Create and track Bugs**

Create a bug, assign it, and move it through its workflow.

**5. Create a Product Backlog**

Add requirements, prioritize them, and establish parent-child relationships.

**6. Configure a Sprint**

Create a two-week sprint, assign stories, and configure team capacity.

**7. Work with Kanban Boards**

Move work items between columns and explore WIP limits.

**8. Create Queries**

Find active bugs, assigned tasks, and pending sprint work.

**9. Create a Dashboard**

Add Query Results, Sprint Burndown, and Velocity widgets.

**10. Integrate Azure Boards with Azure Repos**

Link a work item with a Git branch, commit, and pull request.

Reset checklist

**My recommendation for your DevOps interview preparation:** Give special attention to Work Items, Epic-to-Task hierarchy, Sprint Planning, Backlogs, Queries, Area Path vs Iteration Path, and Azure Boards integration with Azure Repos and Pipelines. These concepts help you explain how a DevOps team manages its actual day-to-day activities.

The most effective next step is to prepare **Azure Boards scenario-based interview questions with practical answers**, especially from a DevOps Engineer's perspective.
