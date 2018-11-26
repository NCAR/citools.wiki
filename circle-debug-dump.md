```text
Environment variables:
    CIRCLE_COMPARE_URL=
    CIRCLE_WORKFLOW_UPSTREAM_JOB_IDS=
    CI=true
    CIRCLE_BRANCH=master
    CIRCLE_BUILD_NUM=62
    HOSTNAME=362f0a89a574
    PHP_INI_DIR=/usr/local/etc/php
    CIRCLE_SHELL_ENV=/tmp/.bash_env-5bfc73ab53bf230008ec7a89-0-build
    GH_TOKEN=----
    SHLVL=1
    CIRCLE_BUILD_URL=https://circleci.com/gh/NCAR/citools/62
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
    PHP_VERSION=7.2.12
    CIRCLE_INTERNAL_SCRATCH=/tmp/circleci-279598332
    GPG_KEYS=----
    PHP_ASC_URL=https://secure.php.net/get/php-7.2.12.tar.xz.asc/from/this/mirror
    PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2
    CIRCLE_WORKFLOW_ID=1834d19b-ba23-4c79-aff8-c1be6ee457f2
    DOCKERHUB_PASSWORD=----
    _=./citools-docgen
    CIRCLE_WORKFLOW_JOB_ID=31216749-e285-472b-84c0-0467cd16abb3
    PHP_URL=https://secure.php.net/get/php-7.2.12.tar.xz/from/this/mirror
    CIRCLE_WORKFLOW_WORKSPACE_ID=1834d19b-ba23-4c79-aff8-c1be6ee457f2
    PATH=/home/circleci/project:/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin
    CIRCLE_INTERNAL_TASK_DATA=/.circleci-task-data
    CIRCLE_PROJECT_REPONAME=citools
    CIRCLE_STAGE=gendocs
    LANG=C.UTF-8
    ARTIFACTORY_PASS=elu6a5EINV8BvlGeRBks9MpM5oDGp2AG
    CIRCLE_USERNAME=gwilliam-ucar-edu
    CIRCLE_NODE_INDEX=0
    SSH_AUTH_SOCK=/tmp/circleci-279598332/ssh_auth_sock
    DEBIAN_FRONTEND=noninteractive
    CIRCLE_JOB=gendocs
    CIRCLE_PROJECT_USERNAME=NCAR
    ARTIFACTORY_USER=circle-ci
    BASH_ENV=/tmp/.bash_env-5bfc73ab53bf230008ec7a89-0-build
    PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
    CIRCLE_PREVIOUS_BUILD_NUM=61
    PWD=/home/circleci/project
    CIRCLECI_TOKEN_gwilliam_ucar_edu_citools=e07d9334f9b45afd1ff427e5a968e91d691938d1
    PHP_SHA256=989c04cc879ee71a5e1131db867f3c5102f1f7565f805e2bb8bde33f93147fe1
    DOCKERHUB_USERNAME=ncarswegci
    CIRCLE_SHA1=913373963b5aeedf0f67d56035b4874242f27f1a
    CIRCLE_NODE_TOTAL=1
git top level directory: /home/circleci/project
ls -la ~/project:
    total 208
    drwxr-xr-x 5 circleci circleci  4096 Nov 26 22:29 .
    drwxr-xr-x 4 circleci circleci  4096 Nov 26 22:29 ..
    drwxr-xr-x 2 circleci circleci  4096 Nov 26 22:29 .circleci
    drwxr-xr-x 8 circleci circleci  4096 Nov 26 22:29 .git
    -rw-r--r-- 1 circleci circleci    42 Nov 26 22:29 .gitignore
    -rw-r--r-- 1 circleci circleci  2434 Nov 26 22:29 CDIMPL-README.md
    -rw-r--r-- 1 circleci circleci   923 Nov 26 22:29 README.md
    -rwxr-xr-x 1 circleci circleci  1144 Nov 26 22:29 build-fsprofile
    -rwxr-xr-x 1 circleci circleci  3865 Nov 26 22:29 check-base-image
    -rwxr-xr-x 1 circleci circleci  1377 Nov 26 22:29 cicada
    drwxr-xr-x 2 circleci circleci  4096 Nov 26 22:29 cicada-bin
    -rw-r--r-- 1 circleci circleci  3036 Nov 26 22:29 cicada-docker-app-config.yml
    -rwxr-xr-x 1 circleci circleci  2367 Nov 26 22:29 circle-build-push
    -rwxr-xr-x 1 circleci circleci  1308 Nov 26 22:29 circle-debug-dump
    -rwxr-xr-x 1 circleci circleci  3003 Nov 26 22:29 circle-deploy
    -rwxr-xr-x 1 circleci circleci  1032 Nov 26 22:29 circle-docker-login-init
    -rwxr-xr-x 1 circleci circleci  4708 Nov 26 22:29 circle-env
    -rwxr-xr-x 1 circleci circleci  1190 Nov 26 22:29 circle-install-tools
    -rw-r--r-- 1 circleci circleci  1825 Nov 26 22:29 circle-post
    -rwxr-xr-x 1 circleci circleci  1838 Nov 26 22:29 circle-sim
    -rwxr-xr-x 1 circleci circleci  5816 Nov 26 22:29 circle-workspace-init
    -rw-r--r-- 1 circleci circleci   105 Nov 26 22:29 circleci-orb.yml
    -rw-r--r-- 1 circleci circleci  2060 Nov 26 22:29 citools-basics.rc
    -rwxr-xr-x 1 circleci circleci  1868 Nov 26 22:29 citools-docgen
    -rwxr-xr-x 1 circleci circleci  6284 Nov 26 22:29 docker-build
    -rwxr-xr-x 1 circleci circleci  7532 Nov 26 22:29 docker-cibuild
    -rwxr-xr-x 1 circleci circleci  2694 Nov 26 22:29 docker-get-login
    -rwxr-xr-x 1 circleci circleci   583 Nov 26 22:29 docker-pull
    -rwxr-xr-x 1 circleci circleci  1671 Nov 26 22:29 docker-tag-push
    -rwxr-xr-x 1 circleci circleci  2638 Nov 26 22:29 get-git-version
    -rwxr-xr-x 1 circleci circleci   782 Nov 26 22:29 get-image-tags
    -rwxr-xr-x 1 circleci circleci  1752 Nov 26 22:29 github-get
    -rwxr-xr-x 1 circleci circleci  2278 Nov 26 22:29 github-get-release-by-name
    -rwxr-xr-x 1 circleci circleci   703 Nov 26 22:29 github-list-tags
    -rwxr-xr-x 1 circleci circleci  1722 Nov 26 22:29 github-patch
    -rwxr-xr-x 1 circleci circleci  1718 Nov 26 22:29 github-post
    -rw-r--r-- 1 circleci circleci   371 Nov 26 22:29 init-path.rc
    -rw-r--r-- 1 circleci circleci   448 Nov 26 22:29 init-scratchdir.rc
    -rwxr-xr-x 1 circleci circleci   802 Nov 26 22:29 install-aws-cli
    -rwxr-xr-x 1 circleci circleci  1262 Nov 26 22:29 install-jq
    -rwxr-xr-x 1 circleci circleci  2512 Nov 26 22:29 parse-semver
    -rw-r--r-- 1 circleci circleci   373 Nov 26 22:29 script-template
    -rwxr-xr-x 1 circleci circleci  2236 Nov 26 22:29 sw-manifest
    -rwxr-xr-x 1 circleci circleci   751 Nov 26 22:29 truthy
    -rwxr-xr-x 1 circleci circleci   435 Nov 26 22:29 vecho
    -rwxr-xr-x 1 circleci circleci 10077 Nov 26 22:29 versions
ls -la /home/circleci:
    total 32
    drwxr-xr-x 4 circleci circleci 4096 Nov 26 22:29 .
    drwxr-xr-x 4 root     root     4096 Nov 26 22:29 ..
    -rw-r--r-- 1 circleci circleci  220 May 15  2017 .bash_logout
    -rw-r--r-- 1 circleci circleci 3526 May 15  2017 .bashrc
    -rw-r--r-- 1 circleci circleci  130 Nov 26 22:29 .gitconfig
    -rw-r--r-- 1 circleci circleci  675 May 15  2017 .profile
    drwxr-xr-x 2 circleci circleci 4096 Nov 26 22:29 .ssh
    drwxr-xr-x 5 circleci circleci 4096 Nov 26 22:29 project
git status:
    On branch master
    Your branch is up-to-date with 'origin/master'.
    nothing to commit, working tree clean
```
