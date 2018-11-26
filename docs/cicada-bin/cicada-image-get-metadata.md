```text
NAME
    cicada-image-get-metadata - Retrieve an image metadata file

SYNOPSIS
    cicada-image-get-metadata [--attr=<attrname>] <file>
    cicada-image-get-metadata -h|--help
    cicada-image-get-metadata --version

DESCRIPTION
    Image metadata files are stored as "assets" of GitHub repo "releases".
    The name of a metadata file asset is the image's IMAGE_TAG metadata
    attribute.
    
    This script retrieves the image metadata asset from the current release.
    
    The following arguments are currently supported:
    
    --attr=<attrname>
        If given, the name of a specific metadata attribute; the value of the
        attribute is written to standard output.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    <file>
        The name of a local file where the metadata file should be copied. If
        not given, the metadata file is landed in the $IMAGE_METADATA_CACHE
        file.
    
```
