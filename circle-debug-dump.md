```text
Environment variables:
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CIRCLE_COMPARE_URL=
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=72
    CI=true
    HOSTNAME=efaea2e047b7
    PHP_INI_DIR=/usr/local/etc/php
    GH_TOKEN=----
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5e0a5cb001f13956a4aaaebb-0-build
    SHLVL=1
    HOME=/home/circleci
    ARCHIVA_PASS=L6FfmZhiWwT@8TvfoPGvNfP4
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/72
    OLDPWD=/home/circleci/project
    NO_PROXY=127.0.0.1,localhost,circleci-internal-outer-build-agent
    CIRCLECI=true
    CIRCLE_REPOSITORY_URL=git@github.com:NCAR/citools.git
    CIRCLE_WORKING_DIRECTORY=~/project
    CIRCLE_INTERNAL_CONFIG=/.circleci-runner-config.json
    PHP_LDFLAGS=-Wl,-O1 -Wl,--hash-style=both -pie
    PHP_MD5=
    PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    PHP_VERSION=7.2.26
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-269743665
    GPG_KEYS=----
    ARCHIVA_USER=sweg-ci
    CIRCLE_WORKFLOW_ID=326bdf4d-a7ce-456a-bbe5-d713fcb20990
    PHP_ASC_URL=https://www.php.net/get/php-7.2.26.tar.xz.asc/from/this/mirror
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=3b400c21-f9e8-4729-a255-3aaac99b148b
    PHP_URL=https://www.php.net/get/php-7.2.26.tar.xz/from/this/mirror
    CIRCLE_WORKFLOW_WORKSPACE_ID=326bdf4d-a7ce-456a-bbe5-d713fcb20990
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    REPO=NCAR/citools
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    LANG=C.UTF-8
    CIRCLE_USERNAME=gwilliam-ucar-edu
    SSH_AUTH_SOCK=/tmp/circleci-269743665/ssh_auth_sock
    CIRCLE_NODE_INDEX=0
    CIRCLE_JOB=gendocs
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_PROJECT_USERNAME=NCAR
    BASH_ENV=/tmp/.bash_env-5e0a5cb001f13956a4aaaebb-0-build
    ARTIFACTORY_USER=circle-ci
    PWD=/home/circleci/project
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=71
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=1dd3bc875e105f5c9d21fb4dc240670bd2c22037820ff03890f5ab883c88b78d
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=b3a4e0aec6fd3b580d6383daa1c30e817f786937
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 252
    drwxr-xr-x 6 circleci circleci  4096 Dec 30 20:23 .
    drwxr-xr-x 4 circleci circleci  4096 Dec 30 20:23 ..
    drwxr-xr-x 2 circleci circleci  4096 Dec 30 20:23 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Dec 30 20:23 .git
    -rw-r--r-- 1 circleci circleci    42 Dec 30 20:23 .gitignore
    -rw-r--r-- 1 circleci circleci  1106 Dec 30 20:23 README.md
    -rwxr-xr-x 1 circleci circleci   900 Dec 30 20:23 aws
    -rwxr-xr-x 1 circleci circleci  1144 Dec 30 20:23 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  2989 Dec 30 20:23 buildinfo
    -rwxr-xr-x 1 circleci circleci  3865 Dec 30 20:23 check-base-image
    -rwxr-xr-x 1 circleci circleci   901 Dec 30 20:23 check-envvars
    -rwxr-xr-x 1 circleci circleci  1308 Dec 30 20:23 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  1299 Dec 30 20:23 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4855 Dec 30 20:23 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Dec 30 20:23 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Dec 30 20:23 circle-post
    -rwxr-xr-x 1 circleci circleci  2645 Dec 30 20:23 circle-sim
    -rwxr-xr-x 1 circleci circleci   308 Dec 30 20:23 citools
    -rw-r--r-- 1 circleci circleci  2061 Dec 30 20:23 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  2789 Dec 30 20:23 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6252 Dec 30 20:23 docker-build
    -rwxr-xr-x 1 circleci circleci  8869 Dec 30 20:23 docker-build2
    -rw-r--r-- 1 circleci circleci  6894 Dec 30 20:23 docker-ci
    -rwxr-xr-x 1 circleci circleci  7532 Dec 30 20:23 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  6137 Dec 30 20:23 docker-cimeta
    -rwxr-xr-x 1 circleci circleci  1436 Dec 30 20:23 docker-citag
    -rwxr-xr-x 1 circleci circleci  2731 Dec 30 20:23 docker-get-login
    -rwxr-xr-x 1 circleci circleci  2453 Dec 30 20:23 docker-image-name
    -rwxr-xr-x 1 circleci circleci   583 Dec 30 20:23 docker-pull
    -rwxr-xr-x 1 circleci circleci  2248 Dec 30 20:23 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  1313 Dec 30 20:23 get-aws-parameters
    -rwxr-xr-x 1 circleci circleci  3068 Dec 30 20:23 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Dec 30 20:23 get-image-tags
    -rwxr-xr-x 1 circleci circleci   530 Dec 30 20:23 git-commit-message-tags
    -rwxr-xr-x 1 circleci circleci   924 Dec 30 20:23 git-unversioned-commits
    -rwxr-xr-x 1 circleci circleci  3234 Dec 30 20:23 github-get
    -rwxr-xr-x 1 circleci circleci  2382 Dec 30 20:23 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   807 Dec 30 20:23 github-list-tags
    -rwxr-xr-x 1 circleci circleci  2054 Dec 30 20:23 github-patch
    -rwxr-xr-x 1 circleci circleci  2377 Dec 30 20:23 github-post
    -rwxr-xr-x 1 circleci circleci  9856 Dec 30 20:23 github-release-util
    -rwxr-xr-x 1 circleci circleci  1076 Dec 30 20:23 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1443 Dec 30 20:23 install-jq
    -rwxr-xr-x 1 circleci circleci  3472 Dec 30 20:23 parse-semver
    -rw-r--r-- 1 circleci circleci   456 Dec 30 20:23 script-template
    -rw-r--r-- 1 circleci circleci   293 Dec 30 20:23 setup-scratchdir.rc
    -rw-r--r-- 1 circleci circleci   679 Dec 30 20:23 suidwrapper.c
    drwxr-xr-x 2 circleci circleci  4096 Dec 30 20:23 test
    drwxr-xr-x 2 circleci circleci  4096 Dec 30 20:23 testlib
    -rwxr-xr-x 1 circleci circleci   755 Dec 30 20:23 truthy
    -rwxr-xr-x 1 circleci circleci   440 Dec 30 20:23 vecho
    -rwxr-xr-x 1 circleci circleci 11976 Dec 30 20:23 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Dec 30 20:23 .
    drwxr-xr-x 4 root     root     4096 Dec 30 20:23 ..
    -rw-r--r-- 1 circleci circleci  220 Apr 18  2019 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 Apr 18  2019 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Dec 30 20:23 .gitconfig
    -rw-r--r-- 1 circleci circleci  807 Apr 18  2019 .profile
    drwxr-xr-x 2 circleci circleci 4096 Dec 30 20:23 .ssh
    drwxr-xr-x 6 circleci circleci 4096 Dec 30 20:23 project
git status:
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
```
