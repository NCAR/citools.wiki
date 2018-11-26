```text
NAME
    circle-env - Define circle-related env variables or verify they are set

SYNOPSIS
    circle-env env_file
    circle-env
    circle-env -h|--help
    circle-env --version

DESCRIPTION
    This script either writes environment variable definitions to a given file
    for various CircleCI/citools variables, or verifies that the same variables
    are defined in the environment.
    
    If a file argument is given on the command line, the script will write
    environment variable definitions to the file. The file can subsequently
    be sourced (from a Bourne-ish shell) to actually set the environment
    variables.
    
    Without the filename argument, the script verifies that the variables
    are defined and returns 1 if any are not. It is meant to be run from
    circle-* scripts.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    When writing variable definitions, the following environment variables can
    be predefined; their values will be propagated through if set, and
    initialized otherwise:
    
    CDIMPL
        The name of the "deployment service" to use. Default is
        "cicada". This name must correspond to a script in the
        $LOCAL_BIN directory. See CDIMPL-README.md.
    
    LOCAL_BIN
        The directory where additional software should be defined for use by
        CircleCI jobs.
    
    STATEDIR
        A workspace subdirectory in which state information can be stored
        for sharing among jobs.
    
    WORKSPACE
        The absolute path or path relative to $CIRCLE_WORKING_DIRECTORY of the
        CircleCI workspace root directory for the current workflow.
    
    When writing variable definitions, the following environment variables will
    always be defined from scratch:
    
    CIRCLE_TAG_IS_SEMVER
        "true" if the CIRCLE_TAG environment variable is set and is a valid
        semantic version string, "false" otherwise.
    
    CIRCLE_TAG_NUM
        If CIRCLE_TAG environment variable is set and is a valid semantic
        version string, the numeric (major.minor.patch) portion of the tag.
    
    CIRCLE_TAG_PRERELEASE
        If CIRCLE_TAG environment variable is set and is a valid semantic
        version string with a prerelease component, the prerelease portion of
        the tag (with its leading "-").
    
    CIRCLE_TAG_META
        If CIRCLE_TAG environment variable is set and is a valid semantic
        version string with a metadata component, the metadata portion of
        the tag (with its leading "+").
    
    CITOOLS_CIRCLE_ENV
        Always set to true by this script.
    
    INIT_RC
        The name of the file the script writes to. This file should be sourced
        at the start of CircleCI "run" job steps to set environment
        variables. The INIT_RC variable can be used by job steps that need to
        modify the environment for subsequent job steps. When writing variable
        definitions, if this is pre-defined and does not match the file name
        given on the command line, the script will abort.
    
```
