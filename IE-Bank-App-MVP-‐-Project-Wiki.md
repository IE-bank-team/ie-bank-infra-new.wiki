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
11. [Getting Started](#getting-started)
12. [Contribution Guidelines](#contribution-guidelines)

## Project Overview
### Introduction
Provide a brief introduction to the IE Bank App, its purpose, and key features.

### Objectives
Outline the main objectives of the MVP, including the business and technical goals.

## Architecture
### Overview
Describe the overall architecture of the application, including both backend and frontend components.

### Diagrams
Insert architectural diagrams showing the relationship between different components.

### Application Design

#### UML Diagram
- **Description**: Explain the overall structure of your application, detailing the interaction between different components.
- **Content to Include**: A comprehensive UML diagram that visualizes the architecture, including services, databases, and external integrations.

#### Sequence Diagram for Identified Use Cases
- **Description**: Describe the flow of operations for major use cases in your application.
- **Content to Include**: Detailed sequence diagrams for key functionalities like user login, money transfer, admin operations, etc.

#### Database Diagram
- **Description**: Outline the database schema and relationships.
- **Content to Include**: A database diagram showing tables, fields, relationships, and indexes.

#### Design Decisions on 12 Factor App Principles
- **Description**: Discuss how the application aligns with the [12 Factor App principles](https://12factor.net/).
- **Content to Include**: Specific design decisions for each applicable principle, such as:
  - *Codebase*: One codebase tracked in revision control, many deploys.
  - *Dependencies*: Explicitly declare and isolate dependencies.
  - *Config*: Store config in the environment.
  - *(Include other applicable principles with relevant decisions).*

## Backend Implementation
### Technologies Used
List the technologies and frameworks used in the backend implementation.

### Dockerization
Explain how the backend services are containerized using Docker.

### Database Design
Detail the database schema and its integration with the backend services.

## Frontend Implementation
### Technologies Used
Detail the technologies and frameworks used for the frontend development.

### Static Web Apps
Discuss how Azure Static Web Apps is used to host the frontend.

## CI/CD Pipeline
### Overview
Describe the CI/CD setup, including the use of GitHub Actions.

## Deployment Strategy

### Environment Design
- **Description**: Detail the setup of different environments (development, testing, staging, production).
- **Content to Include**: 
  - Diagrams illustrating environment architecture.
  - Discussion on environment isolation, configuration management, and resource allocation.

### DevOps Checklist Review
- **Description**: Document the review process based on the [DevOps Checklist - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/checklist/dev-ops).
- **Content to Include**: 
  - Checklist items and how they are addressed in your project.
  - Decisions made for continuous integration, continuous delivery, monitoring, and infrastructure as code.

### DevSecOps with GitHub Security
- **Description**: Discuss the integration of security practices into the DevOps process, guided by [DevSecOps with GitHub Security - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/apps/devsecops-github).
- **Content to Include**: 
  - Security practices implemented in CI/CD pipelines.
  - Measures for code scanning, dependency checks, and automated testing.
  - Strategies for incident response and security monitoring.
## Security
### Authentication
Detail the implementation of the basic authentication system.

### Secure Storage
Explain how user credentials are securely stored and managed.

## Monitoring and Logging
### Azure Monitor
Discuss how Azure Monitor is used for application insights and performance monitoring.

### Logging Strategy
Describe the logging mechanisms in place for debugging and auditing.

## Microsoft Well-Architected Framework Principles
### Reliability
Highlight the reliability design principles implemented in the project.

### Security, Cost Optimization, Operational Excellence, Performance Efficiency
Detail how each of these principles is addressed in the project.

## Getting Started
### Installation
Provide step-by-step instructions for setting up the project locally.

### Configuration
Explain how to configure the application, including environment variables and other settings.

## Contribution Guidelines
Outline the process for contributing to the project, including coding standards, pull request procedures, and code review practices.

