This codebase implements a CI process with end-to-end tests and continuous development deployment for both the mainnet and testnet.

## `@cardano-graphql/api-cardano-db-hasura`
The [test suites](https://github.com/input-output-hk/cardano-graphql/tree/master/packages/api-cardano-db-hasura/__test__/tests) are scoped to the GraphQL queries, as defined in the [schema](https://github.com/input-output-hk/cardano-graphql/blob/master/api-cardano-db-hasura/src/schema.graphql), and are required to be passing before new code is merged. 

## Run all tests once
```
git clone https://github.com/input-output-hk/cardano-graphql.git
cd cardano-graphql
yarn --offline && yarn build
yarn test
```
## TDD
### Wallaby.js
With your [IDE configured](https://wallabyjs.com/download/)
```
yarn dev
```
Starts the service dependencies and performs a background task of auto-transpiling TS from the GraphQL schema.

### TDD `yarn dev:test`
A [multiplex](https://www.npmjs.com/package/stmux) terminal with the code generator task, 
services, tsc watcher, and jest watcher.

## Starting the app `yarn start`
Services and a [ts-node-dev](https://www.npmjs.com/package/ts-node-dev) watcher

## Integration test strategy
It's convenient to use the Apollo Integration test server during development, particularly with 
Wallaby, as it serves the GraphQL server without booting a HTTP server. The same tests are run on 
the CI server to provide end-to-end assurance, using an instance of ApolloClient and the API running 
in a [Docker container](https://github.com/input-output-hk/cardano-graphql/blob/master/docker-compose.yml).
