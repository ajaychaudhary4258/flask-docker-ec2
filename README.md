
# Flask Docker Deployment on AWS EC2

A Python Flask web application containerized using Docker and deployed on an AWS EC2 instance.

## Project Overview

This project demonstrates hands-on practice with Python Flask, Docker containerization, AWS EC2 deployment, and GitHub Actions workflows.

## Maintainer

**Ajay Kumar Chaudhary**

- GitHub: [@ajaychaudhary4258](https://github.com/ajaychaudhary4258)

## Technology Stack

- Python 3.14
- Flask 3.1.1
- Docker
- AWS EC2
- Git and GitHub
- GitHub Actions
- Docker Hub

## Project Features

- Flask web application
- Docker containerization
- Application health-check endpoint
- Docker image build
- GitHub Actions automation workflows
- AWS EC2 deployment practice

## Application Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Application homepage |
| `/health` | GET | Application health check |

## Project Structure

```text
flask-app-ecs/
├── .github/
│   └── workflows/
│       ├── build-and-push.yml
│       ├── code-check.yml
│       └── run-app.yml
├── templates/
│   └── index.html
├── app.py
├── run.py
├── requirements.txt
├── Dockerfile
├── Dockerfile-multi
└── README.md
```

## Run with Docker

Build the Docker image:

```bash
docker build -t flask-app-ecs .
```

Run the container:

```bash
docker run -d --name flask-demo -p 8080:80 flask-app-ecs
```

Open the application:

```text
http://localhost:8080
```

Check application health:

```bash
curl http://localhost:8080/health
```

## GitHub Actions

This repository includes three GitHub Actions workflows:

- **Code Scan:** Runs Flake8 checks on pushes to the main branch.
- **Build and Push:** Builds and pushes the Docker image to Docker Hub when manually triggered.
- **Run App:** Contains an initial self-hosted runner workflow setup. It is not yet a complete deployment pipeline.

## Learning Outcomes

- Practiced Docker image creation and container management.
- Worked with Docker port mapping.
- Deployed a containerized Flask application on AWS EC2.
- Practiced Git and GitHub repository management.
- Explored GitHub Actions workflows.

## Learning Source

This project was initially studied and practiced as part of the DevOps Zero to Hero course by TrainWithShubham. The repository is maintained by Ajay Kumar Choudhary.

---

**Maintained by Ajay Kumar Chaudhary**

