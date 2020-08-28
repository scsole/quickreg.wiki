- We have not used the `latest` tag to prevent breaking changes from causing
  unexpected behaviour. Instead, image versions are always specified.
- To keep the project structure tidy, Docker related files

## Nginx

- Expose `port` `80` for HTTP traffic
- Expose `port` `8080` for HTTP traffic to the phpMyAdmin service
- Tested by visiting [localhost:80](localhost:80) once the container is
  running.  This displayed the "Welcome to nginx" page with no additional
  configuration.
- Mounted config volume at `/etc/nginx/config.d`
- Mounted volume at `/var/www/php`
- Mounts are made read only as the nginx container is only used to serve files
  defined in our configuration
- Since the Nginx container tries to resolve the PHP container, it needs to be
  started after the PHP container starts. Without the `depends_on` properity,
  it may start first, in which case it fails and the service never starts.

## PHP

- Mounted volume at `/var/www/php`
- Can use `docker-compose exec php ash` to check that volumes are correctly
  mounted with expected contents
- By default, Docker Compose creates a *bridge* network. Each container can
  access each other by their private IP address. It may be worthwile providing
  'user-defined' bridges for better isolation. However, such a setup would
  become more complex to configure as the number of services grow.
- Used phpinfo (`echo "<?php phpinfo(); ?>" > ./src/index.php`) to verify the
  base configuration of nginx and php containers.
- As with Nginx, this container must start after the MySQL container.

## MySQL

- Mounted config file at `/etc/mysql/conf.d/my.cnf` This is also read only.
- Additionally, a `mysql-data` volume is required for persistent database
  storage. This data should not be included in the repo which is why we do not
  specify a host mount point.
- Initially tested by creating an empty `test` database and accessing it from a modified
  `index.php`.

## phpMyAdmin

- Tested by visiting [localhost:8080](localhost:8080) once the container is
  running.  This displayed the "Welcome to nginx" page with no additional
  configuration.

