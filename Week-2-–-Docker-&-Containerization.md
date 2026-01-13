## Goal
Containerize the Student Information System using Docker and Docker Compose,
and prepare the infrastructure for Week 3 C++ development.

## What was done
- C++ application was containerized using a custom Dockerfile. 
- Designed a Docker-based architecture separating the C++ application and PostgreSQL database into independent containers.
- Configured the PostgreSQL container with environment variables, persistent volume storage, and healthcheck support.
- Containerized the C++ application using a custom Dockerfile with a CMake-based build process.
- Created a Docker Compose setup to run both services together with inter-container network communication.
- Verified database container health and connectivity using a `SELECT 1` query.
- Managed environment configuration using `.env` and `.env.example` files.
- Built and pushed public Docker images for both the application (`hilalb/student-information-system-app:latest`) and database (`hilalb/student-information-system-postgres:latest`) to Docker Hub.
- Added GitHub Actions CI workflows to validate CMake and Docker builds on pull requests to the `develop` branch.
``
## PRs / Issues
- Dockerfile and docker-compose setup  
  https://github.com/emrekubi/student-information-system/pull/13

- Docker Hub integration and environment configuration  
  https://github.com/emrekubi/student-information-system/pull/14

- CI: GitHub Actions build and docker workflows  
  https://github.com/emrekubi/student-information-system/pull/16

### Public Docker Hub Images

 - https://hub.docker.com/repository/docker/hilalb/student-information-system-postgres 
 - https://hub.docker.com/repository/docker/hilalb/student-information-system-app
 - https://hub.docker.com/r/ezgierdoganfbu/sis-project-app
 - https://hub.docker.com/r/emrekubi/student-app


## Who did what
- **Emre**:
   - Wiki management and documentation updates
   - Project board planning and progress tracking
   - Issue coordination and pull request management
- **Hilal**: 
   - Containerizing the C++ application and PostgreSQL database using Docker.
   - Implemented and configured Docker Compose for multi-service orchestration and runtime setup.
   - Built, tagged, and published application and database container images to Docker Hub.
   - Diagnosed and resolved Docker build and configuration-related issues.
   - Designed and integrated CI workflows using GitHub Actions for automated build validation.
- **Ezgi (C++ Developer)**:
  - Verified Dockerized C++ application build using CMake.
  - Tested PostgreSQL database connectivity from application container.
  - Executed Docker Compose setup on Ubuntu terminal.
  - Performed build and runtime troubleshooting during Week 2.

## Outcome
- Both containers run successfully using docker-compose.
- Database connectivity verified.
- System is ready for C++ CRUD implementation in Week 3.