```text
NAME
    citools-docgen - Generate citools documentation

SYNOPSIS
    citools-docgen [--wikidir=<dir>] docdir
    citools-docgen -h|--help
    citools-docgen --version

DESCRIPTION
    This script creates documentation pages in the GitHub citools wiki. It
    creates man-like text documents by invoking each script with its --help
    option, and a markdown index file with links to the text documents.
    
    The following arguments are currently supported:
    
    --wikidir=<dir>
        The name of the directory in the wiki in which the documents will be
        installed. This is used in constructing the links to the documents in
        the index file. If not given, the last component of the docdir argument
        is used.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    docdir
        The output directory.
    
FILES
    index.md
        The index file name.
    
    <scriptname>.txt
        The help file for a script.
    
```
