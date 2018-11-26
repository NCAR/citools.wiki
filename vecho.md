```text
NAME
    vecho - Verbose-mode echo to stderr

SYNOPSIS
    vecho args...
    vecho -h|--help
    vecho --version

DESCRIPTION
    If the CITOOLS_VERBOSE environment variable is set and not empty,
    echo all command-line arguments to standard error.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    CITOOLS_VERBOSE
       Indicates whether verbose mode is enabled.
    
```
