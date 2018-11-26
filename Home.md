Welcome to the citools wiki!

Most documents in the wiki are generated automatically when a change is
committed. These documents are simply snapshots of each script's 
documentation.

- [build-fsprofile](https://github.com/NCAR/citools.wiki.git/build-fsprofile.md) - Recursively collect relevant metadata, checksums
- [check-base-image](https://github.com/NCAR/citools.wiki.git/check-base-image.md) - Docker base image update checker
- [cicada-bin/cicada-branch-get-last-commit](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-branch-get-last-commit.md) - Get most recent file committed to branch
- [cicada-bin/cicada-branch-trigger-deploy](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-branch-trigger-deploy.md) - Trigger a deployment in CircleCI
- [cicada-bin/cicada-client-init](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-client-init.md) - Initialize CICADA in a client workflow
- [cicada-bin/cicada-clone-branch](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-clone-branch.md) - Do a shallow clone of the given CICADA branch
- [cicada-bin/cicada-image-get-metadata](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-image-get-metadata.md) - Retrieve an image metadata file
- [cicada-bin/cicada-image-get-tag](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-image-get-tag.md) - Retrieve the image tag or asset id for a release tag
- [cicada-bin/cicada-image-register](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-image-register.md) - Register image metadata with CICADA
- [cicada-bin/cicada-log-deployment](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-log-deployment.md) - Log a successful deployment to CICADA
- [cicada-bin/cicada-log-read](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-log-read.md) - Read from a CICADA log
- [cicada-bin/cicada-log-write](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-log-write.md) - Write to a CICADA log
- [cicada-bin/cicada-register-deployment](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-register-deployment.md) - Register the successful deployment of an image
- [cicada-bin/cicada-release-check](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-release-check.md) - Validate/fix a GitHub release for CICADA
- [cicada-bin/cicada-request-approval](https://github.com/NCAR/citools.wiki.git/cicada-bin/cicada-request-approval.md) - Check with CICADA if an image can be deployed
- [cicada](https://github.com/NCAR/citools.wiki.git/cicada.md) - Adaptor for the CICADA pipeline tools
- [circle-build-push](https://github.com/NCAR/citools.wiki.git/circle-build-push.md) - Conditionally build, push, and register a docker image
- [circle-debug-dump](https://github.com/NCAR/citools.wiki.git/circle-debug-dump.md) - Dump out environment variables and other info
- [circle-deploy](https://github.com/NCAR/citools.wiki.git/circle-deploy.md) - Tag and push a docker image and notify the CD implementor
- [circle-docker-login-init](https://github.com/NCAR/citools.wiki.git/circle-docker-login-init.md) - Retrieve and cache a "docker login" command
- [circle-env](https://github.com/NCAR/citools.wiki.git/circle-env.md) - Define circle-related env variables or verify they are set
- [circle-install-tools](https://github.com/NCAR/citools.wiki.git/circle-install-tools.md) - Install miscellaneous tools for a CircleCI workflow
- [circle-sim](https://github.com/NCAR/citools.wiki.git/circle-sim.md) - Simulate a CircleCI build environment by setting env variables
- [circle-workspace-init](https://github.com/NCAR/citools.wiki.git/circle-workspace-init.md) - Initialize the workspace for a CircleCI workflow
- [citools-docgen](https://github.com/NCAR/citools.wiki.git/citools-docgen.md) - Generate citools documentation
- [docker-build](https://github.com/NCAR/citools.wiki.git/docker-build.md) - Print a list of installed software on a linux host
- [docker-cibuild](https://github.com/NCAR/citools.wiki.git/docker-cibuild.md) - Run "docker build" with added labels, produce metadata
- [docker-get-login](https://github.com/NCAR/citools.wiki.git/docker-get-login.md) - Print a command for logging in to a docker registry
- [docker-pull](https://github.com/NCAR/citools.wiki.git/docker-pull.md) - Pull a docker image after authentication as necessary
- [docker-tag-push](https://github.com/NCAR/citools.wiki.git/docker-tag-push.md) - Tag and push a docker image
- [get-git-version](https://github.com/NCAR/citools.wiki.git/get-git-version.md) - If in a git repo, show its best semantic version number
- [get-image-tags](https://github.com/NCAR/citools.wiki.git/get-image-tags.md) - Retrieve a list of all known tags for a given
- [github-get-release-by-name](https://github.com/NCAR/citools.wiki.git/github-get-release-by-name.md) - Look up GitHub release info by release name
- [github-get](https://github.com/NCAR/citools.wiki.git/github-get.md) - Submit a GET request to the GitHub API
- [github-list-tags](https://github.com/NCAR/citools.wiki.git/github-list-tags.md) - List all tag references for a GitHub repo
- [github-patch](https://github.com/NCAR/citools.wiki.git/github-patch.md) - Submit a PATCH request to the GitHub API
- [github-post](https://github.com/NCAR/citools.wiki.git/github-post.md) - Submit a POST request to the GitHub API
- [install-aws-cli](https://github.com/NCAR/citools.wiki.git/install-aws-cli.md) - Install the AWS CLI
- [install-jq](https://github.com/NCAR/citools.wiki.git/install-jq.md) - Install jq
- [parse-semver](https://github.com/NCAR/citools.wiki.git/parse-semver.md) - Parse semantic version strings
- [sw-manifest](https://github.com/NCAR/citools.wiki.git/sw-manifest.md) - Print a list of installed software on a linux host
- [truthy](https://github.com/NCAR/citools.wiki.git/truthy.md) - Return 1 if the string looks false, 0 otherwise
- [vecho](https://github.com/NCAR/citools.wiki.git/vecho.md) - Verbose-mode echo to stderr
- [versions](https://github.com/NCAR/citools.wiki.git/versions.md) - Version strings lister
