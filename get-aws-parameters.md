```text
NAME
    get-aws-parameters - Pull parameter definitions from AWS's Parameter Store

SYNOPSIS
    get-aws-parameters [--prefix=parameter_prefix] variable_names...
    get-aws-parameters -h|--help
    get-aws-parameters --version

DESCRIPTION
    Retrieve parameters from the AWS System Manager Parameter Store and write the
    values as shell variable definitions.
    
    The following arguments are currently supported:
    
    --prefix=<parameter_prefix>
        Assume that the parameters in the Parameter Store have names of the
        form <parameter_prefix><variable_name>. The <parameter_prefix> portion
        will not appear in the output.
    
    -h|--help
        Print this help text and exit.

    --version
        Print the version number of the script and exit.

    variable_names...
        The names of the variables to be output; these are also the names of the
        parameters in the Parameter Store, with the parameter_prefix prepended.
    
    
ENVIRONMENT
    AWS_DEFAULT_PROFILE
    AWS_DEFAULT_REGION
    AWS_ACCESS_KEY_ID
    AWS_SECRET_ACCESS_KEY
        These variables are all supported by the aws cli. Refer to AWS
        documentation for details.
    
```
