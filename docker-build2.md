```text
NAME
    docker-cibuild - Run "docker build" in two passes to extract/embed metadata

SYNOPSIS
    docker-cibuild <build_opts>
    docker-cibuild -h|--help
    docker-cibuild --version

DESCRIPTION
    Run "docker build" in two passes: the output from the first pass is
    captured and information about the base image is extracted from it. 
    Additional information about the git release is also collected. In the
    second pass, the collected metadata is added to the new image using labels.
    Image caching is always enabled in the second pass to speed up the build
    and to force the second image to match the first. A unique tag is generated
    and assigned to the final image, and the collected metadata, the unique tag,
    and the final image digest are written to a separate file called
    "image-meta.json".
    
    The following metadata attributes are added to the image using labels:
      git_remote_origin       Git remote origin url
      git_repo                Git username/reponame from the remote origin url
      git_revision_sha1       Git revision sha1 of most recent commit
      source_version          <major>.<minor>.<patch> for the source release
      image_registry          Docker image registry
      image_repo              Docker image repository
      image_name              Image name
      image_path              The registry/repo/name for the image; if the
                              registry is the default docker registry, it is
                              omitted. If a ":<tag>" or "@<digest>" is
                              appended, the name should usable in a docker
                              "pull" command.
      image_qualifier         Image qualifier string
      base_tag                Full "tagged" name of the base image
      base_digest             Digest of the base image
      base_git_remote_origin  Github repo url for the base image, if the
                               base image was built by this script
      base_git_repo           Git username/reponame of the github repo for the
                               base image, if the base image was built by this
                               script.
    The same attributes are written to the metadata file, along with the
    following additional attributes:
      metadata_version        Metadata format version
      image_digest            Digest of the final image
      image_tag               Unique docker tag assigned to the final image
                               
    The "source_version" and "image_qualifier" are derived from the most
    recent semver git tag. If the current revision is tagged with a semantic
    version, that tag is used, otherwise the most recent tag is used after
    incrementing the patch number. The source_version is the major.minor.patch
    semver component, and the image_qualifier is the metadata semver component
    without its leading "+". See the "get-git-version" script.
    
    The "image_registry", "image_repo", "image_name" and "image_path"
    values are obtained using the "docker-image-name" script.
    
    The unique tag assigned to the image is a semantic version string of the
    form
      <source_version>-<timestamp>.<revision>.<image_qualifier>
    where <source_version> and <image_qualifier> match the respective labels,
    <timestamp> is a compact version of the UTC image creation timestamp, and
    <revision> is the abbreviated git revision hash. If the <image_qualifier>
    label is empty, the tag is of the form
      <source_version>-<timestamp>.<revision>
    
    The following arguments are currently supported:
    
    <build_opts>
        All options are passed verbatim to "docker build".
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

ENVIRONMENT
    IMAGE_METADATA_DIR
        If given, the name of a directory to which the image metadata file
        should be written. Default is ".".
    
```
