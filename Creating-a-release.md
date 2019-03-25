When you are ready to release a new version of `rivet-react`, follow these instructions to make sure that Circle CI, Github PR, and Semantic Versioning all work together.

1. On `develop` bump the version in `package.json` to match the currently released version if it is mismatched.  The release process increments the version number during the build but it is not committed back to the project so it has to be updated manually.
1. Create a pull request from `develop` into `master`
1. Let others review and approve the pull request
1. Merge (using merge and commit so that semantic versioning can use the commit log to determine the version)
1. Merge `master` back into `develop` to sync everything back up.