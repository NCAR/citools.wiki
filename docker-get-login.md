```text
NAME
    docker-get-login - Print a command for logging in to a docker registry

SYNOPSIS
    docker-get-login [--show-type] [registry_type|remote_image_name]
    docker-get-login -h|--help
    docker-get-login --version

DESCRIPTION
    This script prints a "docker login" command that can be used to
    log in to an indicated docker registry.
    
    If no registry_type or remote_image_name argument is provided on the command
    line, environment variables are examined to determine the registry type: if
    AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY are set, the default registry
    type is "ecr"; otherwise, if DOCKERHUB_USERNAME and DOCKERHUB_PASSWORD
    are set, the default registry type is "dockerhub".
    
    The following arguments are currently supported:
    
    --show-type
        Instead of printing a docker command, print the chosen registry type.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    registry_type
        Either "ecr" or "dockerhub" (upper or lower case).
    
    remote_image_name
        A remote image name.
    
ENVIRONMENT
    DOCKERHUB_DOCKER_LOGIN
       If present, a pre-calculated docker login command for dockerhub.
    
    ECR_DOCKER_LOGIN
       If present, a pre-calculated docker login command for ecr.
    
    AWS_REGION
    AWS_ACCESS_KEY_ID
    AWS_SECRET_ACCESS_KEY
       Authentication info for AWS ecr.
    
    DOCKERHUB_USERNAME
    DOCKERHUB_PASSWORD
       Authentication info for docker hub.
    
```
