<div align="center">

# WangYa Technology
### 网雅科技

**AI 中转与智能工具 · AI Relay & Intelligent Tools**

<br/>

[![中文](https://img.shields.io/badge/中文-阅读介绍-c41e3a?style=for-the-badge)](#-中文)
[![English](https://img.shields.io/badge/English-Read%20More-2563eb?style=for-the-badge)](#-english)

<br/>

[HCAI](https://ai.hctopup.com/) · [HCAI Router](https://router.hctopup.com/) · [GitHub](https://github.com/WangYa-Technology)

</div>

---

# 🇨🇳 中文

<div align="right">

[English ↗](#-english)

</div>

## 关于我们

**WangYa Technology（网雅科技）** 专注于 **AI 接口中转** 与 **智能工具** 的研发与运营。

我们致力于为企业与开发者提供高可用、可扩展的 AI 接入基础设施，屏蔽上游模型差异与接口碎片化问题，让用户以统一、稳定、可计量的方式调用主流大语言模型与 AI 能力。

| 定位 | 说明 |
|:---|:---|
| **AI 中转站** | 统一 API 网关、密钥管理、配额计量与多模型路由 |
| **AI 工具** | 面向开发与生产场景的智能应用与配套能力 |
| **开放生态** | 兼容 OpenAI / Claude / Gemini 等主流协议，降低接入成本 |

---

## 核心产品

<table>
<tr>
<td width="50%" valign="top">

<p>
  <a href="https://ai.hctopup.com/">
    <img src="assets/hcai-logo.png" alt="HCAI" width="48" height="48" />
  </a>
</p>

### [HCAI](https://ai.hctopup.com/)
**AI API Gateway · 智能中转站**

面向个人与团队的一站式 AI 接口中转服务。

- 多模型统一接入与调用
- API Key 管理与权限控制
- 配额计量、账单与用量洞察
- 稳定中转与持续运维保障

**访问地址：** [https://ai.hctopup.com/](https://ai.hctopup.com/)

</td>
<td width="50%" valign="top">

<p>
  <a href="https://router.hctopup.com/">
    <img src="assets/hcai-logo.png" alt="HCAI Router" width="48" height="48" />
  </a>
</p>

### [HCAI Router](https://router.hctopup.com/)
**Unified AI Gateway · 统一路由网关**

企业级 AI API 聚合与分发中枢。

- 多上游聚合与智能路由
- 协议兼容与格式转换
- 管理后台与运维可视化
- 适合团队与生产级部署

**访问地址：** [https://router.hctopup.com/](https://router.hctopup.com/)

</td>
</tr>
</table>

---

## Bridge 能力展示

HCAI 以 **API Bridge（接口桥接）** 为核心架构：将分散的上游模型能力收敛为统一出口，实现「一次接入，多模型可用」。

### 架构总览

```text
                        ┌─────────────────────────────────────┐
                        │         应用 / 客户端 / SDK          │
                        │   Chat · Agent · IDE · 业务系统      │
                        └─────────────────┬───────────────────┘
                                          │
                                          │  OpenAI / Claude / Gemini
                                          │  兼容协议
                                          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         HCAI  API  Bridge  Layer                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ 鉴权密钥  │  │ 智能路由  │  │ 协议转换  │  │ 计量计费  │  │ 限流风控  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
          ┌─────────────────────┼─────────────────────┐
          ▼                     ▼                     ▼
   ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
   │   OpenAI    │       │   Claude    │       │   Gemini    │
   │  GPT 系列   │       │  Anthropic  │       │   Google    │
   └─────────────┘       └─────────────┘       └─────────────┘
          │                     │                     │
          └─────────────────────┼─────────────────────┘
                                ▼
                    更多上游模型与订阅源
              （Kiro / Grok / 自建 / 第三方）
```

### Bridge 价值

| 能力 | 说明 |
|:---|:---|
| **协议桥接** | 将不同厂商接口统一为 OpenAI / Claude / Gemini 兼容格式，减少客户端改造 |
| **路由桥接** | 按模型、成本、可用性策略分发请求，提升稳定性与性价比 |
| **账号桥接** | 支持多账号 / 多订阅聚合，降低单点依赖 |
| **计量桥接** | 统一配额、账单与调用记录，便于团队协作与成本管控 |
| **工具桥接** | 与 Chat、Agent、IDE 及自研业务系统无缝对接 |

### 典型调用路径

```text
  开发者 / 业务系统
         │
         │  1. 配置 HCAI Base URL + API Key
         ▼
  ┌──────────────────┐
  │  HCAI / Router   │  ← 统一入口
  │  Bridge Gateway  │
  └────────┬─────────┘
           │
           │  2. 鉴权 · 路由 · 转换 · 计量
           ▼
  ┌──────────────────┐
  │   上游模型服务    │  ← 透明转发
  └────────┬─────────┘
           │
           │  3. 流式 / 非流式响应回传
           ▼
     应用侧直接使用
```

---

## 开源与工程实践

我们持续在 AI 中转、协议兼容与工具链方向进行工程探索与开源协作，相关仓库包括但不限于：

| 项目 | 简介 |
|:---|:---|
| [HCAI-Chat](https://github.com/WangYa-Technology/HCAI-Chat) | HCAI 对话与交互相关能力 |
| [sub2api](https://github.com/WangYa-Technology/sub2api) | 订阅统一接入与中转服务实践 |
| [new-api](https://github.com/WangYa-Technology/new-api) | 统一 AI 模型聚合与分发网关 |
| [CLIProxyAPI](https://github.com/WangYa-Technology/CLIProxyAPI) | CLI / 工具能力的 API 化桥接 |
| [allModel2API](https://github.com/WangYa-Technology/allModel2API) | 多模型一键反代与接入示例 |
| [Kiro-Go](https://github.com/WangYa-Technology/Kiro-Go) | 账号能力转标准 API 的工程方案 |

> 更多项目请访问组织仓库列表：  
> [https://github.com/WangYa-Technology](https://github.com/WangYa-Technology)

---

## 我们服务谁

- **开发者**：快速接入多模型 API，专注业务而非上游对接细节
- **团队与创业公司**：统一密钥、配额与账单，控制 AI 调用成本
- **企业与集成方**：稳定中转、协议兼容与可运维的生产级网关能力

---

## 快速开始

1. 访问 [HCAI](https://ai.hctopup.com/) 或 [HCAI Router](https://router.hctopup.com/)
2. 注册并创建 API Key
3. 将现有 OpenAI / Claude 等兼容客户端的 `Base URL` 指向 HCAI
4. 按控制台文档选择模型并发起调用

```bash
# 示例：将请求指向 HCAI 网关（具体 Endpoint 以控制台为准）
export OPENAI_BASE_URL="https://ai.hctopup.com/v1"
export OPENAI_API_KEY="your-hcai-api-key"
```

---

## 联系与协作

| 渠道 | 说明 |
|:---|:---|
| **HCAI 产品** | [https://ai.hctopup.com/](https://ai.hctopup.com/) |
| **HCAI Router** | [https://router.hctopup.com/](https://router.hctopup.com/) |
| **GitHub** | [github.com/WangYa-Technology](https://github.com/WangYa-Technology) |

如有商务合作、技术对接或开源协作意向，欢迎通过产品站或 GitHub 与我们联系。

---

<div align="center">

**WangYa Technology · 网雅科技**  
*连接智能 · 桥接能力*

[回到顶部](#wangya-technology) · [English ↗](#-english)

</div>

<br/><br/>

---

# 🇬🇧 English

<div align="right">

[中文 ↗](#-中文)

</div>

## About Us

**WangYa Technology** specializes in **AI API relay** and **intelligent tooling**.

We provide highly available, scalable AI access infrastructure for enterprises and developers—abstracting away upstream model differences and fragmented interfaces so teams can invoke mainstream large language models through a unified, stable, and metered experience.

| Focus | Description |
|:---|:---|
| **AI Relay** | Unified API gateway, key management, quota metering, and multi-model routing |
| **AI Tools** | Intelligent applications and supporting capabilities for development and production |
| **Open Ecosystem** | Compatible with OpenAI / Claude / Gemini protocols to reduce integration cost |

---

## Core Products

<table>
<tr>
<td width="50%" valign="top">

<p>
  <a href="https://ai.hctopup.com/">
    <img src="assets/hcai-logo.png" alt="HCAI" width="48" height="48" />
  </a>
</p>

### [HCAI](https://ai.hctopup.com/)
**AI API Gateway**

A one-stop AI API relay service for individuals and teams.

- Multi-model unified access
- API key management & access control
- Metering, billing & usage insights
- Reliable relay & continuous operations

**Visit:** [https://ai.hctopup.com/](https://ai.hctopup.com/)

</td>
<td width="50%" valign="top">

<p>
  <a href="https://router.hctopup.com/">
    <img src="assets/hcai-logo.png" alt="HCAI Router" width="48" height="48" />
  </a>
</p>

### [HCAI Router](https://router.hctopup.com/)
**Unified AI Gateway**

An enterprise-grade AI API aggregation and distribution hub.

- Multi-upstream aggregation & smart routing
- Protocol compatibility & format conversion
- Admin console & operational visibility
- Built for teams & production deployment

**Visit:** [https://router.hctopup.com/](https://router.hctopup.com/)

</td>
</tr>
</table>

---

## Bridge Capabilities

HCAI is built around an **API Bridge** architecture: consolidating fragmented upstream model capabilities into a single egress point—**integrate once, access many models**.

### Architecture Overview

```text
                        ┌─────────────────────────────────────┐
                        │      Apps / Clients / SDKs          │
                        │   Chat · Agent · IDE · Business     │
                        └─────────────────┬───────────────────┘
                                          │
                                          │  OpenAI / Claude / Gemini
                                          │  Compatible Protocols
                                          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      HCAI  API  Bridge  Layer                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │   Auth   │  │  Routing │  │ Protocol │  │ Metering │  │   Rate   │ │
│  │          │  │          │  │ Transform│  │          │  │  Limit   │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
          ┌─────────────────────┼─────────────────────┐
          ▼                     ▼                     ▼
   ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
   │   OpenAI    │       │   Claude    │       │   Gemini    │
   │  GPT Series │       │  Anthropic  │       │   Google    │
   └─────────────┘       └─────────────┘       └─────────────┘
          │                     │                     │
          └─────────────────────┼─────────────────────┘
                                ▼
              More upstream models & subscription sources
              (Kiro / Grok / Self-hosted / Third-party)
```

### Bridge Value

| Capability | Description |
|:---|:---|
| **Protocol Bridge** | Normalize vendor APIs into OpenAI / Claude / Gemini-compatible formats to minimize client changes |
| **Routing Bridge** | Route requests by model, cost, and availability policies for better reliability and value |
| **Account Bridge** | Aggregate multi-account / multi-subscription sources to reduce single-point dependency |
| **Metering Bridge** | Unified quotas, billing, and call logs for team collaboration and cost control |
| **Tooling Bridge** | Seamless integration with Chat, Agents, IDEs, and custom business systems |

### Typical Invocation Path

```text
  Developers / Business Systems
         │
         │  1. Configure HCAI Base URL + API Key
         ▼
  ┌──────────────────┐
  │  HCAI / Router   │  ← Unified Entry
  │  Bridge Gateway  │
  └────────┬─────────┘
           │
           │  2. Auth · Route · Transform · Meter
           ▼
  ┌──────────────────┐
  │ Upstream Models  │  ← Transparent Relay
  └────────┬─────────┘
           │
           │  3. Streaming / Non-streaming Response
           ▼
     Ready for App Consumption
```

---

## Open Source & Engineering

We continuously explore and open-source work in AI relay, protocol compatibility, and tooling. Related repositories include:

| Project | Description |
|:---|:---|
| [HCAI-Chat](https://github.com/WangYa-Technology/HCAI-Chat) | HCAI chat & interaction capabilities |
| [sub2api](https://github.com/WangYa-Technology/sub2api) | Unified subscription access & relay |
| [new-api](https://github.com/WangYa-Technology/new-api) | Unified AI model aggregation gateway |
| [CLIProxyAPI](https://github.com/WangYa-Technology/CLIProxyAPI) | CLI & tooling API bridging |
| [allModel2API](https://github.com/WangYa-Technology/allModel2API) | Multi-model reverse proxy examples |
| [Kiro-Go](https://github.com/WangYa-Technology/Kiro-Go) | Account-to-standard-API engineering |

> More repositories:  
> [https://github.com/WangYa-Technology](https://github.com/WangYa-Technology)

---

## Who We Serve

- **Developers**: Rapid multi-model API access so you can focus on product, not upstream integration
- **Teams & Startups**: Unified keys, quotas, and billing to keep AI costs under control
- **Enterprises & Integrators**: Reliable relay, protocol compatibility, and production-grade gateway operations

---

## Quick Start

1. Visit [HCAI](https://ai.hctopup.com/) or [HCAI Router](https://router.hctopup.com/)
2. Sign up and create an API Key
3. Point your OpenAI / Claude-compatible client's `Base URL` to HCAI
4. Select models in the console and start invoking

```bash
# Example: point requests to the HCAI gateway
# (Exact endpoints are subject to the console documentation)
export OPENAI_BASE_URL="https://ai.hctopup.com/v1"
export OPENAI_API_KEY="your-hcai-api-key"
```

---

## Contact & Collaboration

| Channel | Details |
|:---|:---|
| **HCAI** | [https://ai.hctopup.com/](https://ai.hctopup.com/) |
| **HCAI Router** | [https://router.hctopup.com/](https://router.hctopup.com/) |
| **GitHub** | [github.com/WangYa-Technology](https://github.com/WangYa-Technology) |

For business partnerships, technical integration, or open-source collaboration, please reach us via our product sites or GitHub.

---

<div align="center">

**WangYa Technology**  
*Connecting Intelligence · Bridging Capabilities*

[Back to top](#wangya-technology) · [中文 ↗](#-中文)

<br/>

© WangYa Technology. All rights reserved.

</div>
