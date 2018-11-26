```text
NAME
    cicada-client-init - Initialize CICADA in a client workflow

SYNOPSIS
    cicada-client-init [--check]
    cicada-client-init -h|--help
    cicada-client-init --version

DESCRIPTION
    This script initializes the CICADA package. It is meant to be run
    at the start of a workflow.
    
    The following arguments are currently supported:
    
    --check
        If present, the script will verify that all expected variables and
        files have been initialized. This is meant to be used by cicada-*
        scripts.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    This script assumes that all environment variables managed by circle-env
    have been initialized. It will ensure that the following environment
    variables are also set:
    
     AUTODEPLOY_AUTOMATIC_BUILD
         A boolean string (see "truthy" script) that is true to enable
         auto-deployment of builds with a $TRIGGER_TYPE of "automatic".
         "Auto-deployment" is deployment without an explicit, manual CICADA
         approval; it is only allowed when deploying to the default
         environment (see DEFAULT_DEPLOY_ENV); deployment to any other
         environment always requires explicit manual approval. When
         $TRIGGER_TYPE is "manual", auto-deployment to the default
         environment is always enabled. This variable is defined in the
         CICADA configuration.
    
     CICADA_BRANCH_CONFIG
         Name of the CICADA branch containing configuration files.
    
     CICADA_BRANCH_LOGS
         Name of the CICADA branch containing logs.
    
     CICADA_CLONE_DIR
         Name of the local directory containing CICADA clones.
    
     DEFAULT_DEPLOY_ENV
         The first environment in the $PRERELEASE_ENVIRONMENTS list.
         Manually-triggered build/deployments to the default environment do
         not required explicit manual approval via the CICADA repo.
         Automatically-triggered build/deployments to the default environment
         *do* require explicit manual approval unless the
         AUTODEPLOY_AUTOMATIC_BUILD variable is true.
    
     DEPLOY_ENV
         The deployment environment for the current build.
    
     GH_TOKEN
         A GitHub Personal API Token for accessing the CICADA repo.
    
     IMAGE_METADATA_CACHE
         Name of a file containing image metadata for the current image.
    
     IMAGE_TAG_CACHE
         Name of a file containing the unique tag for the current image.
    
     PRERELEASE_ENVIRONMENTS
         An ordered list of valid prerelease environments. This variable
         is defined in the CICADA configuration.
    
     PRODUCTION_ENVIRONMENT
         The name of the production deployment environment. This variable is
         defined in the CICADA configuration.
    
     RELEASE_ID
         The id of the GitHub release object for the $CIRCLE_TAG release.
    
     RELEASE_OBJ_ASSET_ID_CACHE
         Name of a file containing the asset id for the image metadata file,
         which is stored as an asset of the release.
    
     RELEASE_OBJ_ASSET_LIST
         Name of a file containing the list of assets belonging to the release.
    
     RELEASE_OBJ_CACHE
         Name of a file containing the current release object's metadata.
    
     REPO
         $CIRCLE_PROJECT_USERNAME/$CIRCLE_PROJECT_REPONAME
    
     TRIGGER_TYPE
         The type of trigger for the current job; either "manual" or
         "automatic".
    
```
