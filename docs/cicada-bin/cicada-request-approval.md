```text
NAME
    cicada-request-approval - Check with CICADA if an image can be deployed

SYNOPSIS
    cicada-request-approval
    cicada-request-approval -h|--help
    cicada-request-approval --version

DESCRIPTION
    CICADA logs deployment approvals to log files in the master branch of
    the CICADA repo. Approvals are triggered by committing an image metadata
    file to the appropriate "project" branch of the CICADA repo.
    
    Deployments to the default environment (i.e, the first entry in the
    $PRERELEASE_ENVIRONMENTS list) are automatically approved when
    $TRIGGER_TYPE is "manual", even if no explicit approval has been
    logged. When $TRIGGER_TYPE is "automatic", deployments to the default
    environment are only approved automatically if
    $AUTODEPLOY_AUTOMATIC_BUILD is true.
    
    If a deployment is not automatically approved, the script reads the
    appropriate log file to determine if an image has been approved for
    deployment. If it has not, the script will create a new temporary CICADA
    branch and write the metadata file to it, commit and push the update,
    and then submit a "pull request" to merge the new file into the
    appropriate project branch.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
