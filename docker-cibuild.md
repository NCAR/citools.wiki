```text
NAME
    docker-cibuild - Run "docker build" with added labels, produce metadata

SYNOPSIS
    docker-cibuild [--metadata=<metadata_file>] [--image-name=<image_name>]
                    [--source-version=<src_vers>]
                    [--image-qualifier=<img_qual>] <BUILD_OPTS>
    docker-cibuild -h|--help
    docker-cibuild --version

DESCRIPTION
    This script runs "docker build", adds some useful labels, and applies a
    unique tag to the resulting image. It also captures the build output,
    extracts data from it, supplements it with information from "docker
    inspect" and various git commands, and writes this metadata to a file.
    
    Note that this will not work if the -q|--quiet option to "docker
    build" is given.
    
    The following arguments are automatically passed to "docker build" in
    addition to any provided arguments:
        --label git.remote.origin=<github_repo_url>
        --label git.revision.sha1=<git_commit_hash>
        --label image.registry=<image_registry>
        --label image.repo=<image_repo>
        --label image.name=<tagless_name>    # see --image-name
        --label image.qualifier=<img_qual>   # see --image-qualifier
        --label source.version=<src_vers>    # see --source-version
    
    Metadata is in JSON format as <parameter>:<value> entries, in the
    given order:
    
      Parameter          Value
      ---------          -----
      metadata_version   The version of the metadata format; current value is
                         "1.0.0".
      remote_origin      The github repo URL
      git_repo           The username and repo name of the github repo, with
                          a separating "/".
      revision_sha1      The full sha1 hash of the current git revision
      source_version     The source version (see --source-version=<src_vers>)
      image_created      The ISO8601 UTC creation time of the image
                         (nanosecond resolution)
      image_digest       The digest of the image (with leading "sha256:")
      image_id           The first 12 characters of the image digest
      image_registry     The name of the target docker registry.
      image_repo         The name of the target docker repository.
      image_name         The name of the image.
      image_qualifier    The image qualifier (see --image-qualifier=<img_qual>)
      image_tag          The unique tag assigned to the image by this script;
                         it has the form
                             <source_version>-<ctime>[-<image_qualifier>]    
                         where <ctime> is a compact form of the image creation
                         time.
      base_tag           The full (pullable) "tag name" of the base image
      base_digest        The full (pullable) "digest name" of the base image
      base_remote_origin The github repo url for the base image, if the base
                         image was built by this script.
      base_git_repo      The username and repo name of the github repo for the
                         base image, with a separating "/"; only available
                         if the base image was built by this script.
    
    The "image_registry", "image_repo", and "image_name" are assigned
    defaults using the docker-image-name script.
    
    The basename of the metadata file is the image name.
    
    The image is tagged as <image_name>:<image_tag>.
    
    The following arguments are currently supported:
    
    --metadata=<metadata_file>
        If given, the name of a local file into which the image metadata
        should be written. If not given, "./<image_name>:<image_tag>" is used.
    
    --image-name=<image_name>
        The name of the docker image (without registry or repository components).
        This is required if the IMAGE_NAME environment variable is not set.
    
    --source-version=<src_vers>
        The version number of the source revision. By convention, this is a
        normal semantic version string, without a prerelease or metadata parts.
        It will form part of the unique docker tag for the image, so it must
        consist of legal tag characters. This is required if the SOURCE_VERSION
        environment variable is not set.
    
    --image-qualifier=<img_qual>
        If given, a string that distinguishes the image from other images, or
        provides build metadata. It will form part of the unique docker tag for
        the image, so it must consist of legal tag characters. If not given,
        the IMAGE_QUALIFIER environment variable is used.
    
    <BUILD_OPTS>
        "docker build" options, which are passed through. Including
        -q|--quiet will cause an error.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    IMAGE_QUALIFIER
        The default for the --image-qualifier argument.
    
    SOURCE_VERSION
        The default for the --source-version argument. If not set, the script
        attempts to extract a version string from the RELEASE_TAG and
        CIRCLE_TAG environment variables.
    
```
