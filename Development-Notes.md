
- We have not used the `latest` tag to prevent breaking changes from causing
  unexpected behavior. Instead, image versions are always specified.
- To keep the project structure tidy, Docker related files are stored inside
  the `.docker` directory
- To minimize the size of downloads, we used Alpine linux based images where
  possible.

## Nginx

- Expose `port` `80` for public HTTP traffic
- Expose `port` `8080` for HTTP traffic to the phpMyAdmin service
- Tested by visiting [localhost](http://localhost) once the container is
  running. This displayed the "Welcome to nginx" page with no additional
  configuration.
- Mounted config volume at `/etc/nginx/config.d`
- Mounted volume at `/var/www/php`
- Mounts are read only as the nginx container is only used to serve files
  defined in our configuration.
- Since the Nginx container tries to resolve the PHP container, it needs to be
  started after the PHP container starts. Without the `depends_on` property,
  it may start first, in which case it fails and the service never starts.

## PHP

- Mounted volume at `/var/www/php`
- Can use `docker-compose exec php bash` to check that volumes are correctly
  mounted with expected contents
- By default, Docker Compose creates a *bridge* network. Each container can
  access each other by their private IP address. It may be worthwhile
  providing 'user-defined' bridges for better isolation. However, such a
  setup would become more complex to configure as the number of services
  grow.
- Used phpinfo (`echo "<?php phpinfo(); ?>" > ./src/index.php`) to verify the
  base configuration of nginx and php containers.
- As with Nginx, this container must start after the MySQL container.

## MySQL

- Mounted config file at `/etc/mysql/conf.d/my.cnf` This is also read only.
- Mounted setup file at `/docker-entrypoint-initdb.d/db-setup.sql`. Setup
  files in `docker-entrypoint-initdb.d` will only be executed if a database
  does not already exist in the mounted volume.
- Additionally, a `mysql-data` volume is required for persistent database
  storage. This data should not be included in the repo which is why we do not
  specify a host mount point.
- Initially tested by creating an empty `test` database and accessing it from
  a modified `index.php`.

## phpMyAdmin

- Tested by visiting [localhost:8080](http://localhost:8080) once the container is
  running. This presents the phpMyAdmin login page, once logged in as root,
  tables were added to the test database. These tables could then be read from
  the test php page.

## Public web pages

Our public facing html pages are built using
[Bootstrap](https://getbootstrap.com). As this project is designed to be
deployed on an per event/organization basis, it is not heavily themed to make
it easier to personalize.

The registration numbers table can be searched using an input field. The
filtering is performed using javascript locally. This is adequate for small
databases where it is still 'fast' to iterate through all rows. As the
project grows and more entries are expected this will create a suboptimal
experience. Instead, the search should be replaced with a more efficient
method that reduces the number results returned from the database.
