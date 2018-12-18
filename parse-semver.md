```text
NAME
    parse-semver - Parse semantic version strings

SYNOPSIS
    parse-semver [-i] [-n] [-p] [-m] [-v] version_str
    parse-semver -h|--help
    parse-semver --version

DESCRIPTION
    This script parses a given supposed semantic version string and writes
    one or more of the components to standard output. If the input string is
    not a valid semantic version string, nothing is written and 1 is returned.
    If it is a valid semantic version string, 0 is returned.
    
    Note that a leading "v" or "V" in the input string is allowed, but
    ignored.
    
    The following arguments are currently supported:
    
    -i
        Print the input string (if it is valid).
    
    -n
        Print the numeric component (major.minor.patch).
    
    -p
        Print the prerelease component, with its leading "-".
    
    -m
        Print the metadata component, with its leading "+".
    
    -v
        Print major.minor.patch, major.minor, and major as separate string.
    
    When more than one of the -n, -p, -m options are given, the components
    are printed consecutively with no intervening spaces. For example,
    "-np" would cause "1.0.0-beta+build2" to be transformed to
    "1.0.0-beta".
    
    If -i is given along with -n, -p, or -m, its value is always written
    before the other components and separated from them by a space.
    
    If -v is given along with -n, -p, or -m, its value is always written
    after the other components and separated from them by a space.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
