```text
Environment variables:
    CIRCLE_COMPARE_URL=
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CI=true
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=67
    HOSTNAME=ee7f1adeaea6
    PHP_INI_DIR=/usr/local/etc/php
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5c1925a66a714400083bcb08-0-build
    GH_TOKEN=----
    SHLVL=1
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/67
    HOME=/home/circleci
    OLDPWD=/home/circleci/project
    NO_PROXY=127.0.0.1,localhost,circleci-internal-outer-build-agent
    CIRCLECI=true
    CIRCLE_INTERNAL_CONFIG=/.circleci-runner-config.json
    CIRCLE_WORKING_DIRECTORY=~/project
    CIRCLE_REPOSITORY_URL=git@github.com:NCAR/citools.git
    PHP_LDFLAGS=-Wl,-O1 -Wl,--hash-style=both -pie
    PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2
    PHP_MD5=
    PHP_VERSION=7.2.13
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-002987817
    GPG_KEYS=----
    PHP_ASC_URL=https://secure.php.net/get/php-7.2.13.tar.xz.asc/from/this/mirror
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2
    CIRCLE_WORKFLOW_ID=9c138877-456d-4a8d-9ffc-af580bdc78da
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=4ae5fd0d-c92d-4fc1-aa6f-3b25d0b7e28c
    PHP_URL=https://secure.php.net/get/php-7.2.13.tar.xz/from/this/mirror
    CIRCLE_WORKFLOW_WORKSPACE_ID=9c138877-456d-4a8d-9ffc-af580bdc78da
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    REPO=NCAR/citools
    LANG=C.UTF-8
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    CIRCLE_USERNAME=gwilliam-ucar-edu
    CIRCLE_NODE_INDEX=0
    SSH_AUTH_SOCK=/tmp/circleci-002987817/ssh_auth_sock
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_JOB=gendocs
    CIRCLE_PROJECT_USERNAME=NCAR
    ARTIFACTORY_USER=circle-ci
    BASH_ENV=/tmp/.bash_env-5c1925a66a714400083bcb08-0-build
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=66
    PWD=/home/circleci/project
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=14b0429abdb46b65c843e5882c9a8c46b31dfbf279c747293b8ab950c2644a4b
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=d3917cb49e2b7ca9261b556294e12f9a7bf66545
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 196
    drwxr-xr-x 4 circleci circleci  4096 Dec 18 16:51 .
    drwxr-xr-x 4 circleci circleci  4096 Dec 18 16:51 ..
    drwxr-xr-x 2 circleci circleci  4096 Dec 18 16:51 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Dec 18 16:51 .git
    -rw-r--r-- 1 circleci circleci    42 Dec 18 16:51 .gitignore
    -rw-r--r-- 1 circleci circleci  1106 Dec 18 16:51 README.md
    -rwxr-xr-x 1 circleci circleci  1144 Dec 18 16:51 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  3865 Dec 18 16:51 check-base-image
    -rwxr-xr-x 1 circleci circleci   901 Dec 18 16:51 check-envvars
    -rwxr-xr-x 1 circleci circleci  1308 Dec 18 16:51 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  1257 Dec 18 16:51 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4855 Dec 18 16:51 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Dec 18 16:51 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Dec 18 16:51 circle-post
    -rwxr-xr-x 1 circleci circleci  2645 Dec 18 16:51 circle-sim
    -rwxr-xr-x 1 circleci circleci   308 Dec 18 16:51 citools
    -rw-r--r-- 1 circleci circleci  2061 Dec 18 16:51 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  2797 Dec 18 16:51 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6252 Dec 18 16:51 docker-build
    -rwxr-xr-x 1 circleci circleci  9333 Dec 18 16:51 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  2731 Dec 18 16:51 docker-get-login
    -rwxr-xr-x 1 circleci circleci  2808 Dec 18 16:51 docker-image-name
    -rwxr-xr-x 1 circleci circleci   583 Dec 18 16:51 docker-pull
    -rwxr-xr-x 1 circleci circleci  2121 Dec 18 16:51 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  2638 Dec 18 16:51 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Dec 18 16:51 get-image-tags
    -rwxr-xr-x 1 circleci circleci  3234 Dec 18 16:51 github-get
    -rwxr-xr-x 1 circleci circleci  2382 Dec 18 16:51 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   807 Dec 18 16:51 github-list-tags
    -rwxr-xr-x 1 circleci circleci  2054 Dec 18 16:51 github-patch
    -rwxr-xr-x 1 circleci circleci  2377 Dec 18 16:51 github-post
    -rwxr-xr-x 1 circleci circleci  8677 Dec 18 16:51 github-release-util
    -rwxr-xr-x 1 circleci circleci  1076 Dec 18 16:51 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1443 Dec 18 16:51 install-jq
    -rwxr-xr-x 1 circleci circleci  2981 Dec 18 16:51 parse-semver
    -rw-r--r-- 1 circleci circleci   456 Dec 18 16:51 script-template
    -rw-r--r-- 1 circleci circleci   293 Dec 18 16:51 setup-scratchdir.rc
    -rwxr-xr-x 1 circleci circleci  2236 Dec 18 16:51 sw-manifest
    -rwxr-xr-x 1 circleci circleci   755 Dec 18 16:51 truthy
    -rwxr-xr-x 1 circleci circleci   440 Dec 18 16:51 vecho
    -rwxr-xr-x 1 circleci circleci 10077 Dec 18 16:51 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Dec 18 16:51 .
    drwxr-xr-x 4 root     root     4096 Dec 18 16:51 ..
    -rw-r--r-- 1 circleci circleci  220 May 15  2017 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 May 15  2017 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Dec 18 16:51 .gitconfig
    -rw-r--r-- 1 circleci circleci  675 May 15  2017 .profile
    drwxr-xr-x 2 circleci circleci 4096 Dec 18 16:51 .ssh
    drwxr-xr-x 4 circleci circleci 4096 Dec 18 16:51 project
git status:
    On branch master
    Your branch is up-to-date with 'origin/master'.
    nothing to commit, working tree clean
```
