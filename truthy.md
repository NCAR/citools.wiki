```text
NAME
    truthy - Return 1 if the string looks false, 0 otherwise

SYNOPSIS
    truthy [--not] <strvalue>
    truthy -h|--help
    truthy --version

DESCRIPTION
    If the string is "false", "no", a leading substring of either, regardless
    of case, or if it is empty, return 1 (Bourne shell's concept of false).
    Otherwise, return 0.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    --not
        Reverse the sense fo the result.
    
```
