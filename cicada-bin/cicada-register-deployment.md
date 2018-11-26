```text
NAME
    cicada-register-deployment - Register the successful deployment of an image

SYNOPSIS
    cicada-register-deployment
    cicada-register-deployment -h|--help
    cicada-register-deployment --version

DESCRIPTION
    CICADA logs approvals and deployments to log files in the master branch of
    the CICADA repo. This script logs a deployment, then executes any
    follow-up actions specified in the CICADA configuration.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
