Docker builds are available on DockerHub:
* [cardano-graphql](https://hub.docker.com/repository/docker/inputoutput/cardano-graphql): [Dockerfile](https://github.com/input-output-hk/cardano-graphql/blob/master/Dockerfile)
* [cardano-graphql-hasura](https://hub.docker.com/repository/docker/inputoutput/cardano-graphql-hasura): [Dockerfile](https://github.com/input-output-hk/cardano-graphql/blob/master/hasura/Dockerfile)


As the service dependencies are all defined in their own images, the [docker-compose.yml](https://github.com/input-output-hk/cardano-graphql/blob/master/docker-compose.yml) is used to provide a self-documenting starting point for your own deployment. It is advised to check a copy into source control, and configure it further to meet your requirements. The default configuration uses the IOHK-managed mainnet config, however you can pass `NETWORK=testnet` or mount you own config for complete control. 

## System Requirements
- [docker v19+](https://docs.docker.com/install/)
- [docker-compose 1.24+](https://docs.docker.com/compose/install/)

## Start in _detached_ mode, then view output from containers
```
docker-compose up -d
docker-compose logs -f
```
The initial sync will take some time and the `cardano-graphql` service may need to be restarted once complete. After this you can freely stop, stop, and rebuild the stack **if you retain the volumes** that persist the node and db state. Once synced, the GraphQL Playground will be fully functional at http://localhost:3100. 

## List containers
```
docker-compose ps -a
```
If `cardano-graphql` has a state of `Exit 0`:
```
docker-compose start cardano-graphql
```
## Display running processes
```
docker-compose top
```
## Stop the stack
```
docker-compose stop
```

## Stop and remove containers, networks, images, and volumes
:warning: Only do this if you need to re-sync from genesis, or wish to wipe all state from the host.
```
docker-compose down -v
```

## Troubleshooting
If you have a port clash on the host, change the mapping in the [docker-compose](https://github.com/input-output-hk/cardano-graphql/blob/master/docker-compose.yml)