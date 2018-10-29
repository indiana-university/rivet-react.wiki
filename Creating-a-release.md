When you are ready to release a new version of `rivet-react`, follow these instructions to make sure that Circle CI, Github PR, and Semantic Versioning all work together.

1. on `develop` bump the version in `package.json` to the next minor version (semantic version will ignore this but it's an important step to trigger Semantic Versioning)
1. create a pull request from `develop` into `master`
1. let others review and approve the pull request
1. merge (using merge and commit so that semantic versioning can use the commit log to determine the version)
1. merge `master` back into `develop`