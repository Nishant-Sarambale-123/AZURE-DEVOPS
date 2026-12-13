Monitoring and Troubleshooting – Azure DevOps Interview Notes

Important Interview Topic
 Azure DevOps / AWS DevOps / Cloud DevOps

Monitoring and troubleshooting are essential responsibilities of a DevOps Engineer.

We need to monitor CI/CD pipelines, identify build and deployment failures, analyze application logs, monitor infrastructure health, configure alerts, and resolve production issues.

The following notes cover all the topics in detail, including practical examples, YAML configurations, troubleshooting commands, real-world scenarios, and interview questions.

1. Pipeline Logs
1.1 What are Pipeline Logs?
Pipeline logs are records generated during the execution of an Azure DevOps pipeline.

Whenever a pipeline runs, Azure DevOps records information about each stage, job, task, and command executed.

These logs help DevOps engineers understand:
- Whether the pipeline executed successfully.
- Which stage or task failed.
- What error occurred during execution.
- Whether the build or deployment process completed.
- How much time each task consumed.
- Whether there were permission, authentication, or configuration issues.
Example:

Consider a CI/CD pipeline:
Developer Pushes Code
        |
        v
   Azure Pipeline
        |
        v
  Source Checkout
        |
        v
   Maven Build
        |
        v
  SonarQube Scan
        |
        v
   Docker Build
        |
        v
 Push Image to ACR
        |
        v
   Deploy to AKS


Azure DevOps generates logs for every task.

If Maven build fails, we can open the Maven task logs and identify the exact error.
1.2 Types of Pipeline Logs
Azure DevOps provides different levels of execution information.
Log Type	Description
Pipeline logs	Overall pipeline execution information
Stage logs	Information about individual stages
Job logs	Information about jobs executed by agents
Task logs	Detailed output from individual tasks
Diagnostic logs	Detailed troubleshooting information
Test logs	Unit and integration test execution results

A. Pipeline Logs
These provide an overall view of pipeline execution.

Example:
Pipeline: Java-CI-CD

Stage 1: Build     - Succeeded
Stage 2: Test      - Succeeded
Stage 3: Docker    - Failed
Stage 4: Deploy    - Skipped


B. Task Logs
Task logs provide detailed output for individual tasks.

Example:

Task: Maven Build
[INFO] Scanning for projects...
[INFO] Building Spring Boot Application
[INFO] Compiling source code

[ERROR] Compilation failure
[ERROR] Cannot find symbol: UserService

BUILD FAILURE


This tells us that the failure happened during Java compilation.
C. Diagnostic Logs
Diagnostic logs provide additional information about pipeline execution.

They are useful when normal pipeline logs do not provide enough information.

How to enable diagnostic logging:
1. Open the Azure DevOps pipeline.
2. Select Edit.
3. Select Variables.
4. Add the following variable:
system.debug: true


5. Run the pipeline again.

This enables more detailed logs for supported pipeline tasks and agent operations.

Important interview point: Diagnostic logging can expose additional operational details, so avoid sharing diagnostic logs publicly without checking for secrets and sensitive information.
1.3 How to Access Pipeline Logs
Steps:
1. Open Azure DevOps.
2. Navigate to your organization.
3. Open the required project.
4. Select Pipelines.
5. Select Pipelines again.
6. Open the required pipeline.
7. Select a pipeline run.
8. Select the failed stage or job.
9. Open the failed task.
10. Review the logs.
1.4 Useful Azure DevOps Logging Commands
Azure Pipelines supports special logging commands that allow scripts to communicate with the pipeline agent.

Example:
steps:
- script: |
    echo "Starting application build"
    echo "##vso[task.logissue type=warning]This is a warning"
    echo "##vso[task.logissue type=error]Build validation failed"
  displayName: 'Logging Example'


Important logging commands:
Command	Purpose
task.logissue	Create warning or error
task.setvariable	Set pipeline variable
task.complete	Complete a task
build.updatebuildnumber	Update build number
task.uploadfile	Upload a file as a log artifact
artifact.upload	Upload an artifact

Example of setting a variable:
steps:
- script: |
    echo "##vso[task.setvariable variable=environment]dev"


The variable can be accessed in subsequent steps:
steps:
- script: |
    echo "Environment: $(environment)"


1.5 Publishing Test Results and Logs
Suppose we execute Maven unit tests.

We can publish test results using the PublishTestResults task.
steps:
- task: Maven@4
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean test'

- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    failTaskOnFailedTests: true


This makes test execution results available in the Azure DevOps pipeline summary.

Interview question: Why are pipeline logs important?

Answer:

Pipeline logs help identify the exact stage, job, or task responsible for a failure. They provide error messages, execution details, warnings, and debugging information. We use them to troubleshoot build failures, deployment failures, authentication issues, and infrastructure-related problems.

2. Failed Pipeline Troubleshooting
2.1 What is Pipeline Troubleshooting?
Pipeline troubleshooting is the process of identifying, analyzing, and resolving problems that prevent an Azure DevOps pipeline from completing successfully.

A pipeline can fail due to:
- Source code errors.
- Incorrect YAML syntax.
- Missing dependencies.
- Agent issues.
- Authentication failures.
- Service connection problems.
- Permission issues.
- Network connectivity problems.
- Docker build errors.
- Deployment configuration issues.
2.2 Common Pipeline Failures
Failure	Possible Reason	Solution
Pipeline not triggered	Incorrect trigger configuration	Check YAML triggers
Checkout failure	Repository permissions	Verify repository access
Agent unavailable	No available agent	Check agent pool
YAML validation error	Incorrect YAML syntax	Validate indentation and syntax
Authentication failure	Expired credentials	Update service connection
Dependency failure	Missing Maven/npm package	Verify dependencies
Docker build failure	Invalid Dockerfile	Validate Dockerfile
ACR push failure	Missing permissions	Verify registry access
Deployment failure	Incorrect Kubernetes manifest	Validate YAML manifests
Timeout	Long-running operation	Investigate task duration and timeout settings

2.3 Step-by-Step Troubleshooting Approach
As a DevOps engineer, I generally follow this process.

Step 1: Identify the failed pipeline

Navigate to:
Azure DevOps
     |
     v
  Pipelines
     |
     v
 Pipeline Runs
     |
     v
 Select Failed Run


Step 2: Identify the failed stage

Example:
Build Stage    - Success
Test Stage     - Success
Docker Stage   - Failed
Deploy Stage   - Skipped


Step 3: Open the failed job and task

Identify the exact task responsible for the failure.

Step 4: Analyze the error message

Example:
ERROR: unauthorized: authentication required


This indicates an authentication problem.

Step 5: Check configurations

Depending on the error, check:
- Pipeline YAML.
- Service connections.
- Agent pool.
- Environment variables.
- Variable groups.
- Permissions.
- Secrets.
- Network connectivity.
Step 6: Implement the fix

For example, update the service connection credentials or correct the YAML configuration.

Step 7: Rerun the pipeline

Run the pipeline again and verify that all stages complete successfully.

Step 8: Document the issue

Record the root cause, resolution, and preventive action.
2.4 Troubleshooting Pipeline Agent Issues
Azure DevOps supports two types of agents:
1. Microsoft-hosted agents.
2. Self-hosted agents.
If a pipeline is stuck in the queued state, check the agent pool.

Example YAML:
pool:
  vmImage: 'ubuntu-latest'


This uses a Microsoft-hosted Ubuntu agent.

For a self-hosted agent:
pool:
  name: 'MySelfHostedPool'


Common agent problems:
- Agent is offline.
- Agent service has stopped.
- Agent does not have required software.
- Agent does not have sufficient disk space.
- Agent cannot access the internet.
- Agent does not have the required permissions.
For a self-hosted Linux agent, check the agent service:
sudo systemctl status vsts.agent.service


The actual service name depends on the agent installation.

Check disk space:
df -h


Check memory:
free -m


Check CPU and processes:
top


2.5 Troubleshooting Service Connection Issues
A service connection allows Azure DevOps to authenticate with external services such as:
- Azure subscriptions.
- Azure Container Registry.
- Kubernetes clusters.
- Docker registries.
- GitHub.
Example:

A pipeline needs to push a Docker image to Azure Container Registry.

If the service connection is invalid, the pipeline may fail with:
Unauthorized: authentication required


Troubleshooting:
1. Open Project Settings.
2. Navigate to Service Connections.
3. Select the required service connection.
4. Verify its authentication configuration.
5. Check whether credentials or federated identity configuration are valid.
6. Verify the service principal has the required Azure RBAC permissions.
7. Check whether the pipeline is authorized to use the connection.
Important: For Azure resources, prefer workload identity federation or managed identity where supported rather than long-lived client secrets.

3. Build Failures
3.1 What is a Build Failure?
A build failure occurs when the CI process cannot successfully compile, package, validate, or create the application artifact.

For example, consider a Java Spring Boot application.

Build process:
Developer Pushes Code
        |
        v
    Azure Repos
        |
        v
   Azure Pipeline
        |
        v
      Maven
        |
        v
 Compile Java Code
        |
        v
    Run Tests
        |
        v
 Generate JAR File


If any required step fails, the build may fail.
3.2 Common Reasons for Build Failures
A. Compilation Errors
Example:
[ERROR] cannot find symbol
symbol: class UserService


Possible reasons:
- Missing Java class.
- Incorrect package name.
- Incorrect import statement.
- Method name mismatch.
- Incorrect Java version.
Solution:

Check source code and fix compilation errors.
B. Dependency Errors
Example:
Could not resolve dependencies
Could not find artifact


Possible reasons:
- Incorrect dependency version.
- Maven repository unavailable.
- Internet connectivity issue.
- Missing package in repository.
Solution:

Check pom.xml.

Example:
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.3.0</version>
</dependency>


Verify that the dependency version exists and that the configured repositories are accessible.
C. Unit Test Failures
Example:
Tests run: 100
Failures: 5
Errors: 0

BUILD FAILURE


Possible reasons:
- Incorrect application logic.
- Failed assertions.
- Missing test configuration.
- Database connectivity problems.
- Environment-specific issues.
Solution:

Check test reports and identify the failed test cases.
D. SonarQube Quality Gate Failure
SonarQube analyzes source code for:
- Bugs.
- Vulnerabilities.
- Code smells.
- Security hotspots.
- Code coverage.
Example:
Quality Gate: FAILED

New Bugs: 2
New Vulnerabilities: 1
Coverage: 45%


If the pipeline is configured to fail when the quality gate fails, the build will stop.

Solution:

Review SonarQube findings and fix the issues according to project quality requirements.
E. Docker Build Failure
Example:
ERROR: failed to solve: failed to read Dockerfile


Possible reasons:
- Dockerfile missing.
- Incorrect Dockerfile path.
- Invalid Docker instructions.
- Missing build context.
- Base image unavailable.
Solution:

Check the Dockerfile and build context.

Example Dockerfile:
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]


3.3 Example Azure Pipeline for Build Troubleshooting
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: Maven@4
  displayName: Maven Build
  inputs:
    mavenPomFile: pom.xml
    goals: clean package
    publishJUnitResults: true
    testResultsFiles: '**/surefire-reports/TEST-*.xml'

- task: PublishBuildArtifacts@1
  displayName: Publish Build Artifact
  inputs:
    PathtoPublish: 'target'
    ArtifactName: 'application'


This pipeline:
1. Triggers when code is pushed to the main branch.
2. Uses an Ubuntu build agent.
3. Executes Maven clean package.
4. Runs the configured tests.
5. Publishes the generated build files.
3.4 How to Troubleshoot Maven Build Failures
Useful commands:
Command	Purpose
mvn clean	Removes previous build output
mvn compile	Compiles the source code
mvn test	Executes unit tests
mvn package	Packages the application
mvn clean install	Builds and installs the artifact into the local Maven repository
mvn clean package -X	Enables detailed Maven debugging output

Interview question: How do you troubleshoot a failed build?

Answer:

First, I open the pipeline execution logs and identify the failed task. Then I check whether the issue is related to compilation, dependencies, unit tests, code quality, or Docker image creation. I reproduce the issue locally if required, fix the root cause, validate the changes, and rerun the pipeline.

4. Deployment Failures
4.1 What is a Deployment Failure?
A deployment failure occurs when an application cannot be successfully deployed to the target environment.

Target environments may include:
- Azure Virtual Machines.
- Azure App Services.
- Azure Kubernetes Service (AKS).
- Azure Container Apps.
- On-premises servers.
Example deployment architecture:
     Azure Repos
     Source Code
          |
          v
    Azure Pipelines
     Build and Test
          |
          v
 Azure Container Registry
      Stores Images
          |
          v
 Azure Kubernetes Service
    Application Deployment
          |
          v
    Application Running


4.2 Common Deployment Failures
Error	Possible Reason
ImagePullBackOff	Kubernetes cannot pull container image
CrashLoopBackOff	Application container repeatedly crashes
ErrImagePull	Image does not exist or authentication fails
CreateContainerConfigError	Missing configuration or secret
Pending Pod	Insufficient resources or scheduling problem
Deployment timeout	Application does not become ready
Unauthorized	Insufficient permissions
Connection refused	Application or service is not listening
Health check failure	Readiness or liveness probe failing

4.3 Troubleshooting AKS Deployment Failures
Suppose we deploy a Java application to AKS and the pod enters CrashLoopBackOff.

Step 1: Check pods
kubectl get pods


Example:
NAME                  READY   STATUS
java-app-7d8f9c       0/1     CrashLoopBackOff


Step 2: Check pod details
kubectl describe pod java-app-7d8f9c


Step 3: Check application logs
kubectl logs java-app-7d8f9c


Step 4: Check logs from the previous crashed container
kubectl logs java-app-7d8f9c --previous


Step 5: Check deployment
kubectl get deployment


Step 6: Check services
kubectl get svc


Step 7: Check events
kubectl get events --sort-by=.metadata.creationTimestamp


Common Kubernetes Deployment Scenarios
Scenario 1: ImagePullBackOff

Possible causes:
- Incorrect image name.
- Incorrect image tag.
- Image not available in ACR.
- Missing registry permissions.
- Incorrect image pull secret.
Check:
kubectl describe pod


For AKS, verify the cluster has appropriate ACR pull permissions, such as the required AcrPull role when using the applicable registry permission model.

Scenario 2: CrashLoopBackOff

Possible causes:
- Application startup failure.
- Incorrect environment variables.
- Missing configuration.
- Database connectivity issues.
- Incorrect application command.
- Memory-related termination.
Check:
kubectl logs --previous


Scenario 3: Pod Pending

Possible causes:
- Insufficient CPU.
- Insufficient memory.
- Node unavailable.
- PVC not bound.
- Node selector or affinity constraints.
Check:
kubectl describe pod
kubectl get nodes
kubectl describe nodes


Scenario 4: Application is running but not accessible

Check:
kubectl get svc
kubectl get endpoints
kubectl describe svc


Verify:
- Service selector matches pod labels.
- Target port is correct.
- Container is listening on the expected port.
- Network policies and ingress rules allow traffic.
4.4 Deployment Rollback
Sometimes a new application version introduces bugs in production.

In such situations, we may need to roll back to the previous stable version.

Kubernetes command:

Check rollout history:
kubectl rollout history deployment/java-app


Rollback:
kubectl rollout undo deployment/java-app


Check rollout status:
kubectl rollout status deployment/java-app


Rollback to a particular revision:
kubectl rollout undo deployment/java-app --to-revision=2


Interview question: How do you troubleshoot deployment failures?

Answer:

I first check the deployment stage logs in Azure DevOps. If the deployment targets AKS, I check pod status using kubectl get pods, inspect events using kubectl describe pod, and review application logs using kubectl logs.

I also verify image availability in ACR, service connections, Kubernetes manifests, secrets, resource limits, and readiness probes. Once I identify the root cause, I fix it and redeploy. If production is affected, I consider rolling back to the last stable release.

5. Azure Monitor
5.1 What is Azure Monitor?
Azure Monitor is Microsoft's centralized monitoring solution for collecting, analyzing, and visualizing telemetry from Azure infrastructure, applications, and services.

It helps DevOps engineers monitor the health, performance, availability, and resource utilization of cloud applications.

Azure Monitor collects data from:
- Virtual Machines.
- AKS clusters.
- Azure App Services.
- Azure Storage.
- Azure SQL Database.
- Application Insights.
- Custom applications.
- Other supported Azure resources.
5.2 Why Do We Use Azure Monitor?
Azure Monitor helps us:
- Monitor CPU and memory utilization.
- Track application response times.
- Monitor network performance.
- Identify infrastructure issues.
- Detect application failures.
- Configure automated alerts.
- Analyze logs.
- Create dashboards.
- Improve application availability.
- Troubleshoot production incidents.
5.3 Azure Monitor Architecture
       DATA SOURCES
  -----------------------
   VM | AKS | App Services
   Applications | Storage
  -----------------------
           |
           v
      AZURE MONITOR
   Collects and Processes
         Telemetry
           |
    +------+------+------+
    |      |      |      |
    v      v      v      v
 Metrics Logs Dashboards Alerts
    |      |      |      |
    +------+------+------+
           |
           v
    Monitoring & Analysis


5.4 Important Components of Azure Monitor
A. Metrics
Metrics are numerical values that represent the performance and health of a resource over time.

Examples:
- CPU percentage.
- Memory utilization, where available through the relevant monitoring integration.
- Network traffic.
- Disk IOPS.
- Request count.
- Response time.
Example: Virtual Machine CPU Utilization
Time	CPU Usage
10:00	30%
10:05	45%
10:10	92%
10:15	95%

If CPU usage remains above 90%, we may configure an alert.
B. Logs
Logs contain detailed information about system activities and events.

Examples:
- Application exceptions.
- Authentication failures.
- Deployment events.
- HTTP request errors.
- Infrastructure events.
Azure Monitor Logs stores queryable log data in Log Analytics workspaces.
C. Alerts
Alerts notify us when a monitoring condition is met.

Example:
Condition: VM CPU > 90%
Duration: 5 minutes
Action: Send email notification


D. Dashboards
Dashboards display monitoring information in a visual format.

They can show:
- CPU utilization.
- Memory usage.
- Application availability.
- HTTP error rate.
- Network traffic.
- Resource health.
5.5 Azure Monitor Metrics vs Logs
This is a very common interview question.
Feature	Metrics	Logs
Data	Numerical data	Detailed records
Format	Time-series based	Event and record based
Usage	Performance monitoring	Troubleshooting
Nature	Lightweight	Can contain detailed information
Example	CPU 90%	Application exception
Access	Metrics Explorer	Log Analytics using KQL

Example:

If a VM CPU reaches 95%, metrics help identify the performance issue.

If an application returns HTTP 500 errors, logs help identify the reason.
5.6 How to Monitor an Azure VM
Steps:
1. Open Azure Portal.
2. Search for Virtual Machines.
3. Select the VM.
4. Open Monitoring.
5. Select Metrics.
6. Choose the metric, such as Percentage CPU.
7. Select an appropriate time range.
8. Analyze the graph.
You can also configure alerts from the Alerts section.

6. Application Insights
6.1 What is Application Insights?
Application Insights is an Application Performance Management (APM) feature of Azure Monitor.

It helps monitor application performance, availability, failures, dependencies, and user requests.

It is mainly used by developers and DevOps engineers to understand how an application behaves in production.
6.2 Why Do We Use Application Insights?
Suppose we have deployed a Java Spring Boot application to Azure App Service.

Users complain that the application is slow.

Using Application Insights, we can monitor:
- Application response time.
- Failed HTTP requests.
- Exceptions.
- Database dependencies.
- External API calls.
- Application availability.
- Request volume.
- Application performance.
6.3 Important Application Insights Features
A. Application Performance Monitoring
Tracks application performance and identifies slow requests.

Example:
API: /api/users

Average Response Time: 2.5 seconds
Failed Requests: 15
Successful Requests: 985


B. Application Map
Application Map provides a visual representation of application components and their dependencies.

Example:
       Frontend
           |
           v
       Backend API
           |
     +-----+------+
     |     |      |
     v     v      v
    SQL  Payment External
    DB    API    Service


It helps identify which dependency is causing performance issues.
C. Failures
The Failures section helps identify:
- Failed requests.
- Exception details.
- HTTP 4xx errors.
- HTTP 5xx errors.
- Dependency failures.
D. Live Metrics
Live Metrics provides near-real-time information about application activity.

It can show:
- Incoming requests.
- Failed requests.
- Request duration.
- Server health.
- Dependency calls.
E. Availability Tests
Availability tests help check whether an application endpoint is reachable and responding correctly.

Example:
Application URL:
https://myapp.azurewebsites.net

Test Frequency: 5 minutes

Expected Result: HTTP 200


If the endpoint becomes unavailable, Azure Monitor can generate an alert based on the availability test results.
F. Dependency Tracking
Tracks external dependencies called by the application.

Examples:
- SQL Database.
- REST APIs.
- Storage services.
- External payment gateways.
Suppose the application takes 10 seconds to respond.

Application Insights may show:
Total Request Duration: 10 seconds

Application Processing: 1 second
Database Query:         7 seconds
External API:           2 seconds


This indicates that the database query is the main performance bottleneck.
6.4 How to Integrate Application Insights
For Azure App Services, Application Insights can be enabled through the Azure Portal.

General process:
1. Open the App Service.
2. Navigate to Application Insights.
3. Enable or connect an Application Insights resource.
4. Configure the application instrumentation.
5. Verify that telemetry is being received.
For Java applications, OpenTelemetry-based instrumentation is a common approach.

Example dependency for a Java application using the OpenTelemetry Java agent:
opentelemetry-javaagent.jar


The agent can collect traces, metrics, and other telemetry depending on the configuration and exporters.

For a Java application, telemetry can include:
- HTTP request traces.
- Database calls.
- Exceptions.
- Response times.
- Custom business events.
6.5 Application Insights Query Example
Application Insights supports KQL (Kusto Query Language).

Find failed requests:
requests
| where success == false
| project timestamp, name, resultCode, duration
| order by timestamp desc


Find exceptions:
exceptions
| project timestamp, type, outerMessage
| order by timestamp desc


Find slow requests:
requests
| where duration > 2s
| project timestamp, name, duration
| order by duration desc


Note: The exact tables available depend on the telemetry data model and workspace configuration. Workspace-based Application Insights commonly uses tables such as AppRequests and AppExceptions.

Interview question: What is the difference between Azure Monitor and Application Insights?

Answer:

Azure Monitor is the overall monitoring platform for Azure infrastructure and applications. Application Insights is an application performance monitoring capability within Azure Monitor.

Azure Monitor can monitor VMs, networks, storage, and other resources, while Application Insights focuses on application requests, dependencies, exceptions, performance, and availability.

7. Log Analytics
7.1 What is Log Analytics?
Azure Log Analytics is a capability of Azure Monitor that allows us to collect, store, query, and analyze log data using Kusto Query Language (KQL).

It is used for troubleshooting infrastructure, applications, security events, and operational issues.

The data is stored in a Log Analytics workspace.
7.2 What is a Log Analytics Workspace?
A Log Analytics workspace is a centralized environment where Azure Monitor stores and organizes log data.

It acts as a central repository for logs collected from different Azure resources and monitoring agents.

Example:
       Azure Environment
     +---------+----------+
     |         |          |
     v         v          v
    VM        AKS     App Service
     |         |          |
     +---------+----------+
               |
               v
      Log Analytics Workspace
               |
               v
           KQL Queries
               |
               v
       Analysis & Troubleshooting


7.3 What is KQL?
KQL stands for Kusto Query Language.

It is a query language used to analyze log data in Azure Monitor and Log Analytics.

KQL is used to:
- Search logs.
- Filter records.
- Sort records.
- Calculate statistics.
- Group records.
- Identify application errors.
- Investigate performance issues.
- Generate monitoring reports.
7.4 Important KQL Operators
Operator	Purpose
where	Filters records
project	Selects columns
summarize	Performs aggregation
count	Counts records
sort by	Sorts records
order by	Sorts records
extend	Creates calculated columns
distinct	Returns unique values
top	Returns top records
join	Combines tables
bin	Groups data into time intervals

7.5 Practical KQL Queries for Interviews
These are important to practice.
Query 1: Get Recent VM Heartbeat Records
Heartbeat
| sort by TimeGenerated desc
| take 20


Purpose:

Displays the latest heartbeat records received from monitored machines.
Query 2: Check VM CPU Usage
Perf
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue)
    by Computer, bin(TimeGenerated, 5m)
| sort by TimeGenerated desc


Purpose:

Analyzes average CPU utilization over five-minute intervals.

Note: This requires the relevant performance counter collection to be configured.
Query 3: Find Failed HTTP Requests
For the Application Insights workspace-based data model:
AppRequests
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs
| order by TimeGenerated desc


Purpose:

Identifies failed application requests.
Query 4: Find HTTP 500 Errors
AppRequests
| where ResultCode startswith "5"
| summarize ErrorCount = count()
    by bin(TimeGenerated, 5m)
| order by TimeGenerated desc


Purpose:

Counts server-side HTTP errors every five minutes.
Query 5: Find Application Exceptions
AppExceptions
| project TimeGenerated, ExceptionType, ProblemId, OuterMessage
| order by TimeGenerated desc


Purpose:

Identifies exceptions generated by an application.
Query 6: Find Top 10 Slow Requests
AppRequests
| order by DurationMs desc
| take 10


Purpose:

Identifies the slowest application requests.
Query 7: Count Requests by HTTP Status Code
AppRequests
| summarize TotalRequests = count()
    by ResultCode
| order by TotalRequests desc


Purpose:

Provides a breakdown of requests based on HTTP status codes.
Query 8: Find Logs for a Particular Application
AppTraces
| where AppRoleName == "payment-service"
| project TimeGenerated, Message, SeverityLevel
| order by TimeGenerated desc


Purpose:

Filters application traces for a particular application role.

Note: The field names depend on the telemetry schema and instrumentation configuration.
7.6 Azure Monitor vs Log Analytics vs Application Insights
Very important interview comparison.
Feature	Azure Monitor	Log Analytics	Application Insights
Main purpose	Overall monitoring	Log analysis	Application monitoring
Scope	Infrastructure and applications	Collected log data	Application telemetry
Metrics	Yes	Can analyze metric-related data where available	Yes, through Azure Monitor telemetry
Logs	Yes	Main capability	Application logs and telemetry
Query language	KQL for logs	KQL	KQL
Main use	Monitoring resources	Troubleshooting logs	Application performance

Remember:
- Azure Monitor is the overall monitoring platform.
- Log Analytics is used to query and analyze collected logs.
- Application Insights monitors application performance and behavior.

8. Notifications and Alerts
8.1 What are Alerts in Azure DevOps and Azure Monitor?
Alerts are automated notifications generated when a predefined condition or event occurs.

They help DevOps engineers identify problems quickly without continuously checking dashboards.

Examples:
- Pipeline failure.
- CPU utilization above 90%.
- Application response time above five seconds.
- HTTP 500 errors increasing.
- VM becomes unavailable.
- AKS node becomes unhealthy.
- Application availability test fails.
There are two related but different areas:

Azure DevOps notifications: Pipeline and development activity.

Azure Monitor alerts: Infrastructure and application health.
8.2 Azure DevOps Notifications
Azure DevOps provides notification subscriptions for events such as:
- Build completed.
- Build failed.
- Release completed.
- Pull request created.
- Pull request approved.
- Work item updated.
- Deployment completed.
Example:

Suppose a CI pipeline fails.

Azure DevOps can send an email notification to the developer or DevOps team.

How to Configure Notifications
1. Open Azure DevOps.
2. Navigate to User Settings.
3. Select Notifications.
4. Review existing subscriptions.
5. Create or customize a subscription.
6. Select the event.
7. Define the filter conditions.
8. Configure recipients and delivery preferences.
8.3 Azure Monitor Alerts
Azure Monitor supports several alert types.
A. Metric Alerts
Metric alerts monitor numerical metrics.

Example:
Resource: Azure Virtual Machine

Metric: Percentage CPU

Condition: Greater than 90%

Evaluation Frequency: 5 minutes

Action: Send email


B. Log Search Alerts
Log search alerts execute KQL queries and generate alerts when the query results meet configured criteria.

Example:

We want to identify whether an application has generated more than 10 HTTP 500 errors in five minutes.

Query:
AppRequests
| where ResultCode startswith "5"
| where TimeGenerated > ago(5m)
| summarize ErrorCount = count()


Alert condition:
ErrorCount > 10


C. Activity Log Alerts
These alerts monitor Azure subscription-level control-plane activities.

Examples:
- VM stopped.
- Resource deleted.
- Resource configuration changed.
- Network security group modified.
D. Availability Alerts
These alerts monitor application availability tests and help identify when an application endpoint becomes unavailable.
8.4 What is an Action Group?
An Action Group defines what happens when an Azure Monitor alert is triggered.

It specifies notification channels and automated actions.

Supported action types include:
- Email.
- SMS.
- Push notifications.
- Voice calls, where supported.
- Webhooks.
- Azure Functions.
- Logic Apps.
- Automation runbooks.
- ITSM integrations.
Example:
       Azure Monitor Alert
                |
                v
           Action Group
                |
       +--------+---------+
       |        |         |
       v        v         v
     Email     SMS     Webhook
       |        |         |
       v        v         v
    DevOps   On-call   Incident
     Team    Engineer  System


8.5 How to Create an Alert in Azure Monitor
Steps:
1. Open Azure Portal.
2. Search for Monitor.
3. Open Alerts.
4. Select Create.
5. Select Alert Rule.
6. Select the target resource.
7. Configure the monitoring condition.
8. Select or create an Action Group.
9. Provide alert rule name and severity.
10. Review and create the alert.
8.6 Alert Severity Levels
Severity	Meaning	Example
Sev 0	Critical	Major production outage
Sev 1	Error	Critical service failure
Sev 2	Warning	High CPU utilization
Sev 3	Informational	Non-critical operational event
Sev 4	Verbose	Detailed diagnostic information

8.7 Alert Processing Rules
Alert processing rules help control how alerts are processed.

For example:
- Suppress notifications during planned maintenance.
- Apply notification rules to specific resources.
- Route alerts to different action groups.
They are useful for reducing unnecessary notifications and alert noise.
8.8 What is Alert Fatigue?
Alert fatigue happens when DevOps engineers receive too many unnecessary alerts.

For example:

If an application generates 100 notifications for minor temporary CPU spikes, engineers may start ignoring alerts.

Solutions:
- Configure appropriate thresholds.
- Use alert severity levels.
- Configure evaluation periods.
- Group related alerts.
- Suppress alerts during maintenance.
- Use actionable alert messages.
- Avoid duplicate alerts.
Interview question: How do you configure alerts for production applications?

Answer:

I use Azure Monitor to configure metric-based and log-based alerts. For example, I can create a metric alert when VM CPU utilization exceeds 90% for a defined period.

For application monitoring, I can use Application Insights and Log Analytics to detect increased HTTP 500 errors or slow response times.

I configure Action Groups to send notifications through email, SMS, or webhooks to the responsible teams.

9. Real-Time DevOps Troubleshooting Scenarios
These scenarios are particularly important for interviews because interviewers often ask how you would troubleshoot an actual production issue.
Scenario 1: Azure Pipeline Suddenly Started Failing
Question: Yesterday the pipeline was working fine, but today it started failing. How will you troubleshoot?

Answer:

I would first open the failed pipeline run and compare it with the last successful execution.

I would check:
- Recent code changes.
- YAML changes.
- Agent availability.
- Dependency versions.
- Service connection status.
- Credential expiration.
- External repository availability.
- Changes in build tools or runtime versions.
After identifying the root cause, I would fix the configuration or code and rerun the pipeline.
Scenario 2: Pipeline is Stuck in Queued State
Possible causes:
- No available agent.
- Agent pool is offline.
- Parallel job limit reached.
- Agent demands are not satisfied.
Troubleshooting:
Azure DevOps
     |
     v
Project Settings
     |
     v
Agent Pools
     |
     v
Check Agent Status


For a self-hosted agent, verify the agent service and machine health.
Scenario 3: Docker Image Push to ACR Failed
Error:
unauthorized: authentication required


Possible reasons:
- Service connection is invalid.
- Service principal lacks permissions.
- Incorrect registry configuration.
- Pipeline is not authorized to use the connection.
Solution:

Verify the service connection, authentication mechanism, and required registry permissions.
Scenario 4: AKS Deployment Failed
Error:
Pod Status: ImagePullBackOff


Solution:
kubectl get pods
kubectl describe pod


Check image name, image tag, registry permissions, and image pull secrets.
Scenario 5: Application is Running but Responding Slowly
Question: How would you troubleshoot application performance?

Answer:

I would use Application Insights to inspect request duration, dependency calls, exceptions, and failed requests.

I would use Azure Monitor to check infrastructure metrics such as CPU and network utilization.

I would also query Log Analytics to identify slow requests and recurring errors.

If database calls are slow, I would investigate database performance. If CPU utilization is high, I would check application resource consumption and scaling requirements.
Scenario 6: Application Returns HTTP 500 Errors
Troubleshooting process:
1. Open Application Insights.
2. Navigate to Failures.
3. Identify the failed API.
4. Check exception details.
5. Review dependency failures.
6. Query Log Analytics.
7. Identify the root cause.
8. Fix and redeploy the application.
Example query:
AppRequests
| where ResultCode startswith "5"
| project TimeGenerated, Name, ResultCode
| order by TimeGenerated desc


Scenario 7: Production Application is Completely Down
My approach:
1. Check application availability.
2. Check Azure service health.
3. Check VM or AKS cluster health.
4. Check application logs.
5. Check recent deployments.
6. Check network connectivity.
7. Check database connectivity.
8. Identify the root cause.
9. Roll back if a recent deployment caused the issue.
10. Verify application recovery.
I would also communicate the incident status to the relevant stakeholders.
Scenario 8: CPU Utilization is Consistently Above 90%
I would:
1. Open Azure Monitor.
2. Check VM CPU metrics.
3. Identify when the increase started.
4. Review running processes.
5. Check application logs.
6. Investigate traffic spikes.
7. Check for memory pressure or inefficient queries.
8. Scale the resources if required.
9. Configure an alert to prevent recurrence.
Scenario 9: Application Insights is Not Receiving Telemetry
Possible reasons:
- Incorrect instrumentation configuration.
- Missing Application Insights connection string.
- Incorrect OpenTelemetry exporter.
- Network restrictions.
- Application instrumentation not initialized.
- Incorrect sampling or filtering configuration.
Troubleshooting:
1. Verify Application Insights resource.
2. Check connection string.
3. Verify SDK or agent initialization.
4. Check network connectivity.
5. Review application startup logs.
6. Verify telemetry ingestion.
Scenario 10: Log Analytics Query Returns No Results
Possible reasons:
- Incorrect workspace selected.
- Wrong table name.
- Incorrect time range.
- Logs are not being collected.
- Diagnostic settings are not configured.
- Monitoring agent or data collection rule is misconfigured.
Example:
Heartbeat
| take 10


If no results are returned, verify that the machine is configured to send heartbeat data to the selected workspace.

10. Practical End-to-End Monitoring Architecture
Consider a Java Spring Boot application deployed to AKS using Azure DevOps.

Architecture:
          Azure Repos
        Source Code Management
                 |
                 v
          Azure Pipelines
       Build | Test | SonarQube
              | Docker
                 |
                 v
     Azure Container Registry
          Docker Images
                 |
                 v
      Azure Kubernetes Service
       Application Deployment
                 |
                 v
      Monitoring & Observability
                 |
       +---------+----------+
       |         |          |
       v         v          v
  Azure      Application   Log
  Monitor    Insights      Analytics
       |         |          |
       +---------+----------+
                 |
                 v
       Alerts and Notifications
                 |
                 v
       Action Groups | Email
         SMS | Webhooks


How this works in a real project
1. Developers push source code into Azure Repos.
2. Azure Pipelines automatically starts the CI pipeline.
3. Maven compiles the Java application and runs unit tests.
4. SonarQube performs code quality analysis.
5. Docker builds the application image.
6. The image is pushed to ACR.
7. The CD pipeline deploys the image to AKS.
8. Application Insights collects application telemetry when configured with suitable instrumentation.
9. Azure Monitor collects infrastructure metrics and monitoring data.
10. Log Analytics stores and analyzes collected logs.
11. Alerts are configured for application and infrastructure failures.
12. Action Groups notify the DevOps team when an alert condition is met.
This provides end-to-end visibility from source code integration to production application monitoring.

11. Important Interview Questions and Answers
Here are frequently asked interview questions based on monitoring and troubleshooting.
Q1. What is Azure Monitor?
Answer:

Azure Monitor is Microsoft's monitoring platform for collecting, analyzing, and visualizing metrics and logs from Azure infrastructure and applications. It helps monitor resource health, application performance, and availability.
Q2. What is the difference between Azure Monitor and Application Insights?
Answer:

Azure Monitor provides centralized monitoring for infrastructure and applications. Application Insights is an application performance monitoring capability within Azure Monitor that tracks requests, dependencies, exceptions, and application availability.
Q3. What is Log Analytics?
Answer:

Log Analytics is a capability of Azure Monitor used to query and analyze collected log data using KQL.
Q4. What is KQL?
Answer:

Kusto Query Language is used to query, filter, aggregate, and analyze log data in Azure Monitor and Log Analytics.
Q5. How do you troubleshoot a failed Azure pipeline?
Answer:

I check the pipeline execution summary, identify the failed stage and task, analyze the error logs, verify dependencies and configurations, check agent availability and service connections, fix the root cause, and rerun the pipeline.
Q6. How do you troubleshoot build failures?
Answer:

I inspect Maven or other build tool logs, check compilation errors, dependency resolution, unit test failures, Java versions, and code quality reports. I reproduce the issue locally when required and fix the root cause.
Q7. How do you troubleshoot deployment failures in AKS?
Answer:

I use kubectl get pods, kubectl describe pod, kubectl logs, and kubectl get events. I check image availability, registry permissions, Kubernetes manifests, secrets, probes, resource limits, and service configurations.
Q8. What is the difference between metrics and logs?
Answer:

Metrics are numerical measurements used for performance monitoring, whereas logs are detailed records of events and activities used for troubleshooting and investigation.
Q9. What is an Action Group?
Answer:

An Action Group defines the notification or automated action that should execute when an Azure Monitor alert is triggered. It can send emails, SMS, push notifications, or invoke webhooks and automation workflows.
Q10. What is an Azure Monitor alert?
Answer:

An Azure Monitor alert automatically detects a configured condition, such as high CPU utilization or increased HTTP 500 errors, and triggers the associated action group.
Q11. What is Application Map in Application Insights?
Answer:

Application Map provides a visual representation of an application's components and dependencies. It helps identify failing services and performance bottlenecks.
Q12. What is Live Metrics in Application Insights?
Answer:

Live Metrics provides near-real-time information about application requests, failures, dependencies, and performance.
Q13. How do you monitor an Azure VM?
Answer:

I use Azure Monitor Metrics to check CPU utilization, disk activity, and network traffic. For guest-level monitoring, I configure Azure Monitor Agent and the required data collection rules to collect additional performance and log data.
Q14. How do you identify HTTP 500 errors?
Answer:

I use Application Insights or Log Analytics to filter application requests with HTTP 500 status codes. I then inspect exception details and dependency failures to identify the root cause.
Q15. How do you monitor AKS?
Answer:

I use Azure Monitor for containers and the supported AKS monitoring integration to monitor cluster health, nodes, pods, CPU, memory, and container logs. I can also use Container Insights and Log Analytics for deeper troubleshooting.
Q16. What is alert fatigue?
Answer:

Alert fatigue occurs when engineers receive too many unnecessary notifications. It can be reduced by configuring meaningful thresholds, proper severity levels, alert grouping, and maintenance suppression.
Q17. How do you troubleshoot an application that is slow?
Answer:

I check Application Insights request duration, dependency calls, exceptions, and failed requests. I also review infrastructure metrics in Azure Monitor and investigate database performance, CPU utilization, memory pressure, and network latency.
Q18. How do you troubleshoot missing logs in Log Analytics?
Answer:

I verify the selected workspace, time range, table name, diagnostic settings, data collection rules, monitoring agent configuration, and resource permissions.
Q19. How do you troubleshoot a pipeline that works locally but fails in Azure DevOps?
Answer:

I compare local and agent environments, including OS, tool versions, environment variables, file permissions, dependencies, network access, and credentials. I also check whether the pipeline is using the correct agent image.
Q20. What is the difference between Azure DevOps notifications and Azure Monitor alerts?
Answer:

Azure DevOps notifications focus on development and CI/CD events such as pipeline failures, builds, and pull requests. Azure Monitor alerts focus on infrastructure and application conditions such as CPU utilization, application failures, and service availability.

12. Important Commands and Queries – Quick Revision
This is your last-minute interview revision sheet.
A. Azure DevOps / Build Commands
Command	Purpose
mvn clean	Clean previous build
mvn compile	Compile Java code
mvn test	Execute unit tests
mvn package	Package application
mvn clean install	Build and install artifact
docker build -t app:v1 .	Build Docker image
docker images	List Docker images
docker push	Push Docker image

B. Kubernetes Troubleshooting Commands
Command	Purpose
kubectl get pods	Check pod status
kubectl get nodes	Check cluster nodes
kubectl get deployments	Check deployments
kubectl get svc	Check services
kubectl describe pod NAME	Inspect pod details
kubectl logs NAME	Check application logs
kubectl logs NAME --previous	Check previous container logs
kubectl get events	Check cluster events
kubectl rollout status deployment/NAME	Check deployment status
kubectl rollout undo deployment/NAME	Roll back deployment
kubectl top pods	Check pod CPU and memory
kubectl top nodes	Check node CPU and memory

C. KQL Queries
Requirement	Query
Recent heartbeats	Heartbeat \| take 20
Failed requests	AppRequests \| where Success == false
HTTP 500 errors	"AppRequests \| where ResultCode startswith ""5"""
Application exceptions	AppExceptions \| take 20
Slow requests	AppRequests \| order by DurationMs desc
Recent traces	AppTraces \| order by TimeGenerated desc


13. Important Differences for Interviews
Topic	What You Should Remember
Azure Monitor	Overall monitoring platform
Application Insights	Application performance monitoring
Log Analytics	Centralized log analysis using KQL
Azure Monitor Metrics	Numerical performance measurements
Azure Monitor Logs	Detailed event and log records
Metric Alert	Alert based on numerical metrics
Log Alert	Alert based on query results
Action Group	Defines alert notification and action
Application Map	Shows application dependencies
Live Metrics	Near-real-time application monitoring
Diagnostic Logs	Detailed troubleshooting information
Pipeline Logs	CI/CD execution information


14. Practical Interview Preparation – Test Your Knowledge
Interview Knowledge Check
1/5 answered



1. Which Azure service is primarily used for application performance monitoring?

Azure Repos

Application Insights

Azure Boards

Azure Artifacts



2. Which language is used to query Log Analytics data?

SQL

Python

KQL

Bash



3. Which command checks the reason behind a Kubernetes pod failure?

kubectl describe pod

kubectl get nodes

kubectl version

kubectl config view



4. What defines the actions to execute when an Azure Monitor alert fires?

Service connection

Agent pool

Action Group

Variable group



5. Which Azure component provides centralized infrastructure and application monitoring?

Azure Monitor

Azure Repos

Azure Boards

Azure Artifacts


Submit Answers

15. How to Explain Monitoring and Troubleshooting in an Interview
If an interviewer asks:

"Explain your monitoring and troubleshooting responsibilities as a DevOps engineer."

You can give this answer:

As a DevOps engineer, monitoring and troubleshooting are important parts of my responsibilities.

On the CI/CD side, I monitor Azure DevOps pipeline executions and analyze build, test, and deployment logs whenever a pipeline fails. I identify whether the issue is related to source code, dependencies, agent availability, service connections, Docker image creation, or deployment configuration.

For application and infrastructure monitoring, I use Azure Monitor to monitor resource health, CPU utilization, memory where configured, network activity, and application availability.

I use Application Insights to monitor application response times, failed requests, exceptions, and external dependencies.

For centralized log analysis, I use Log Analytics and KQL queries to identify application errors, HTTP 500 responses, and performance-related issues.

I also configure metric-based and log-based alerts using Azure Monitor and Action Groups to notify the responsible teams through email or other notification channels.

If a deployment fails in AKS, I use Kubernetes commands such as kubectl get pods, kubectl describe pod, and kubectl logs to identify the root cause. If a production deployment introduces an issue, I follow the rollback strategy to restore the previous stable version.

My main objective is to identify issues quickly, minimize application downtime, and maintain application availability.

16. Recommended Preparation Priority
Topic	Interview Priority
Pipeline logs and troubleshooting	Very High
Build and deployment failures	Very High
Azure Monitor	Very High
Application Insights	Very High
Log Analytics and KQL	Very High
Notifications and alerts	High

My recommendation: Practise KQL queries, Azure Pipeline troubleshooting, and AKS deployment troubleshooting hands-on. These are especially valuable for DevOps interviews because they test practical production-support knowledge rather than just theoretical Azure definitions.
