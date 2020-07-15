# Yarn
The project is composed of multiple packages, and uses [Yarn Workspaces](https://classic.yarnpkg.com/en/docs/workspaces/) to centrally manage development dependencies via an offline cache.
``` console
git clone --branch {VERSION_TAG} https://github.com/input-output-hk/cardano-graphql.git
cd cardano-graphql
yarn --offline --frozen-lockfile && yarn build
```
Entrypoint at `./packages/server/dist/index.js`

# Nix
``` console
nix-build -A cardano-graphql
```
## Hasura
Currently the Hasura components are sourced in this repository for convenience.
``` console
nix-build -A graphql-engine
nix-build -A hasura-cli
```