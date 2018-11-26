```text
NAME
    docker-cibuild - Run "docker build" with added labels, produce metadata

SYNOPSIS
    docker-cibuild [--metadata=file] <BUILD_OPTS>
    docker-cibuild -h|--help
    docker-cibuild --version

DESCRIPTION
    This script passes all arguments with the exception of "--metadata=*"
    to "docker build" and adds some useful "--label" arguments; it also
    captures the output, extracts data from it, and supplements it with
    information from "docker inspect" and git; this metadata is written to
    the file named in the --metadata= argument, or to standard output.
    If a semantic version number can be determined, it also tags the image
    with unique tag of the form 
    
        <semver_num>-<YYYYmmdd>T<HHMMSS>Z[<semver_meta>]
    
    where <semver_num> is the numeric "major.minor.patch" portion of the
    semantic version string, and <YYYmmdd>T<HHMMSS>Z is a UTC timestamp
    reflecting the creation time of the image, and <semver_meta> is the
    metadata portion of the semantic version string, with "." in place of
    "+". For example, given the semantic version string "1.0.2-beta+build2"
    and a creation time of 2018-10-28T14:22:13Z, the tag would be
    "1.0.2-20181028T142213Z.build2". Note that the build tag is itself
    a valid semantic version string.
    
    Note that this will not work if the -q|--quiet option to "docker
    build" is given.
    
    The following arguments are automatically passed to "docker build" in
    addition to any provided arguments:
        --label git.remote.origin=<github_repo_url>
        --label git.revision.sha1=<git_commit_hash>
        --label version=<semver>
    
    The script is meant to be executed as part of an automated build when a
    "release tag" is assigned to a release. In CircleCI, the release tag is
    available in the CIRCLE_TAG environment variable when a build is
    triggered via a tag. The script will actually check the RELEASE_TAG
    environment variable first, then CIRCLE_TAG. If a release tag is
    provided, it should be a valid semantic version tag.
    
    The output from "docker build" will be written to standard output. If
    no "--metadata=file" argument is given, the metadata will follow.
    In any case, metadata is presented as "<parameter>=<value>"
    definitions, one per line, in the given order:
    
      Parameter         Value
      ---------         -----
      METADATA_VERSION  The version of the metadata format; current value is
                        "1.0.0".
      REMOTE_ORIGIN     The github repo URL
      REPO_OWNER        The username of the github repo owner
      REPO_NAME         The name of the github repo
      REVISION_SHA1     The full sha1 hash of the current git revision
      VERSION           A version string for the current revision; the
                        environment variable RELEASE_TAG is used if set,
                        otherwise the environment variable CIRCLE_TAG is used.
      IMAGE_CREATED     The ISO8601 UTC creation time of the image (nanosecond
                        resolution)
      IMAGE_DIGEST      The digest of the image (with leading "sha256:")
      IMAGE_ID          The first 12 characters of the image digest
      IMAGE_TAG         The tag assigned to the image by the script, if there
                        is one. The tag is of the form
                        <semver_num>-<timestamp>[<semver_meta>] (see
                        description above.)
      BASE_TAG          The full (pullable) "tag name" of the base image
      BASE_DIGEST       The full (pullable) "digest name" of the base image
      BASE_REPO_OWNER   The username of the github repo owner of the base image
                        project, if the base image was built by this script.
      BASE_REPO_NAME    The name of the github repo of the base image project,
                        if the base image was built by this script.
      BASE_VERSION      The release tag of the base image, if the base image
                        was built by this script.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    RELEASE_TAG
        If given, a (nominally semantic) version tag for the release. If not
        explicitly set, $CIRCLE_TAG is used.
    
    CIRCLE_TAG
        The active release tag. Set by CircleCI.
    
```
