##Goal
Docker containers to run the C++ application and PostgreSQL database, and prepare the system for containerized execution.

##What was done
	•	PostgreSQL database was configured as a Docker container.
	•	C++ application was containerized using a custom Dockerfile.
	•	Docker Compose file was created to run both containers together.
	•	Inter-container network communication was configured.
	•	Environment variables were defined using .env files.
	•	Initial Docker images were built and pushed to Docker Hub.
	•	Docker Hub links were added to README.md.

##PRs / Issues
	•	Dockerfile and docker-compose setup
https://github.com/emrekubi/student-information-system/pull/13
	•	Docker Hub integration and environment configuration
https://github.com/emrekubi/student-information-system/pull/14

##Who did what
	•	Emre: Wiki management, project board updates, and issue coordination.
	•	Hilal: Dockerfile, Docker Compose, Docker Hub image creation and CI research.
	•	Ezgi: CMake test fixes, Docker build troubleshooting, and application build verification.