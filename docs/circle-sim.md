```text
NAME
    circle-sim - Simulate a CircleCI build environment by setting env variables

SYNOPSIS
    circle-sim <command> ...
    circle-sim -h|--help
    circle-sim --version

DESCRIPTION
    This script simulates a CircleCI build environment by setting environment
    variable that CircleCI would normally set before running the indicated
    command. It will not set CIRCLE_TAG, and CIRCLE_BRANCH will be set to
    "master" by default, but if CIRCLE_TAG and CIRCLE_BRANCH are already in
    the environment when this script is invoked, the existing values will be
    passed on.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
