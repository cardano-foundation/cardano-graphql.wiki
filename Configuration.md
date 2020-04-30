## ENVs

### `ALLOWED_ORIGINS`: string | RegExp | (string | RegExp)[]
See [CORS](https://github.com/input-output-hk/cardano-graphql/wiki/In-Production#cors) for more info

### `API_PORT`: Number
Default: `3100`

### `CACHE_ENABLED=true`
Cache hits on specific resolvers. This enables a sensible configuration, however may become more flexible in the future.

### `ENGINE_API_KEY`: String
For use with [Apollo Platform](https://www.apollographql.com/docs/apollo-server/migration-engine/), or other compatible service to receive query traces.

### `HASURA_URI`
Hasura GraphQL server endpoint eg `http://localhost:8090/v1/graphql`

### `PROMETHEUS_METRICS=true`
Serves a Prometheus server request information exporter at `/metrics`

### `QUERY_DEPTH_LIMIT`
Default `10`
Used to set [depthLimit](https://github.com/stems/graphql-depth-limit)

### `TRACING=true`
Passed as an option to [ApolloServer](https://www.apollographql.com/docs/apollo-server/api/apollo-server/)