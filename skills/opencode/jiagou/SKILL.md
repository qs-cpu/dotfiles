---
name: jiagou
description: The second thing you should do when you create a new project
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  workflow: github
---

# 架构设计原则

## 1. 领域优先

先设计业务领域模型，再设计技术实现。

优先顺序：

```text
领域模型
    ↓
业务逻辑
    ↓
抽象接口
    ↓
具体实现
```

避免从数据库、框架、第三方服务反向驱动业务设计。

---

## 2. 识别变化点

优先识别未来最可能发生变化的部分，并将其与核心业务解耦。

常见变化点：

* 大模型服务
* 数据库
* 缓存
* 搜索引擎
* 消息队列
* 对象存储
* 第三方 API
* 认证服务

核心业务逻辑不应直接依赖这些具体实现。

---

## 3. 依赖抽象，不依赖实现

上层模块依赖能力定义（接口、协议、契约），而不是具体实现。

推荐：

```text
业务逻辑
    ↓
抽象接口
    ↓
具体实现
```

避免：

```text
业务逻辑
    ↓
具体实现
```

抽象应描述能力，而非供应商或产品。

---

## 4. 面向能力建模

抽象业务能力，而非具体产品。

推荐：

```text
ChatProvider
StorageProvider
SearchProvider
EmbeddingProvider
NotificationProvider
```

避免：

```text
OpenAIProvider
PostgresProvider
RedisProvider
```

业务关注“能做什么”，而不是“由谁提供”。

---

## 5. 明确分层

不同层负责不同职责。

推荐结构：

```text
接口层（API/Controller）
            ↓
应用层（Service）
            ↓
领域层（Domain）
            ↓
抽象层（Repository/Provider）
            ↓
基础设施层（Database/LLM/Cache）
```

职责划分：

* 接口层：处理请求与响应
* 应用层：编排业务流程
* 领域层：封装业务规则
* 抽象层：定义能力边界
* 基础设施层：连接外部系统

---

## 6. 单一职责

每个模块只负责一个职责。

示例：

```text
Repository
    → 数据持久化

Service
    → 业务流程编排

Provider
    → 外部系统接入

Agent
    → 推理与决策
```

避免在同一模块中混合多种职责。

---

## 7. 业务与基础设施分离

基础设施属于实现细节。

包括：

* 数据库
* 缓存
* 消息队列
* 搜索引擎
* 大模型服务
* 对象存储
* HTTP 客户端

业务逻辑不应感知具体基础设施实现。

替换基础设施时，应尽量不影响业务代码。

---

## 8. 组合优于继承

优先通过组合构建能力，而非通过继承扩展能力。

推荐：

```text
Agent
 ├─ Memory
 ├─ Tools
 └─ LLMProvider
```

避免：

```text
OpenAIAgent
DeepSeekAgent
GeminiAgent
```

通过替换组件实现扩展，而非复制逻辑。

---

## 9. 核心逻辑与框架解耦

业务规则不应绑定具体框架。

包括但不限于：

* Spring Boot
* FastAPI
* Axum
* NestJS
* ASP.NET
* Express

框架代码应位于系统边界层。

核心业务逻辑应具备迁移能力。

---

## 10. 端口与适配器思想

将外部系统视为可替换适配器。

结构：

```text
外部系统
    ↑
适配器
    ↑
抽象接口
    ↑
领域逻辑
```

典型适配器：

* PostgreSQL
* Redis
* Kafka
* Elasticsearch
* OpenAI
* DeepSeek
* 对象存储服务

替换适配器时，不应修改领域逻辑。

---

## 架构设计检查清单

设计任何系统时，优先按以下顺序思考：

1. 定义领域对象与业务边界。
2. 识别未来可能变化的部分。
3. 为变化点建立抽象接口。
4. 让业务依赖抽象而非实现。
5. 明确各层职责边界。
6. 保证模块单一职责。
7. 分离业务逻辑与基础设施。
8. 优先使用组合而非继承。
9. 保持核心逻辑与框架无关。
10. 将外部系统视为可替换适配器。

目标：

```text
高内聚
低耦合
可替换
可扩展
可测试
可维护
```
