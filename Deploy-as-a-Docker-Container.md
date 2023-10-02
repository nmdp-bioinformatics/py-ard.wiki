# Docker deployment of `py-ard` REST Web Service

For deploying to production, build a Docker image and use that image for deploying to a server.

Build the docker image:
```shell
make docker-build
```

builds a Docker image named `pyard-service:latest`

Build the docker and run it with:
```shell
make docker
```

The endpoint should then be available at [localhost:8080](http://0.0.0.0:8080)