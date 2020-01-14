```text
Environment variables:
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CIRCLE_COMPARE_URL=
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=73
    CI=true
    HOSTNAME=5cb90ab5c560
    PHP_INI_DIR=/usr/local/etc/php
    GH_TOKEN=----
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5e1e1af42ea0de4c7f6a07c1-0-build
    SHLVL=1
    HOME=/home/circleci
    ARCHIVA_PASS=L6FfmZhiWwT@8TvfoPGvNfP4
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/73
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
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-902609622
    GPG_KEYS=----
    ARCHIVA_USER=sweg-ci
    CIRCLE_WORKFLOW_ID=29dd0c7b-6235-44b2-b42e-9385c261ff10
    PHP_ASC_URL=https://www.php.net/get/php-7.2.26.tar.xz.asc/from/this/mirror
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=b002fb6f-2ab5-4687-b749-3ab8d6a2be40
    PHP_URL=https://www.php.net/get/php-7.2.26.tar.xz/from/this/mirror
    CIRCLE_WORKFLOW_WORKSPACE_ID=29dd0c7b-6235-44b2-b42e-9385c261ff10
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    REPO=NCAR/citools
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    LANG=C.UTF-8
    CIRCLE_USERNAME=gwilliam-ucar-edu
    SSH_AUTH_SOCK=/tmp/circleci-902609622/ssh_auth_sock
    CIRCLE_NODE_INDEX=0
    CIRCLE_JOB=gendocs
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_PROJECT_USERNAME=NCAR
    BASH_ENV=/tmp/.bash_env-5e1e1af42ea0de4c7f6a07c1-0-build
    ARTIFACTORY_USER=circle-ci
    PWD=/home/circleci/project
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=72
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=1dd3bc875e105f5c9d21fb4dc240670bd2c22037820ff03890f5ab883c88b78d
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=d5e159ffe7fd576a259e6e7fd791976d040615fb
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 252
    drwxr-xr-x 6 circleci circleci  4096 Jan 14 19:48 .
    drwxr-xr-x 4 circleci circleci  4096 Jan 14 19:48 ..
    drwxr-xr-x 2 circleci circleci  4096 Jan 14 19:48 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Jan 14 19:48 .git
    -rw-r--r-- 1 circleci circleci    42 Jan 14 19:48 .gitignore
    -rw-r--r-- 1 circleci circleci  1106 Jan 14 19:48 README.md
    -rwxr-xr-x 1 circleci circleci   900 Jan 14 19:48 aws
    -rwxr-xr-x 1 circleci circleci  1144 Jan 14 19:48 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  2989 Jan 14 19:48 buildinfo
    -rwxr-xr-x 1 circleci circleci  3865 Jan 14 19:48 check-base-image
    -rwxr-xr-x 1 circleci circleci   901 Jan 14 19:48 check-envvars
    -rwxr-xr-x 1 circleci circleci  1308 Jan 14 19:48 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  1299 Jan 14 19:48 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4855 Jan 14 19:48 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Jan 14 19:48 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Jan 14 19:48 circle-post
    -rwxr-xr-x 1 circleci circleci  2645 Jan 14 19:48 circle-sim
    -rwxr-xr-x 1 circleci circleci   308 Jan 14 19:48 citools
    -rw-r--r-- 1 circleci circleci  2061 Jan 14 19:48 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  2789 Jan 14 19:48 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6252 Jan 14 19:48 docker-build
    -rwxr-xr-x 1 circleci circleci  8869 Jan 14 19:48 docker-build2
    -rw-r--r-- 1 circleci circleci  6894 Jan 14 19:48 docker-ci
    -rwxr-xr-x 1 circleci circleci  7532 Jan 14 19:48 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  6137 Jan 14 19:48 docker-cimeta
    -rwxr-xr-x 1 circleci circleci  1436 Jan 14 19:48 docker-citag
    -rwxr-xr-x 1 circleci circleci  2731 Jan 14 19:48 docker-get-login
    -rwxr-xr-x 1 circleci circleci  2453 Jan 14 19:48 docker-image-name
    -rwxr-xr-x 1 circleci circleci   583 Jan 14 19:48 docker-pull
    -rwxr-xr-x 1 circleci circleci  2248 Jan 14 19:48 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  1313 Jan 14 19:48 get-aws-parameters
    -rwxr-xr-x 1 circleci circleci  3068 Jan 14 19:48 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Jan 14 19:48 get-image-tags
    -rwxr-xr-x 1 circleci circleci   530 Jan 14 19:48 git-commit-message-tags
    -rwxr-xr-x 1 circleci circleci   924 Jan 14 19:48 git-unversioned-commits
    -rwxr-xr-x 1 circleci circleci  3234 Jan 14 19:48 github-get
    -rwxr-xr-x 1 circleci circleci  2382 Jan 14 19:48 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   807 Jan 14 19:48 github-list-tags
    -rwxr-xr-x 1 circleci circleci  2054 Jan 14 19:48 github-patch
    -rwxr-xr-x 1 circleci circleci  2377 Jan 14 19:48 github-post
    -rwxr-xr-x 1 circleci circleci  9856 Jan 14 19:48 github-release-util
    -rwxr-xr-x 1 circleci circleci  1076 Jan 14 19:48 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1443 Jan 14 19:48 install-jq
    -rwxr-xr-x 1 circleci circleci  3472 Jan 14 19:48 parse-semver
    -rw-r--r-- 1 circleci circleci   456 Jan 14 19:48 script-template
    -rw-r--r-- 1 circleci circleci   293 Jan 14 19:48 setup-scratchdir.rc
    -rw-r--r-- 1 circleci circleci   679 Jan 14 19:48 suidwrapper.c
    drwxr-xr-x 2 circleci circleci  4096 Jan 14 19:48 test
    drwxr-xr-x 2 circleci circleci  4096 Jan 14 19:48 testlib
    -rwxr-xr-x 1 circleci circleci   755 Jan 14 19:48 truthy
    -rwxr-xr-x 1 circleci circleci   440 Jan 14 19:48 vecho
    -rwxr-xr-x 1 circleci circleci 11976 Jan 14 19:48 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Jan 14 19:48 .
    drwxr-xr-x 4 root     root     4096 Jan 14 19:48 ..
    -rw-r--r-- 1 circleci circleci  220 Apr 18  2019 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 Apr 18  2019 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Jan 14 19:48 .gitconfig
    -rw-r--r-- 1 circleci circleci  807 Apr 18  2019 .profile
    drwxr-xr-x 2 circleci circleci 4096 Jan 14 19:48 .ssh
    drwxr-xr-x 6 circleci circleci 4096 Jan 14 19:48 project
git status:
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
```
