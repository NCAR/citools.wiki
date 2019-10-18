```text
NAME
    docker-citag - Tag and optionally push an image built using docker-cibuild

SYNOPSIS
    docker-citag <image> <tags...>
    docker-citag --push <image> [<tags>...]
    docker-citag -h|--help
    docker-citag --version

DESCRIPTION
    Tag and optionally push an image built using the docker-cibuild script;
    these images contains labels that identify the registry, repo, name, and
    a unique tag.
    
    The following arguments are currently supported:
    
    --push
        If given, push all tags to the docker registery.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    <image>
        The id/name of an image.
    
    <tags>...
        A list of tags to apply. This is optional if the --push option is
        included, in which case only the unique tag already assigned to the
        image is pushed.
    
```
