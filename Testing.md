This codebase implements a CI process with end-to-end tests and continuous development deployment for both the mainnet and testnet. The [test suites](https://github.com/input-output-hk/cardano-graphql/tree/master/src/__test__/tests) are scoped to the GraphQL queries, as defined in the [schema](https://github.com/input-output-hk/cardano-graphql/blob/master/src/schema.graphql), and are required to be passing before new code is merged. 

## Run tests once
```
git clone https://github.com/input-output-hk/cardano-graphql.git
cd cardano-graphql
yarn test:e2e
```