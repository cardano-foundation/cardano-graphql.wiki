## After Cardano DB has changed
1. [Rebuild](https://github.com/input-output-hk/cardano-graphql/wiki/Docker#rebuild-cardano-db) if required 
2. Update Hasura if required
[Official Documentation](https://docs.hasura.io/1.0/graphql/manual/index.html)
- `cd packages/api-cardano-db-hasura/hasura/project && hasura console`
- Make the required metadata changes through the managed Hasura Console instance presented, and changes will be synced