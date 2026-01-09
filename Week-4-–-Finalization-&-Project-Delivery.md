### Goal

Week 4 focuses on completing the Student Information System, finalizing core functionalities, validating the full system workflow, and preparing the project for final submission and evaluation.

### Final Application Features (Week 4)

During this week, the C++ application was completed with essential Student Information System functionalities.
Implemented features include:
1. Menu-driven command-line interface
2. Student record creation
3. Student record listing
4. Student record update
5. Student record deletion
6. Input validation and basic error handling.

These features form a complete CRUD (Create, Read, Update, Delete) workflow for managing student data.

### Database Operations

All CRUD operations are executed directly on the PostgreSQL database. 

Key implementation details:
- SQL queries are executed from the C++ application using libpq
- Transactions ensure data consistency during create and update operations
- Query results are parsed and displayed via the CLI interface
- Database connection lifecycle is managed safely within the application.

This guarantees data integrity and reliable persistence.

### End-to-End System Validation

The full system was tested end-to-end using Docker Compose.
Validation steps included:
1. Starting all services using docker compose up
2. Verifying PostgreSQL container health
3. Running the C++ application inside the application container
4. Executing all CRUD operations via the CLI menu
5. Confirming data persistence across container restarts.

This validates that the system behaves correctly in a containerized environment.

### Documentation & Project Cleanup

Final documentation updates were completed to ensure clarity and usability.

Completed tasks:

1. Updated README.md with final setup and usage instructions
2. Verified INSTALL.md for clean project installation steps
3. Cleaned unused configuration and temporary files
4. Ensured consistent naming and folder structure
5. Final review of Dockerfile, docker-compose.yml, and CI workflows

### CI/CD Final Validation

CI pipelines were executed successfully before final submission.

Verified workflows:

- CMake build validation
- Docker image build verification
- Pull request checks on develop and main branches.

This ensures that the project is stable and reproducible.

### PRs / Issues

Final C++ CRUD implementation

https://github.com/emrekubi/student-information-system/pull/19

Documentation finalization and cleanup

https://github.com/emrekubi/student-information-system/pull/20

### Who did what

Emre (Project Manager):

- Final Wiki updates and documentation review
- Coordinated final submissions and deadlines
- Reviewed and merged final pull requests

Ezgi (C++ Developer):

- Implemented full CRUD functionality
- Added input validation and error handling
- Tested database operations end-to-end

Hilal (Docker & DevOps Engineer):

- Verified Docker Compose stability
- Finalized Docker images and runtime setup
- Ensured CI workflows passed successfully

### Outcome

- Fully functional Student Information System
- Complete CRUD support via C++ CLI application
- Stable Docker-based runtime environment
- Verified CI pipelines
- Project is ready for final evaluation and delivery