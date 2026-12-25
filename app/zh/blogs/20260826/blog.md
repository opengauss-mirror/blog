---
title: '基于n8n的openGauss DataVec向量数据库集成实践'
date: '2026-08-26'
category: 'blog'
tags: ['DataVec', 'n8n', 'RAG']
archives: '2026-08'
author: 'openGauss'
summary: '借助 n8n 的节点编排能力，介绍如何在 n8n 中安装并使用社区节点，将 openGauss DataVec 作为向量数据库用于向量检索和 RAG 场景。'
img: '/zh/blogs/20260826/01.png'
times: '19:00'
---

随着向量数据库与大模型技术的成熟，RAG（检索增强生成）已成为AI应用落地的热门路径之一。openGauss DataVec作为openGauss的原生向量引擎，为开发者提供了一种无需引入额外向量数据库组件的轻量方案——在熟悉的关系型数据库之上，直接完成向量的存储、索引与检索。

本专栏旨在系统梳理基于openGauss DataVec的RAG全链路开发实践，整体按照**“全景体验→理解原理→优化质量→应用部署→进阶扩展”**的逻辑推进。涵盖从数据准备、向量化、检索优化、评估调优，到服务部署、图谱扩展和NPU全本地化部署的完整技术栈：

![alt text](01.png)

本篇作为开篇，聚焦于零代码体验——**借助n8n的节点编排能力，**介绍如何在 n8n 中安装并使用社区节点`n8n-nodes-opengauss-datavec`，将 openGauss DataVec 作为向量数据库用于向量检索和 RAG 等场景。

## 概述：什么是n8n

n8n-nodes-opengauss-datavec`是一个 n8n 社区节点包，封装了 openGauss / openGauss DataVec 向量数据库扩展，提供两个互补的节点：一个面向 LangChain/AI Agent 生态的向量库节点，一个面向传统数据操作的通用 SQL 节点。两者共用同一套 openGaussDataVecApi 凭证，可在同一工作流里自由组合（例如：先用 SQL 节点建表，再用向量库节点灌库与检索）。

包含组件：

openGauss DataVec Store：**AI Vector Store 节点，4 种模式；

openGauss：**通用 SQL 节点，6 种操作；

openGauss DataVec API：**数据库凭证

推荐节点选型如下表所示：

![alt text](02.png)

## 环 境 准 备

▐ 启动openGauss实例（含DataVec）

openGauss从7.0.0版本开始已将DataVec向量引擎深度集成到数据库内核中。本文以Docker方式启动：

```
# 启动容器$ docker run -d \    --name opengauss \    --privileged=true \    --restart=always \    -p 5432:5432 \    -e GS_PASSWORD=openGauss@123 \    -v ./opengauss:/var/lib/opengauss/data \    opengauss/opengauss:7.0.0-RC1# 确认容器正常运行$ docker psCONTAINER ID   IMAGE                           COMMAND                  CREATED         STATUS         PORTS                                         NAMES28f7942c4dba   opengauss/opengauss:7.0.0-RC1   "entrypoint.sh gauss…"   3 seconds ago   Up 3 seconds   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   opengauss
```

特别说明： openGauss 容器默认已创建 gaussdb 用户和 postgres 库，启动时使用环境变量`GS_PASSWORD`指定用户密码。

▐ 部署n8n

本文以容器方式部署 n8n

```
# 创建挂载卷$ docker volume create n8n_data# 启动容器$ docker run -it -d \    --name n8n \    -p 5678:5678 \    -v n8n_data:/home/node/.n8n \    docker.n8n.io/n8nio/n8n# 确认容器正常运行$ docker psCONTAINER ID   IMAGE                           COMMAND                  CREATED         STATUS         PORTS                                         NAMES6dbb4b4f7fca   docker.n8n.io/n8nio/n8n         "tini -- /docker-ent…"   4 seconds ago   Up 4 seconds   0.0.0.0:5678->5678/tcp, [::]:5678->5678/tcp   n8n
```

通过访问`http://YOUR_SERVER_IP:5678`进入 n8n 登录页面。

## 安装并配置节点

▐ 安装社区节点

（1）通过 n8n UI 在线安装节点

n8n 启动后访问 http://YOUR_SERVER_IP:5678

进入**Settings → Community Nodes → Install a community node

输入包名：n8n-nodes-opengauss-datavec

勾选「I understand the risks」并点击 Install

安装完成后可以看到已安装的包及版本

![alt text](03.png)

（2）验证节点能否正常加载

浏览器访问 http://YOUR_SERVER_IP:5678

左侧菜单点击 + 按钮 →**Workflow**，新建工作流

点击画布中央的 + 按钮，在弹出的节点窗口中搜索 openGauss

出现* openGauss**和**openGauss DataVec Store**节点即安装成功。

![alt text](04.png)

▐ 配置连接凭据

凭据用于建立到 openGauss 的连接，所有节点共享。

1.左侧菜单点击 + 按钮 →**Credentials → Add new credential

2.搜索并选择**openGauss DataVec

3.填写以下字段并保存：

![alt text](05.png)

4.确认成功连接到数据库

![alt text](06.png)

## AI 服务集成

▐ 创建向量表

参考模板：***https://github.com/mryanzhicong/n8n-nodes-opengauss-datavec/blob/main/templates/Create_Table.json

![alt text](07.png)

▐ 文档分块 → 向量化 → 写入向量库

参考模板：https://github.com/mryanzhicong/n8n-nodes-opengauss-datavec/blob/main/templates/Insert_Vectors.json

![alt text](08.png)

▐ 进行独立召回测试

参考模板：https://github.com/mryanzhicong/n8n-nodes-opengauss-datavec/blob/main/templates/Basic_Retrieval.json

![alt text](09.png)

▐ 构建完整的 RAG 管道

参考模板：https://github.com/mryanzhicong/n8n-nodes-opengauss-datavec/blob/main/templates/RAG.json

![alt text](10.png)

## 结 语

本文从环境搭建出发，完成了openGauss DataVec + n8n的集成部署、社区节点安装与凭证配置，并基于四条典型工作流（建表、向量入库、独立召回、RAG问答）展示了该节点包的核心操作模式。

√ 理解n8n社区节点的安装与凭证配置流程

√ 掌握openGauss DataVec Store的4种操作模式及其适用场景

√ 能够独立搭建从向量入库到RAG问答的完整工作流

下一篇预告：

我们将脱离低代码平台，用 Python 手写最小 RAG——使用 BGE 做 Embedding、openGauss DataVec 做向量检索、DeepSeek 做生成回答，完整拆解**“向量化→入库→检索→生成”**四个环节。欢迎继续关注。
