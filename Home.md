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

As of writing this page, our compose file format is `3.8` which supports the
Docker Engine releases from `19.03.0`. Your installed version can be checked
using `docker --version`. This choice was somewhat arbitrary other than being
the latest file format today, as we currently do not use parameters that are
not present in older releases.

## Building and running the containers

To build and start the containers in the background, first navigate the repos
root directory (you should see the `docker-compose.yml` file), then run:

```bash
docker-compose up -d
```

To view running container, run:

```bash
docker-compose ps
```

To stop all containers, run:

```bash
docker-compose stop
```

To view the logs from all containers

```bash
docker-compose logs -f [service]
```
