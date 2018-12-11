```text
NAME
    docker-cibuild - Run "docker build" with added labels, produce metadata

SYNOPSIS
    docker-cibuild [--metadata=<metadata_file>] [--image-name=<tagless_name>]
                    [--source-version=<src_vers>]
                    [--image-qualifier=<img_qual>] <BUILD_OPTS>
    docker-cibuild -h|--help
    docker-cibuild --version

DESCRIPTION
    This script runs "docker build", adds some useful labels, and applies a
    unique tag to the resulting image. It also captures the build output,
    extracts data from it, supplements it with information from "docker
    inspect" and various git commands, and writes this metadata to standard
    output.
    
    Note that this will not work if the -q|--quiet option to "docker
    build" is given.
    
    The following arguments are automatically passed to "docker build" in
    addition to any provided arguments:
        --label git.remote.origin=<github_repo_url>
        --label git.revision.sha1=<git_commit_hash>
        --label image.name=<tagless_name>    # see --image-name
        --label image.qualifier=<img_qual>   # see --image-qualifier
        --label source.version=<src_vers>    # see --source-version
    
    Metadata is presented as "<parameter>=<value>" definitions, one per line,
    in the given order:
    
      Parameter          Value
      ---------          -----
      METADATA_VERSION   The version of the metadata format; current value is
                         "1.0.0".
      REMOTE_ORIGIN      The github repo URL
      GIT_REPO           The username and repo name of the github repo, with
                          a separating "/".
      REVISION_SHA1      The full sha1 hash of the current git revision
      SOURCE_VERSION     The source version (see --source-version=<src_vers>)
      IMAGE_CREATED      The ISO8601 UTC creation time of the image
                         (nanosecond resolution)
      IMAGE_DIGEST       The digest of the image (with leading "sha256:")
      IMAGE_ID           The first 12 characters of the image digest
      IMAGE_NAME         The full (registry) docker name, without a tag or
                          digest (see --image-name=<tagless_name>)
      IMAGE_QUALIFIER    The image qualifier (see --image-qualifier=<img_qual>)
      IMAGE_TAG          The unique tag assigned to the image by this script;
                         it has the form
                             <src_vers>-<ctime>[.<img_qual>]    
                         where <ctime> is a compact form of the image creation
                         time.
      BASE_TAG           The full (pullable) "tag name" of the base image
      BASE_DIGEST        The full (pullable) "digest name" of the base image
      BASE_REMOTE_ORIGIN The github repo url for the base image, if the base
                         image was built by this script.
      BASE_GIT_REPO      The username and repo name of the github repo for the
                         base image, with a separating "/"; only available
                         if the base image was built by this script.
    
    The following arguments are currently supported:
    
    --metadata=<metadata_file>
        If given, the name of a local file into which the image metadata should be
        written, instead of standard ouptut.
    
    --image-name=<tagless_name>
        The full name of the image (including its registry, if not dockerhub),
        without a trailing ":<tag>" or "@<digest>" component. This is
        required if the IMAGE_NAME environment variable is not set.
    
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
    IMAGE_NAME
        The default for the --image-name argument.
    
    SOURCE_VERSION
        The default for the --source-version argument.
    
    IMAGE_QUALIFIER
        The default for the --image-qualifier argument.
    
```
