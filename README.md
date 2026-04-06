# OpenClaw 使用指南

个人 OpenClaw AI 助理使用文档与配置。

## 目录

- [第 1 章：OpenClaw 简介](#第-1-chap-openclaw-简介)
- [第 2 章：快速开始](#第-2-chap-快速开始)
- [第 3 章：Gateway 管理](#第-3-chap-gateway-管理)
- [第 4 章：Agent 与 Channel](#第-4-chap-agent-与-channel)
- [第 5 章：基础命令速查](#第-5-chap-基础命令速查)
- [第 6 章：工具系统与技能安装](#第-6-chap-工具系统与技能安装)
- [第 7 章：上下文记忆与个性化训练](#第-7-chap-上下文记忆与个性化训练)

## 第 1 章：OpenClaw 简介

OpenClaw 是一个统一的 AI 助理平台，支持多通道（Telegram、Signal、Discord 等）和自定义 Agent。

**核心组件**：
- **Gateway**：中央服务，处理路由和认证
- **Node**：工作节点，执行任务
- **Agent**：AI 助手实例，可配置多模型
- **Channel**：消息通道（Telegram、Signal、WhatsApp 等）
- **Skill**：专用工具模块，扩展能力

## 第 2 章：快速开始

### 安装 OpenClaw

```bash
brew install openclaw
```

### 启动 Gateway

```bash
openclaw gateway start
```

### 初始化配置

运行 `BOOTSTRAP.md` 流程，完成身份设定和用户配置。

## 第 3 章：Gateway 管理

### 常用命令

```bash
# 查看状态
openclaw gateway status

# 启动/停止/重启
openclaw gateway start
openclaw gateway stop
openclaw gateway restart

# 查看日志
openclaw gateway logs

# 诊断问题
openclaw gateway diagnose
```

### 配置管理

Gateway 配置文件位于 `~/.openclaw/config/gateway.yaml`。

**关键配置项**：
- `channels`: 消息通道配置
- `nodes`: 工作节点配置
- `models`: AI 模型配置

## 第 4 章：Agent 与 Channel

### Agent 管理

```bash
# 列出 Agent
openclaw agent list

# 创建 Agent
openclaw agent create --name <名称> --model <模型>

# 删除 Agent
openclaw agent delete <名称>

# 重启 Agent
openclaw agent restart <名称>
```

### Channel 管理

```bash
# 列出 Channel
openclaw channel list

# 添加 Telegram
openclaw channel add telegram --bot-token <token>

# 添加 Signal
openclaw channel add signal --device <设备>

# 删除 Channel
openclaw channel delete <名称>
```

## 第 5 章：基础命令速查

### Gateway 命令
- `openclaw gateway status` - 查看服务状态
- `openclaw gateway start/stop/restart` - 管理服务
- `openclaw gateway logs` - 查看日志

### Agent 命令
- `openclaw agent list` - 列出 Agent
- `openclaw agent create <名称>` - 创建 Agent
- `openclaw agent delete <名称>` - 删除 Agent

### Channel 命令
- `openclaw channel list` - 列出 Channel
- `openclaw channel add <类型>` - 添加 Channel
- `openclaw channel delete <名称>` - 删除 Channel

### 模型命令
- `openclaw model list` - 列出可用模型
- `openclaw model set <模型>` - 设置默认模型

### 其他命令
- `openclaw status` - 系统状态概览
- `openclaw doctor` - 诊断问题
- `openclaw update` - 检查更新

## 第 6 章：工具系统与技能安装

技能是 OpenClaw 的专用工具模块，提供特定能力。

### 技能管理

```bash
# 搜索技能
clawhub search <关键词>

# 安装技能
clawhub install <技能名>

# 更新技能
clawhub update <技能名>

# 列出已安装技能
clawhub list
```

### 推荐技能

**基础工具**：weather, summarize, memory_search
**效率工具**：imsg, himalaya, things-mac
**媒体处理**：video-frames, openai-whisper
**专业工具**：github, gog, mcporter

详见 [第 6 章](#第-6-chap-工具系统与技能安装)。

## 第 7 章：上下文记忆与个性化训练

OpenClaw 的记忆系统分为三层：
- 短期记忆：会话上下文
- 中期记忆：memory/YYYY-MM-DD.md
- 长期记忆：MEMORY.md

### 记忆命令

```bash
# 搜索记忆
memory_search <关键词>

# 读取记忆文件
read memory/YYYY-MM-DD.md
read MEMORY.md
```

详见 [第 7 章](#第-7-chap-上下文记忆与个性化训练)。

## 本地优先架构

推荐采用本地部署方案：
- **推理引擎**: Ollama / LM Studio
- **检索系统**: Chroma / Qdrant
- **自动化**: OpenClaw + 脚本
- **存储**: 本地文件 + Git

## 更新日志

- 2026-04-07: 初始版本，包含第 5-7 章
- 2026-04-07: 完成第 5-7 章编写

---

*最后更新：2026-04-07*
