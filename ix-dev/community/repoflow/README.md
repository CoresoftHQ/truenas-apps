# RepoFlow

[RepoFlow](https://repoflow.io) is a self-hosted universal package and artifact management platform. It lets you host, proxy and manage packages for npm, PyPI, Docker, Maven, NuGet, Helm, Cargo, RubyGems and many more registry types from a single web interface.

This app deploys the full RepoFlow stack as described in the [official Docker Compose installation guide](https://docs.repoflow.io/Self-Hosting/Installation/docker-compose/deploying): an Nginx reverse proxy, the RepoFlow client (frontend) and server (backend), a PostgreSQL database, a MinIO S3-compatible object store and a Hasura GraphQL engine.

> The default administrator login is the username you configure (default `admin`) with the admin password you set during installation. Change it after the first login.
