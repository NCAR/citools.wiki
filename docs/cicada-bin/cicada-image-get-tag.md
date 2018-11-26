```text
NAME
    cicada-image-get-tag - Retrieve the image tag or asset id for a release tag

SYNOPSIS
    cicada-image-get-tag [--asset-id]
    cicada-image-get-tag -h|--help
    cicada-image-get-tag --version

DESCRIPTION
    Image metadata files are stored as "assets" of GitHub repo "releases".
    The name of a metadata file asset is the image's IMAGE_TAG metadata
    attribute. The image tag has the form
    
       <semver_num>-<timestamp><semver_meta>
    
    where <semver_num> is the "major.minor.patch" component of the semantic
    version, and <timestamp> is the UTC creation timestamp for the image, and
    <semver_meta> is the metadata portion of the semantic version (with the
    leading "+" replaced with ".").
    
    The script retrieves image tag for the indicated release and writes it
    to standard output.
    
    The following arguments are currently supported:
    
    --asset-id
        If given the asset id for the image metadata object is written, rather
        than the image tag.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
