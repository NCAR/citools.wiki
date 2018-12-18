```text
NAME
    circle-docker-login-init - Retrieve and cache a "docker login" command

SYNOPSIS
    circle-docker-login-init remote_image_name...
    circle-docker-login-init -h|--help
    circle-docker-login-init --version

DESCRIPTION
    Log in to docker registry and cache the login command.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    remote_image_name...
        The name of the remote image, with or without a tag or
        digest specification. Multiple images can be supplied; ultimately there
        will be only one login per register type ("ecr" or "dockerhub").
    
```
