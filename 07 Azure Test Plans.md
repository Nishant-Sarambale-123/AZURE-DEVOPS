Azure Test Plans – Detailed Interview Notes

High-priority interview topic
 Azure DevOps

Azure Test Plans is a testing and quality management service within Microsoft Azure DevOps. It helps QA engineers, developers, testers, and DevOps teams plan, organize, execute, track, and manage software testing activities.

It supports manual testing, test case management, exploratory testing, test execution, and integration with automated testing frameworks.

These notes cover all six topics from the fundamentals to practical scenarios and interview questions.
1. What is Azure Test Plans?
Azure Test Plans is a test management solution in Azure DevOps used to manage the complete software testing lifecycle.

It allows teams to:
- Create and manage test plans.
- Create manual test cases.
- Organize test cases into test suites.
- Execute test cases manually.
- Record test results such as Passed, Failed, and Blocked.
- Track bugs and link them to failed test cases.
- Perform exploratory testing.
- Integrate automated test execution through Azure Pipelines.
- Generate testing reports and track test progress.








learn.microsoft.com


Why do we use Azure Test Plans?
Consider an example of an e-commerce application.

The application has the following functionalities:
1. User registration.
2. User login.
3. Product search.
4. Add products to cart.
5. Payment processing.
6. Order confirmation.
Before releasing the application into production, the QA team needs to verify that all functionalities are working correctly.

Using Azure Test Plans:
- QA creates a test plan for the application release.
- Creates test suites for different modules.
- Creates test cases for individual functionalities.
- Executes the test cases.
- Records Pass or Fail results.
- Creates bugs for failed test cases.
- Tracks overall testing progress.
Important Azure Test Plans terminology
Term	Meaning
Test Plan	Container for organizing testing activities
Test Suite	Collection of related test cases
Test Case	Individual testing scenario with steps
Test Step	Action performed during testing
Expected Result	Expected application behavior
Test Run	Execution of one or more test cases
Test Result	Outcome of test execution
Bug	Defect identified during testing
Exploratory Testing	Testing without predefined test cases
Test Configuration	Environment or configuration in which testing happens

Azure Test Plans workflow








dev.to


Typical workflow:
1. Create an Azure DevOps project.
2. Navigate to Test Plans.
3. Create a test plan.
4. Create test suites.
5. Add test cases to test suites.
6. Assign testers.
7. Execute test cases.
8. Record test results.
9. Create bugs for failed test cases.
10. Analyze test reports.
11. Complete testing and approve the release.

2. Manual Testing in Azure Test Plans
What is manual testing?
Manual testing is a software testing approach where a tester manually executes test cases without using automation scripts.

The tester interacts with the application, performs different operations, verifies actual results against expected results, and records the outcome.

Azure Test Plans provides functionality to organize and execute these manual test cases.
Example: Login functionality
Suppose we have an application with a login page.

Requirements:
- Users should be able to log in using valid credentials.
- Invalid credentials should display an error.
- Empty fields should display validation messages.
The QA engineer creates manual test cases to validate these requirements.
Manual test case example
Test Case 1: Verify login with valid credentials
Field	Details
Test Case ID	TC001
Title	Verify login with valid credentials
Priority	High
Test Type	Manual
Preconditions	User account must exist
Username	testuser@gmail.com
Password	Valid password

Test steps:
Step	Action	Expected Result
1	Open application URL	Login page should appear
2	Enter valid username	Username should be accepted
3	Enter valid password	Password should be accepted
4	Click Login	User should be logged in
5	Verify dashboard	Dashboard should be displayed

Actual result:

User successfully logs in and the dashboard is displayed.

Passed
 Test case execution result.
Manual testing types
1. Functional testing

Verifies whether application features work according to requirements.

Example:
- Login functionality.
- Registration functionality.
- Payment processing.
2. Regression testing

Verifies that new code changes have not broken existing functionality.

Example:

A developer modifies the login functionality. The QA team tests login, registration, password reset, and other related features to ensure everything still works.

3. Smoke testing

Basic testing to verify whether the major functionalities of a new build are working.

Example:
- Application launches.
- Login works.
- Dashboard loads.
- Important APIs respond.
4. Sanity testing

Focused testing to verify whether a particular functionality works after a small change or bug fix.

5. Integration testing

Verifies whether multiple modules or services work together correctly.

Example:

Verify communication between:
- Application.
- Payment service.
- Database.
- Notification service.
How to execute manual test cases in Azure Test Plans






















10











Steps:
1. Log in to Azure DevOps.
2. Open the required organization.
3. Select the project.
4. Navigate to Test Plans.
5. Create a new test plan.
6. Create a test suite.
7. Select the test suite.
8. Click New Test Case.
9. Enter test case details.
10. Add test steps and expected results.
11. Save the test case.
12. Select the test case and choose Run for web application.
13. Execute each test step.
14. Mark the test steps as Passed or Failed.
15. Save the execution results.
Test case execution statuses
Status	Meaning
Not Run	Test case has not been executed
Passed	Actual result matches expected result
Failed	Actual result does not match expected result
Blocked	Testing cannot continue due to a dependency or issue
Not Applicable	Test does not apply to the current scenario

Note: The exact status options and workflow can vary depending on the test runner and test management configuration. In Azure Test Plans, Not Applicable is commonly used at the test-step level or in specific test result workflows.
Advantages of manual testing
- No automation scripts are required.
- Useful for exploratory testing.
- Helps identify usability issues.
- Suitable for testing new functionalities.
- Allows testers to observe unexpected behavior.
- Useful when requirements are changing frequently.
Limitations
- Time-consuming for repetitive testing.
- Human errors are possible.
- Difficult to execute large regression suites frequently.
- Less suitable for performance testing.
- Requires manual effort for repeated test execution.

3. Test Cases in Azure Test Plans
What is a test case?
A test case is a documented set of conditions, inputs, actions, and expected results used to verify a particular functionality of an application.

It describes what needs to be tested and how the testing should be performed.

In Azure DevOps, a test case is a work item of type Test Case.
Example
Suppose you are testing an employee management application.

Requirement:

An employee should be able to log in using a valid username and password.

A test case documents the complete testing procedure.
Components of a test case
Component	Description
Test Case ID	Unique identifier
Title	Name of the test scenario
Description	Explanation of what is being tested
Assigned To	Person responsible for testing
State	Current test case lifecycle state
Priority	Importance of the test case
Preconditions	Conditions required before execution
Test Steps	Actions performed by the tester
Expected Result	Expected behavior
Area Path	Team or functional area
Iteration Path	Sprint or iteration
Parameters	Reusable input values
Attachments	Supporting documents or screenshots

Example test case
TC002 – Verify login with invalid password
Work item type

Test Case

Priority
High

Assigned To

QA Engineer


Precondition

User must have a registered account.

Test Steps
Step	Action	Expected Result
1	Open login page	Login page appears
2	Enter valid username	Username accepted
3	Enter invalid password	Password entered
4	Click Login	Error message displayed

Expected final result

User should not be allowed to log in with an invalid password.

How to create a test case
1. Open Azure DevOps.
2. Navigate to Test Plans.
3. Open an existing test plan.
4. Select a test suite.
5. Click New Test Case.
6. Enter the test case title.
7. Add test steps.
8. Add expected results for each step.
9. Set priority.
10. Assign the test case to a tester.
11. Save the test case.
Test case parameters
Parameters allow testers to reuse the same test case with different input values.

Example:

Instead of creating three separate login test cases, we can create one parameterized test case.
Username	Password	Expected Result
user1@gmail.com	Valid123	Login successful
user2@gmail.com	Valid456	Login successful
user3@gmail.com	Invalid123	Login failed

In Azure Test Plans, parameters can be defined in test steps using a parameter syntax such as @Username and @Password, with values supplied through a shared parameter set.

Benefits:
- Avoids duplicate test cases.
- Improves reusability.
- Reduces maintenance.
- Makes data-driven testing easier.
Shared steps
Shared steps are reusable groups of test steps that can be included in multiple test cases.

Example:

Suppose multiple test cases require the following steps:
1. Open application.
2. Navigate to login page.
3. Enter username.
4. Enter password.
Instead of writing these steps repeatedly, create a shared step called Login to Application.

You can reuse it in multiple test cases.

Advantages:
- Reduces duplication.
- Makes test cases easier to maintain.
- Improves consistency.
- Saves testing time.
Test case states
Common test case lifecycle states include:
State	Meaning
Design	Test case is being created
Ready	Test case is ready for execution
Closed	Test case is no longer active

The available states can depend on the Azure DevOps process configuration.
Test case vs test scenario
Test Scenario	Test Case
High-level functionality to test	Detailed testing procedure
Describes what to test	Describes how to test
Less detailed	More detailed
Example: Verify login functionality	Verify login with valid credentials

Interview example:

If the interviewer asks how you create test cases, explain:

"I first understand the business requirements and identify the scenarios that need to be tested. Then I create test cases in Azure Test Plans, define preconditions, add test steps and expected results, set priorities, and assign them to the QA team. After that, I execute the test cases and record the results."

4. Test Suites in Azure Test Plans
What is a test suite?
A test suite is a collection of related test cases organized together for a particular functionality, module, requirement, or testing objective.

It helps organize test cases and makes test execution easier.
Example
Consider an e-commerce application.

We can create one test plan called:

E-commerce Application – Release 1.0

Inside this plan, we can create multiple test suites.








learn.microsoft.com


Example structure:
Test Plan: E-commerce Release 1.0

Login Test Suite

TC001 – Valid login

TC002 – Invalid login

TC003 – Empty credentials


Payment Test Suite

TC004 – Successful payment

TC005 – Failed payment

TC006 – Invalid card details


Shopping Cart Test Suite

TC007 – Add product to cart

TC008 – Remove product

TC009 – Update quantity



Types of test suites
Azure Test Plans supports three important types of test suites.
4.1 Static Test Suite
A static test suite is a manually created collection of test cases.

The tester manually selects which test cases should belong to the suite.

Example:

Login Test Suite:
- Valid login.
- Invalid login.
- Password reset.
- Account lockout.
Characteristics:
- Test cases are manually added.
- Testers control suite membership.
- Useful for organizing test cases by module.
- Membership does not automatically change based on query conditions.
4.2 Requirement-Based Test Suite
A requirement-based test suite is created by associating test cases with a requirement or user story.

Example:

User Story:

"As a user, I should be able to log in to the application."

We create test cases associated with this user story.
- Verify login with valid credentials.
- Verify login with invalid credentials.
- Verify account lockout.
- Verify password validation.
Characteristics:
- Connected to requirements or user stories.
- Helps measure requirement test coverage.
- Useful for tracking whether requirements are tested.
- Test cases are linked to the corresponding requirement work items.
4.3 Query-Based Test Suite
A query-based test suite dynamically includes test cases based on a work item query.

Example:

Suppose we want to collect all test cases where:
- Priority = 1.
- Area Path = Banking.
- State = Ready.
We create a query-based test suite using these conditions.

Whenever a test case matches the query, it can appear in the suite automatically.

Characteristics:
- Uses work item query conditions.
- Dynamically identifies matching test cases.
- Reduces manual organization.
- Useful for large projects.
Comparison of test suite types
Feature	Static	Requirement-Based	Query-Based
Manual selection	Yes	Based on requirement association	No, query-driven
Requirement linkage	Not inherently	Yes	Not inherently
Dynamic membership	No	Based on linked requirements	Yes
Main purpose	Manual grouping	Requirement coverage	Filter-based grouping

Test Plan vs Test Suite vs Test Case
This is a very common interview question.
Feature	Test Plan	Test Suite	Test Case
Purpose	Organize testing	Group test cases	Define testing steps
Level	Highest	Middle	Individual
Contains	Test suites	Test cases	Steps and expected results
Example	Release 1.0	Login suite	Verify valid login

Remember this hierarchy:

Test Plan → Test Suite → Test Case → Test Steps

5. Test Runs in Azure Test Plans
What is a test run?
A test run is a record of the execution of one or more test cases.

When a tester executes test cases in Azure Test Plans, Azure DevOps records the execution details, including:
- Which test cases were executed.
- Who executed the test cases.
- When the tests were executed.
- Which test cases passed.
- Which test cases failed.
- Which test cases were blocked.
- Execution duration.
- Bugs associated with failed tests.
- Test execution history.
Example
Suppose the QA team is testing an e-commerce application before the production release.

The team has 100 test cases.

During execution:
Result	Number of test cases
Passed	75
Failed	15
Blocked	5
Not Run	5
Total	100

Azure Test Plans helps track these results and understand the application's testing status.








modernrequirements.com


How to execute a test run
1. Open Azure DevOps.
2. Select the required project.
3. Navigate to Test Plans.
4. Open the required test plan.
5. Select the test suite.
6. Select the test cases that need execution.
7. Click Run.
8. Choose the appropriate runner, such as Run for web application for manual browser testing.
9. Execute the test steps.
10. Mark each step as Passed or Failed.
11. Record actual results.
12. Attach screenshots or supporting evidence if required.
13. Save and close the test run.
14. Review the execution results.
Test execution workflow








learn.microsoft.com


Test run results
After execution, Azure DevOps maintains the test results.
Result	Description	Example
Passed	Test executed successfully	Login works
Failed	Actual result differs from expected result	Login fails unexpectedly
Blocked	Execution cannot proceed	Payment API unavailable
Not Executed	Test has not been executed	Test pending

Test run vs test result
This is an important interview distinction.

Test Run:

A test run is the overall execution record containing one or more test executions.

Test Result:

A test result represents the outcome of an individual test case execution within a test run.

Example:

You execute 10 test cases in one test run.
- The test run is the overall execution record.
- Each of the 10 test case executions has its own result.
Test run reporting
Azure Test Plans provides test execution information to help QA teams analyze testing progress.

Common information includes:
- Total test cases.
- Passed test cases.
- Failed test cases.
- Not-run test cases.
- Test execution trends.
- Test results by tester.
- Test results by test suite.
Important testing metrics
1. Test Execution Percentage
\[
\text{Execution \%} =
\frac{\text{Executed Tests}}{\text{Total Tests}}\times100
\]

Example:
- Total test cases = 100.
- Executed test cases = 80.
Execution percentage = 80%.

2. Test Pass Percentage
\[
\text{Pass \%} =
\frac{\text{Passed Tests}}{\text{Executed Tests}}\times100
\]

Example:
- Executed tests = 80.
- Passed tests = 72.
Pass percentage = 90%.

3. Test Failure Percentage
\[
\text{Failure \%} =
\frac{\text{Failed Tests}}{\text{Executed Tests}}\times100
\]

Example:
- Executed tests = 80.
- Failed tests = 8.
Failure percentage = 10%.

4. Requirement Coverage
\[
\text{Coverage \%} =
\frac{\text{Requirements with Associated Tests}}{\text{Total Requirements}}\times100
\]

Example:
- Total requirements = 50.
- Requirements with associated test cases = 45.
Coverage = 90%.
What happens when a test case fails?
Suppose you are testing the payment functionality.

Expected result:

Payment should be successful.

Actual result:

Payment fails with an internal server error.

The QA engineer can:
1. Mark the test step as Failed.
2. Record the actual result.
3. Capture a screenshot.
4. Attach logs if available.
5. Create a bug directly from the failed test.
6. Assign the bug to the development team.
7. Track the bug through its lifecycle.
8. Retest after the developer fixes the issue.








learn.microsoft.com


Bug lifecycle integration
Typical workflow:
Test Case Execution
        |
        v
   Test Failed
        |
        v
   Create Bug
        |
        v
Assign to Developer
        |
        v
Developer Fixes Bug
        |
        v
    QA Retesting
        |
        v
   Test Passed
        |
        v
    Close Bug


The exact bug workflow depends on the project's process configuration.
Why are test runs important?
- Track testing progress.
- Identify application defects.
- Maintain execution history.
- Measure release quality.
- Identify untested functionalities.
- Support release decisions.
- Provide visibility to developers, testers, and managers.

6. Exploratory Testing in Azure Test Plans
What is exploratory testing?
Exploratory testing is a software testing technique in which testers explore an application without following predefined, detailed test cases.

The tester simultaneously learns about the application, designs test scenarios, performs testing, and analyzes the results.

Unlike traditional manual testing, exploratory testing does not require every testing step to be documented in advance.
Example
Suppose you are testing an online banking application.

The application supports:
- Login.
- Fund transfers.
- Account balance checking.
- Beneficiary management.
- Transaction history.
Instead of following predefined test cases, the tester explores the application.

Possible activities:
1. Enter invalid login credentials multiple times.
2. Try logging in with an empty username.
3. Transfer money with insufficient balance.
4. Enter a negative transfer amount.
5. Refresh the page during a transaction.
6. Click the transfer button multiple times.
7. Check whether the transaction is duplicated.
8. Try using the application on different browsers.
During this process, the tester may discover defects that were not covered by existing test cases.








learn.microsoft.com


How exploratory testing works
The typical process is:

Step 1: Understand the application

The tester understands the application's functionality and business requirements.

Step 2: Define a testing objective

Example:

"Explore the payment functionality to identify transaction failures and unexpected behavior."

Step 3: Start an exploratory testing session

The tester launches the application and begins exploring its functionality.

Step 4: Perform testing

The tester performs different operations without strictly following predefined test cases.

Step 5: Record observations

The tester documents:
- Actions performed.
- Issues identified.
- Unexpected application behavior.
- Screenshots.
- Notes and observations.
Step 6: Create bugs

If a defect is discovered, the tester creates a bug and provides supporting evidence.

Step 7: Review results

The team reviews the findings and determines whether additional test cases should be created.
Exploratory testing in Azure Test Plans
Azure Test Plans provides exploratory testing capabilities through exploratory testing sessions and the Test & Feedback extension.

The Test & Feedback extension can be used with supported browser workflows to capture feedback and evidence while exploring an application.






















10











Features of exploratory testing
1. Exploratory sessions

Testers can organize their exploratory activities into sessions.

A session can have a specific objective, such as testing payment functionality.

2. Capture screenshots

Testers can capture screenshots to provide evidence of application issues.

3. Create bugs

Testers can create bugs directly from their exploratory testing activities.

4. Capture notes

Testers can record observations and unexpected application behavior.

5. Attach evidence

Supporting evidence can be attached to feedback and bug work items.

6. Link work items

Exploratory testing findings can be associated with relevant work items, such as user stories and bugs.
Exploratory testing vs manual testing
Manual Testing	Exploratory Testing
Often follows predefined test cases	Does not require predefined detailed test cases
Steps are documented before execution	Test scenarios evolve during execution
Expected results are defined in advance	Tester investigates unexpected behavior
Structured execution	Flexible execution
Useful for requirement validation	Useful for discovering unknown defects

Important: Exploratory testing is itself a type of manual testing. It is not a completely separate testing category.
Advantages of exploratory testing
- Helps identify unexpected defects.
- Useful when requirements are incomplete.
- Encourages creative thinking.
- Helps discover usability problems.
- Requires less initial test case preparation.
- Useful for testing new application features.
Limitations
- Testing coverage can be difficult to measure.
- Results may depend on tester experience.
- Reproducing defects can be challenging if actions are not recorded.
- It is not ideal as the only approach for repetitive regression testing.
- Documentation can be less structured.
Interview scenario
Question: How would you perform exploratory testing for a banking application?

Answer:

"First, I understand the banking application's main functionalities. Then I define an objective for the exploratory testing session. For example, I explore fund transfers by trying valid and invalid amounts, insufficient balance, duplicate submissions, and session timeouts. I record observations, capture screenshots, and create bugs in Azure DevOps whenever I identify unexpected behavior. I also convert important discovered scenarios into reusable test cases for future regression testing."

7. Automated Testing Integration with Azure Test Plans
What is automated testing?
Automated testing is a software testing approach where test scripts and automation frameworks execute test cases automatically without requiring a tester to perform every step manually.

Automation is especially useful for:
- Regression testing.
- Repeated test execution.
- API testing.
- UI testing.
- Smoke testing.
- Integration testing.
Azure Test Plans can integrate with automated testing frameworks and Azure Pipelines.
Common automation tools
Tool	Purpose
Selenium	Browser UI automation
Playwright	Web application automation
Cypress	Frontend testing
JUnit	Java unit testing
TestNG	Java testing framework
NUnit	.NET testing framework
PyTest	Python testing framework
Postman/Newman	API testing

How automated testing integrates with Azure Test Plans
Consider an application developed using Java.

The development team commits code to Azure Repos.

Azure Pipeline automatically:
1. Downloads the source code.
2. Compiles the application.
3. Runs unit tests using JUnit or TestNG.
4. Builds the application.
5. Executes automated UI or API tests.
6. Publishes test results to Azure DevOps.
7. Makes test results available for analysis.








ajmerainfotech.medium.com


Automated testing workflow
Developer
    |
    v
Azure Repos
    |
    v
Azure Pipeline Trigger
    |
    v
Build Application
    |
    v
Run Automated Tests
    |
    v
JUnit / TestNG / Selenium
    |
    v
Generate Test Results
    |
    v
Publish Test Results
    |
    v
Azure DevOps Test Results
    |
    v
Analyze Passed / Failed Tests


Integration using Azure Pipelines
Azure Pipelines provides tasks for executing automated tests and publishing their results.

Two important tasks are:
1. VSTest@3
2. PublishTestResults@2
1. VSTest task
VSTest@3 is used to execute tests using the Visual Studio Test Platform.

It is commonly used for .NET test execution and supported test assemblies.

Example:
steps:
- task: VSTest@3
  inputs:
    testSelector: 'testAssemblies'
    testAssemblyVer2: |
      **\*test*.dll
      !**\obj\**
    searchFolder: '$(System.DefaultWorkingDirectory)'


This task discovers and executes matching test assemblies.
2. PublishTestResults task
PublishTestResults@2 publishes test result files to Azure DevOps.

It supports formats such as:
- JUnit.
- NUnit.
- VSTest.
- XUnit.
- CTest.
Example:
steps:
- task: PublishTestResults@2
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: '**/TEST-*.xml'
    searchFolder: '$(System.DefaultWorkingDirectory)'
    mergeTestResults: true
    failTaskOnFailedTests: true


Explanation:
Property	Meaning
testResultsFormat	Format of the test result files
testResultsFiles	Location or pattern for result files
searchFolder	Directory where results are searched
mergeTestResults	Combines results into one report
failTaskOnFailedTests	Fails the task when tests fail

Important: The automation framework must generate the result files before publishing them. PublishTestResults@2 does not execute tests; it only publishes existing results.
3. Example: Java Maven project with JUnit
Suppose your project uses Maven and JUnit.

The Maven Surefire plugin executes unit tests and generates JUnit XML reports.

Default report location:
target/surefire-reports/


Azure Pipeline YAML:
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: Maven@4
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean test'
    publishJUnitResults: true
    testResultsFiles: '**/surefire-reports/TEST-*.xml'

- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    failTaskOnFailedTests: true


Here:
- Maven executes the tests.
- JUnit performs test execution.
- Surefire generates XML reports.
- Azure Pipelines publishes the results.
- Test results become visible in the pipeline's Tests tab.
Note: Maven@4 can publish JUnit results itself when publishJUnitResults is enabled. The separate publishing task is shown to explain the publishing mechanism; in a production pipeline, avoid unintentionally publishing the same results twice.
4. Example: Selenium automation
Suppose Selenium is used to test an application's login page.

Automation script:
@Test
public void verifyLogin() {

    WebDriver driver = new ChromeDriver();

    driver.get("https://example.com/login");

    driver.findElement(By.id("username"))
          .sendKeys("testuser");

    driver.findElement(By.id("password"))
          .sendKeys("password123");

    driver.findElement(By.id("login"))
          .click();

    Assert.assertTrue(
        driver.getTitle().contains("Dashboard")
    );

    driver.quit();
}


The Selenium script:
1. Opens the browser.
2. Navigates to the login page.
3. Enters credentials.
4. Clicks the login button.
5. Verifies the dashboard.
6. Passes or fails the test.
The automation framework generates test results, which Azure Pipelines can publish.
Automated test cases vs manual test cases in Azure Test Plans
Azure Test Plans allows manual test cases to be associated with automation.

Important concepts:

Automated Test Name

The name of the automated test method or test that is executed by the automation framework.

Automated Test Storage

The assembly or test package containing the automated test.

Automated Test Type

The type of automation framework or test adapter associated with the automated test.

These fields help associate a Test Case work item with its corresponding automated test.
How to associate an automated test with a test case
A typical workflow is:
1. Create a test case in Azure Test Plans.
2. Define the test case steps and expected results.
3. Implement the corresponding automation script.
4. Configure the automation framework in the build.
5. Build and execute the automation tests through Azure Pipelines.
6. Associate the automated test with the Azure Test Case work item using supported test association mechanisms.
7. Execute the automated test.
8. Publish test results.
9. Review the execution results.
The exact association and execution workflow depends on the framework, test runner, pipeline, and Azure DevOps configuration.
Manual testing vs automated testing
Manual Testing	Automated Testing
Tester executes test cases	Automation scripts execute tests
No scripting required	Programming/scripting required
Suitable for exploratory testing	Suitable for repetitive testing
Slower for large regression suites	Faster for repeated execution
Human interaction	Tool-based execution
Useful for usability testing	Useful for regression and API testing

Benefits of automated testing integration
- Faster test execution.
- Continuous testing during CI/CD.
- Early defect identification.
- Reusable test scripts.
- Better regression coverage.
- Centralized test result reporting.
- Reduced repetitive manual effort.
- Better release quality.

7.1 On-demand automated test execution
Azure Test Plans also supports running associated automated tests directly from Test Plans.

For example:
1. Create automated test scripts.
2. Build the test project using Azure Pipelines.
3. Associate automated test methods with Azure Test Case work items.
4. Configure the build and release pipeline in the test plan.
5. Select the automated test cases.
6. Choose the automated execution option.
7. Azure DevOps triggers the configured pipeline.
8. Review the automated test results.
This is useful when QA engineers want to execute a selected group of automated tests without manually running the entire regression suite.

An important distinction: Azure Test Plans manages test planning and association; Azure Pipelines provides the execution infrastructure. 

Microsoft Learn+1

7.2 Azure Test Plans vs Azure Pipelines
This is a frequently asked DevOps interview question.
Azure Test Plans	Azure Pipelines
Test management tool	CI/CD automation tool
Creates test plans	Creates build and deployment pipelines
Manages test suites	Executes pipeline jobs
Manages test cases	Executes automated tests
Supports manual testing	Supports automated testing
Tracks test execution	Publishes pipeline test results
Helps track requirement coverage	Helps automate software delivery

How they work together:

Azure Test Plans organizes test cases and testing activities, while Azure Pipelines executes automated tests and publishes their results.
7.3 How test results appear in Azure DevOps
After a pipeline executes automated tests:
1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select the pipeline.
4. Open the completed pipeline run.
5. Navigate to the Tests tab.
6. Review passed and failed tests.
7. Open failed tests to inspect error details.
8. Investigate the failure and fix the issue.








learn.microsoft.com


You can also review test results through the Test Plans Runs hub and associated test reports, depending on how the tests were executed and associated.

8. Test Configurations in Azure Test Plans
This is an additional topic worth preparing for interviews.
What are test configurations?
Test configurations allow QA engineers to execute the same test cases under different environments, browsers, operating systems, or hardware configurations.

For example, suppose an application needs to work on multiple browsers.

You can create configurations such as:
- Chrome on Windows.
- Firefox on Windows.
- Edge on Windows.
- Chrome on Linux.
Instead of creating separate test cases for each browser, you can execute the same test cases using different configurations.
Example
Test Case: Verify login functionality.
Configuration	Result
Chrome + Windows	Passed
Firefox + Windows	Passed
Edge + Windows	Failed
Chrome + Linux	Passed

This helps identify browser-specific issues.
Configuration variables
A configuration can contain variables such as:
Variable	Value
Browser	Chrome
Operating System	Windows
Environment	QA
Application Version	1.0

Benefits
- Supports cross-browser testing.
- Supports cross-platform testing.
- Reduces duplicate test cases.
- Helps identify environment-specific defects.
- Improves testing coverage.
9. Shared Parameters and Shared Steps
These are important supporting features of Azure Test Plans.
Shared Parameters
Shared parameters allow the same test data to be reused across multiple test cases.

Example:

You have multiple login test cases that need different usernames and passwords.

Instead of creating the same data repeatedly, create a shared parameter set.
Username	Password	Expected Result
user1	Valid123	Success
user2	Valid456	Success
user3	Invalid123	Failure

Shared Steps
Shared steps allow common testing steps to be reused in different test cases.

Example:

A login procedure is required in 20 different test cases.

You create one shared step containing:
1. Open application.
2. Enter username.
3. Enter password.
4. Click Login.
You can reuse it in all 20 test cases.
Shared Steps vs Shared Parameters
Shared Steps	Shared Parameters
Reuse test execution steps	Reuse test data
Contains actions	Contains input values
Reduces duplicate instructions	Reduces duplicate data
Example: Login steps	Example: Username/password combinations

10. Requirements Traceability in Azure Test Plans
What is requirements traceability?
Requirements traceability means establishing relationships between business requirements, test cases, test execution results, and bugs.

It helps ensure that every important requirement is tested.
Example
Suppose the product owner creates a user story:

"Users should be able to transfer money between bank accounts."

The QA team creates test cases associated with this user story.
User Story	Test Case	Result
Money transfer	Valid transfer	Passed
Money transfer	Insufficient balance	Passed
Money transfer	Invalid account	Failed
Money transfer	Negative amount	Passed

If the invalid account test fails, a bug can be linked to the test case.
Traceability flow
Requirement / User Story

Money transfer functionality

Test Cases

Valid transfer, invalid account, insufficient balance

Test Execution

Passed / Failed results

Bug / Defect

Created and linked to failed test


Benefits
- Ensures all requirements are tested.
- Identifies missing test coverage.
- Helps track defects.
- Improves release quality.
- Makes audits and compliance easier.
Azure DevOps supports links between test cases, requirements, test suites, and bugs. 

Microsoft Learn+1

11. Azure Test Plans in a Real-Time DevOps Project
Let's understand how Azure Test Plans fits into an actual software development project.
Scenario: Banking application
Suppose your organization is developing a banking application.

The application includes:
- Customer login.
- Account management.
- Fund transfers.
- Transaction history.
- Payment processing.
The development team uses Azure DevOps.
Tools used
Azure DevOps Component	Purpose
Azure Boards	Requirement and task management
Azure Repos	Source code management
Azure Pipelines	CI/CD automation
Azure Test Plans	Test management
Azure Artifacts	Package management

End-to-end project workflow








dev4side.com


Step 1: Requirement creation

The business analyst creates user stories in Azure Boards.

Example:

"As a banking customer, I should be able to transfer money to another account."

Step 2: Development

Developers write application code and push it to Azure Repos.

Step 3: CI pipeline

Azure Pipelines automatically:
- Pulls source code.
- Compiles the application.
- Runs unit tests.
- Performs code quality checks.
- Builds application packages.
Step 4: Test plan creation

The QA team creates a test plan:

Banking Application – Sprint 1

Step 5: Test suite creation

The QA team creates:
- Login Test Suite.
- Account Management Test Suite.
- Fund Transfer Test Suite.
- Transaction History Test Suite.
Step 6: Test case creation

The QA team creates test cases for each functionality.

Example:

Fund Transfer Test Suite:
- Verify successful fund transfer.
- Verify insufficient balance.
- Verify invalid beneficiary account.
- Verify duplicate transactions.
Step 7: Testing

The QA team executes the manual test cases and records results.

Automated tests can also be executed through Azure Pipelines.

Step 8: Defect management

If a test fails, QA creates a bug in Azure Boards and links it to the relevant test case.

Step 9: Bug fixing

Developers fix the defect and push the updated code.

Step 10: Retesting

QA executes the failed test case again to verify the fix.

Step 11: Regression testing

The QA team executes the regression suite to ensure that existing functionality is not affected.

Step 12: Release approval

After successful testing and satisfaction of release criteria, the team proceeds with production deployment.
Interview answer: Explain Azure Test Plans in your project.
"I use Azure Test Plans as a centralized test management solution. We create test plans based on releases or sprints and organize test cases into different suites according to application modules. Testers execute manual test cases and update their results as Passed, Failed, or Blocked. Whenever we identify a defect, we create a bug in Azure Boards and link it to the corresponding test case. For automation, we integrate our test frameworks with Azure Pipelines and publish test results so that the team can monitor testing progress and application quality."

12. Important Azure Test Plans Interview Questions and Answers
These are important questions to prepare for Azure DevOps Engineer, DevOps Engineer, and Azure Cloud Engineer interviews.
Q1. What is Azure Test Plans?
Answer:

Azure Test Plans is a test management service in Azure DevOps used to plan, organize, execute, and track software testing activities.

It supports manual testing, exploratory testing, user acceptance testing, and automated testing integration.

It provides test plans, test suites, test cases, test runs, test results, and reporting capabilities.
Q2. What is the difference between a test plan and a test suite?
Answer:

A test plan is a high-level container used to organize testing activities for a sprint, release, or milestone.

A test suite is a collection of related test cases within a test plan.

For example:
- Test Plan: Banking Application Release 1.0.
- Test Suite: Login Testing.
- Test Cases: Valid login, invalid login, password reset.
Q3. What are the three types of test suites?
Answer:
1. Static Test Suite – Test cases are manually added.
2. Requirement-Based Test Suite – Test cases are associated with requirements or user stories.
3. Query-Based Test Suite – Test cases are dynamically included based on work item query conditions.
Q4. What is a test case?
Answer:

A test case is a documented set of testing steps, inputs, preconditions, and expected results used to verify application functionality.

For example, testing whether a user can log in using valid credentials.
Q5. What is a test run?
Answer:

A test run is an execution record containing one or more test case executions.

It records execution details, test results, and other information such as the tester and execution time.
Q6. What is the difference between a test run and a test result?
Answer:

A test run represents the overall execution session, whereas a test result represents the outcome of an individual test case execution.

For example, if we execute 20 test cases in one test run, each test case has its own execution result.
Q7. What happens when a test case fails?
Answer:

When a test case fails, the QA engineer records the actual result, captures screenshots or logs, and creates a bug in Azure Boards.

The bug is assigned to a developer. After the developer fixes it, QA performs retesting and updates the test result.
Q8. What is exploratory testing?
Answer:

Exploratory testing is a testing approach where testers explore application functionality without following predefined detailed test cases.

Azure DevOps provides the Test & Feedback browser extension to capture screenshots, record observations, and report bugs during exploratory testing.
Q9. What is the Test & Feedback extension?
Answer:

Test & Feedback is a browser extension for Chrome and Microsoft Edge that helps testers perform exploratory testing and collect stakeholder feedback.

It supports:
- Screenshot capture.
- Screen recording.
- Notes and comments.
- Bug creation.
- Diagnostic information collection.
- Work item association.
Q10. What is automated testing integration?
Answer:

Automated testing integration means connecting automated testing frameworks with Azure Pipelines and Azure Test Plans.

For example, we can use Selenium, JUnit, TestNG, or PyTest to automate application testing.

Azure Pipelines executes the automated tests and publishes test results to Azure DevOps.
Q11. What is PublishTestResults@2?
Answer:

PublishTestResults@2 is an Azure Pipeline task used to publish automated test results to Azure DevOps.

It supports formats such as JUnit, NUnit, VSTest, and XUnit.

The results can be viewed in the Tests tab of the pipeline run.
Q12. What is VSTest@3?
Answer:

VSTest@3 is an Azure Pipelines task used to execute tests using the Visual Studio Test Platform.

It is commonly used to execute .NET unit and functional tests.
Q13. Can we integrate Selenium with Azure Test Plans?
Answer:

Yes. Selenium automated tests can be integrated with Azure Test Plans through Azure Pipelines.

We create Selenium scripts, execute them through the pipeline, publish test results, and associate automated test methods with test case work items for traceability.
Q14. What is the difference between manual and automated testing?
Answer:

Manual testing requires testers to execute test steps manually, whereas automated testing uses scripts and testing frameworks to execute test scenarios automatically.

Manual testing is useful for exploratory and usability testing, while automation is useful for regression testing and repetitive test execution.
Q15. What is requirement-based testing?
Answer:

Requirement-based testing involves creating and associating test cases with specific requirements or user stories.

It helps track whether all business requirements have been tested.
Q16. What are shared steps?
Answer:

Shared steps are reusable groups of test steps that can be used in multiple test cases.

They reduce duplication and simplify test case maintenance.
Q17. What are shared parameters?
Answer:

Shared parameters allow testers to reuse test data across multiple test cases.

For example, different username and password combinations can be maintained in a shared parameter set.
Q18. Can we execute the same test case multiple times?
Answer:

Yes. Azure Test Plans allows test cases to be executed multiple times.

This is useful for regression testing, retesting bug fixes, and testing across different configurations.
Q19. What is regression testing?
Answer:

Regression testing verifies that new code changes or bug fixes have not affected existing application functionality.

For example, after modifying the login module, we execute existing login and related test cases to ensure everything works correctly.
Q20. How do Azure Test Plans and Azure Pipelines work together?
Answer:

Azure Test Plans manages test cases and testing activities, while Azure Pipelines automates the execution of tests as part of CI/CD.

The pipeline executes the automated tests and publishes results to Azure DevOps, where the team can analyze test quality and progress.
Q21. What is test configuration?
Answer:

Test configuration allows the same test cases to be executed across different environments, browsers, operating systems, or other configurations.

For example, Chrome on Windows and Firefox on Linux.
Q22. What is UAT?
Answer:

UAT stands for User Acceptance Testing.

It is performed to verify whether the application meets business requirements and customer expectations before production release.

Azure Test Plans allows teams to create UAT test plans, assign testers, and track execution results.
Q23. What is test traceability?
Answer:

Test traceability establishes relationships between requirements, test cases, test results, and bugs.

It ensures that business requirements are covered by testing and helps track defects associated with those requirements.
Q24. Can we use Azure Test Plans without Azure Pipelines?
Answer:

Yes. Azure Test Plans supports manual and exploratory testing independently.

However, Azure Pipelines is commonly used when we need automated test execution as part of CI/CD.
Q25. Where can we see automated test results?
Answer:

We can view automated test results in the Tests tab of an Azure Pipeline run. We can also review associated test results through the Azure DevOps Test Runs hub.

13. Practical Troubleshooting Scenarios
These questions are particularly useful for experienced DevOps interviews.
Scenario	Possible troubleshooting approach
Test case is not executing	Check test case assignment, configuration, and execution permissions
Automated tests are not appearing	Verify test discovery, framework adapters, and test result publishing
Pipeline shows no test results	Check whether XML or TRX reports are generated and whether publishing paths are correct
All automated tests are failing	Check application availability, environment variables, credentials, and dependencies
Selenium tests fail in pipeline	Check browser installation, WebDriver compatibility, headless configuration, and network access
Test case is not associated with requirement	Verify work item links and requirement-based suite configuration
Test results are duplicated	Check whether multiple pipeline tasks publish the same report files
Test execution is blocked	Check application availability, test data, dependent services, and environment readiness
Test passes locally but fails in pipeline	Compare runtime versions, environment variables, permissions, and configuration

Scenario 1: Automated tests pass locally but fail in Azure Pipeline. What will you check?
Answer:

First, I compare the local and pipeline environments.

I check:
1. Java or .NET runtime versions.
2. Browser and WebDriver versions.
3. Environment variables.
4. Application URL and connectivity.
5. Test data and credentials.
6. Dependency versions.
7. Pipeline agent configuration.
8. Logs and stack traces.
Then I identify the difference and fix the pipeline or test configuration.
Scenario 2: Pipeline is successful, but test results are not visible. What will you do?
Answer:

I check whether the automation framework generated test reports.

Then I verify:
- Report format.
- Report file location.
- File matching pattern.
- PublishTestResults task configuration.
- Pipeline task execution status.
For example, if the framework generates JUnit XML reports under target/surefire-reports/, I verify that the publishing task points to the correct directory.
Scenario 3: A developer fixed a bug, but the test still fails. What will you do?
Answer:

I first reproduce the issue and review the latest application build.

Then I check whether the fix was deployed to the correct environment, whether the correct test data is used, and whether the issue is still reproducible.

If it still fails, I attach updated evidence and communicate the findings to the developer.
Scenario 4: How do you ensure all requirements are tested?
Answer:

I use requirement-based test suites and associate test cases with the corresponding user stories or requirements.

I review requirement coverage and identify requirements without associated test cases or execution results.

14. Important Azure Test Plans Concepts – Quick Revision
Topic	Remember this
Azure Test Plans	Test management solution
Manual Testing	Human executes test cases
Test Case	Testing instructions and expected results
Test Suite	Collection of test cases
Test Plan	Container for organizing testing
Static Suite	Manually selected test cases
Requirement-Based Suite	Test cases associated with requirements
Query-Based Suite	Query-driven test case collection
Test Run	Execution record
Test Result	Individual execution outcome
Exploratory Testing	Testing without predefined detailed test cases
Test & Feedback	Browser extension for exploratory testing
Shared Steps	Reusable testing instructions
Shared Parameters	Reusable test data
Test Configuration	Browser/OS/environment configuration
UAT	User Acceptance Testing
VSTest@3	Executes supported tests using Visual Studio Test Platform
PublishTestResults@2	Publishes test results
Selenium	Browser automation
JUnit	Java testing framework
PyTest	Python testing framework
Traceability	Requirement-to-test-to-defect relationships

15. Most Important Topics to Prepare for Interviews
Recommended preparation order
Priority	Topic
Very High	Azure Test Plans fundamentals
Very High	Test Plans vs Test Suites vs Test Cases
Very High	Static, Requirement-Based and Query-Based Suites
Very High	Manual test execution
Very High	Test Runs and Test Results
Very High	Automated testing with Azure Pipelines
High	PublishTestResults@2
High	Exploratory Testing
High	Test & Feedback extension
High	Bug creation and tracking
High	Requirement traceability
Medium	Shared Steps and Parameters
Medium	Test Configurations
Medium	Test reporting and metrics

16. Official Microsoft Documentation
Use these resources for practical learning and interview preparation.
1. Azure Test Plans – Official Documentation – Complete documentation.
2. What is Azure Test Plans? – Fundamentals and architecture.
3. Create and Manage Test Plans – Practical test plan creation.
4. Set Up Automated Testing – Automation integration.
5. Test Plans Licensing and Permissions – Access and permissions.

Final interview preparation advice
For an Azure DevOps Engineer interview, concentrate particularly on these three practical workflows:
1. Manual testing: Create a test plan → Create a suite → Create test cases → Execute → Record results → Create bugs.
2. Exploratory testing: Install Test & Feedback → Explore application → Capture evidence → Create bugs.
3. Automated testing: Write automation scripts → Integrate with Azure Pipelines → Execute tests → Publish results → Analyze failures.
One additional point worth remembering: full test management capabilities, such as creating and managing test plans and suites, generally require Basic + Test Plans access or an eligible Visual Studio subscription. Basic access supports manual test execution and result viewing, subject to permissions. 

Microsoft Learn+1

These three workflows are more important in practical interviews than simply memorizing definitions.
