# IBM DevOps and Software Engineering Capstone

## Project Overview

This project is a Flask-based REST API microservice for managing customer account information. It demonstrates key concepts from the IBM DevOps and Software Engineering Capstone, including REST API development, test-driven development, containerization, and CI/CD automation.

The application follows a Model-View-Controller (MVC) structure, separating business logic, database operations, and API routes.

## Key Features

- Customer account management through RESTful API endpoints.
- CRUD operations for account records.
- PostgreSQL database integration.
- Input validation and error handling.
- Automated testing using Python testing tools.
- Docker-based containerization.
- Kubernetes deployment configuration.
- CI/CD pipeline configuration using GitHub Actions and Tekton.

*Feature availability and execution depend on the configured development environment.*

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | REST API framework |
| PostgreSQL | Database management |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| Git & GitHub | Version control |
| GitHub Actions | Continuous Integration |
| Tekton | CI/CD pipeline automation |
| Nose / Pytest | Automated testing |

## Project Structure

```text
devops-capstone-project/
│
├── service/                 # Flask application
│   ├── common/              # Shared utilities
│   ├── config.py            # Application configuration
│   ├── models.py            # Database models
│   └── routes.py            # REST API endpoints
│
├── tests/                   # Automated tests
├── deploy/                  # Deployment configurations
├── tekton/                  # Tekton pipeline definitions
├── .github/workflows/       # GitHub Actions workflows
├── bin/                     # Setup scripts
├── Dockerfile               # Container configuration
├── Makefile                 # Development commands
├── requirements.txt         # Python dependencies
└── README.md
```

## API Functionality

The service is designed to support the following account operations:

| HTTP Method | Operation | Description |
|---|---|---|
| POST | Create | Add a customer account |
| GET | Read | Retrieve an account |
| GET | List | Retrieve account records |
| PUT | Update | Modify account details |
| DELETE | Delete | Remove an account |

## Database Design

The application uses a PostgreSQL database to persist customer account information.

The Account model includes:

- ID
- Name
- Email
- Address
- Phone Number
- Date Joined

## DevOps Concepts

This project includes configurations demonstrating several DevOps practices:

- **Version Control:** Managing source code with Git and GitHub.
- **Continuous Integration:** Automating build and test workflows.
- **Containerization:** Packaging the application using Docker.
- **Orchestration:** Kubernetes deployment configurations.
- **Continuous Delivery:** Pipeline definitions using Tekton.
- **Test-Driven Development:** Writing tests to validate application behavior.

## Project Attribution

This project is based on the IBM DevOps and Software Engineering Capstone project implementation.

Original repository: https://github.com/elazkany/devops-capstone-project

Course: IBM DevOps and Software Engineering Professional Certificate.

The original implementation and its contributors are acknowledged. This repository is maintained as a learning and demonstration project.

## License

This project includes the Apache License 2.0. Refer to the LICENSE file for details.