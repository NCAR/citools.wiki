```text
NAME
    github-get-release-by-name - Look up GitHub release info by release name

SYNOPSIS
    github-get-release-by-name [--repo=<repoowner_reponame>] 
                               [--outfile=<outfile>] <release_name>
    github-get-release-by-name -h|--help
    github-get-release-by-name --version

DESCRIPTION
    Use the GitHub API to look up a release by name. This requires getting
    a list of all releases for a repo and searching for a matching
    name.
    
    If the HTTP response status is 404, a "Not found" message is emitted and 1
    is returned. If the HTTP response status is another non-200 status, the
    entire response header and body are written to standard error and 1 is
    returned. If the HTTP response status is 200, the response header is
    discarded, the body is written to standard output, and 0 is returned.
    
    The following arguments are currently supported:
    
    --outfile=<outfile>
        If given, a file to write the result to. If not given, standard output
        is used.
    --repo=<repoowner_reponame>
        The repo owner and repo name, separated by "/". If not given, the
        REPO environment variable is used.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    <release_name>
        The name to search for.
    
ENVIRONMENT
    GH_TOKEN
       A GitHub Personal API Token that will be used to authenticate.
    
    GH_USER
       If given, use basic authentication with the given user. Required if
       GH_TOKEN is not set.
    
    REPO
       The repo owner and repo name, separated by "/".
    
```
