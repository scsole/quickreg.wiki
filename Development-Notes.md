# Development Notes

- We have not used the `latest` tag to prevent breaking changes from causing
  unexpected behaviour.

## Nginx

- Expose `port` `80` for HTTP traffic
- Tested by visiting [localhost:80](localhost:80) once the container is
  running.  This displayed the "Welcome to nginx" page with no additional
  configuration.
