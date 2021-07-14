1. Branch from `master`
2. Update the changelog with meaningful descriptions, and links to PRs where appropriate
3. `./scripts/bump_version.sh {SemVerType}` See [SemVer](https://semver.org/) compliant types.
4. Push the branch and merge into `master` via a PR
5. Use the GitHub GUI to create a release and tag from `master`, matching the version in [package.json](https://github.com/input-output-hk/cardano-graphql/blob/master/package.json)
6. The [post-release workflow](https://github.com/input-output-hk/cardano-graphql/actions/workflows/post_release.yml) will build a Docker image for the version and deploy it to dockerhub.
