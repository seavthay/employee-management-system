# Employee Management System (EMS)

A web-based Employee Management System designed to help small and medium-sized companies manage employee information and essential HR operations through a centralized platform.

## Overview

The Employee Management System (EMS) is a full-stack web application developed to simplify employee administration and improve the management of human resource information.

The system provides role-based access for administrators, HR managers, and employees, allowing each user to access functionality according to their responsibilities.

This project is being developed as a practical software engineering project, following structured project planning, modular architecture, and modern development practices.

## Features

The planned features include:

- **Authentication:** Secure user login and logout.
- **User & Role Management:** Manage user accounts and access permissions.
- **Employee Management:** Create, view, update, and manage employee records.
- **Department Management:** Organize company departments.
- **Position Management:** Manage job positions.
- **Attendance Management:** Record and review employee attendance.
- **Leave Management:** Submit, approve, and reject leave requests.
- **Payroll Management:** Maintain employee payroll records.
- **Announcements:** Publish company announcements.
- **Dashboard:** Display relevant information and summaries.

> Note: Features are planned and will be marked as implemented as development progresses.

## User Roles

| Role | Description |
|---|---|
| Administrator | Manages user accounts, roles, and system access. |
| HR Manager | Manages employee information and HR operations. |
| Employee | Views personal information and uses employee services. |

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| API | REST API |
| Containerization | Docker |
| Deployment | AWS EC2 |
| Version Control | Git, GitHub |

## System Architecture

The application follows a modular monolithic architecture.

```text
              User
               |
               v
        React Frontend
               |
          REST API
               |
               v
       Node.js + Express
               |
       Business Logic
               |
        Data Access
               |
               v
          PostgreSQL
```

The frontend communicates with the backend through REST APIs. The backend handles authentication, authorization, business logic, and database operations.

## Project Structure

```text
employee-management-system/
├── frontend/          # React application
├── backend/           # Express application
├── deployment/        # Docker and deployment configs
├── docs/              # Project documentation
├── .gitignore
└── README.md
```

The project structure may evolve as development progresses.

## Getting Started

### Prerequisites

Before running the project, make sure you have installed:

- Node.js
- npm
- Docker and Docker Compose
- Git

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd employee-management-system
```

Follow the setup instructions in the frontend and backend directories once their configurations are available.

### Environment Variables

The application uses environment variables for configuration, such as:

- Database connection settings
- Application port
- Authentication secrets
- Frontend API URL

Refer to the environment example files (`.env.example`) for the required configuration.

Never commit actual secrets or production credentials to Git.

## API Documentation

API specifications will be maintained separately.

See: [`docs/05-api-design.md`](docs/05-api-design.md)

## Testing

Automated tests will be added for important application functionality, including:

- Authentication and authorization
- Employee management
- Department management
- Leave request workflows
- API validation and error handling

## Deployment

The application is planned to be containerized using Docker and deployed to AWS EC2.

Deployment instructions and configuration will be documented as the deployment environment is implemented.

## Project Documentation

Detailed project documentation is maintained in the `docs/` directory.

| Document | Description |
|---|---|
| [Project Overview](docs/01-project-overview.md) | Project purpose, objectives, users, and scope. |
| [Requirements](docs/02-requirements.md) | Functional and non-functional requirements. |
| [System Architecture](docs/03-system-architecture.md) | System components, architecture, and data flow. |
| [Database Design](docs/04-database-design.md) | Database entities, relationships, and schema. |
| [API Design](docs/05-api-design.md) | REST API endpoints and specifications. |
| [Development Plan](docs/06-development-plan.md) | Development phases and tasks. |

## Project Status

**Status:** Planning

This project is currently in the planning and design phase. Features, documentation, and implementation will be updated as development progresses.

## License

License information will be added before public distribution.