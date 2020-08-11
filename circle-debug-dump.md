```text
NAME
    circle-debug-dump - Dump out environment variables and other info

SYNOPSIS
    circle-debug-dump

DESCRIPTION
This script just dumps to standard output various information that can be
helpful when debugging a CircleCI job.
    
All environment variables are displayed, but the values of variables that
look like secure keys are shown as "----".

```
