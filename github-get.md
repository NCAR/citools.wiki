```text
NAME
    github-get - Submit a GET request to the GitHub API

SYNOPSIS
    github-get [--type=<content_type] path
    github-get -h|--help
    github-get --version

DESCRIPTION
    Submit a GET request to the GitHub API.
    
    If the HTTP response status is 404, a "Not found" message is emitted and 1
    is returned. If the HTTP response status is another non-200 status, the
    entire response header and body are written to standard error and 1 is
    returned. If the HTTP response status is 200, the response header is
    discarded, the body is written to standard output, and 0 is returned.
    
    The "path" argument is 
    
    The following arguments are currently supported:
    
    --type=<content_type>
        An alternate content type to use (default is application/vnd.github.v3+json)
        Use basic authentication with the given user. Required if the GH_TOKEN
        environment variable is not set.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    path
        The target URL without the leading "scheme" (e.g.,"/user/repos").
    
ENVIRONMENT
    GITHUB_URL
       The base URL that the command-line argument will be appended to.
       If not given, https://api.github.com is used.
    
    GH_TOKEN
       If given, a GitHub Personal API Token that will be used to authenticate.
    
    GH_USER
       If given, use basic authentication with the given user. Required if
       GH_TOKEN is not set.
    
```
