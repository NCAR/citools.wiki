```text
NAME
    cicada-log-write - Write to a CICADA log

SYNOPSIS
    cicada-log-write [--project=<project>] --deploy-env=<deploy_env>
                     --type=approved|deployed --image-tag=<image_tag>
                     [<details>]
    cicada-log-write -h|--help
    cicada-log-write --version

DESCRIPTION
    This script writes a log message to the CICADA GitHub repo.
    
    Every log message is associated with a project (target repo), an image tag,
    a type, and a deployment environment. The start of every log entry has a
    distinct format that allows the logs to be searched unambiguously.
    
    The following arguments are currently supported:
    
    --deploy-env=<deploy_env>
        The deployment environment (required if DEPLOY_ENV environment variable
        is not set).
    
    --image-tag=<image_tag>
        The image tag to include in the message (required). An image tag has
        the form <semver_num>-<timestamp><semver_meta>, where <semver_num> is
        the "major.minor.patch" part of the release tag, <timestamp> is the
        UTC creation time of a specific image, and <semver_meta> is the metadata
        portion of the release tag, with "+" replaced by ".".
    
    --project=<project>
        The project (GitHub repo) that is the subject of the log entry. If not
        set, the CIRCLE_PROJECT_REPONAME environment variable is checked for a
        default value.
    
    --type=approved|deployed
        The approval type (required).
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    <details>
        Optional details (i.e., a user who triggered an event) that will be
        included at the end of the log message.
    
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
