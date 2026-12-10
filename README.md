# IBM DevOps and Software Engineering Capstone

## Project Overview

This project is a Flask-based REST API microservice for managing customer account information. It is based on the IBM DevOps and Software Engineering Capstone implementation.

## Key Features

- REST API for customer account management.
- CRUD operations for account records.
- PostgreSQL database integration.
- Automated testing.
- Docker containerization.
- Kubernetes deployment configurations.
- CI/CD pipeline configurations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | REST API framework |
| PostgreSQL | Database |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| Git and GitHub | Version control |
| GitHub Actions | Continuous Integration |
| Tekton | Pipeline automation |

## Project Structure

```text
devops-capstone-project/
├── service/
│   ├── common/
│   ├── config.py
│   ├── models.py
│   └── routes.py
├── tests/
├── deploy/
├── tekton/
├── .github/workflows/
├── bin/
├── Dockerfile
├── Makefile
├── requirements.txt
└── README.md
```

## API Functionality

| HTTP Method | Operation |
|---|---|
| POST | Create account |
| GET | Read account |
| GET | List accounts |
| PUT | Update account |
| DELETE | Delete account |

## Project Attribution

Based on the IBM DevOps and Software Engineering Capstone project.

Course: IBM DevOps and Software Engineering Professional Certificate.


## License

See the LICENSE file for licensing information.