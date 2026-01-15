Week 2 Report

 the project focused on setting up the technical foundation using Docker and Docker Compose. The C++ application and PostgreSQL database were successfully containerized, and all services were configured to run together in a unified environment. Inter-container communication was tested and verified, ensuring system stability. From a project management perspective, tasks were coordinated effectively, progress was tracked through GitHub branches and pull requests, and the project was prepared for application-level development in Week 3.

This week focused on Docker container creation.

Student 2 :i worked on Dockerizing the postgreSQL database for the project.i created a postgreSQL Dockerfile using the official postgreSQL image and configured the database using environment variables.i then built the Docker image locally and pushed it to Docker image locally and pushed it to DockerHub,after that i created  a docker-compose.ymlfile to run the database and application containers together usinf a shared network and a persistent volume.finally, i tested the setup using Docker compose and the containers started successfully.All work was committed to my feature branch with proper commit messages

Student 3 i completed week 2 Dockerization tasks on the feature branch. i created dockerfiles for the application and database, configured docker-compose to run multi-container services, tested the setup locally and commited the changes to the feature branch as instructed
