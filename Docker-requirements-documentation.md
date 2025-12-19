This document describes the Docker related requirements and container architecture.

1. PostgreSQL Container
- Base image: postgres:latest
- Runs as a detached container
- Uses environment variables:
  POSTGRES_DB
  POSTGRES_USER
  POSTGRES_PASSWORD
- Uses a volume for data persistence
- Port 5432 exposed only inside Docker network
- Logs accessed via docker logs

2. C++ Application Container
- Base image: ubuntu:22.04
- Required packages installed using apt-get:
  g++, cmake, libpqxx-dev
- Application runs as a foreground process
- Environment variables passed using -e or --env-file
- Uses CMD to start application

Volumes
- Named volume or bind mount for PostgreSQL data directory
- Ensures database data persists after container removal

Networking
- Custom Docker bridge network
- Containers communicate using container names
- Port 5432 is exposed internally within the Docker network

Health Checks (From Dockerfile lab)
- PostgreSQL: pg_isready command
- Application container depends on database readiness

Logs & Debugging (From Section 6)
- Logs monitored using docker logs
- docker inspect used for debugging container state
