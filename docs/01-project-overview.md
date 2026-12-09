# Employee Management System (EMS)
## Project Overview

**Project Name:** Employee Management System (EMS)  
**Project Type:** Web-Based Business Application  
**Target Customers:** Small and Medium-Sized Companies (SMEs)  
**System Scope:** Single Organization  
**Project Status:** Planning  
**Version:** 1.0

## 1. Project Background

Small and medium-sized companies often manage employee information and daily HR activities using spreadsheets, paper documents, or multiple disconnected applications.

As a company grows, these methods can become difficult to maintain. Employee records may be duplicated, attendance information may be inconsistent, and HR staff may spend considerable time handling routine administrative tasks.

The Employee Management System (EMS) aims to provide a centralized web-based platform that helps companies organize employee information and manage essential human resource activities more efficiently.

The system will allow authorized users to access and manage information according to their responsibilities and permissions.

## 2. Project Purpose

The purpose of this project is to design and develop a centralized Employee Management System for small and medium-sized companies.

The system aims to:

- Centralize employee information in one database.
- Simplify employee record management.
- Improve the management of attendance and leave requests.
- Support payroll record management.
- Provide role-based access to protect sensitive information.
- Reduce repetitive manual administrative work.
- Make employee information easier to access and maintain.

## 3. Project Objectives

The project has the following objectives:

1. **Centralized Data Management:** Provide a single platform for storing and managing employee-related information.
2. **Operational Efficiency:** Reduce the time required to perform common HR management tasks.
3. **Access Control:** Ensure users can only access functions and information permitted by their roles.
4. **Data Accuracy:** Reduce errors and duplication through structured data management and validation.
5. **Maintainability:** Develop the system using a modular architecture that supports future improvements.
6. **Practical Deployment:** Deploy the application in a production-like environment using Docker and AWS EC2.

## 4. Target Users

The system is designed for the following user groups:

----------------------------------------------------------------------------------------------------------------
| User Role          Main Responsibilities                                                                     |
----------------------------------------------------------------------------------------------------------------
| Administrator      Manage user accounts, roles, system settings, and overall access.                         |
----------------------------------------------------------------------------------------------------------------
| HR Manager         Manage employee records, departments, positions, attendance, leave, and payroll records.  |
----------------------------------------------------------------------------------------------------------------
| Employee           View personal information, check attendance records, and submit leave requests.           |
----------------------------------------------------------------------------------------------------------------

Each role will have different permissions based on its responsibilities.

## 5. Project Scope

### 5.1 In Scope

The initial version of the system will focus on essential employee management functions.

------------------------------------------------------------------------------------------------------------
| Module                           Description                                                             |
------------------------------------------------------------------------------------------------------------
| Authentication                   User login, logout, and secure account authentication.                  |
------------------------------------------------------------------------------------------------------------
| User & Role Management           Manage user accounts and role-based access.                             |
------------------------------------------------------------------------------------------------------------
| Employee Management              Create, view, update, and manage employee records.                      |
------------------------------------------------------------------------------------------------------------
| Department Management            Create and manage company departments.                                  |
------------------------------------------------------------------------------------------------------------
| Position Management              Manage job positions and employee assignments.                          |
------------------------------------------------------------------------------------------------------------
| Attendance Management            Record and review employee attendance.                                  |
------------------------------------------------------------------------------------------------------------
| Leave Management                 Submit, review, approve, and reject leave requests.                     |
------------------------------------------------------------------------------------------------------------
| Payroll Management               Maintain payroll records and basic salary information.                  |
------------------------------------------------------------------------------------------------------------
| Announcements                    Publish and display company announcements.                              |
------------------------------------------------------------------------------------------------------------
| Dashboard                        Display relevant summaries and key information based on user roles.     |
------------------------------------------------------------------------------------------------------------

### 5.2 Out of Scope

The following features will not be included in the initial version:

- Multi-company or multi-tenant management.
- Native Android or iOS mobile applications.
- Biometric hardware integration.
- RFID attendance device integration.
- Automatic bank salary transfers.
- Tax filing and government payroll integrations.
- Advanced AI-based HR analytics.
- Recruitment and applicant tracking.
- Complex enterprise resource planning (ERP) functionality.

These features may be considered for future versions if the project requires them.

## 6. System Scope and Boundaries

The EMS will be developed for **one organization**.

This means:

- The system will manage employees belonging to a single company.
- Users will operate within the same organization's environment.
- The system will support multiple departments and job positions within that organization.
- User access will be controlled through roles and permissions.
- The initial version will not support separate companies sharing the same application environment.

The system will consist of three main parts:

1. **Frontend:** A React-based web application through which users interact with the system.
2. **Backend:** A Node.js and Express REST API responsible for business logic, authentication, authorization, and data processing.
3. **Database:** PostgreSQL for storing and managing application data.

## 7. Technology Stack

------------------------------------------------------------------------------------------------------------
| Layer                 Technology             Purpose                                                     |
------------------------------------------------------------------------------------------------------------
| Frontend              React                  Build the user interface.                                   |
------------------------------------------------------------------------------------------------------------
| Backend               Node.js + Express      Develop REST APIs and application logic.                    |
------------------------------------------------------------------------------------------------------------
| Database              PostgreSQL             Store structured application data.                          |
------------------------------------------------------------------------------------------------------------
| API Communication     REST API / JSON        Enable communication between frontend and backend.          |
------------------------------------------------------------------------------------------------------------
| Containerization      Docker                 Package and run application services consistently.          |
------------------------------------------------------------------------------------------------------------
| Deployment            AWS EC2                Host the application in a cloud environment.                |
------------------------------------------------------------------------------------------------------------
| Version Control       Git + GitHub           Track source code changes and collaborate.                  |
------------------------------------------------------------------------------------------------------------

The selected technologies are intended to provide a practical foundation for developing, testing, deploying, and maintaining the application.

## 8. Expected Deliverables

The project is expected to produce the following deliverables:

1. Project documentation, including requirements, architecture, database design, and API specifications.
2. A functional React-based frontend.
3. A Node.js and Express backend REST API.
4. A PostgreSQL database with version-controlled migrations.
5. Authentication and role-based authorization.
6. Core employee management modules.
7. Automated tests for important application functionality.
8. Docker configuration for running the application.
9. A deployed application accessible through a web browser.
10. A README containing setup instructions and project documentation links.

## 9. Success Criteria

The project will be considered successful when:

- Users can securely authenticate and access the system.
- Different user roles have appropriate access permissions.
- HR managers can manage employee, department, and position records.
- Employees can view relevant personal information and submit leave requests.
- HR managers can review and process leave requests.
- Attendance and payroll records can be managed.
- The frontend and backend communicate correctly through REST APIs.
- Application data is stored and retrieved reliably from PostgreSQL.
- The application can run consistently using Docker.
- The system can be deployed and accessed in the target AWS environment.
- Important features have appropriate tests and documentation.

## 10. Assumptions and Constraints

### Assumptions

- The company has access to computers and an internet connection.
- Each user has an account to access the system.
- Administrators or HR managers are responsible for maintaining employee information.
- The company follows a defined set of employee management policies.
- Payroll calculations and policies will initially be relatively simple.

### Constraints

- The initial release is limited to a single organization.
- Development time and resources are limited.
- The system will initially be developed as a modular monolithic application.
- The project will prioritize essential HR functionality over advanced enterprise features.
- Production deployment will depend on available AWS resources and configuration.

## 11. Future Enhancements

Potential improvements for future versions include:

- RFID and biometric attendance integration.
- Employee self-service improvements.
- Email and notification integrations.
- Advanced payroll calculations and reporting.
- Performance evaluation and employee appraisal.
- Recruitment and applicant tracking.
- Mobile application support.
- Advanced HR analytics and reporting.

These enhancements are not commitments for the initial release. They represent possible directions for future development.

**End of Project Overview**