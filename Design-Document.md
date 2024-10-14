## Introduction

### Product Description

The IE Bank Corporation's bank account management system is undergoing an upgrade to introduce new features that enhance user experience and improve data management. The decision to develop this software focuses on extending the web application’s capabilities while addressing the bank’s business needs, regulatory requirements, and scalability. The upgrade addresses gaps in the current system, particularly adding the "country" field, improving testing and security, and ensuring better deployment practices. 

The primary objectives of this software project are:
- To provide a user-friendly homepage.
- To add the ability for users to enter and manage the country field for bank accounts.
- To enhance overall system reliability, maintainability, and security through better testing and automated deployment.
- To implement a User Acceptance Testing (UAT) environment for testing the features before production deployment.

**Key Features:**
1. Addition of a new country field for account creation.
2. Introduction of a home page for easier navigation.
3. Improved security with encryption in transit and at rest, as well as OAuth-based user authentication.
4. Automated deployment pipelines using GitHub Actions and integration with Azure.
5. Infrastructure as code (IaC) for easy management of cloud resources.

## Assumptions and Constraints

### Assumptions

- The required software platforms (Azure, Node.js, Vue.js, Python, PostgreSQL) and infrastructure will be available and functional throughout the project.
- All personnel involved (developers, testers, business analysts) have the necessary technical skills.
- Azure subscription will be available and affordable for the duration of the project.
- The system's existing codebase is free from significant bugs that could hinder progress.
- Required equipment and development tools are available for use in different environments.

### Constraints

- The system must adhere to industry standards for data security and regulatory compliance, including GDPR.
- Frontend development must use Vue.js, and backend development must use Flask (Python).
- Deployment is restricted to Azure App Services and Azure PostgreSQL databases.
- Project timelines are strictly defined, with the final delivery scheduled for October 14, 2024.
- The system should be budget-friendly, with the infrastructure based on the affordable B1 Azure App Service Plan.
  
## General System Description

### System Context

The IE Bank Account Management System allows users to manage bank accounts through a Model-View-Controller (MVC) architecture. The system consists of:
- **Frontend (Vue.js)**: A user interface where users can create, update, and delete bank accounts.
- **Backend (Flask)**: Provides RESTful APIs for performing operations such as account creation and updates.
- **Database (PostgreSQL)**: Stores all account information, including the new country field.

### Infrastructure Architecture Design

The system is hosted on Microsoft Azure, with separate deployments for development, UAT, and production environments. Each environment includes:
- **Azure App Service**: Hosts both the frontend and backend.
- **Azure PostgreSQL**: Stores bank account data and is configured with high availability.
- **Azure Application Insights**: Monitors system performance and logs errors.

### Environments Design

- **Local Development Environment**: Uses SQLite for testing, Vue.js for the frontend, and Flask for the backend.
- **Cloud Development Environment**: Hosted on Azure with PostgreSQL for the database.
- **User Acceptance Testing (UAT)**: A production-like environment used for validating functionality before the final deployment.

### Release Strategy

The system follows a CI/CD pipeline using GitHub Actions. Code is first deployed to the development environment, followed by UAT for testing. Upon approval, the final code is pushed to production.

## Functional Requirements

1. Create a new bank account with fields for name, currency, and country.
2. Edit account details (name, currency, country).
3. View all accounts, including account number and balance.
4. Delete an account by its unique ID.
5. Query accounts based on specific fields (account number, name, etc.).
6. Display a homepage for navigation.
7. Validate country field selection from a predefined list.
8. Ensure unique account numbers during account creation.
9. Encrypt sensitive data during transmission.
10. Log all transactions and modifications for auditing.
11. Provide user-friendly error messages.
12. Handle 500 concurrent users without performance degradation.
13. Support for RESTful API integration.
14. Automated testing of HTTP methods (GET, POST, PUT, DELETE).
15. Load the frontend dynamically with account details.
16. Ensure only authorized users access account information.
17. Provide real-time updates to the UI.
18. Implement form validation for all input fields.
19. Handle system failures with auto-scaling.
20. Ensure compliance with banking industry regulations.

## Non-functional Requirements

### Security
1. All sensitive data must be encrypted (TLS/SSL).
2. OAuth-based authentication for access control.
3. API requests should be validated for security.
4. Securely store credentials using Azure Key Vault.
5. Implement network security rules to limit database access.

### Availability and Reliability
1. The system must maintain 99.9% uptime.
2. Azure autoscaling should handle traffic spikes.
3. Regular system health checks and load testing.
4. Maintenance should occur outside of peak hours.
5. Backup mechanisms to restore lost data.

### Recoverability
1. Daily backups of all critical data.
2. Disaster recovery plans with 30-minute recovery time.
3. Geographic redundancy for the database.
4. Failover mechanisms in place for application failure.
5. Automated system alerts for critical failures.

### Business Continuity
1. Redundant systems to ensure service during failures.
2. Data replication across regions for resilience.
3. Regular disaster recovery drills.
4. Clear communication protocols during downtime.
5. 24-hour service restoration after major incidents.

### Cost Management
1. Autoscaling to reduce idle costs.
2. Regular cost monitoring with alerts for overruns.
3. Use Azure Reserved Instances to reduce hosting costs.
4. Limit resources in non-production environments.
5. Optimize the usage of Azure resources based on demand.

### System Maintenance and Support
1. Real-time monitoring with Azure Monitor.
2. Apply security patches within 48 hours of release.
3. Regularly review logs to detect potential security threats.
4. Provide comprehensive system documentation for developers.
5. Ensure a 24-hour response time for any production issues.

## Software Modeling

### Use Case and Sequential Model

1. **Register User**: A user registers for a bank account, entering their name, password, and country details.
2. **Create Account**: A user creates an account by providing name, currency, and country.
3. **Edit Account**: A user edits the account information, updating details like name and currency.

### Entity Relationship Diagram

A diagram depicting the relationships between users, accounts, transactions, and countries will be included.

### Data Flow Diagram

A diagram showing the flow of data between the frontend, backend, and database will be included.

## Software Quality Assurance (SQA) Requirements

### Test Plan

The testing plan includes:
- **Unit Testing**: Verifying each individual component (backend functions, APIs).
- **Functional Testing**: Testing the complete system for expected behavior.
- **Integration Testing**: Ensuring smooth interaction between frontend, backend, and database.
- **Load Testing**: Testing system performance under heavy load.
