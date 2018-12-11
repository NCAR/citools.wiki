```text
NAME
    check-envvars - Verify that the indicated environment variables are set

SYNOPSIS
    check-envvars [--prog=<progname>] <envvars>
    check-envvars -h|--help
    check-envvars --version

DESCRIPTION
    This is meant to be used in scripts that expect certain environment
    variables to be set.
    
    The following arguments are currently supported:
    
    --prog=<prog>
        The name of the invoking script; this name is used in error messages
        instead of "check-envvars".
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
