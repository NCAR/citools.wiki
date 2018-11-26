```text
NAME
    cicada-image-register - Register image metadata with CICADA

SYNOPSIS
    cicada-image-register image_metadata_file
    cicada-image-register -h|--help
    cicada-image-register --version

DESCRIPTION
    Image metadata files are stored as "assets" of GitHub repo "releases".
    The name of a metadata file asset is the image's IMAGE_TAG metadata
    attribute.
    
    This script uploads the given image metadata file as an asset to the
    appropriate release object in the target project's GitHub repo.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
