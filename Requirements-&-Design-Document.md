## Introduction

### General System Description

The bank account management system is being developed to provide enhanced capabilities for managing customer bank accounts at IE University. The software upgrade is necessary to support additional features requested by business analysts, including better account management, new field support, and improved user interaction.

Key features and capabilities of the software include:

- A home page that can access the Accounts page with a button.
- The ability to add a new field for the country in bank account data.
- Seamless integration into the current IT infrastructure for User Acceptance Testing (UAT).

The software is intended to improve user experience, provide more flexibility in managing accounts, and support testing before deployment to production.

### System Context

The software product will run as part of the existing IE Bank infrastructure. It integrates with the current backend services for account management. The product will operate as a web application accessible via standard browsers. It will require a backend API to manage bank accounts and integrate new functionalities connecting to a Postgres Database. Expected users include bank employees, business analysts, and IT staff. The system will be deployed in both dev and UAT environments.

### Assumptions

- The hardware and software platforms required for the web application are available (provided Azure hosting).
- Personnel for testing the system in UAT are available.
- Users have access to modern web browsers for accessing the web application.

### Constraints

- The application is expected to be built using technologies currently supported by the IT department (e.g., Azure, GitHub flow).
- The schedule requires that the UAT environment be deployed promptly for business analysts to start testing.
- GitHub-based secrets management, vulnerable to leakage.
- Python used for backend, more optimal languages such as JavaScript or a .NET framework would be better for scalability.

## Software Requirements

### Functional requirements

1. The web application must display a home page when the root URL is accessed.
2. The home page must provide a button to navigate to the Accounts page.
3. The system must allow the user to add a new bank account.
4. The user must be able to specify the country when creating a new bank account.
5. The backend API must support the creation of a bank account with a country field.
6. The system must support GitHub flow as the branch-based workflow strategy.
7. The system must include unit tests for backend API endpoints.
8. The system must include functional tests for backend API features.
9. Total test coverage must be over 75%.
10. The UAT environment must mimic the production environment configuration.
11. The backend API must be integrated with a database to store account information.
12. The system must display a confirmation message after successfully creating a new account.
13. The system must handle errors gracefully and provide appropriate user feedback.
14. The system must provide basic account search functionality.
15. The backend API must return responses in JSON format.
16. The system must support integration with Azure for deployment and monitoring.

### Non-functional requirements

#### Security

1. Data entered by users must be encrypted in transit using HTTPS.
2. The system must use a secure database to store account information.

#### Availability and reliability

1. Maintenance windows must be communicated in advance to users.
2. The system must ensure a 99% uptime during business hours.
3. The application must be able to recover from minor outages within 5 minutes.

#### Recoverability

1. The system must support automated recovery from server failures.
2. Backup data must be available to restore accounts in case of a disaster.
3. The system must allow recovery testing every quarter.
4. User data must be recoverable within an hour of a failure.
5. The system must log recovery actions for audit purposes.

#### Business Continuity

1. The UAT environment must be available to test disaster recovery scenarios.
2. The application must provide fallback procedures in case of major outages.
3. Essential business functions must continue without interruption during disasters.
4. Users must be informed about any business continuity actions taken.

#### Cost management

1. The project must use existing cloud infrastructure to minimize costs.
2. Usage of Azure resources must be monitored to avoid unexpected charges.
3. The system must be designed for cost-effective scaling in the future.
4. Monthly budget reviews must be conducted to ensure financial control.
5. Development tools must be chosen based on their cost-efficiency.

#### System maintenance and support

1. The system must provide clear logging to assist with debugging.
2. Azure Monitor must be used to track system health.
3. Application Insights must be integrated for monitoring.
4. The UAT environment must mirror the production environment for accurate support.
5. System maintenance must be documented and communicated to relevant personnel.

## Software modelling

### Use Case and Sequential model

| Use Case Name  | Access Home Page                                                                                                                                                                               |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summary        | The user must be able to access the home page of the application by entering the root URL.                                                                                                     |
| Basic Flow     | The use case starts when the user enters the root URL. The system displays the home page. The user clicks on the button to go to the Accounts page. The system navigates to the Accounts page. |
| Preconditions  | The web application must be deployed and running.                                                                                                                                              |
| Postconditions | The user can access the Accounts page.                                                                                                                                                         |

| Use Case Name  | Create Bank Account                                                                                                                                                                                                                                                                                                                |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summary        | The user must be able to create a new bank account by providing the required information, including the country field.                                                                                                                                                                                                             |
| Basic Flow     | The use case starts when the user navigates to the Accounts page. The user clicks on the "Create Account" button. The system displays a form. The user fills in the required information, including the country field. The user submits the form. The system creates the bank account. The system displays a confirmation message. |
| Preconditions  | The user must be logged in and have access to the Accounts page. (TBD)                                                                                                                                                                                                                                                             |
| Postconditions | The user successfully creates a new bank account, and the system stores the information in the database.                                                                                                                                                                                                                           |

### Entity relationship diagram

```mermaid
erDiagram
  Account {
    int id PK
    string name
    string account_number
    float balance
    string currency
    string country
    string status
    datetime created_at
  }

  User {

  }



  User ||--o{ Account : "creates"

```

The Entity Relationship Diagram (ERD) for the bank account management system is shown below:



**Description**: The ERD includes the following entities:

- **User**: Represents the user interacting with the system.
- **Account**: Represents a bank account with details such as account number, balance, currency, country, status, and creation date.
  &#x20;

Relationships:

- A **User** can create multiple **Accounts**.

### Data flow diagram

```mermaid
graph TD
    User[User] -->|Creates| Account[Account]
    User -->|Views| Account
    UAT[User Acceptance Testing Environment] -->|Validates| Account
    Backend[Backend API] -->|Manages| Account
    Account -->|Data Stored| Database[Postgres Database]
```



## Design

### Infrastructure Architecture design

![Untitled Diagram drawio](https://github.com/user-attachments/assets/3973e967-bf41-4e9f-bc7e-9307bf5bade4)



### GUI mockups

### Environments design

The proposed system requires the following environments:

- **Local Development Environment**: Used by developers to implement new features and fix bugs. The local environment includes a local server, code editor, and version control system.
- **Cloud Development Environment**: Hosted on Azure for developers to collaborate on the project, enabling shared access and integration testing.
- **User Acceptance Testing Environment**: Mimics the Production Environment and is used by business analysts to validate the application before release.

### Release strategy

The release strategy for the application includes deploying code and infrastructure components to each environment using Azure. The GitHub flow strategy will be used to ensure that code changes are reviewed before being merged. The release will proceed from the local development environment to cloud development, and finally to the UAT environment for business validation.

## Software Quality Assurance (SQA)

### Test plan

- **Testing Approach**: The entire system will be tested by grouping major software features and writing unit tests for each component. Functional tests will be used to verify that the backend API works as expected.
- **Tests to be Performed**: Testing will include unit tests for backend logic, functional tests to verify account creation and validation, and integration tests to confirm that all components work seamlessly together.

Given the limited time and resources available for testing in this assignment, the focus will be on the backend API. Unit tests and functional tests must be created for the new account management features, including the addition of the country field.
---
## Introduction

### General System Description

<!-- TODO: Provide a Product Description.

- Describe why the software (or upgrade) is being developed,  
- List the most important features and capabilities,  
- What is the software project intended to accomplish (objectives) 

This section should also summarize the decision to develop software of a particular type. 
For some software types, certain sections are not applicable
 -->

### System Context

<!-- TODO: Describe the context where this software product will run. Does it require other software? Expected number of users? Any other context relevant for the document
 -->

### Assumptions

<!-- TODO: Provide a list of assumptions that are made in the design of the software.

Assumptions are statements about future situations, beyond the control of the project, 
whose outcome influence the success of a project. Identify basic assumptions upon which 
the specific software requirements depend such that if the assumptions change, the 
requirements also change.

Assumptions include:  
- Availability of a hardware / software platform  
- Developments in technology  
- Availability of personnel 
- Availability of specific equipment
 -->

### Constraints

<!-- TODO: Provide a list of constraints that are imposed on the design of the software.

Constraints are conditions outside the control of the project that limit the design 
alternatives. Describe any high level items that limit the developer's options for designing 
the software such as: 
- Standards (including hardware and software) Imposed on the Solution  
- Schedule  
- Budget  
- Preferred Software Programming Language(s)  
- Required Development Tools  
- Handling of Security Requirements (if any)  
- Potential Risks 
- Policy and Regulation
 -->

## Software Requirements
### Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

### Non-functional requirements

#### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

#### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

#### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

#### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

#### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

#### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload

-->

## Software modelling

### Use Case and Sequential model

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

## Software Quality Assurance (SQA)

### Test plan

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->
