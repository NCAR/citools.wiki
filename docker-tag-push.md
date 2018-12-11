```text
NAME
    docker-tag-push - Tag and push a docker image

SYNOPSIS
    docker-tag-push [--semver=<version>] local_image remote_image [tags...]
    docker-tag-push -h|--help
    docker-tag-push --version

DESCRIPTION
    This script is a front-end for "docker tag" and "docker push".
    
    To tag and push, the script requires at least two arguments: a local image
    name and a remote image name. If no tags are specified on the command line,
    the local image name should include a tag; this will be applied to the
    remote image. If the remote image should be pushed to a registry other
    than dockerhub, the remote image name should start with the registry name.
    
    This script uses the docker-get-login if necessary to retrieve a command
    for logging in to the remote registry.
    
    The following arguments are currently supported:
    
    --semver=<version>
        If included, this adds additional tags. Given a semantic version string
        of the form "<major>.<minor>.<patch>", the tags "<major>",
        "<major>.<minor>", and "<major>.<minor>.<patch>" are added.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    local_image
        A local image name.
    
    remote_image
        A remote image name, with or without tags.
    
    [tags]
        Additional tags.
    
```
