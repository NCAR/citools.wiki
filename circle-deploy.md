```text
NAME
    circle-deploy - Tag and push a docker image and notify the CD implementor

SYNOPSIS
    circle-deploy
    circle-deploy -h|--help
    circle-deploy --version

DESCRIPTION
    This script pulls the target docker image from its registry, tags it,
    pushes the tagged image back, and registers the deployment with the
    CD implementor.
    
    Given a semantic version tag in $CIRCLE_TAG with fields <major>, <minor>,
    and <patch>, the following remote tags will be applied:
    
        <major>.<minor>.<patch>$CIRCLE_TAG_META
        latest
        $DEPLOY_ENV
    
    In addition, if $CIRCLE_TAG_PRERELEASE is empty (signifying a production
    deployment), the following additional tags will also be applied:
        <major>.<minor>.<patch> (if $CIRCLE_TAG_META is not empty)
        <major>.<minor>
        <major>
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    CIRCLE_PROJECT_REPONAME
        The name of the project repository. Set by CircleCI.
    
    CIRCLE_TAG_PRERELEASE
        If CIRCLE_TAG environment variable is set and is a valid semantic
        version string with a prerelease component, the prerelease component
        (with its leading "-").
    
    CIRCLE_TAG_META
        If CIRCLE_TAG environment variable is set and is a valid semantic
        version string with a metadata component, the metadata component
        (with its leading "+").
    
    DEPLOY_ENV
        The deployment environment.
    
    IMAGE_NAME
        The tag-less name of the target image in its docker registry.
    
    STATEDIR
        The location of the state directory in the workspace.
    
FILES
    /image-meta
        A file used to cache the image metadata once it is retrieved from
        CICADA.
    
```
