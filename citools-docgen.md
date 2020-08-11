```text
NAME
    citools-docgen - Generate documentation from --help output

SYNOPSIS
    citools-docgen [--bindir=dir] docdir
    citools-docgen -h|--help
    citools-docgen --version

DESCRIPTION
    The following arguments are currently supported:
    
    --bindir=dir
        If given, the top-level directory containing the scripts to document.
        If not given, the top-level directory in the repo is used if a list of
        scripts is not provided via the DOCGEN_PROGS environment variable. If a
        relative path is provided, it is assumed to relative to the top-level
        directory in the repo.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    docdir
        The output directory.
    
ENVIRONMENT
    DOCGEN_PROGS
        If set, a whitespace-separated list of programs with a --help option
        that should be used to generate documentation. If not set, scripts
        under the --bindir directory containing a line starting with "PROG="
        or "$PROG =" are used.
    
    REPO
        The owner/repo name of the target script repository. Default is
        "NCAR/citools".
    
FILES
    index.md
        The index file name.
    
    <scriptname>.txt
        The help file for a script.
    
```
