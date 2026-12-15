
# Episode 6 - Docker Compose

Welcome to Episode 6 of Docker Zero to Hero by System That Ships!

In this episode, learn how to manage multiple Docker containers
using Docker Compose.

## Learning objectives

- Understand Docker Compose architecture.
- Understand Compose YAML syntax.
- Create your first Compose application.
- Run multiple services using one Compose file.
- Configure service dependencies.
- Understand Docker Compose networking.
- Persist application data using named volumes.
- Troubleshoot Compose applications.

## Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose plugin
- Basic Docker commands
- Basic YAML understanding

Verify your installation:

```bash
docker --version
docker compose version
```

## Episode Labs

### Lab 01 - Introduction

Understand Docker Compose and why it is useful.

Folder: `01-introduction/`

### Lab 02 - Compose YAML

Understand services, images, ports, volumes,
networks and environment variables.

Folder: `02-compose-yaml/`

### Lab 03 - First Compose Application

Run a simple Nginx website using Docker Compose.

Folder: `03-first-compose-app/`

Application URL:

http://localhost:8080

Commands:

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

### Lab 04 - Multi-Service Application

Run WordPress and MySQL using a single Compose file.

Folder: `04-multi-service-app/`

Application URL:

http://localhost:8080

Commands:

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

### Lab 05 - Volumes and Networks

Learn persistent storage and custom networking
with WordPress and MySQL.

Folder: `05-volumes-and-networks/`

Commands:

```bash
docker compose config
docker compose up -d
docker compose ps
docker volume ls
docker network ls
docker compose down
```

To remove the containers, networks and named volumes:

```bash
docker compose down -v
```

WARNING: The command above deletes the Compose-managed
named volumes and their stored data.

## Important Docker Compose Commands

| Command | Description |
|---|---|
| docker compose up -d | Start services in background |
| docker compose up --build | Build and start services |
| docker compose down | Stop and remove containers and networks |
| docker compose ps | List services |
| docker compose logs | View logs |
| docker compose logs -f | Follow logs |
| docker compose exec | Execute command in a running service |
| docker compose stop | Stop services |
| docker compose start | Start stopped services |
| docker compose restart | Restart services |
| docker compose config | Validate and display configuration |

## Key Takeaways

By the end of this episode, you should be able to:

1. Define multiple services in a Compose file.
2. Run an application using one command.
3. Configure service-to-service communication.
4. Configure named volumes for persistent storage.
5. Understand the relationship between containers,
   services, networks and volumes.

## What's Next?

Episode 7 - Multi-Container Applications

We will build a practical application with:

- Frontend
- Backend API
- Database
- Docker networking
- Docker Compose

## GitHub Repository

https://github.com/systemsthatship/docker-zero-to-hero.git

## Channel

System That Ships

Learn. Build. Ship.

