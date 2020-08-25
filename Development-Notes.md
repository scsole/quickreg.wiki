# Development Notes

- We have not used the `latest` tag to prevent breaking changes from causing
  unexpected behaviour.

## Nginx

- Expose `port` `80` for HTTP traffic
- Tested by visiting [localhost:80](localhost:80) once the container is
  running.  This displayed the "Welcome to nginx" page with no additional
  configuration.
- Mounted config volume at `/etc/nginx/config.d`
- Mounted volume at `/var/www/php`
- Mounts are made read only as the nginx container is only used to serve files
  defined in our configuration

## PHP

- Mounted volume at `/var/www/php`
- Can use `docker-compose exec php bash` to check that volumes are correctly
  mounted with expected contents
- By default, Docker Compose creates a *bridge* network. Each container can
  access each other by their private IP address. It may be worthwile providing
  'user-defined' bridges for better isolation. However, such a setup would
  become more complex to configure as the number of services grow.
- Used phpinfo (`echo "<?php phpinfo(); ?>" > ./src/index.php`) to verify the
  base configuration of nginx and php containers.
