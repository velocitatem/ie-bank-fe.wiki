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
13. The system must handle errors gracefully and provide appropriate user feedback.
15. The backend API must return responses in JSON format.
16. The system must support integration with Azure for deployment and monitoring.
17. The country field must be given in the ISO 3166 standard, otherwise will not be accepted
```mermaid
sequenceDiagram
    participant User
    participant HomePage
    participant Router

    User->>HomePage: Click "View Accounts"
    HomePage->>Router: goToAccounts()
    Router->>User: Navigate to /accounts
```


### Non-functional requirements

#### Security

1. Data entered by users must be encrypted in transit using HTTPS.
2. The system must use a secure database to store account information.
1. Branch Protection must be setup adequately in order to prevent malicious actors from adding unwanted code.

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
5. Development tools must be chosen based on their cost-efficiency.

#### System maintenance and support

1. The system must provide clear logging to assist with debugging.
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

From this we can further note the details of the SDLC and how branches should be deployed in accordance to rules to be specified in the deployment workflows. In which, the development environment should be deployed when merging into the `dev` branch and the UAT should be deployed when any updates are done to the `main` branch via pull request. These workflows should also be triggered manually.

### GUI mockups
A simple mockup such as this one serves as an intuitive guide for what the accounts page should look like. In addition to this a welcome page mockup is added.


![Untitled Diagram drawio(1)](https://github.com/user-attachments/assets/e3588fe2-f7d7-4a21-ae65-e15034b1dd04)

![Screenshot 2024-10-15 at 13-20-55 Welcome to Our Financial Services](https://github.com/user-attachments/assets/2ee98226-3002-4418-933f-fa5f0376ba7c)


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
- **Tests to be Performed**: Testing will include unit tests for backend logic, functional tests to verify account creation and validation, and integration tests to confirm that all components work seamlessly together. All routes in the backend should be tested under functional testing paradigms. As mentioned a test coverage of the global backend project should be at least 75%, accounting for files for which coverage is counted but cannot be tested directly.

Given the limited time and resources available for testing in this assignment, the focus will be on the backend API. Unit tests and functional tests must be created for the new account management features, including the addition of the country field.
