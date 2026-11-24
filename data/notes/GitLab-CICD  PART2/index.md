---
title: GitLab CI/CD part2
date: 2026-11-23
slug: "gitlab-ci-cd-part2"
---

# tigger

+ 一个 Pipeline 去启动另一个 Pipeline。

+ 一个项目有多个流水线，如果想实现一个流水线执行完就去执行另一个流水线，就用这个。

使用 `trigger` 去触发另一个pipeline



```yml
stages:
  - build
  - deploy

build:
  stage: build
  script:
    - echo "构建项目"

deploy:
  stage: deploy
  trigger:
    project: mygroup/deploy-project
    branch: main
```

+ GitLab 去 mygroup/deploy-project 项目。
+ 在那个项目的 main 分支启动一条新的 Pipeline。

## 在同一个项目里创建子流水线

```yml
stages:
  - build
  - deploy

build:
  stage: build
  script:
    - echo "主流水线构建"

deploy:
  stage: deploy
  trigger:
    include: ci/deploy.yml
```

4. trigger 常见写法
写法	用途
trigger: project	触发另一个 GitLab 项目
trigger: include	触发子 Pipeline
trigger: branch	指定触发项目的分支
trigger: strategy	控制触发 Job 是否等待下游 Pipeline，以及如何反映下游结果

# image service environment

字段	解决的问题	通俗理解
image	Job 在什么环境里执行？	给 Job 准备一台装好工具的环境
services	Job 旁边还需要什么服务？	给 Job 配一个数据库、Redis 等
environment	代码部署到哪里了？	告诉 GitLab 这是部署到测试环境还是生产环境

## service

job需要的服务

```yml
test:
  image: maven:3.9-eclipse-temurin-17

  services:
    - name: mysql:8.0
      alias: mysql

  variables:
    MYSQL_ROOT_PASSWORD: root
    MYSQL_DATABASE: test

  script:
    - mvn test
```

## environment

它主要告诉 GitLab：这个 Job 把程序部署到了什么环境。

例如，你有三个环境：
- 开发环境 dev
- 测试环境 staging
- 生产环境 production

```yml
deploy_staging:
  stage: deploy
  script:
    - echo "正在部署到测试环境"
  environment:
    name: staging
    url: https://staging.example.com
```

# 模板库设计规范

# 设计CI模板库