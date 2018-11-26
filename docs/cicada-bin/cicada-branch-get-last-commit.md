```text
NAME
    cicada-branch-get-last-commit - Get most recent file committed to branch

SYNOPSIS
    cicada-branch-get-last-commit
    cicada-branch-get-last-commit -h|--help
    cicada-branch-get-last-commit --version

DESCRIPTION
    This script expects to be run from a CircleCI job triggered by the
    addition of an image metadata file to a CICADA "deployment branch".
    
    It finds the most recently committed image metadata file and writes the
    image tag and commit details to standard output.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
