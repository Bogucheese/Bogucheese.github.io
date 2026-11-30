---
title: 六级备考练习 CET-6 Practice
description: FastAPI + Vue3 + SQLite 的个人六级备考站：FSRS-6 单词、76 套真题、AI 批改与 PWA
category: Web
tags: [FastAPI, Vue 3, SQLite, FSRS, PWA, AI 批改]
cover: assets/covers/cet6-practice.jpg
date: 2026-11-12
status: 已完成
featured: false
github: ""
demo: ""
---

## 项目简介

一个按自己节奏刷六级真题、背单词、让 AI 按六级标准批改作文和翻译的个人备考站。

它不是简单的题库页面：单词按 FSRS-6 遗忘曲线调度，真题按「年份—场次—套数」组织，模考严格计时 130 分钟，交卷后客观题自动判分、主观题后台 AI 批改，手机可以装成 PWA，也可以打成一个极简 Android WebView APK。

## 功能模块

| 模块 | 说明 |
|---|---|
| 每日单词 | FSRS-6：每个词独立维护稳定度 S / 难度 D，按目标保持率安排复习；四档反馈实时显示下次间隔 |
| 记忆曲线 | 平均保持率、模型预测 vs 实测、未来 30 天复习量、记忆强度分布、个人记忆系数校准 |
| 词库 | 六级大纲 5400+ 词：音标、中英释义、词频、柯林斯星级、真题出现次数 |
| 真题 | 2015–2026 共 76 套，多题多卷，同一场次听力共用；缺原声的场次用 edge-tts 合成兜底 |
| 考试模式 | 130 分钟：写作 30 / 听力 30 / 阅读 40 / 翻译 30；答题卡、自动保存、断点恢复 |
| AI 批改 | 作文/翻译按六级 15 分档打分，输出逐句纠错、润色范文、好句与模板；失败时降级启发式粗评 |
| 成绩单 | 710 分制曲线、425 过线线、历次成绩与复盘 |

## 页面截图

![六级备考网站概览：词库进度、记忆保持率、今日计划与最近模考](assets/screenshots/cet6-dashboard.png)

![记忆曲线：模型预测 vs 实测、个人校准、未来 30 天复习量与记忆强度分布](assets/screenshots/cet6-memory.png)

![每日单词：新词、拼写复习、短语三条队列；先连记几个，再回头抽查](assets/screenshots/cet6-study.png)

## 技术栈

- 后端：Python 3.12 · FastAPI · SQLAlchemy · SQLite（单用户，备份 = 复制一个文件）
- 前端：Vue 3 · Vite · Pinia · vue-router · 原生 CSS · PWA（vite-plugin-pwa）
- 记忆算法：FSRS-6 公式：`R = (1 + FACTOR × t / S) ^ DECAY`，按目标保持率反解间隔；`review_logs` 存每次复习快照，用于个人系数校准
- 数据管道：懒笔记 76 套真题 + 答案；GitHub 公开源补缺；ECDICT 词库；音频关联与 edge-tts 兜底；所有脚本可独立重跑、导入幂等
- AI 批改：OpenAI 兼容接口，结构化 JSON 契约，240 秒超时、重试、分数裁剪、启发式降级
- 部署：阿里云轻量服务器 + systemd + Nginx Basic Auth + 每日 03:30 数据库备份

## Agent 协作

| 阶段 | 提示词目标 | Skill / Tool |
|---|---|---|
| 需求/架构 | 模块边界、数据模型、API 契约 | Read、Write |
| 垂直切片 | 一个模块端到端 + 验收命令 | Bash、`web-gui-tester` |
| 算法/管道 | FSRS 单测、幂等导入、`parse_warnings` | Python、SQLite |
| AI 批改 | 严格 JSON 契约 + 超时/重试/降级 | httpx、unittest |
| 部署 | PWA/APK/云部署 + 备份 | systemd、rsync/ssh |

## 说明

- 数据来自公开教育/开源资源，仅限个人学习使用；
- 710 分制是按题均分做的线性估算，不是官方常模转换分，只用于观察自己的相对变化；
- AI 批改是参考，不是官方阅卷；API Key 只保存在本机数据库。

## 复盘

这个项目最大的收获有三点：算法要有日志，否则无法校准；数据管道要可重跑，数据质量修复是长期工作；AI 输出要有契约，超时、重试、裁剪、降级缺一不可。
