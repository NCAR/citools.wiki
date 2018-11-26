```text
NAME
    build-fsprofile - Recursively collect relevant metadata, checksums

SYNOPSIS
    build-fsprofile [--git-hash] paths...
    build-fsprofile -h|--help
    build-fsprofile --version

DESCRIPTION
    This script recursively visits all files under the indicated paths
    and prints out metadata that can be used to determine if the tree content
    has been modified. Specifically, it prints out the path, file mode, link
    count, owner, group, size, and, for regular files, a checksum and octet
    count.
    
    The script can be used, for example, to determine whether a software
    package update in a docker build has actually changed anything.
    
    The following arguments are currently supported:
    
    --git-hash
        Instead of writing information about each file, a single hash value
        is written for all files using "git hash-object".
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
