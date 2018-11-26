```text
NAME
    circle-build-push - Conditionally build, push, and register a docker image

SYNOPSIS
    circle-build-push build-args...
    circle-build-push -h|--help
    circle-build-push --version

DESCRIPTION
    This script ensures that there is a registered docker image for the
    current project's $CIRCLE_TAG release. If there isn't one, the
    script builds a new image and metadata file, tags the image with the
    default deployment environment tag and pushes it to its registry, and
    registers the image metadata file.
    
    In either case, the script stores the image tag to the CircleCI
    workspace for later access.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

        build_args...
            All other arguments are passed to docker-cibuild.
    
ENVIRONMENT
    The script assumes all variables managed by circle-env have been set. In
    addition, the following are all required:
    
    GH_TOKEN
        A GitHub Personal Access Token that allows read access to the target
        repo.
    
    IMAGE_NAME
        The tag-less name of the target image in its docker registry.
    
```
