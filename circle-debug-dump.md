```text
Environment variables:
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CIRCLE_COMPARE_URL=
    GH_USER_EMAIL=sweg-ci@ucar.edu
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=82
    CI=true
    HOSTNAME=6117f071b4af
    PHP_INI_DIR=/usr/local/etc/php
    GH_TOKEN=----
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5f32d6badd63ed487d8525e7-0-build
    SHLVL=1
    HOME=/home/circleci
    ARCHIVA_PASS=L6FfmZhiWwT@8TvfoPGvNfP4
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/82
    OLDPWD=/home/circleci/project
    NO_PROXY=127.0.0.1,localhost,circleci-internal-outer-build-agent
    CIRCLECI=true
    CIRCLE_REPOSITORY_URL=git@github.com:NCAR/citools.git
    CIRCLE_WORKING_DIRECTORY=~/project
    CIRCLE_INTERNAL_CONFIG=/.circleci-runner-config.json
    PHP_LDFLAGS=-Wl,-O1 -pie
    GH_USER_NAME=NCAR SWEG CI
    PHP_MD5=
    PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    PHP_VERSION=7.2.33
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-878911668
    GPG_KEYS=----
    ARCHIVA_USER=sweg-ci
    CIRCLE_WORKFLOW_ID=fc64c1d9-2e05-4b23-9828-4f9cfd3a5a7c
    PHP_ASC_URL=https://www.php.net/distributions/php-7.2.33.tar.xz.asc
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=a9c5d9ef-fedd-4df2-8085-fc872bccd378
    PHP_URL=https://www.php.net/distributions/php-7.2.33.tar.xz
    CIRCLE_WORKFLOW_WORKSPACE_ID=fc64c1d9-2e05-4b23-9828-4f9cfd3a5a7c
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    REPO=NCAR/citools
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    LANG=C.UTF-8
    CIRCLE_USERNAME=gwilliam-ucar-edu
    SSH_AUTH_SOCK=/tmp/circleci-878911668/ssh_auth_sock
    CIRCLE_NODE_INDEX=0
    CIRCLE_JOB=gendocs
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_PROJECT_USERNAME=NCAR
    BASH_ENV=/tmp/.bash_env-5f32d6badd63ed487d8525e7-0-build
    ARTIFACTORY_USER=circle-ci
    PWD=/home/circleci/project
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=81
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=0f160a3483ffce36be5962fab7bcf09d605ee66c5707df83e4195cb796bbb03a
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=c082224690f27e4b21b98406dcf0f9b724650ef4
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 256
    drwxr-xr-x 6 circleci circleci  4096 Aug 11 17:35 .
    drwxr-xr-x 4 circleci circleci  4096 Aug 11 17:35 ..
    drwxr-xr-x 2 circleci circleci  4096 Aug 11 17:35 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Aug 11 17:35 .git
    -rw-r--r-- 1 circleci circleci    42 Aug 11 17:35 .gitignore
    -rw-r--r-- 1 circleci circleci  1106 Aug 11 17:35 README.md
    -rwxr-xr-x 1 circleci circleci   900 Aug 11 17:35 aws
    -rwxr-xr-x 1 circleci circleci  1144 Aug 11 17:35 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  2989 Aug 11 17:35 buildinfo
    -rwxr-xr-x 1 circleci circleci  3865 Aug 11 17:35 check-base-image
    -rwxr-xr-x 1 circleci circleci   901 Aug 11 17:35 check-envvars
    -rwxr-xr-x 1 circleci circleci  1308 Aug 11 17:35 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  1299 Aug 11 17:35 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4855 Aug 11 17:35 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Aug 11 17:35 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Aug 11 17:35 circle-post
    -rwxr-xr-x 1 circleci circleci  2645 Aug 11 17:35 circle-sim
    -rwxr-xr-x 1 circleci circleci   308 Aug 11 17:35 citools
    -rw-r--r-- 1 circleci circleci  2061 Aug 11 17:35 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  4413 Aug 11 17:35 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6252 Aug 11 17:35 docker-build
    -rwxr-xr-x 1 circleci circleci  8869 Aug 11 17:35 docker-build2
    -rw-r--r-- 1 circleci circleci  6894 Aug 11 17:35 docker-ci
    -rwxr-xr-x 1 circleci circleci  7532 Aug 11 17:35 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  6137 Aug 11 17:35 docker-cimeta
    -rwxr-xr-x 1 circleci circleci  1436 Aug 11 17:35 docker-citag
    -rwxr-xr-x 1 circleci circleci  2731 Aug 11 17:35 docker-get-login
    -rwxr-xr-x 1 circleci circleci  2453 Aug 11 17:35 docker-image-name
    -rwxr-xr-x 1 circleci circleci   583 Aug 11 17:35 docker-pull
    -rwxr-xr-x 1 circleci circleci  2248 Aug 11 17:35 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  1313 Aug 11 17:35 get-aws-parameters
    -rwxr-xr-x 1 circleci circleci  3068 Aug 11 17:35 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Aug 11 17:35 get-image-tags
    -rwxr-xr-x 1 circleci circleci   530 Aug 11 17:35 git-commit-message-tags
    -rwxr-xr-x 1 circleci circleci   924 Aug 11 17:35 git-unversioned-commits
    -rwxr-xr-x 1 circleci circleci  3234 Aug 11 17:35 github-get
    -rwxr-xr-x 1 circleci circleci  2382 Aug 11 17:35 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   807 Aug 11 17:35 github-list-tags
    -rwxr-xr-x 1 circleci circleci  2054 Aug 11 17:35 github-patch
    -rwxr-xr-x 1 circleci circleci  2377 Aug 11 17:35 github-post
    -rwxr-xr-x 1 circleci circleci  9856 Aug 11 17:35 github-release-util
    -rwxr-xr-x 1 circleci circleci  1076 Aug 11 17:35 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1443 Aug 11 17:35 install-jq
    -rwxr-xr-x 1 circleci circleci  3472 Aug 11 17:35 parse-semver
    -rw-r--r-- 1 circleci circleci   456 Aug 11 17:35 script-template
    -rw-r--r-- 1 circleci circleci   293 Aug 11 17:35 setup-scratchdir.rc
    -rw-r--r-- 1 circleci circleci   679 Aug 11 17:35 suidwrapper.c
    drwxr-xr-x 2 circleci circleci  4096 Aug 11 17:35 test
    drwxr-xr-x 2 circleci circleci  4096 Aug 11 17:35 testlib
    -rwxr-xr-x 1 circleci circleci   755 Aug 11 17:35 truthy
    -rwxr-xr-x 1 circleci circleci   440 Aug 11 17:35 vecho
    -rwxr-xr-x 1 circleci circleci 11976 Aug 11 17:35 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Aug 11 17:35 .
    drwxr-xr-x 4 root     root     4096 Aug 11 17:35 ..
    -rw-r--r-- 1 circleci circleci  220 Apr 18  2019 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 Apr 18  2019 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Aug 11 17:35 .gitconfig
    -rw-r--r-- 1 circleci circleci  807 Apr 18  2019 .profile
    drwxr-xr-x 2 circleci circleci 4096 Aug 11 17:35 .ssh
    drwxr-xr-x 6 circleci circleci 4096 Aug 11 17:35 project
git status:
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
```
