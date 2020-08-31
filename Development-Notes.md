
- To prevent unexpected behaviour changes, we have not used the `latest` tag
  with images. Instead, image versions are always specified.
- To keep the project structure tidy, Docker related files are stored inside
  the `.docker` directory with additional per container directories beneath it.
- To minimize the size of downloads, we prefer Alpine linux based images where
  possible.
- By default, Docker Compose creates a *bridge* network. Each container can
  access each other by their private IP address. It may be worthwhile
  providing 'user-defined' bridges for better isolation. However, such a
  setup would become more complex to configure as the number of services
  grow. Docker compose will resolve service names to their containers private
  IP address when running.
- We have only tested this project on Linux hosts. MacOS users may wish to use
  the `delegated` configuration to mounted volumes for better performance.

## Nginx

- Exposed ports:
  - `80` for public HTTP traffic
  - `8080` for HTTP traffic to the phpMyAdmin console
- Volumes:
  - `/etc/nginx/config.d`: NGINX config files, read-only
  - `/var/www/php`: Access to php and html files, read-only
  - `/usr/src/phpmyadmin`: Named volume for use with phpMyAdmin, read-only
- Mounts are read only as the NGINX should not be able to modify the website
  contents or its service configuration.
- Tested by visiting [localhost](http://localhost) once the container is
  running. This displays the "Welcome to nginx" page with no configuration.
- Since the Nginx container tries to resolve the PHP and phpMyAdmin container,
  it must be started after these two containers. Without the `depends_on` property,
  NGINX may start first, in which case the container fails to start.

## PHP

- Volumes:
  - `/var/www/php`: Access to php files
- Use `docker-compose exec php bash` to check that volumes are correctly
  mounted with expected contents, and could ping the `mysql` container.
- Used phpinfo (`echo "<?php phpinfo(); ?>" > ./src/index.php`) to verify the
  base configuration of nginx and php containers. When visiting
  [localhost](http://localhost) with an appropriate NGINX configuration, the
  paged displayed the phpinfo page.
- As with Nginx, this container must start after the MySQL container.

## MySQL

- Volumes:
  - `/etc/mysql/conf.d/my.cnf`: MySQL configuration files, read-only
  - `/docker-entrypoint-initdb.d/db-setup.sql`: Setup scripts, read-only
  - `mysql-data`: Named volume for persistent database storage
- All scripts in `docker-entrypoint-initdb.d` will only be executed if a database
  does not already exist in the mounted volume. If the database schema is changed
  the volume must be destroyed before the project is started.
- Since the database can contains personal information it must not be included in
  the repository. The `mysql-data` volume is used to prevent the database from
  being destroyed every time the container is destroyed on a given host.
- Tested by creating an database with some a table and example data. The contents can
  be viewed with the following commands:

```bash
docker-compose exec mysql bash
export MYSQL_PWD=insecure_root_pw
mysql -u root # Then perform queries such as `SHOW databases;`
```

## phpMyAdmin

- Volumes:
  - /usr/src/phpmyadmin: Named volume for persistent php storage
- Tested by visiting [localhost:8080](http://localhost:8080) once the container is
  running. This presents the phpMyAdmin login page, once logged in as root,
  tables were added to the test database. These tables could then be read from
  the test php page.
- This container depends on the MySQL container.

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
