
Welcome to the QuickREG wiki! This page provides an overview of the project.

## Project structure

The underlying setup of this project is a LEMP stack using Docker containers
for each of the following components.

- [Nginx](https://hub.docker.com/_/nginx)
- [PHP](https://hub.docker.com/_/php)
- [MySQL](https://hub.docker.com/_/mysql)
- [phpMyAdmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin)

To simplify defining each container, we have a Docker Compose configuration
file. This lets us build images and start up containers in a unified manner.

As of writing, our compose file format is `3.0` which supports the Docker
Engine releases from `1.13.0`. We have used Docker Engine 19.03.0 during
development. Your installed version can be checked using `docker --version`.

## Building and running the containers

To build and start the containers in the background, first clone the
repository and navigate to the projects root directory (you should see the
`docker-compose.yml` file), then run:

```bash
docker-compose up -d
```

Once everything is downloaded, built, and running, the website can be
accessed at [localhost](http://localhost) and the admin console at
[localhost:8080](http://localhost:8080)

## Useful commands

To view running containers:

```bash
docker-compose ps
```

To stop all containers:

```bash
docker-compose stop
```

To stop and destroy all containers along with associated volumes and images, run:

```bash
docker-compose down -v --rmi all:
```

To view the logs from all containers:

```bash
docker-compose logs -f [service]
```

To start a basic shell inside a container:

```bash
docker-compose exec service sh
```