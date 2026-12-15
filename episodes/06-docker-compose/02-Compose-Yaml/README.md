# 02 - Understanding Docker Compose YAML

A Compose file describes the services that make up
our application.

## Basic structure

services:
  web:
    image: nginx
    ports:
      - "8080:80"

## Important sections

### services

Defines the containers required by the application.

### image

Specifies the Docker image used by a service.

### ports

Maps a host port to a container port.

### volumes

Mounts persistent storage or host directories.

### networks

Defines how services communicate.

### environment

Passes configuration values to containers.

## Validate Compose configuration

docker compose config
