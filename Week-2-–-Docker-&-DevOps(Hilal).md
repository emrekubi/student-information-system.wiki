# Week 2 – Docker & DevOps Setup

Week 2 focuses on containerizing the Student Information System and establishing a reproducible development environment using Docker, Docker Compose, and CI workflows.

---

## System Architecture for DevOps (Week 2)

The system is composed of two main services running in separate Docker containers:

- **Database Service**
  - PostgreSQL
  - Runs as `sis-db`
  - Uses a named Docker volume for persistent data storage

- **Application Service**
  - C++ command-line application
  - Built using CMake
  - Runs the `sis_app` binary inside a container

Both services communicate over a dedicated Docker network defined in `docker-compose.yml`.

---

## Docker Compose Configuration

### PostgreSQL Container
- Configured via environment variables (`.env`)
- Healthcheck ensures the database is ready before usage
- Data persistence is handled using a named volume

### C++ Application Container
- Built from a custom `Dockerfile`
- Compiles the application using CMake
- Designed to connect to PostgreSQL over the Docker network

---

## Public Docker Hub Images 

To ensure reproducibility and easy setup, public Docker images were built and pushed to Docker Hub:

- **Application Image:** https://hub.docker.com/repository/docker/hilalb/student-information-system-app/general
- **Database Image:** https://hub.docker.com/repository/docker/hilalb/student-information-system-postgres/general

These images allow the system to be run without building locally if desired.

---

## How to Run 

### 1) Create the environment file

```bash
cp .env.example .env
```

### 2) Start the PostgreSQL database

```bash
docker compose up -d db
```

This command starts only the PostgreSQL service in detached mode. The container runs as sis-db and initializes the database using the environment variables defined in the .env file. A healthcheck is used to ensure the database becomes ready before it is accessed.

### 3) Verify database connectivity

```bash
docker exec -it sis-db psql -U sis_user -d sis -c "SELECT 1;"
```

This command is used to verify that the PostgreSQL container is running correctly and accepting connections. The SELECT 1 query is a simple sanity check that confirms the database is reachable and operational.

### 4) Build and run the application container:
```bash
docker compose up --build app
```

This command builds the C++ application image using the custom Dockerfile and starts the application container. During the build process, the application is compiled using CMake and the resulting sis_app binary is executed inside the container.

## Build Configuration Note
During Docker image creation, the build initially failed due to test targets being compiled inside the container environment where test source files may not always be available. To resolve this issue without modifying the existing C++ project structure, a CMake build option was introduced.

Docker builds explicitly disable test compilation using the following configuration:
```text
 DBUILD_TESTS=OFF
```


This ensures that Docker image builds remain stable and reproducible while preserving full test support for local development and CI workflows.

## CI Integration 
 GitHub Actions workflows were added to automate build validation

- CMake configure and build validation
- Dockerfile build verification on pull requests targeting the develop branch

This CI setup helps prevent broken application or Docker builds from being merged into the main development branch and improves overall project stability.
