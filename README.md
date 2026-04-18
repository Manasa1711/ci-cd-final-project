# ci-cd-final-project
# CI/CD Final Project

## Project Name
CI/CD Final Project — IBM DevOps and Software Engineering

## Description
This project demonstrates a complete CI/CD pipeline implementation using GitHub Actions
and Tekton on an OpenShift Cluster. It includes automated linting, unit testing, and
deployment of a Python Flask microservice application.

## Project Structure
- `.github/workflows/workflow.yml` — GitHub Actions CI workflow
- `.tekton/tasks.yml` — Tekton pipeline tasks (cleanup, clone, lint, nose, deploy)
- `service/` — Flask application source code
- `tests/` — Unit test files

## CI/CD Pipeline Steps
1. Cleanup workspace
2. Clone repository
3. Lint with flake8
4. Run unit tests with nose
5. Deploy to OpenShift

## Technologies Used
- GitHub Actions
- Tekton Pipelines
- Red Hat OpenShift
- Python / Flask
- Flake8 (linting)
- Nose (unit testing)

## Author
sn-labs-user
