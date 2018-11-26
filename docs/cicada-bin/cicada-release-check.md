```text
NAME
    cicada-release-check - Validate/fix a GitHub release for CICADA

SYNOPSIS
    cicada-release-check
    cicada-release-check -h|--help
    cicada-release-check --version

DESCRIPTION
    Image metadata files are stored as "assets" of GitHub repo "releases".
    The name of a metadata file asset is the image's IMAGE_TAG metadata
    attribute.
    
    This verifies that the GitHub release object exists and is configured
    correctly. It is generally executed at the start of a CircleCI workflow.
    
    The CICADA framework prescribes that release objects have the following
    attributes:
     - The associated tag is a valid semantic version string.
     - If the tag has a pre-release component, it must be an approved name;
       approved names can be defined in the PRERELEASE_ENVIRONMENTS
       environment variable.
     - The release *name* is the release *tag* without a prerelease
       component (e.g. if the tag is "1.0.0-test+build1", the name is
       "1.0.0+build1".).
     - The release is associated with a specific commit SHA (not a branch).
     - When an associated image is deployed, an image metadata file with
       the name <semver_num>-<timestamp>[<semver_meta>] is uploaded as an
       asset to the release, where <semver_num> is the "major.minor.patch"
       part of the release tag, <timestamp> is a compact UTC timestamp
       indicating the image creation time, and <semver_meta> is the metadata
       portion of the release tag (if it is not empty, and with its leading
       "+" replaced with ".").
     - If there is no metadata file asset corresponding to the current
       release tag, the release tag must have a "prerelease" component
       whose name matches the default deployment environment
       ($DEFAULT_ENVIRONMENT).
    
    If either of the first two prescriptions is invalid, the script will
    write an error message and return 1, which should cause the invoking
    CircleCI job to fail.
    
    The script will enforce the remaining prescriptions by modifying the
    release object if necessary. If the last prescription causes the release
    tag to change, the script will return an error after making the
    change; however, the change of tag should trigger a new CircleCI job
    with the new tag.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    CIRCLE_TAG_PRERELEASE
        If CIRCLE_TAG environment variable is set and is a valid semantic
        version string with a prerelease component, the prerelease portion of
        the tag (with its leading "-").
    DEFAULT_DEPLOY_ENV
         The first environment in the $PRERELEASE_ENVIRONMENTS list.
    
     IMAGE_METADATA_CACHE
         Name of a file containing image metadata for the current image.
    
     RELEASE_ID
         The id of the GitHub release object for the $CIRCLE_TAG release.
    
```
