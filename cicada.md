```text
NAME
    cicada - Adaptor for the CICADA pipeline tools

SYNOPSIS
    cicada init
    cicada register-image-metadata <image_metadata_file>
    cicada get-image-metadata <image_metadata_file>
    cicada request-deployment-approval <image_metadata_file>
    cicada register-deployment <image_metadata_file>
    cicada -h|--help
    cicada --version

DESCRIPTION
    This script is an adaptor for the CICADA CD implementation See
    CDIMPL-README.md.
    
    Cicada can handle both the pipeline management and image mapping
    responsibilities required of a CircleCI CD implementor. It uses branches
    in a special GitHub repo (called CICADA) and CircleCI branch-triggered
    jobs to handle pipeline management, and it uses GitHub release objects
    and their assets to handing image mapping.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
