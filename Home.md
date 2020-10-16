The data returned by this API is sourced from a PostgreSQL database produced by [cardano-db-sync-extended](https://github.com/input-output-hk/cardano-db-sync/tree/master/cardano-db-sync-extended), with runtime query translation and results mapping performed by [Hasura](https://hasura.io/). Cardano GraphQL exposes a domain model and provides addition controls to limit access, prior to delegating the query.

Metadata and SQL migrations are performed by `@cardano-graphql/server` using [Hasura CLI](https://hasura.io/docs/1.0/graphql/manual/hasura-cli/install-hasura-cli.html), which is included in the [Dockerfile](https://github.com/input-output-hk/cardano-graphql/blob/2.0.0/Dockerfile) and [NixOS](./nix/nixos/cardano-graphql-service.nix) service. If deploying via a different method, install `hasura` and make available on the system `PATH`.

# User Guides
- [Docker](https://github.com/input-output-hk/cardano-graphql/wiki/Docker)
- [Nix](https://github.com/input-output-hk/cardano-graphql/wiki/Nix)
- [Build From Source With Yarn](https://github.com/input-output-hk/cardano-graphql/wiki/Build-From-Source-With-Yarn)
- [Configuration](https://github.com/input-output-hk/cardano-graphql/wiki/Configuration)
- [Client Libraries](https://github.com/input-output-hk/cardano-graphql/wiki/Client-Libraries)
- [Interacting With The API](https://github.com/input-output-hk/cardano-graphql/wiki/Interacting-With-The-API)
- [Testing](https://github.com/input-output-hk/cardano-graphql/wiki/Testing)

# Maintainer Guides

> The project uses the [GitLab Flow](https://docs.gitlab.com/ee/topics/gitlab_flow.html) 
process, so branch from `master` for all changes.

- [Development](https://github.com/input-output-hk/cardano-graphql/wiki/Development)
- [Releasing New Versions](https://github.com/input-output-hk/cardano-graphql/wiki/Releasing-New-Versions)