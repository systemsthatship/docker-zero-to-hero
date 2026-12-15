# 01 - Introduction to Docker Compose

## What is Docker Compose?

Docker Compose is a tool for defining and running
multi-container Docker applications.

Instead of managing containers individually, we define
the application services in a YAML file.

Docker Compose helps us:

- Define multiple services.
- Configure networks.
- Configure persistent volumes.
- Manage environment variables.
- Start and stop the complete application.

## Docker commands vs Docker Compose

### Running a container manually

docker run -d --name web -p 8080:80 nginx

### Running the same service using Compose

docker compose up -d

## Key concepts

- Services
- Images
- Containers
- Networks
- Volumes
- Environment variables

## Prerequisites

- Docker Engine or Docker Desktop
- Docker Compose plugin

## Verify installation

docker --version
docker compose version
