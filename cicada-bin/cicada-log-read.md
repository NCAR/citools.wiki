```text
NAME
    cicada-log-read - Read from a CICADA log

SYNOPSIS
    cicada-log-read [--project=<project>] --deploy-env=<deploy_env>
               [--type=approved|deployed] [--image-tag=<image_tag>]
    cicada-log-read -h|--help
    cicada-log-read --version

DESCRIPTION
    This script reads log messages from the CICADA GitHub repo.
    
    Every log message is associated with a project (target repo), an image tag,
    a type, and a deployment environment. The start of every log entry has a
    distinct format that allows the logs to be searched unambiguously.
    
    The following arguments are currently supported:
    
    --deploy-env=<deploy_env>
        The deployment environment (required).
    
    --image-tag=<image_tag>
        If given, only log entries with a matching image tag are shown.
    
    --project=<project>
        The project (GitHub repo) that is the subject of the log entry. If not
        set, the CIRCLE_PROJECT_REPONAME environment variable is checked for a
        default value.
    
    --type=approved|deployed
        If given, only log entries with a matching type are shown.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    ENVIRONMENT
        CIRCLE_PROJECT_REPONAME
            The name of the active project repository. Set by CircleCI.
    
        DEPLOY_ENV
            The deployment environment.
    
        STATEDIR
            The location of the state directory in the workspace.
    
        GH_TOKEN
            A GitHub Personal Access Token that allows write access to the
            master branch of the CICADA repo.
    
```
