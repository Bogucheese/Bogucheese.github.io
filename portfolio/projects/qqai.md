---
title: QQai · QQ + DeepSeek 机器人
description: 把 DeepSeek 接进 QQ：NapCat/OneBot 11、上下文、工具调用、长期记忆、权限边界与云部署
category: AI
tags: [Python, DeepSeek, OneBot, NapCat, Docker, systemd]
cover: assets/covers/qqai.jpg
date: 2026-11-11
status: 已完成
featured: false
github: ""
demo: ""
---

## 项目简介

QQai 是一个把 DeepSeek 接进 QQ 的聊天机器人：群聊 @ 或私聊即可对话，支持多轮上下文、工具调用、唤醒词、超长回复分条、长期记忆和群成员名录。

链路很短：QQ 客户端 ↔ NapCatQQ（OneBot 11）↔ bot.py ↔ DeepSeek API。真正花时间的不是接模型，而是把上下文、工具权限、记忆边界和长期运行做扎实。

## 功能亮点

- **对话**：群聊 @ / 唤醒词 / 私聊；可选群聊自动回复，带群级与用户级回复间隔；纯图片、表情不插话；超长回复按 1200 字分条并引用原消息。
- **上下文**：每个用户（群聊里是「群 + 人」）独立上下文；可切换群聊共享上下文；最近 20 条、默认 2 小时不活跃清理；`/reset` 随时清空。
- **工具调用**：时间、计算、天气、公开网页读取、联网搜索、资料记忆；最多 4 轮，失败降级为文字回复；执行层再检查一次权限。
- **长期记忆**：SQLite 落盘；自动提取 + `/remember`；敏感信息拒绝保存、重复去重、保留期清理；`/profile` 查看、`/optout` 停止、`/forget` 删除。
- **安全边界**：群/私聊白名单、每用户每小时 60 次/每天 300 次、全局并发 4；网页读取带 SSRF 防护（内网/回环/云元数据拦截、重定向逐跳校验）；网页内容按不可信数据包裹。
- **长期运行**：断线自动重连、会话过期清理、启动日志打印工具列表；systemd + Docker 部署，异常自动重启。

## 消息链路

![QQai 的消息链路：QQ 客户端 → NapCatQQ（OneBot 11）→ bot.py → DeepSeek；下方是上下文、工具、记忆与安全四条边界](assets/screenshots/qqai-architecture.svg)

## 部署拓扑

![QQai 上云拓扑：公网只开 22，NapCat 的 3001/6099 只绑 127.0.0.1，WebUI 通过 SSH 隧道访问](assets/screenshots/qqai-deploy.svg)

## 技术栈

| 模块 | 实现 |
|---|---|
| 接入 | NapCatQQ（OneBot 11 WebSocket）→ bot.py（Python asyncio + websockets） |
| 模型 | DeepSeek OpenAI 兼容接口；`deepseek-chat` 支持工具调用，`deepseek-reasoner` 自动禁用工具 |
| 上下文 | 内存短期上下文 + SQLite 长期记忆；群成员名录按群分开保存 |
| 工具 | JSON Schema 注册；权限白名单 + 私聊限制 + 群聊一律禁用开发者工具；执行层复核 |
| 部署 | 阿里云 2 核 2G；Docker 跑 NapCat，systemd 守护 bot；3001/6099 只绑 127.0.0.1，WebUI 走 SSH 隧道 |
| 更新 | tar.gz 排除 `.env`/`.venv`/`data`；`remote-deploy.sh` 幂等；systemd `Restart=always` |

## Agent 协作

| 阶段 | 提示词目标 | Skill / Tool |
|---|---|---|
| 协议对齐 | OneBot 事件、消息段、过滤点 | Read、Bash |
| 最小链路 | QQ → NapCat → bot → DeepSeek | Python、websockets |
| 工具权限 | JSON Schema + 执行层复核 | Python、unittest |
| 安全审计 | SSRF、提示注入、限流 | Read、Bash |
| 部署 | Docker + systemd + SSH 隧道 | Docker、systemd、SSH |

## 边界

- NapCat 是非官方 QQ 框架，建议使用小号，不要用主号；
- 私聊白名单和群白名单必须配置，否则任何陌生人都能消耗 API 额度；
- 不把 3001/6099 暴露到公网，`.env` 权限 600，不提交到 Git；
- 工具权限不依赖模型自觉，执行层必须再检查一次。

## 复盘

QQai 让我对「Agent 落地」有了更具体的理解：模型可以决定「要不要调工具」，但不能决定「有没有权限」；记忆可以提升体验，但必须可查、可删、可退出；长期运行靠的不是提示词，而是重连、限流、白名单、日志和 systemd。
