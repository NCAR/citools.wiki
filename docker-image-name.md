```text
NAME
    docker-image-name - Provide definitions for docker image name components

SYNOPSIS
    docker-image-name [--export]
    docker-image-name -h|--help
    docker-image-name --version

DESCRIPTION
    This script prints variable definitions to standard output for the following
    variables:
        IMAGE_REGISTRY
            The docker image registry name.
    
        IMAGE_REPO
            The docker image repository name.
    
        IMAGE_NAME
            The base image name.
    
        IMAGE_PATH
            The full "path" of the image (except for the tag/digest qualifier).
            This is normally
              ${IMAGE_REGISTRY}/${IMAGE_REPO}/${IMAGE_NAME}
    
            However, if the image registry is the default registry, it is
              ${IMAGE_REPO}/${IMAGE_NAME}
    
    If any of these variables except IMAGE_PATH is already defined as environment
    variables, those values are used. Otherwise, defaults are used. The default for
    IMAGE_REGISTRY is "registry-1.docker.io". The default for IMAGE_REPO
    is "ncar". The default for IMAGE_NAME is ${CIRCLE_PROJECT_REPONAME}
    if it is set, or the basename of the git remore origin URL otherwise.
    IMAGE_PATH is always derived from the other variables.
    
    The output is in the form of Bourne-compatible variable assignments, and can
    be "eval'ed".
    
    The following arguments are currently supported:
    
    --export
        If included, an "export" command is also printed.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
