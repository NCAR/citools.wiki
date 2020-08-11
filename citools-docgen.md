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
    this script as well. For acceptable results, the --help option should
    output plain text in man-page-like form. In particular, the first line
    of --help should start with "NAME", and the second line should be of
    the form
      <progname> - <description>
    
    Repos that use CircleCI to automate builds can add the following code to
    their config.yml configuration file:
    
          - run:
              name: "Generate documentation"
              command: |
                  set +e
                  git config --global user.email "${GH_USER_EMAIL}"
                  git config --global user.name "${GH_USER_NAME}"
                  git clone --depth 1 https://${GH_TOKEN}@github.com/NCAR/citools.git /tmp/citools
                  REPO=$CIRCLE_PROJECT_USERNAME/$CIRCLE_PROJECT_REPONAME
                  export REPO
                  git clone https://${GH_TOKEN}@github.com/$REPO.wiki.git /tmp/wiki
                  /tmp/citools/citools-docgen --bindir=`pwd` /tmp/wiki
                  cd /tmp/wiki
                  git add .
                  if git commit -m 'Latest doc build' ; then
                      git push
                  fi
    
    The GH_TOKEN, GH_USER_EMAIL, and GH_USER_NAME environment variables are
    typically defined the CircleCI context for the build.
    
    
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
