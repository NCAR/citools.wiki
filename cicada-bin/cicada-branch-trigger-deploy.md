```text
NAME
    cicada-branch-trigger-deploy - Trigger a deployment in CircleCI

SYNOPSIS
    cicada-branch-trigger-deploy -h|--help
    cicada-branch-trigger-deploy --version

DESCRIPTION
    This script logs a deployment authorization and triggers the deployment
    of an image for another project. It is meant to be run in a CircleCI job
    that is triggered when an image metadata file is uploaded to a branch in
    the "CICADA" github repo.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
