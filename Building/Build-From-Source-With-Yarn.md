The project is composed of multiple packages, and uses [Yarn Workspaces](https://classic.yarnpkg.com/en/docs/workspaces/) to centrally manage development dependencies via an offline cache.
``` console
git clone --branch {VERSION_TAG} https://github.com/cardano-foundation/cardano-graphql.git
cd cardano-graphql
yarn --offline --frozen-lockfile && yarn build
```
``` console
HASURA_URI=http://localhost:8090 \\
GENESIS_FILE_BYRON=./config/network/mainnet/genesis/byron.json \\
GENESIS_FILE_SHELLEY=./config/network/mainnet/genesis/shelley.json \\
POSTGRES_DB=cexplorer \\
POSTGRES_HOST=localhost \\
POSTGRES_PASSWORD=somePassword \\
POSTGRES_PORT=5432 \\
POSTGRES_USER=someUsername \\
node ./packages/server/dist/index.js
```