Docker builds of `cardano-graphql` are available on
[DockerHub][], built using the root [Dockerfile](https://github.com/input-output-hk/cardano-graphql/blob/master/Dockerfile)

[DockerHub]: https://hub.docker.com/repository/docker/inputoutput/cardano-graphql

# Prerequisites
- [Docker](https://docs.docker.com/install/)
- [Docker-compose](https://docs.docker.com/compose/install/)

As the service dependencies are all defined in their own images, the [docker-compose.yml](https://github.com/input-output-hk/cardano-graphql/blob/master/docker-compose.yml) is used to provide a self-documenting starting point for your own deployment. It is advised to check a copy into source control, and configure it further to meet your requirements. Unless there is a specific need to re-sync from genesis, new versions of services will be created with the existing volumes mounted.

```
docker-compose up -d
```
The initial sync will take some time, but then you can freely stop, stop, and rebuild the stack **if you retain the volumes** that persist the node and db state.

## Will not require re-sync :heavy_check_mark: 
```
docker-compose stop
docker-compose start
``` 
## Stop and remove containers, networks, images, and volumes :warning: 
```
docker-compose down -v
```
## View output from containers
```
docker-compose logs -f
```
## List containers
```
docker-compose ps
```
## Display running processes
```
docker-compose top
```