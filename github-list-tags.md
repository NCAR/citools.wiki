```text
NAME
    github-list-tags - List all tag references for a GitHub repo

SYNOPSIS
    github-list-tags repo_owner/repo_name
    github-list-tags -h|--help
    github-list-tags --version

DESCRIPTION
    This script lists all tag references for a GitHub repo.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    repo_owner/repo_name
        The owner username and repo name, separated by /.
    
ENVIRONMENT
    GH_TOKEN
        A GitHub Personal Access Token that allows read access to the target
        repo.
    
    GH_USER
       If given, use basic authentication with the given user. Required if
       GH_TOKEN is not set.
    
```
