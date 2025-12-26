## Goal
Containerize the Student Information System using Docker and Docker Compose,
and prepare the infrastructure for Week 3 C++ development.

## What was done
- PostgreSQL database container was configured.
- C++ application was containerized using a custom Dockerfile.
- Docker Compose file was created to run both services together.
- Inter-container network communication was configured.
- Environment variables were defined using `.env` files.
- Docker images were built and pushed to Docker Hub.
- CI workflows were added using GitHub Actions.

## PRs / Issues
- Dockerfile and docker-compose setup  
  https://github.com/emrekubi/student-information-system/pull/13

- Docker Hub integration and environment configuration  
  https://github.com/emrekubi/student-information-system/pull/14

- CI: GitHub Actions build and docker workflows  
  https://github.com/emrekubi/student-information-system/pull/16

## Who did what
- **Emre**: Wiki management, project board updates, issue coordination.
- **Hilal**: Dockerfile, Docker Compose, Docker Hub image creation, CI research.
- **Ezgi**: CMake test fixes, Docker build troubleshooting, local container testing.

## Outcome
- Both containers run successfully using docker-compose.
- Database connectivity verified.
- System is ready for C++ CRUD implementation in Week 3.