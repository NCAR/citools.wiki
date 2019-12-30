```text
NAME
        versions - Version strings lister

SYNOPSIS
        versions -l|--list
        versions -c|--current [-n|--no-metadata]
        versions -i|--inc [-f|--field=N|patch|minor|major]
        versions -h|--help

DESCRIPTION
        This script is used to evaluate and manipulate multi-part version
        strings. It reads version strings from standard input, one per line.
        A typical use case is expected to involve piping the output of "git
        tag --list" to the script.

        An input version string may optionally start with "v" or "V",
        which is ignored.

        Following the optional "v" or "V", the version string is assumed to
        consist of one or more dot-separated purely numeric components,
        followed by an optional "pre-release version" string, followed by an
        optional "metadata" string. Any input strings that do not conform to
        this format are silently ignored.

        The leading numeric components represent a major version followed by
        progressively more minor versions.

        The pre-release string, if present, starts with either the first
        non-numeric dot-separated component, the first non-numeric substring
        in a component that starts with digits, or the component following the
        first hyphen, whichever comes first. The pre-release string must
        consist of dot-separted components that contain only ASCII
        alphanumerics and hyphens.

        The metadata component, if present, must be separated from the
        preceeding components by a '+' character. This script does not place
        any restrictions on the content of the metadata component.

        Note that "semantic version" strings are consistent with this scheme,
        with the following additional restrictions: there is no leading "v"
        or "V"; there are exactly three leading numeric components; the
        pre-release string always uses a leading hyphen separator; and the
        metadata component can consist only of dot-separted components that
        contain only ASCII alphanumerics and hyphens.

        Output consists of a set of "normalized" version strings written to
        standard output. These have the following format:

          [v|V]<numvers>[-<prerelease>][+<metadata>]

        where [] indicates optional parts, <numvers> is a set of one or more
        dot- separated numeric components, and <prerelease> and <metadata> are
        pre-release and metadata strings as previously described. A leading
        "v" or "V" will be preserved.

        The following options are supported:

        -c|--current
            Find the current (latest) version string in the input. No more than
            one version string will be output.

        -f|--field=N|major|minor|patch
            When used with -i|--inc, indicates which component of the version
            string should be incremented. The value can be a zero-based integer
            index of one of the predefined strings "major" (=0), "minor"
            (=1), or "patch") (=2).
        
        -i|--inc
            Find the latest version string in the input and increment either
            the last numeric component, or the numeric component
            indicated by the -f|--field argument. Following numeric fields are
            all set to 0, and the prerelease and metadata fields will be
            empty. Exactly one version string will be output; if no valid
            versions strings are read from input, the "current" version is
            assumed to be "0.0.0".

        -l|--list
            Validate the input version strings and sort them all from low to
            high. The last string output will be the latest version string.

        -n|--no-metadata
            When used with -c|--current, do not include the metadata part of
            the version string. Note that if the version string is a valid
            "semantic version" string; this will make the string compatible
            with docker tags.
```
