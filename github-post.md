```text
NAME
    github-post - Submit a POST or PUT request to the GitHub API

SYNOPSIS
    github-post [--put] path
    github-post -h|--help
    github-post --version

DESCRIPTION
    Submit a POST (or PUT) request to the GitHub API. The body of the request is
    read from standard input.
    
    If the HTTP response status is 404, a "Not found" message is emitted and 1
    is returned. If the HTTP response status is another non-200 status, the
    entire response header and body are written to standard error and 1 is
    returned. If the HTTP response status is 200, the response header is
    discarded, the body is written to standard output, and 0 is returned.
    
    The following arguments are currently supported:
    
    --put
        Submit a PUT rather than a POST.
    
    --user=<github_user>
        Use basic authentication with the given user. Required if the GH_TOKEN
        environment variable is not set.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    path
        The URL without the leading "scheme" (e.g., "/user/repos").
    
ENVIRONMENT
    GITHUB_URL
       The base URL that the command-line argument will be appended to.
       If not given, "https://api.github.com" is used.
    
    GH_TOKEN
       If given, a GitHub Personal API Token that will be used to authenticate.
    
    GH_USER
       If given, use basic authentication with the given user. Required if
       GH_TOKEN is not set.
    
```
