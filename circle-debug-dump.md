```text
Environment variables:
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CIRCLE_COMPARE_URL=
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=71
    CI=true
    HOSTNAME=24d17329c95d
    PHP_INI_DIR=/usr/local/etc/php
    GH_TOKEN=----
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5dc5d4c9b7ede47600064649-0-build
    SHLVL=1
    HOME=/home/circleci
    ARCHIVA_PASS=L6FfmZhiWwT@8TvfoPGvNfP4
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/71
    OLDPWD=/home/circleci/project
    NO_PROXY=127.0.0.1,localhost,circleci-internal-outer-build-agent
    CIRCLECI=true
    CIRCLE_REPOSITORY_URL=git@github.com:NCAR/citools.git
    CIRCLE_WORKING_DIRECTORY=~/project
    CIRCLE_INTERNAL_CONFIG=/.circleci-runner-config.json
    PHP_LDFLAGS=-Wl,-O1 -Wl,--hash-style=both -pie
    PHP_MD5=
    PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    PHP_VERSION=7.2.24
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-899596382
    GPG_KEYS=----
    ARCHIVA_USER=sweg-ci
    CIRCLE_WORKFLOW_ID=2690d65d-a9aa-44f2-b417-0a004a4aa474
    PHP_ASC_URL=https://www.php.net/get/php-7.2.24.tar.xz.asc/from/this/mirror
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=cc8a87e2-1f2e-46ac-9798-f97a4408ea21
    PHP_URL=https://www.php.net/get/php-7.2.24.tar.xz/from/this/mirror
    CIRCLE_WORKFLOW_WORKSPACE_ID=2690d65d-a9aa-44f2-b417-0a004a4aa474
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    REPO=NCAR/citools
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    LANG=C.UTF-8
    CIRCLE_USERNAME=gwilliam-ucar-edu
    SSH_AUTH_SOCK=/tmp/circleci-899596382/ssh_auth_sock
    CIRCLE_NODE_INDEX=0
    CIRCLE_JOB=gendocs
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_PROJECT_USERNAME=NCAR
    BASH_ENV=/tmp/.bash_env-5dc5d4c9b7ede47600064649-0-build
    ARTIFACTORY_USER=circle-ci
    PWD=/home/circleci/project
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=70
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=a6a6cc03388060aa5f8f9e45799b72bce1c7ed7b9d7b3f1187787202aad91d25
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=85d4eac60b955070951d68578b1703b25c4911fd
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 244
    drwxr-xr-x 4 circleci circleci  4096 Nov  8 20:49 .
    drwxr-xr-x 4 circleci circleci  4096 Nov  8 20:49 ..
    drwxr-xr-x 2 circleci circleci  4096 Nov  8 20:49 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Nov  8 20:49 .git
    -rw-r--r-- 1 circleci circleci    42 Nov  8 20:49 .gitignore
    -rw-r--r-- 1 circleci circleci  1106 Nov  8 20:49 README.md
    -rwxr-xr-x 1 circleci circleci   900 Nov  8 20:49 aws
    -rwxr-xr-x 1 circleci circleci  1144 Nov  8 20:49 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  3865 Nov  8 20:49 check-base-image
    -rwxr-xr-x 1 circleci circleci   901 Nov  8 20:49 check-envvars
    -rwxr-xr-x 1 circleci circleci  1308 Nov  8 20:49 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  1299 Nov  8 20:49 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4855 Nov  8 20:49 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Nov  8 20:49 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Nov  8 20:49 circle-post
    -rwxr-xr-x 1 circleci circleci  2645 Nov  8 20:49 circle-sim
    -rwxr-xr-x 1 circleci circleci   308 Nov  8 20:49 citools
    -rw-r--r-- 1 circleci circleci  2061 Nov  8 20:49 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  2789 Nov  8 20:49 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6252 Nov  8 20:49 docker-build
    -rwxr-xr-x 1 circleci circleci  8869 Nov  8 20:49 docker-build2
    -rw-r--r-- 1 circleci circleci  6894 Nov  8 20:49 docker-ci
    -rwxr-xr-x 1 circleci circleci  7532 Nov  8 20:49 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  6137 Nov  8 20:49 docker-cimeta
    -rwxr-xr-x 1 circleci circleci  1436 Nov  8 20:49 docker-citag
    -rwxr-xr-x 1 circleci circleci  2731 Nov  8 20:49 docker-get-login
    -rwxr-xr-x 1 circleci circleci  2453 Nov  8 20:49 docker-image-name
    -rwxr-xr-x 1 circleci circleci   583 Nov  8 20:49 docker-pull
    -rwxr-xr-x 1 circleci circleci  2248 Nov  8 20:49 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  1313 Nov  8 20:49 get-aws-parameters
    -rwxr-xr-x 1 circleci circleci  2646 Nov  8 20:49 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Nov  8 20:49 get-image-tags
    -rwxr-xr-x 1 circleci circleci   530 Nov  8 20:49 git-commit-message-tags
    -rwxr-xr-x 1 circleci circleci   924 Nov  8 20:49 git-unversioned-commits
    -rwxr-xr-x 1 circleci circleci  3234 Nov  8 20:49 github-get
    -rwxr-xr-x 1 circleci circleci  2382 Nov  8 20:49 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   807 Nov  8 20:49 github-list-tags
    -rwxr-xr-x 1 circleci circleci  2054 Nov  8 20:49 github-patch
    -rwxr-xr-x 1 circleci circleci  2377 Nov  8 20:49 github-post
    -rwxr-xr-x 1 circleci circleci  9856 Nov  8 20:49 github-release-util
    -rwxr-xr-x 1 circleci circleci  1076 Nov  8 20:49 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1443 Nov  8 20:49 install-jq
    -rwxr-xr-x 1 circleci circleci  2981 Nov  8 20:49 parse-semver
    -rw-r--r-- 1 circleci circleci   456 Nov  8 20:49 script-template
    -rw-r--r-- 1 circleci circleci   293 Nov  8 20:49 setup-scratchdir.rc
    -rw-r--r-- 1 circleci circleci   679 Nov  8 20:49 suidwrapper.c
    -rwxr-xr-x 1 circleci circleci  2176 Nov  8 20:49 sw-manifest
    -rwxr-xr-x 1 circleci circleci   755 Nov  8 20:49 truthy
    -rwxr-xr-x 1 circleci circleci   440 Nov  8 20:49 vecho
    -rwxr-xr-x 1 circleci circleci 10077 Nov  8 20:49 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Nov  8 20:49 .
    drwxr-xr-x 4 root     root     4096 Nov  8 20:49 ..
    -rw-r--r-- 1 circleci circleci  220 Apr 18  2019 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 Apr 18  2019 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Nov  8 20:49 .gitconfig
    -rw-r--r-- 1 circleci circleci  807 Apr 18  2019 .profile
    drwxr-xr-x 2 circleci circleci 4096 Nov  8 20:49 .ssh
    drwxr-xr-x 4 circleci circleci 4096 Nov  8 20:49 project
git status:
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
```
