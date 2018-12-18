```text
NAME
    github-release-util - Utility for managing GitHub "release" object

SYNOPSIS
    github-release-util --create-release
    github-release-util --download-asset=<regex> [--cache=<dir>] [<release_tag>]
    github-release-util --get-releases [--cache=<dir>]
    github-release-util --get-release [--cache=<dir>] [<release_tag>]
    github-release-util --patch-release [--cache=<dir>] [<release_tag>]
    github-release-util --purge-cache [--cache=<dir>]
    github-release-util --upload-asset=<file_name> [--asset=<name>] [--cache=<dir>]
                        [<release_tag>]
    github-release-util -h|--help
    github-release-util --version

DESCRIPTION
    This script supports various operations on GitHub "release" objects.
    
    The following arguments are currently supported:
    
    --create-release
        Create a release using a JSON object read from standard input. 
        The object should contain the following members: tag_name,
        target_commitish, name, body, draft, and prerelease. Any other members
        are ignored.
    
    --download-asset=<regex>
        Download the indicated asset; select the first asset with a name
        matching the given pattern. The pattern must be a simple regular
        expression, which will be automatically anchored at the beginning
        (i.e. there is an implied leading "^"). Write the asset contents
        to standard output.
    
    --get-releases
        Retrieve JSON objects for all releases; JSON is written to standard
        output.
    
    --get-release
        Retrieve a specific release. A JSON object is written to standard
        output.
    
    --patch-release
        Read a JSON object from standard input and use it to patch the release.
        The object should contain the following members: tag_name,
        target_commitish, name, body, draft, and prerelease. Any other members
        are ignored.
    
    --purge-cache
        Purge the cache.
    
    --upload-asset=<file_name>
        Upload the named file as an asset to the release. The name of the
        asset will be the basename of the file, unless the --asset option
        is also given.
    
    --asset
        When used with --upload-asset, the name to assign to the asset,
        instead of the basename of the uploaded file. Note that GitHub has
        restrictions on asset names and silently maps illegal characters to
        "." on upload. To be safe, you should only use alphanumerics,
        "-", "_", and "." in asset names.
    
    --cache=<dir>
        The name of a directory in which release info will be cached. If not
        given, the directory named by the STATEDIR environment variable is used
        if it is set; otherwise, "$TMPDIR" is used if set; otherwise
        "/tmp" is used.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    release_tag
        The "tag_name" of the release (not the "name"). If not given, the
        RELEASE_TAG environment variable is used.
    
ENVIRONMENT
    GH_TOKEN
       A GitHub Personal API Token that will be used to authenticate.
    
    GH_USER
       If given, use basic authentication with the given user. Required if
       GH_TOKEN is not set.
    
    GH_REPO
        The target Github username and repository name, with a separating
        "/". If not set, the value is derived using "git config --get
        remote.origin.url"
    
    RELEASE_TAG
        The default release tag, if the --release-tag argument is not
        given.
    
    STATEDIR
        A directory for storing job state. The script uses this directory
        for cacheing if no --cache argument is given.
    
```
