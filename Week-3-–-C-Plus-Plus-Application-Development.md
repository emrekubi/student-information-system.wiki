## Week 3 – C++ Application Development

### Goal
Week 3 focuses on developing the core C++ application logic of the Student Information System and integrating it with the Docker-based infrastructure prepared in Week 2.

### Application Scope (Week 3)
The primary goal of this week is to implement the foundational structure of the Student Information System as a C++ command-line application.  
The application is designed to:

- Run inside a Docker container  
- Connect to a PostgreSQL database service  
- Provide a menu-driven interface for user interaction  
- Prepare the system for full CRUD functionality  

### C++ Application Structure
The C++ application follows a modular structure to ensure maintainability and scalability.

Key components include:

- Main application entry point  
- Menu-based user interface  
- Database connection module  
- Student entity definitions  
- Utility and configuration handling  

The application is compiled using **CMake** and produces the `sis_app` binary, which is executed inside the application container.

### Database Integration
PostgreSQL integration was implemented using the native PostgreSQL client library (libpq / libpqxx).

Key points:

1. Database connection parameters are passed via environment variables  
2. The application connects to the PostgreSQL container over the Docker network  
3. Connection initialization and validation logic is implemented at application startup  
4. Successful connection is verified before executing application logic  

This ensures reliable communication between the C++ application and the database container.

### Docker Runtime Validation
The C++ application was tested entirely within the Docker environment.

Validation steps included:

- Building the application container using Docker Compose  
- Running the application container alongside the PostgreSQL service  
- Verifying successful startup of the application  
- Confirming database connectivity from inside the container  
- Monitoring container logs for runtime errors  

This confirms that the application behaves consistently across environments.

### Development Workflow
During Week 3, development followed a container-first approach:

1. Code changes were built and tested inside Docker  
2. Docker Compose was used to orchestrate services  
3. Runtime behavior was validated using container logs and CLI output  
4. CI pipelines ensured build stability for C++ and Docker configurations  

### PRs / Issues
- Week 3 – Development Progress Tracking  
  https://github.com/emrekubi/student-information-system/issues/33  

- C++ backend implementation and CRUD preparation  
  https://github.com/emrekubi/student-information-system/pull/28  

- CMakeLists.txt updates for database integration  
  https://github.com/emrekubi/student-information-system/pull/27  

### Who did what
**Emre (Project Manager):**
- Managed Week 3 Wiki documentation  
- Coordinated development tasks and timelines  
- Reviewed pull requests and ensured milestone completion  

**Ezgi (C++ Developer):** 
- Implemented the C++ application structure  
- Developed the menu-based application flow  
- Integrated PostgreSQL connectivity using libpq  
- Tested application logic inside Docker containers 

**Hilal (Docker & DevOps Engineer):**
- Updated Dockerfiles for C++ application runtime  
- Assisted with container networking and debugging  
- Verified Docker Compose orchestration and service communication  

### Outcome
- The C++ application runs successfully inside a Docker container  
- PostgreSQL database connectivity is verified  
- Application structure is ready for full CRUD implementation  
- The system is prepared for final feature completion in Week 4
