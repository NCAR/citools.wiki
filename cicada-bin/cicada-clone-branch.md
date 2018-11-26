```text
NAME
    cicada-clone-branch - Do a shallow clone of the given CICADA branch

SYNOPSIS
    cicada-clone-branch [--dir=<dir>] <branch>
    cicada-clone-branch -h|--help
    cicada-clone-branch --version

DESCRIPTION
    This script will do a shallow (depth=1) clone of the indicated branch.
    The clone will written to a subdirectory called <branch> under the
    indicated directory.
    
    The following arguments are currently supported:
    
    --dir=<dir>
        The directory under which the clone subdirectory will be written. If
        not given, the environment variable CICADA_CLONE_DIR will be checked
        for a default.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    branch
        The branch name.
    
ENVIRONMENT
    CICADA_CLONE_DIR
        Default parent directory of the clone directory.
    
     GH_TOKEN
         A GitHub Personal API Token for accessing the CICADA repo.
    
```
