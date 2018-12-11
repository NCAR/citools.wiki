```text
NAME
    circle-sim - Simulate a CircleCI build environment by setting env variables

SYNOPSIS
    circle-sim [<rcfiles...>]
    circle-sim -h|--help
    circle-sim --version

DESCRIPTION
    This script simulates a CircleCI build environment by setting environment
    variable that CircleCI would normally set before running an interactive
    shell. It will not set CIRCLE_TAG, and CIRCLE_BRANCH will be set to
    "master" by default, but if CIRCLE_TAG and CIRCLE_BRANCH are already in
    the environment when this script is invoked, the existing values will be
    passed on.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    <rcfiles...>
        Source the indicated files before starting the shell. This can be used
        to define additional environment variables (e.g. variables that would
        be defined in a context or as project variables in an actual CircleCI
        job). This can appear multiple times. CircleCI documents the precedence
        of environment variable sources at:
    
           https://circleci.com/docs/2.0/env-vars
    
ENVIRONMENT
    GH_TOKEN
        A GitHub Personal Access Token that allows read access to the target
        repo. This should either be in the environment before invoking the
        script, or defined in a file passed as a command-line argument.
    
```
