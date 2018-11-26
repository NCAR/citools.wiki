```text
NAME
    get-git-version - If in a git repo, show its best semantic version number

SYNOPSIS
    get-git-version [-v|--verbose] [--ignore-untracked]
    get-git-version -h|--help
    get-git-version --version

DESCRIPTION
    If run in a git repository, this tries to determine the semantic version
    number for the current state.
    
    If the repo contains any uncommitted/untracked files, or if the current
    revision is not associated with a semantic version tag, then the script
    will attempt to create a "development" version by incrementing the
    "patch" number of the latest relevant semantic version tag that can be
    found, and adding a "prerelease" string of the form "<tstamp>.dev",
    where <tstamp> is a UTC timestamp of the form "<YYYYmmdd>T<HHMMSS>Z".
    
    If there are no uncommitted/untracked files and the current revision is
    associated with one of more semantic version tags, then the latest
    semantic version tag is used.
    
    If no relevant semantic version tag can be gleaned from the repo,
    "0.0.1-<tstamp>.dev" is used.
    
    The script will write the version tag to standard output. 
    
    The following arguments are currently supported:
    
    -v|--verbose
        Write information messages to stderr.
    
    --ignore-untracked
        Untracked files are ignored when determining whether the repo is
        up-to-date.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
