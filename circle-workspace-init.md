```text
NAME
    circle-workspace-init - Initialize the workspace for a CircleCI workflow

SYNOPSIS
    circle-workspace-init [--root=<workspace_root>] [--bin=<workspace_bin>]                           [--state=<workspace_state>] --initrc=<init_rc>
    circle-workspace-init -h|--help
    circle-workspace-init --version

DESCRIPTION
    This script initializes the "workspace" at the start of a CircleCI
    workflow.
    
    A CircleCI configuration should define a workspace root directory and create
    two directories under it: one for dynamically-installed software and one
    for workflow state. It should then install the "citools" scripts into
    the workspace and invoke this script:
    
      mkdir -p ${WORKSPACE}/bin ${WORKSPACE}/state
      git clone --depth 1 git@github.com:NCAR/citools.git ${WORKSPACE}/bin
      ${WORKSPACE}/bin/circle-workspace-init \
          --root= --bin=bin --state=state \
          --init-rc=/state/init.rc
    
    Following these commands, the configuration should run a
    "persist_to_workspace" job step with the root set to the $WORKSPACE
    directory and paths "bin" and "state":
    
      - persist_to_workspace:
          root: workspace
          paths:
            - bin
            - state
    
    In subsequent jobs that attach the workspace, "run" job steps in the
    workflow should begin with the following command:
    
      . ${WORKSPACE}/state/init.rc
    
    The "${WORKSPACE}/state/init.rc" file is written by circle-workspace-init.
    It contains environment variable definitions useful to subsequent
    jobsteps. The name of the file is stored in its own environment variable,
    INIT_RC; the definition of INIT_RC is actually included in init.rc.
    See circle-env for more information on the environment variables
    defined.
    
    In addition to writing the "init.rc" file, circle-workspace-init
    installs the "jq" utility (and possibly other software) in
    ${WORKSPACE}/bin, and caches "docker login" commands.
    
    The following arguments are currently supported:
    
    --root=<workspace_root>
        The root directory of the workspace. The path can be absolute or
        relative to $CIRCLE_WORKING_DIRECTORY. The path will be stored in the
        WORKSPACE environment variable in the <init_rc> file. If not given,
        the WORKSPACE environment variable must be set.
    
    --bin=<workspace_bin>
        A directory in which dynamically-installed software should be
        installed. If given, the path must be absolute or relative to
        $WORKSPACE. If absolute, it must be under $WORKSPACE. If not given,
        the LOCAL_BIN environment variable will be used if set, otherwise the
        script's own directory is used. The path will be stored in the
        LOCAL_BIN environment variable in the <init_rc> file.
    
    --state=<workspace_state>
        A directory in which workflow state will be stored. If given, the
        path must be absolute or relative to $WORKSPACE. If absolute, it
        must be under $WORKSPACE. If not given, the STATEDIR environment
        variable will be used if set, otherwise $WORKSPACE/state is
        used. The path will be stored in the STATEDIR environment variable
        in the <init_rc> file.
    
    --initrc=<init_rc>
        A path of a file into which environment variable definitions will be
        written. If given, the path must be absolute or relative to
        $WORKSPACE. If absolute, it must be under $WORKSPACE. If not given,
        the INIT_RC environment variable will be used if set; otherwise
        $WORKSPACE/state/init.rc is used.  The path will be stored in the
        INIT_RC environment variable in the <init_rc> file.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

```
