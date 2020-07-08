# Yarn
The project is composed of multiple packages, and uses [Yarn Workspaces](https://classic.yarnpkg.com/en/docs/workspaces/) to centrally manage development dependencies via an offline cache.
``` console
git clone --branch {VERSION_TAG} https://github.com/input-output-hk/cardano-graphql.git
cd cardano-graphql
yarn --offline --frozen-lockfile && yarn build
HASURA_URI=http:localhost:8090 node  ./packages/server/dist/index.js
```