```text
NAME
    sw-manifest - Print a list of installed software on a linux host

SYNOPSIS
    sw-manifest
    sw-manifest <docker_image>
    sw-manifest -h|--help
    sw-manifest --version

DESCRIPTION
    Print a list of installed software on a linux host, including the output
    of "uname -mvr", the distro version, and all packages reported by the
    resident package manager.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    <docker-image>
        If a non-option argument is given, it is assumed to be the name of
        a local docker image; a temporary container is created and the
        script is run inside the container.
    
```
