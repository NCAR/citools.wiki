```text
Environment variables:
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CIRCLE_COMPARE_URL=
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=70
    CI=true
    HOSTNAME=6edeec6c62d4
    PHP_INI_DIR=/usr/local/etc/php
    GH_TOKEN=----
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5daa2043d525554828b03cf7-0-build
    SHLVL=1
    HOME=/home/circleci
    ARCHIVA_PASS=L6FfmZhiWwT@8TvfoPGvNfP4
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/70
    OLDPWD=/home/circleci/project
    NO_PROXY=127.0.0.1,localhost,circleci-internal-outer-build-agent
    CIRCLECI=true
    CIRCLE_REPOSITORY_URL=git@github.com:NCAR/citools.git
    CIRCLE_WORKING_DIRECTORY=~/project
    CIRCLE_INTERNAL_CONFIG=/.circleci-runner-config.json
    PHP_LDFLAGS=-Wl,-O1 -Wl,--hash-style=both -pie
    PHP_MD5=
    PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2
    PHP_VERSION=7.2.23
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-476516719
    GPG_KEYS=----
    ARCHIVA_USER=sweg-ci
    CIRCLE_WORKFLOW_ID=05bd128a-c42d-42a5-9170-02c07830a38d
    PHP_ASC_URL=https://www.php.net/get/php-7.2.23.tar.xz.asc/from/this/mirror
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=22dd9eb4-c742-4b64-b198-62cf36b361f1
    PHP_URL=https://www.php.net/get/php-7.2.23.tar.xz/from/this/mirror
    CIRCLE_WORKFLOW_WORKSPACE_ID=05bd128a-c42d-42a5-9170-02c07830a38d
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    REPO=NCAR/citools
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    LANG=C.UTF-8
    CIRCLE_USERNAME=gwilliam-ucar-edu
    SSH_AUTH_SOCK=/tmp/circleci-476516719/ssh_auth_sock
    CIRCLE_NODE_INDEX=0
    CIRCLE_JOB=gendocs
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_PROJECT_USERNAME=NCAR
    BASH_ENV=/tmp/.bash_env-5daa2043d525554828b03cf7-0-build
    ARTIFACTORY_USER=circle-ci
    PWD=/home/circleci/project
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=69
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=74e045ec8ff26290db6a3688826dcdf43b87bc509e508e9cb76dab742804ca14
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=52b45d83e4b02ac604acc85767b1330f05cf2501
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 240
    drwxr-xr-x 4 circleci circleci  4096 Oct 18 20:27 .
    drwxr-xr-x 4 circleci circleci  4096 Oct 18 20:27 ..
    drwxr-xr-x 2 circleci circleci  4096 Oct 18 20:27 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Oct 18 20:27 .git
    -rw-r--r-- 1 circleci circleci    42 Oct 18 20:27 .gitignore
    -rw-r--r-- 1 circleci circleci  1106 Oct 18 20:27 README.md
    -rwxr-xr-x 1 circleci circleci   900 Oct 18 20:27 aws
    -rwxr-xr-x 1 circleci circleci  1144 Oct 18 20:27 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  3865 Oct 18 20:27 check-base-image
    -rwxr-xr-x 1 circleci circleci   901 Oct 18 20:27 check-envvars
    -rwxr-xr-x 1 circleci circleci  1308 Oct 18 20:27 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  1299 Oct 18 20:27 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4855 Oct 18 20:27 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Oct 18 20:27 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Oct 18 20:27 circle-post
    -rwxr-xr-x 1 circleci circleci  2645 Oct 18 20:27 circle-sim
    -rwxr-xr-x 1 circleci circleci   308 Oct 18 20:27 citools
    -rw-r--r-- 1 circleci circleci  2061 Oct 18 20:27 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  2789 Oct 18 20:27 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6252 Oct 18 20:27 docker-build
    -rwxr-xr-x 1 circleci circleci  8869 Oct 18 20:27 docker-build2
    -rw-r--r-- 1 circleci circleci  6894 Oct 18 20:27 docker-ci
    -rwxr-xr-x 1 circleci circleci  7532 Oct 18 20:27 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  6137 Oct 18 20:27 docker-cimeta
    -rwxr-xr-x 1 circleci circleci  1436 Oct 18 20:27 docker-citag
    -rwxr-xr-x 1 circleci circleci  2731 Oct 18 20:27 docker-get-login
    -rwxr-xr-x 1 circleci circleci  2453 Oct 18 20:27 docker-image-name
    -rwxr-xr-x 1 circleci circleci   583 Oct 18 20:27 docker-pull
    -rwxr-xr-x 1 circleci circleci  2248 Oct 18 20:27 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  1313 Oct 18 20:27 get-aws-parameters
    -rwxr-xr-x 1 circleci circleci  2646 Oct 18 20:27 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Oct 18 20:27 get-image-tags
    -rwxr-xr-x 1 circleci circleci   530 Oct 18 20:27 git-commit-message-tags
    -rwxr-xr-x 1 circleci circleci   924 Oct 18 20:27 git-unversioned-commits
    -rwxr-xr-x 1 circleci circleci  3234 Oct 18 20:27 github-get
    -rwxr-xr-x 1 circleci circleci  2382 Oct 18 20:27 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   807 Oct 18 20:27 github-list-tags
    -rwxr-xr-x 1 circleci circleci  2054 Oct 18 20:27 github-patch
    -rwxr-xr-x 1 circleci circleci  2377 Oct 18 20:27 github-post
    -rwxr-xr-x 1 circleci circleci  9856 Oct 18 20:27 github-release-util
    -rwxr-xr-x 1 circleci circleci  1076 Oct 18 20:27 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1443 Oct 18 20:27 install-jq
    -rwxr-xr-x 1 circleci circleci  2981 Oct 18 20:27 parse-semver
    -rw-r--r-- 1 circleci circleci   456 Oct 18 20:27 script-template
    -rw-r--r-- 1 circleci circleci   293 Oct 18 20:27 setup-scratchdir.rc
    -rwxr-xr-x 1 circleci circleci  2176 Oct 18 20:27 sw-manifest
    -rwxr-xr-x 1 circleci circleci   755 Oct 18 20:27 truthy
    -rwxr-xr-x 1 circleci circleci   440 Oct 18 20:27 vecho
    -rwxr-xr-x 1 circleci circleci 10077 Oct 18 20:27 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Oct 18 20:27 .
    drwxr-xr-x 4 root     root     4096 Oct 18 20:27 ..
    -rw-r--r-- 1 circleci circleci  220 Apr 18  2019 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 Apr 18  2019 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Oct 18 20:27 .gitconfig
    -rw-r--r-- 1 circleci circleci  807 Apr 18  2019 .profile
    drwxr-xr-x 2 circleci circleci 4096 Oct 18 20:27 .ssh
    drwxr-xr-x 4 circleci circleci 4096 Oct 18 20:27 project
git status:
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
```
