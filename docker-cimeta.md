```text
NAME
    docker-cimeta - Extract metadata from a docker-cibuild image

SYNOPSIS
    docker-cimeta [--attr=<name>] <image>
    docker-cimeta -h|--help
    docker-cimeta --version

DESCRIPTION
    Inspect a docker image built using docker-cibuild and extract relevant
    metadata. Write the data to standard output as a JSON object.
    
    The following metadata attributes are included:
      base_digest             Digest of the base image
      base_git_remote_origin  Github repo url for the base image, if the
                               base image was built by this script
      base_git_repo           Git username/reponame of the github repo for the
                               base image, if the base image was built by this
                               script.
      base_tag                Full "tagged" name of the base image
      docker_version          The docker version used when building the image
      git_branch              Git branch
      git_remote_origin       Git remote origin url
      git_repo                Git username/reponame from the remote origin url
      git_revision_sha1       Git revision sha1 of most recent commit
      image_created
      image_digest            The image digest
      image_name              Image name
      image_path              The registry/repo/name for the image; if the
                              registry is the default docker registry, it is
                              omitted. If a ":<tag>" or "@<digest>" is
                              appended, the name should usable in a docker
                              "pull" command.
      image_qualifier         Image qualifier string
      image_registry          Docker image registry
      image_repo              Docker image repository
      image_tag               Unique docker tag assigned to the final image
      prerelease              The "prerelease" tag, if set
      source_version          <major>.<minor>.<patch> for the source release
    
    The following arguments are currently supported:
    
    --attr=<name>
        Instead of writing all attributes as a JSON object, show the unquoted
        value of the named attribute. This can be given multiple times.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
