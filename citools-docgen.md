```text
NAME
    citools-docgen - Generate documentation from --help output

SYNOPSIS
    citools-docgen [--bindir=dir] docdir
    citools-docgen -h|--help
    citools-docgen --version

DESCRIPTION
    This script creates documentation pages in the GitHub citools wiki. It
    creates man-like text documents by invoking each script with its --help
    option, and a markdown index file with links to the text documents.
    
    Other repos that use the same scripting conventions as citools can use
    this script as well.
    
    To help identify script files, citools-docgen assumes that all supported scripts
    contain a line starting with "PROG=" or "$PROG =".
    
    The following arguments are currently supported:
    
    --bindir=dir
        If given, the top-level directory containing the scripts to document.
        If not given, the top-level directory in the repo is used. If a
        relative path is provided, it is assumed to relative to the top-level
        directory in the repo.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    docdir
        The output directory.
    
ENVIRONMENT
    REPO
        The owner/repo name of the target script repository. Default is
        "NCAR/citools".
    
FILES
    index.md
        The index file name.
    
    <scriptname>.txt
        The help file for a script.
    
```
