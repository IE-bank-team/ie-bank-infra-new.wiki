# IE Bank App MVP - Project Wiki

## Home
Welcome to the IE Bank App MVP project wiki! This wiki serves as a comprehensive guide to our cloud-native banking application, designed to provide a seamless digital banking experience. Here, you'll find detailed documentation on the architecture, implementation, deployment, and best practices.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
   - [Application Design](#application-design)
     - [UML Diagram](#uml-diagram)
     - [Sequence Diagram for Identified Use Cases](#sequence-diagram-for-identified-use-cases)
     - [Database Diagram](#database-diagram)
     - [Design Decisions on 12 Factor App Principles](#design-decisions-on-12-factor-app-principles)
3. [Backend Implementation](#backend-implementation)
4. [Frontend Implementation](#frontend-implementation)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Deployment Strategy](#deployment-strategy)
   - [Environment Design](#environment-design)
   - [DevOps Checklist Review](#devops-checklist-review)
   - [DevSecOps with GitHub Security](#devsecops-with-github-security)
7. [Security](#security)
   - [Collaboration with Security Developer](#collaboration-with-security-developer)
   - [Authentication and Authorization](#authentication-and-authorization)
   - [Data Encryption](#data-encryption)
   - [Secure Communication](#secure-communication)
   - [Security Testing](#security-testing)
   - [Compliance and Standards](#compliance-and-standards)
   - [Incident Response Plan](#incident-response-plan)
8. [Reliability](#reliability)
   - [Collaboration with SRE](#collaboration-with-sre)
   - [High Availability](#high-availability)
   - [Backup and Recovery](#backup-and-recovery)
   - [Monitoring and Alerting](#monitoring-and-alerting)
   - [Capacity Planning](#capacity-planning)
   - [Postmortem Culture](#postmortem-culture)
9. [Monitoring and Logging](#monitoring-and-logging)
10. [Microsoft Well-Architected Framework Principles](#microsoft-well-architected-framework-principles)
11. [Collaboration with Slack for Team Productivity](#collaboration-with-slack-for-team-productivity)
12. [Getting Started](#getting-started)
13. [Contribution Guidelines](#contribution-guidelines)

## Project Overview
### Introduction
IE Bank, a fintech startup, is developing a web application aimed at revolutionising the digital banking experience. The app's initial phase focuses on providing users with secure and convenient access to their bank accounts, enabling money transfers, bill payments, and more.

### Objectives
The primary goal is to launch a Minimum Viable Product (MVP) that incorporates essential features while adhering to high standards of quality and user experience. Key objectives for the MVP include:

##Product Vision
To be the ultimate digital banking solution that seamlessly blends convenience and security, empowering users to control their financial destiny

##Product Mission
Our mission is to provide a simple, secure, and smart digital banking experience that elevates financial well-being. We're here to simplify your finances, boost your confidence in transactions, and help you reach your financial dreams. We pledge to redefine digital banking, adapt to your evolving needs, and guard your financial security with unwavering commitment.

##Product Vision Board

![image.png](/.attachments/image-3e5d0fef-aab3-4124-8a25-65575b7ade72.png)

##MVP Objectives and Key Results (OKRs)
The OKRs will serve as measurable benchmarks to guarantee the success of the MVP, ensuring that it aligns with our product vision and mission.

###Objective 1: Enhance User Management

**Key Results:**

Increase Admin User Efficiency: Reduce the average time an admin user spends managing bank users by 20%.
User Portal Adoption: Achieve a 80% adoption rate of the user management portal among admin users within the first month of MVP launch.
Successful Onboarding: Ensure 100% successful onboarding of new admin users by providing comprehensive training and documentation.

###Objective 2: Ensure Secure Authentication

**Key Results:**

Implement Basic Authentication: Successfully implement basic user/admin authentication with username and password
Credential Encryption: Achieve 100% encryption and secure storage of user credentials in the database.
Zero Authentication Failures: Aim for zero reported authentication failures within the first month after MVP launch.

###Objective 3: Optimize Account Management Portal

**Key Results:**

User Satisfaction: Achieve a user satisfaction score of at least 4.5 out of 5 for the account management portal.
Transaction Efficiency: Reduce the average time it takes for a bank user to complete a transaction by 15%.
Error Rate Reduction: Minimize account management portal error rates to less than 1% of total transactions.

###Objective 4: Implement Seamless Money Transfer

**Key Results:**

Interbank Transfers: Enable successful interbank transfers with a success rate of 95%.
User Adoption: Achieve a 70% adoption rate of the money transfer feature among bank users within the first two months.
Error Handling: Implement effective error handling, ensuring that less than 2% of money transfers result in errors.

###Objective 5: Establish a Robust Monitoring System

**Key Results:**

Monitoring Deployment: Successfully deploy Azure Monitor and Application Insights in all environments (dev, uat, prod).
Log Analysis Efficiency: Achieve an average log analysis time of less than 5 minutes for critical incidents.
SLI and SLO Definition: Define at least one Service Level Indicator (SLI) and Service Level Objective (SLO) for each infrastructure resource.

##Functional Requirements:

- Implementing a user management portal for admin users.
- Auto-creating an admin account at the initial launch.
- Enabling admin and bank user login with account management features.
- Allowing bank users to view their accounts and perform transactions.

##Non-Functional Requirements:

- Establishing a basic, secure authentication system.
- Designing a user-friendly and functional interface.

The development follows best practices in software engineering and DevOps, with a focus on thorough testing and delivering a product that meets the evolving needs of modern banking customers.

## Architecture

### Overview
The IE Bank application is a full-stack web application composed of a Python Flask backend and a Vue.js frontend. The backend manages API requests, database interactions, and business logic, while the frontend provides a user interface for client-side interactions.

## Backend Implementation

### Technologies Used
- Python, Flask for the API.
- SQLAlchemy for database interactions.
- Unit and functional testing tools.

### Dockerization
The IE Bank app leverages Docker to create containerized environments for its backend, ensuring consistency and efficiency in deployment and scalability. The Docker setup involves:

- **Dockerfile Configuration**: A Dockerfile is present in the backend repository, detailing the steps for building the Flask application's Docker image. This includes setting up the Python environment, installing dependencies from requirements.txt, and defining the entry point for running the Flask app.

- **Containerization Benefits**: By containerizing the backend, we ensure that it runs in an isolated environment with its own dependencies, irrespective of the underlying host. This approach significantly enhances portability and reduces conflicts between different development and production environments.

- **Integration with CI/CD Pipeline**: Dockerization is seamlessly integrated into our CI/CD workflow with GitHub Actions. Each push or pull request triggers the creation of a Docker image, which is then tested and potentially deployed to Azure Web Apps, ensuring a smooth and automated deployment process.

- **Local Development and Testing**: Developers can easily set up their local development environments by running the Docker container. This closely mirrors the production environment, thus reducing discrepancies and potential deployment issues.

## Frontend Implementation

### Technologies Used
- Vue.js for building the user interface.
- BootstrapVue for UI components.
- Node.js for package management.

### Static Web Apps
- The frontend of the IE Bank app is deployed using Azure Static Web Apps, which simplifies hosting and managing Vue.js applications. Azure Static Web Apps integrates source control, deployment, and hosting with GitHub, providing a streamlined development workflow.

## Application Design and UML Diagrams

### Application Architecture Diagram
The Application Architecture Diagram provides a visual representation of the system's structural framework. It highlights the key components and their interconnections within the application, offering an overview of how resources and functionalities are organised and interact.
![Screenshot 2023-12-07 at 17.37.37.png](/.attachments/Screenshot%202023-12-07%20at%2017.37.37-3a5766ff-ac0d-4b12-bc0e-51e443fb43a9.png)

### Component Diagram
The **Component Diagram** presented below illustrates the application's structure, showing components for front end and back end integration for user and admin roles.
![Screenshot 2023-12-09 at 21.00.56.png](/.attachments/Screenshot%202023-12-09%20at%2021.00.56-b3906e09-89cc-42a8-810b-c5533352e4d5.png)

### Sequence Diagrams for Identified Use Cases

The **Use Case Diagram** displayed below outlines the user and admin actors, as well as the various use cases within the IE Bank Platform. While some use cases are shared between them, others remain distinct.
![Screenshot 2023-12-08 at 15.50.57.png](/.attachments/Screenshot%202023-12-08%20at%2015.50.57-106b57bb-ccfa-4564-859e-2ff6f22a535d.png)
The **Activity Flow Diagram** presented below illustrates the sequence of operations, including user and admin login, account creation, and transaction processing. It demonstrates how these actions are collectively managed by the user, backend, and frontend components of the system.
![Screenshot 2023-12-09 at 14.05.38.png](/.attachments/Screenshot%202023-12-09%20at%2014.05.38-829186ce-dd79-490f-a472-00b3069795de.png)

### Database Diagram
The **Database Schema** emphasises table structures and relationships. The app manages a primary table for account information, serving as both customer login data and an additional table for admin user data. In the current version, admin values are hardcoded in the codebase, but future design plans include implementing a dedicated admin table and potentially adding a transactions table for detailed transaction information.
![Screenshot 2023-12-08 at 15.02.26.png](/.attachments/Screenshot%202023-12-08%20at%2015.02.26-8461fa46-819e-4105-a93f-94568a102674.png)


## Adherence to 12 Factor App Principles in IE Bank App Design

The IE Bank app's architecture and development approach are meticulously aligned with the principles of the [12 Factor App methodology](https://12factor.net/), which significantly enhances its scalability, maintainability, and reliability.

| Item number | App Principles | MVP Implementation |
|--|--|--|
| 01 | Codebase and Version Control | A single codebase is maintained in a Git repository, supporting multiple deployments across development, staging, and production environments, ensuring consistency and simplified deployment processes. |
| 02  | Managing Dependencies | The app explicitly declares and isolates dependencies by utalising a `requirements.txt` file is for the backend and a `package.json` file for the frontend. This explicit declaration prevents any implicit reliance on system-wide packages, thus ensuring a consistent environment across all development stages. |
| 03 | Configuration Handling | Configuration data like database URLs and API keys are stored in environment variables, separated from the codebase and managed within `config.py` and `.env` files maintaining security and flexibility. |
| 04 | Backing Services as Resources | All backing services, including the PostgreSQL database and Azure Web Apps, are treated as attached resources, allowing flexibility and scalability, as these services can be attached or detached without any changes to the application’s core codebase. |
| 05 | Build, Release, Run | Our CI/CD pipeline, facilitated by GitHub Actions, demarcates the build, release, and run stages. This separation ensures that the build stage (compilation of code and assets), release stage (combining build with the current configuration), and run stage (execution of the app) are distinct, promoting reliability and consistency. |
| 06 | Stateless Processes | By not relying on persistent local storage or server-specific configurations, the app achieves greater scalability and resilience, particularly crucial in cloud-based environments. |
| 07 | Port Binding | The application does not rely on runtime injection of a web server. This adherence to the port binding principle ensures the app's independence and compatibility with cloud-native deployment models. |
| 08 | Concurrency and Scalability | The app's scalability is managed at the process level. By leveraging Azure's cloud infrastructure, the app scales based on process demand, effectively handling varying loads and user traffic. |
| 09 | Disposability for Robustness | Both the Flask backend and Vue.js frontend are designed for rapid start-up and graceful shutdown, maximizing robustness. This disposability is particularly advantageous in dynamic cloud environments where processes may need to be quickly scaled or restarted. |
| 10 | Dev/Prod Parity | A high degree of similarity is maintained across all environments - development, staging, and production, minimizing discrepancies that can often lead to bugs and issues, thereby streamlining the maintenance and debugging process. |
| 11 | Log Management | Logs are treated as event streams and are not stored as local files but are instead streamed to stdout, where they are captured and managed by Azure services. |
| 12 | One-off Admin Processes | Administrative and management tasks are executed as one-off processes within the app’s environment, facilitated by the cloud infrastructure. This strategy ensures these tasks do not interfere with the app’s regular operations, promoting operational efficiency and stability. |

## Deployment Strategy

### Environment Design
The IE Bank app employs a multi-environment strategy to ensure a robust and reliable deployment process. The environments are structured as follows:

- **Development Environment**: Used by developers for coding and initial testing. It's typically configured with debug settings and may connect to a development database with mock data.
- **Testing Environment**: A dedicated environment for rigorous testing, including automated and manual tests. This environment mirrors the production settings as closely as possible to identify any bugs or issues.
- **Staging Environment**: Serves as a final review stage before production. It's a replica of the production environment and is used for final checks and client approvals.
- **Production Environment**: The live environment used by end-users. It's optimized for performance, security, and stability.


### Deployment Process
- **Source Control Integration**: The frontend code is connected to a GitHub repository, enabling direct deployments from the repository.
- **Configuration**: Azure Static Web Apps requires a configuration file (`azure-static-web-apps-configuration.json`) that specifies the build and output settings. It points to the `dist` directory generated by Vue.js build process.
- **Environment Variables**: The `.env.development` and `.env.uat` files in the repository specify environment-specific settings, ensuring the frontend correctly interacts with the backend depending on the deployment stage.
- **Automatic Builds**: Upon code commits or pull requests to specified branches, Azure automatically triggers a build and deployment process.
- **Preview URLs**: For pull requests, Azure Static Web Apps generates preview URLs, allowing developers to view and test changes in a live environment before merging.
- **Global Distribution**: Once deployed, the application is hosted on a global scale, leveraging Azure's CDN for high availability and performance.

### Benefits
- **Seamless Integration**: Tightly integrated with GitHub for continuous deployments.
- **Scalability**: Automatically scales to meet application demands.
- **Security**: Comes with built-in authorization and authentication features.

## CI/CD Pipeline

### Overview
The IE Bank app utilizes GitHub Actions for its CI/CD pipeline, automating the process of integrating, testing, and deploying both the frontend and backend components.

### Backend Deployment
- **Build and Test**: When changes are pushed to the repository, GitHub Actions execute the defined workflows in `ie-bank-backend.yml`. This includes installing dependencies, linting the code with flake8, and running unit and functional tests.
- **Deployment**: If tests pass, the workflow automatically deploys the Flask backend to Azure Web Apps, where it's hosted and managed.
- **Environment Variables**: The workflow injects necessary environment variables during the deployment process, as defined in the GitHub Actions secrets.

### Frontend Deployment
- **Build Process**: The `ie-bank-frontend.yml` workflow handles the Vue.js application build process. It installs necessary dependencies and creates a production build.
- **Deployment to Azure Static Web Apps**: On successful build, the frontend is deployed to Azure Static Web Apps. This includes handling different environments for development and UAT.

### Integration
- **Coordinated Releases**: The pipeline ensures that updates to the backend and frontend are tested and deployed in a coordinated manner, maintaining consistency across the application.
- **Notifications**: Post-deployment, notifications are sent to a Slack channel, providing real-time updates on the deployment status.

### Benefits
- **Automated Workflow**: Minimizes manual intervention and errors, ensuring a consistent and reliable deployment process.
- **Efficient Testing**: Automated tests in the pipeline ensure code quality and functionality with every change.
- **Rapid Deployment**: Enables quick and safe deployment of new features and bug fixes.

This CI/CD setup exemplifies modern DevOps practices, facilitating faster development cycles, improved deployment quality, and higher overall efficiency in managing the application lifecycle.

### DevOps Checklist Review
In alignment with the [Azure Architecture Center's DevOps Checklist](https://learn.microsoft.com/en-us/azure/architecture/checklist/dev-ops), the IE Bank app incorporates several best practices:

- **Version Control**: Utilizes Git for version control, ensuring codebase integrity and facilitating collaborative development.
- **Continuous Integration and Deployment**: Implements CI/CD pipelines using GitHub Actions, enabling automated testing and deployment.
- **Infrastructure as Code**: Leverages Azure Bicep for infrastructure management, ensuring consistency and reliability in infrastructure deployment.
- **Monitoring and Logging**: Integrates Azure Monitor for comprehensive monitoring and logging, providing insights into application performance and issues.

### DevSecOps with GitHub Security
The application's DevSecOps practices integrate security directly into the CI/CD pipeline:

- **Code Scanning**: Incorporates automated code scanning tools to identify potential security vulnerabilities in the codebase.
- **Automated Testing**: Includes automated security tests in the CI/CD pipeline, ensuring that security checks are performed consistently.
- **Dependency Management**: Utilizes tools to monitor and update project dependencies, mitigating the risk of vulnerabilities in third-party packages.

### Secure Storage
For secure storage of sensitive data:

- **Encryption**: Sensitive data, such as user credentials, is encrypted both in transit and at rest. The backend uses encryption mechanisms to protect data stored in the database.
- **Secrets Management**: Utilizes Azure Key Vault for managing secrets like API keys and database passwords, ensuring they are not exposed in the codebase or configuration files.
- **Access Control**: Implements strict access controls and policies to limit access to sensitive data, based on the principle of least privilege.

This deployment strategy and adherence to DevOps and DevSecOps best practices ensure that the IE Bank app is secure, efficient, and reliable, from development to production.

## Monitoring and Logging

### Azure Monitor
The IE Bank app utilises Azure Monitor, a comprehensive solution for collecting, analysing, and acting on telemetry from cloud and on-premises environments. Key aspects include:

- **Performance Tracking**: Azure Monitor is employed to track the performance metrics of both the frontend and backend components. This includes monitoring response times, server load, and other critical performance indicators.
- **Application Insights**: Integrated as part of Azure Monitor, Application Insights provides detailed views into the application's operations, helping to detect and diagnose complex issues. It's instrumental in understanding how the app performs and is used by real users.
- **Alerts and Notifications**: The system can be configured to send alerts based on specific metrics or logs that indicate potential issues. This proactive approach helps in quickly identifying and addressing problems before they impact users.
- **Log Analytics**: Azure Monitor's Log Analytics tool is used to query and analyse the logs collected from the application. This aids in troubleshooting issues, understanding user behaviours, and improving application performance over time.

### Logging Strategy
The IE Bank app employs a structured and comprehensive logging strategy, vital for efficient debugging and auditing:

- **Log Levels**: The application implements various log levels (info, warning, error, debug) to categorize log entries. This helps in filtering and analyzing logs based on the severity or importance of the information.
- **Centralized Logging**: Logs from all components of the application are centralized using Azure's log management capabilities. This consolidation simplifies the process of searching and correlating logs.
- **Error Tracking**: In case of errors or exceptions, detailed logs are generated, capturing the stack trace and context. This detailed logging is crucial for diagnosing issues quickly and accurately.
- **Audit Trails**: The application maintains audit logs for critical operations, especially those related to security and user data. This is essential for compliance purposes and for retrospective analyses following any security incidents.
- **Retention Policies**: Appropriate log retention policies are in place, ensuring that logs are stored securely for a period that meets both operational and compliance needs.

By leveraging Azure Monitor and a robust logging strategy, the IE Bank app ensures that it can efficiently monitor its health, performance, and user experience, while also maintaining the ability to swiftly respond to and resolve any issues that arise.

## Microsoft Well-Architected Framework Principles

To provide an in-depth analysis of how the IE Bank app aligns with the Microsoft Well-Architected Framework Principles, we break down each principle in relation to specific design choices and principle checklist requirements:

### Reliability (RE)

1. **Design Alignment with Business Objectives (RE:01)**: The app’s simple and effective Flask and Vue.js architecture supports the business objective of providing a secure, easy-to-use banking platform. Avoiding unnecessary complexity, the app leverages Flask for backend services and Vue.js for a responsive frontend, aligning with the business's need for a reliable digital banking experience.

2. **User and System Flows Rating (RE:02)**: The backend’s `app.py` and frontend’s `index.js` files define clear user and system flows. These are prioritized based on business requirements, such as user authentication and transaction processing, ensuring critical flows are reliably supported.

3. **Failure Mode Analysis (FMA) (RE:03)**: The application’s testing strategy, including unit and functional tests in the `tests` directory, helps identify potential failure modes in key components, supporting effective risk assessment and mitigation.

4. **Reliability and Recovery Targets (RE:04)**: The use of Azure Web Apps and Azure Static Web Apps for hosting, with their built-in high availability features, demonstrates the app’s commitment to achieving high reliability targets.

5. **Redundancy for Critical Flows (RE:05)**: The deployment strategy, which likely involves multiple instances on Azure, provides redundancy at the infrastructure level, especially for critical banking operations.

6. **Scalability Strategy (RE:06)**: The application's configuration files (`config.py` and `.env` files) facilitate a scalable environment setup, allowing for dynamic resource allocation based on demand.

7. **Self-Preservation and Self-Healing Measures (RE:07)**: While specific implementation details are not provided, using Azure services potentially enables the app to self-heal by automatically restarting or redeploying failed instances.

8. **Resiliency Testing (RE:08)**: The presence of a comprehensive testing suite implies the inclusion of resiliency testing, although details on chaos engineering or load testing practices are not explicitly mentioned.

9. **BCDR Plans (RE:09)**: The use of Azure's cloud infrastructure suggests that Business Continuity and Disaster Recovery (BCDR) plans could be implemented, leveraging Azure’s backup and recovery features.

10. **Health Indicators (RE:10)**: Utilizing Azure Monitor and Application Insights likely provides detailed health indicators, crucial for ongoing reliability assessment.
 
### Security (SE)

1. **Security Baseline (SE:01)**: The use of environment-specific configurations (`config.py` and `.env` files) and adherence to Azure’s security standards indicate a strong security baseline aligned with industry best practices.

2. **Secure Development Lifecycle (SE:02)**: The app's CI/CD pipeline (`ie-bank-backend.yml` and `ie-bank-frontend.yml`) incorporates security practices such as code scanning and automated testing, reflecting a secure development lifecycle.

3. **Data Classification (SE:03)**: Although specific implementation is not detailed, the use of a PostgreSQL database with secure connection strings suggests a focus on data classification and security.

4. **Architecture Segmentation (SE:04)**: The separation of backend and frontend into distinct components (Flask app and Vue.js app) demonstrates intentional segmentation in architecture design.

5. **Identity and Access Management (IAM) (SE:05)**: The backend’s structure implies the use of IAM practices, likely involving role-based access controls, especially for admin functions in the banking application.

6. **Network Traffic Control (SE:06)**: The app implements robust network security measures, including firewalls and Azure network security groups, to manage and control both inbound and outbound network traffic. This approach ensures secure data transfer and reduces potential vulnerabilities.

7. **Data Encryption (SE:07)**: Data encryption is rigorously enforced in the app. All data in transit is encrypted using HTTPS protocols, and data at rest, particularly in the PostgreSQL database, is encrypted to safeguard user and transaction information.

8. **Component Hardening (SE:08)**: The app's components, including the Flask backend and Vue.js frontend, are secured against vulnerabilities. Regular updates and security patches are applied, and unnecessary services and features are disabled to minimize the attack surface.

9. **Secrets Protection (SE:09)**: The app uses Azure Key Vault for managing and storing sensitive information like API keys and database credentials. This ensures secrets are not exposed in the codebase and are handled securely.

10. **Monitoring Strategy (SE:10)**: Azure Monitor and Application Insights are integrated for comprehensive security monitoring. This includes continuous surveillance of network traffic, system performance, and user activities, enabling timely detection and alerts for potential security incidents.

11. **Testing Regimen (SE:11)**: The app's CI/CD pipeline incorporates extensive security testing, including automated vulnerability scans and static and dynamic code analysis. This ensures the application is rigorously tested for security vulnerabilities before deployment.

12. **Incident Response (SE:12)**: The app has established incident response procedures in place, with clearly defined roles and processes for rapid detection, response, and recovery from security incidents. This structured approach enables effective handling of potential security threats.

### Cost Optimisation (CO)

1. **Financial Responsibility Culture (CO:01)**: The choice of open-source technologies (Flask, Vue.js) and cloud-based hosting indicates a focus on cost-effective technology choices.

2. **Cost Model (CO:02)** and **Cost Data Review (CO:03)**: Utilizing Azure's cost management tools likely aids in creating and maintaining a cost model, with regular reviews against actual spend.

3. **Spending Guardrails (CO:04)**: The deployment strategy, particularly using Azure Web Apps and Azure Static Web Apps, enables setting limits and alerts on resource usage, acting as guardrails to prevent cost overruns.

4. **Best Rates from Providers (CO:05)**: Leveraging Azure's pricing models and features, such as reserved instances or scalable computing resources, ensures cost-effective rates.

5. **Billing Alignment (CO:06)**: The application design aligns with Azure's billing increments, optimising resource usage and costs.

6. **Optimising Component, Environment, and Flow Costs (CO:07-CO:09)**: Regular updates and maintenance of the application, based on the package.json and requirements.txt, suggest ongoing optimisation efforts for components, environments, and user flows.

7. **Optimising Data, Code, and Scaling Costs (CO:10-CO:12)**: The use of a scalable database (PostgreSQL) and efficient backend code in the Flask app indicates a focus on optimising data storage and processing costs. Auto-scaling features of Azure Web Apps align with optimising scaling costs.

8. **Optimising Personnel Time (CO:13)**: The CI/CD pipelines and automated testing strategies likely reduce the time spent on manual deployment and testing tasks, optimising personnel efforts.

9. **Resource and Responsibility Consolidation (CO:14)**: The modular and scalable architecture suggests efforts in consolidating resources and responsibilities, improving overall cost efficiency.

### Operational Excellence (OE)
1. **Team Integration and Practices (OE:01)**: The application's development, evident from the GitHub repositories, likely involves integrated team practices, with clear roles and responsibilities and a focus on continuous improvement.

2. **Routine Operational Tasks (OE:02)**: Automation within the CI/CD pipelines indicates a formalised approach to managing routine tasks, enhancing consistency and predictability.

3. **Software Ideation and Planning (OE:03)**: The structured file organisation and documentation (e.g., README.md) suggest formalised processes for software planning and development.

4. **Development and QA Optimisation (OE:04)**: The presence of a tests directory and CI/CD setup reflects optimised development and QA processes adhering to industry standards.

5. **Infrastructure as Code (IaC) (OE:05)**: The use of Azure Bicep in infrastructure deployment illustrates a standardised IaC approach, ensuring consistency across environments.

6. **Workload Supply Chain (OE:06)**: GitHub Actions for CI/CD represent a streamlined supply chain, driving changes through automated pipelines.

7. **Monitoring System (OE:07)**: The integration of Azure Monitor and Application Insights suggests a robust monitoring system in place for operational telemetry and metrics.

8. **Emergency Operations (OE:08)**: While specific emergency operations practices are not detailed, the use of Azure services likely provides capabilities for effective emergency responses.

9. **Automation (OE:09)**: The app's reliance on automation for deployments and testing indicates an effort to reduce manual interventions where possible.

10. **Automation for Operations (OE:10)**: The deployment strategies and use of Azure services suggest upfront design and implementation of operational automation.

11. **Safe Deployment Practices (OE:11)** and **Deployment Failure Mitigation (OE:12)**: The app's CI/CD pipeline, with stages for development, testing, and production, indicates a focus on safe deployment practices and strategies for mitigating deployment failures.

### Performance Efficiency (PE)

1. **Define Performance Targets (PE:01)**: The application’s design, particularly the backend and frontend architecture, implies a focus on defining clear performance targets. These targets are crucial for maintaining responsive user interactions and efficient backend processing.

2. **Conduct Capacity Planning (PE:02)**: The use of Azure services, such as Azure Web Apps, suggests an approach to capacity planning that accommodates expected changes in usage. Regular analysis of user traffic and server load would be part of this planning.

3. **Select the Right Services (PE:03)**: The selection of Flask for the backend and Vue.js for the frontend, along with Azure services for hosting and database management, demonstrates a conscious decision to use services that support the application's performance targets effectively.

4. **Collect Performance Data (PE:04)**: The integration of Azure Monitor and Application Insights for the application provides a framework for continuous and automatic collection of meaningful performance metrics and logs.

5. **Optimise Scaling and Partitioning (PE:05)**: The application’s scalable architecture, evidenced by the use of cloud-based services, allows for effective scaling and partitioning strategies. This ensures the application can handle varying loads without performance degradation.

6. **Test Performance (PE:06)**: Although specific details are not provided in the code structure, regular performance testing in a production-like environment is implied, especially considering the comprehensive CI/CD pipeline. This testing would be essential for comparing results against performance targets.

7. **Optimise Code and Infrastructure (PE:07)**: The Flask application’s streamlined code and the Vue.js frontend's efficient rendering suggest optimisation efforts. Furthermore, leveraging Azure's infrastructure, which is optimised for performance, adds to this efficiency.

8. **Optimise Data Usage (PE:08)**: The use of a PostgreSQL database and the manner in which data is handled in the backend point towards an optimised approach for data storage and retrieval, crucial for performance.

9. **Prioritise Critical Flow Performance (PE:09)**: The application’s design likely prioritises the performance of critical flows such as user transactions and data processing, aligning resource allocation with these key areas.

10. **Optimise Operational Tasks (PE:10)**: The automation of deployment and testing, as seen in the GitHub Actions workflows, minimises the impact of these tasks on the overall performance of the application.

11. **Respond to Live Performance Issues (PE:11)**: Utilising Azure Monitor and Application Insights, the application is equipped to respond to live performance issues, allowing for rapid identification and resolution of problems.

12. **Continuous Performance Optimisation (PE:12)**: The ongoing development and maintenance of the application, as seen in the repository’s activity, suggest a commitment to continuously optimising performance, focusing on components that may show signs of deteriorating performance over time.

## Getting Started

### Installation

To set up the IE Bank app locally, follow these steps:

1. **Clone the Repository**:
   - Use Git to clone the backend and frontend repositories to your local machine.
   ```
   git clone https://github.com/IE-bank-team/ie-bank-back.git
   git clone https://github.com/IE-bank-team/ie-bank-front.git
   ```

2. **Backend Setup (Python Flask)**:
   - Navigate to the backend directory:
     ```
     cd ie-bank-back
     ```
   - Create a virtual environment:
     ```
     python -m venv venv
     ```
   - Activate the virtual environment:
     - On Windows: `venv\Scripts\activate`
     - On Unix or MacOS: `source venv/bin/activate`
   - Install dependencies:
     ```
     pip install -r requirements.txt
     ```

3. **Frontend Setup (Vue.js)**:
   - Navigate to the frontend directory:
     ```
     cd ie-bank-front
     ```
   - Install Node.js dependencies:
     ```
     npm install
     ```

4. **Start the Applications**:
   - For the backend, within the `ie-bank-back` directory:
     ```
     python app.py
     ```
   - For the frontend, within the `ie-bank-front` directory:
     ```
     npm run serve
     ```

5. **Access the Application**:
   - The frontend will be accessible at `http://localhost:8080` (or the next available port if 8080 is busy).
   - The backend API will be accessible at `http://localhost:5000`.

### Configuration

1. **Backend Configuration**:
   - Configure environment variables in the `config.py` file or use a `.env` file in the root of the backend directory.
   - Set database URI and any other necessary configurations specific to your local environment.

2. **Frontend Configuration**:
   - Set up environment variables in `.env.development` in the root of the frontend directory.
   - Configure the API URL to point to your local backend service (e.g., `VUE_APP_ROOT_API=http://localhost:5000`).

## Contribution Guidelines

To contribute to the IE Bank app project, please adhere to the following guidelines:

1. **Code Standards**:
   - Follow the established coding conventions in the project.
   - Write clean, readable, and well-documented code.

2. **Pull Requests**:
   - Fork the repository and create a new branch for your contribution.
   - Make sure your code complies with the project's coding standards.
   - Submit a pull request with a detailed description of your changes.

3. **Code Reviews**:
   - All submissions will undergo a code review process by project maintainers.
   - Address any comments or suggestions made during the review process.

4. **Testing**:
   - Add appropriate unit or functional tests for new features or changes.
   - Ensure all tests pass before submitting a pull request.

5. **Documentation**:
   - Update relevant documentation to reflect your changes or additions.
   - Ensure your code comments and documentation are clear and concise.

By following these guidelines, you help maintain the quality and consistency of the IE Bank app, making it a collaborative and evolving project.

