```text
NAME
    docker-image-name - Provide definitions for docker image name components

SYNOPSIS
    docker-image-name [--export]
    docker-image-name --path
    docker-image-name -h|--help
    docker-image-name --version

DESCRIPTION
    This script prints variable definitions to standard output for the following
    variables:
        IMAGE_REGISTRY
            The docker image registry name.
    
        IMAGE_REGISTRY_PATH
            If the registry is the default registry, an empty string; otherwise,
            the registry with a trailing /. This is meant to be combined with
            The image registryThe combined registry, repo, and name, as it would be used in
            a docker command. 
            is left out of this string.
    
        IMAGE_REPO
            The docker image repository name.
    
        IMAGE_NAME
            The base image name.
    
    If any of these variables is already defined as environmnet variables,
    those values are used. Otherwise, defaults are used. The default for
    IMAGE_REGISTRY is "registry-1.docker.io". The default for IMAGE_REPO
    is "ncar". The default for IMAGE_NAME is ${CIRCLE_PROJECT_REPONAME}
    if it is set, or the basename of the git remore origin URL otherwise.
    
    The output is in the form of Bourne-compatible variable assignments, and can
    be "eval'ed".
    
    The following arguments are currently supported:
    
    --export
        If included, an "export" command is also printed.
    
    --path
        If given, instead of printing out variable definitions, a complete
        image "path" is printed out. The form is usually
    
          //
    
        However, if the image registry is the default registry, the form is
    
          /
    
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
