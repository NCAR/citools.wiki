```text
NAME
    get-git-version - If in a git repo, show its best semantic version number

SYNOPSIS
    get-git-version [-v|--verbose] [--ignore-untracked]
    get-git-version -h|--help
    get-git-version --version

DESCRIPTION
    If run in a git repository, this determines the best semantic version
    number for the current state.
    
    If the repo is up-to-date and there is a semantic version tag associated
    with the current release, that version tag is selected. Otherwise, a
    semantic version string will be contructed; it will have the form
      <major>.<minor>.<patch>-<timestamp>.<revision>
    where <major>.<minor>.<patch> is the most recent semver git tag with the
    patch number incremented by one, <timestamp> is a compact UTC timestamp,
    and <revision> is the abreviated git revision hash. If the is no git tag
    that is a valid semver string, <major>.<minor>.<patch> will be 0.0.1.
    If the repo contains any uncommitted/untracked files, ".snapshot" is
    appended.
    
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
