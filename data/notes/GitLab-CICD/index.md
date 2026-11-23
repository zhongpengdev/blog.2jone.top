---
title: GitLab CI/CD PART1
date: 2026-11-21
slug: "gitlab-ci-cd"
---

# install

1. gitlab
2. gitlab-runner

# stages job script

.gitlab-ci.yml

stage -> job -> script

同一个stage下面的不同job是并行的，在不同的docker并行的跑

```yml
# 1. stages：制定整条流水线的大步骤与先后顺序
stages:
  - test       # 第一步：测试
  - build      # 第二步：打包
  - deploy     # 第三步：发布

# 2. job（任务名称，自己随便起）：具体的打工仔
run_unit_test:
  stage: test                     # 说明自己属于哪个阶段
  script:                         # 3. script：具体在终端里敲什么命令（核心！）
    - echo "正在运行单元测试..."
    - mvn test

build_jar:
  stage: build                    # 属于打包阶段
  script:
    - echo "正在编译成 Jar 包..."
    - mvn clean package

deploy_to_server:
  stage: deploy                   # 属于发布阶段
  script:
    - echo "正在把代码推到服务器上运行..."
```

# tags retry when timeout

## tags

tags：指定runner

```yml
build_ios:
    stage: compile
    tags:
        - macos_runner
    script:
        - fastlane build
```

## when

when: 什么时候开始

when: manual 手动触发
when: always 成功失败都触发
when: on_failure 失败了触发

## retry

配置失败后自动重试最多几次

```yml
test_job:
  stage: test
  retry: 2           # 如果挂了，别急着亮红叉，自动重试最多 2 次！
  script:
    - mvn test

```

## timeout

任务最长的上限时间

```yml
test_job:
  stage: test
  timeout: 10m       # 超过 10 分钟还没结束，强制判定失败掐死！
  script:
    - mvn test
```

# only except rules workflow

only except 是用来控制那些git分支的代码改动了才执行的

```yml
deploy_prod:
  stage: deploy
  script:
    - echo "部署到生产环境"
  only:
    - main        # 只有在 main 分支提交代码，这个任务才会出现并执行！
    - tags        # 或者打了 git tag 版本号标签（如 v1.0.0）才跑
```

```yml
test_job:
  stage: test
  script:
    - mvn test
  except:
    - main        # 除了 main 分支，其他分支提交代码都会跑测试
```

```yml
deploy_job:
  stage: deploy
  script:
    - echo "准备发布！"
  rules:
    # 规则 1：如果是 main 分支，需要人工在网页上点按钮发布（manual）
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual

    # 规则 2：如果是 dev 分支，且这次改动了 src 目录下的代码，自动发布！
    - if: '$CI_COMMIT_BRANCH == "dev"'
      changes:
        - src/**/*
      when: on_success

    # 规则 3：其他情况（比如你自己瞎建的个人小分支），坚决不跑（never）！
    - when: never
```

现在一般使用rules规则来控制

only except rules都是管的是某个job

workflow管的是整个的流水线的

# cache

cache是为了缓存构建过的依赖的，保存的是依赖本身，有过期时间的，有可能会过期

# artifacts dependencies

构建的结果用到别的地方

比如build的结果 -> test用

# needs

可以让这个job不用等待整个前置流程全部执行完毕，只等待自己的job执行完毕就可以开始执行

没有needs时候是顺序执行的

默认顺序是先前后端都build完成后，再进行前后端的test

但是完全可以是先等后端build完就test后端。

```yml
stages:
  - build
  - test
  - deploy

build_backend:
  stage: build
  script:
    - echo "编译后端"

build_frontend:
  stage: build
  script:
    - echo "编译前端"

test_backend:
  stage: test
  script:
    - echo "测试后端"

test_frontend:
  stage: test
  script:
    - echo "测试前端"
```

使用needs：

```yml
test_backend:
  stage: test
  needs:
    - build_backend
  script:
    - echo "测试后端"
```

artifacts: true：还要把这个 Job 保存的 Artifacts 下载下来。

默认也是直接使用needs的构建产物，所以可以省去

+ 所以使用 `needs` 是不需要配置 `dependendies` 的，默认就是开启。

```yml
stages:
  - build
  - test
  - deploy

# 编译后端
build_backend:
  stage: build
  script:
    - mvn package
  artifacts:
    paths:
      - target/*.jar

# 编译前端
build_frontend:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/

# 测试后端
test_backend:
  stage: test
  needs:
    - job: build_backend
      artifacts: true
  script:
    - ls target/
    - echo "测试后端"

# 测试前端
test_frontend:
  stage: test
  needs:
    - job: build_frontend
      artifacts: true
  script:
    - ls dist/
    - echo "测试前端"
```

## needs: []

这个job不需要等待任何前置流程, 流水线开始时候就可以直接开始构建

```yml
stages:
  - build
  - test

build:
  stage: build
  script:
    - echo "编译"

test:
  stage: test
  needs: []
  script:
    - echo "测试"

```

# include extends

+ include：把别的 CI 配置文件引进来。
+ extends：继承别人写好的 Job 配置，自己不用重复写。

用来拆分yaml文件的，拆成主yaml，再引入其他yml，方便管理。

.gitlab-ci.yml:

```yml
include:
  - local: 'ci/build.yml'
  - local: 'ci/test.yml'
  - local: 'ci/deploy.yml'
```

ci/build.yml:

```yml
build:
  stage: build
  script:
    - mvn package
```

inlcude有常见的几种不同的引入方式：

include 常见的几种方式：
写法	意思
local	引入当前项目里的其他 YAML 文件
remote	引入网上的 YAML 文件
project	引入其他 GitLab 项目中的 YAML 文件
template	Gitlab提供的模板

## extends

继承别人写好的Job

痛点：

```yml
build:
  image: maven:3.9-eclipse-temurin-17
  cache:
    paths:
      - .m2/repository/
  script:
    - mvn package

test:
  image: maven:3.9-eclipse-temurin-17
  cache:
    paths:
      - .m2/repository/
  script:
    - mvn test

check:
  image: maven:3.9-eclipse-temurin-17
  cache:
    paths:
      - .m2/repository/
  script:
    - mvn verify
```


使用 `extends` 先定义一个公共模板，然后让其他的Job再继承它。

+ 使用 `.base` 代表的是这是一个被继承的Job。

```yml
.base:
  image: maven:3.9-eclipse-temurin-17
  cache:
    paths:
      - .m2/repository/
```

其他的去继承这个Job，实际上 `extends` 就是直接将 .base里面的东西写入这个里面。

```yml
.base:
  image: maven:3.9-eclipse-temurin-17
  cache:
    paths:
      - .m2/repository/

build:
  extends: .base
  script:
    - mvn package

test:
  extends: .base
  script:
    - mvn test

check:
  extends: .base
  script:
    - mvn verify
```

## include 和 extends 一起使用

公共的放在 `ci/common.yml`

```yml
.maven-base:
  image: maven:3.9-eclipse-temurin-17
  cache:
    paths:
      - .m2/repository/
```

主 .gitlab-ci.yml

```yml
include:
  - local: 'ci/common.yml'

stages:
  - build
  - test

build:
  stage: build
  extends: .maven-base
  script:
    - mvn package

test:
  stage: test
  extends: .maven-base
  script:
    - mvn test
```








