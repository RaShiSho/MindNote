# MindNote

> Markdown-native Personal Knowledge RAG Agent

MindNote 是一个面向 Markdown 笔记库的本地优先知识库 Agent。它不绑定 Obsidian、Logseq、Typora 或 VS Code 等具体笔记软件，而是直接关注 `.md` 文件本身，帮助用户对个人笔记进行语义检索、知识问答、引用溯源、写作辅助、学习复习和知识维护。

## 1. 项目介绍

### 1.1 项目定位

MindNote 是一个基于本地 Markdown 文件夹构建的个人知识库 RAG Agent。

它将用户长期积累的 Markdown 笔记转化为可检索、可问答、可分析、可扩展的智能知识系统，支持本地大模型推理、向量数据库检索、Agent 工具调用、MCP 接入和 RAG 质量评估。

### 1.2 项目背景

许多学生、开发者和知识工作者使用 Markdown 工具记录知识，例如 Obsidian、Logseq、Typora、VS Code Notes 等。这些工具通常具备良好的写作体验，但在跨笔记语义搜索、上下文问答、知识整理和自动复习方面能力有限。

MindNote 希望解决的问题是：

- 用户笔记越来越多后，很难快速找到相关知识。
- 关键词搜索无法理解语义相近但表达不同的内容。
- 笔记内容分散，难以形成系统化总结。
- 用户希望使用本地模型保护隐私，但仍获得接近 AI 知识库的体验。
- 个人项目需要覆盖 RAG、Agent、MCP、Memory、评估、前后端工程等完整 AI 应用能力。

### 1.3 核心价值

- 面向所有 Markdown 笔记库，不绑定具体软件。
- 默认本地优先，保护个人笔记隐私。
- 支持基于引用来源的可靠问答。
- 支持语义搜索、双链关系、标签和元数据检索。
- 支持 Agent 工具调用，不只是普通聊天机器人。
- 支持 RAG 评估，能量化检索和回答质量。
- 具备可扩展能力，可接入 MCP、Godot 游戏、微调数据导出等方向。

## 2. 产品目标

| 目标 | 说明 | 实现方式 | 技术栈 |
|---|---|---|---|
| 通用 Markdown 知识库 | 支持任意 `.md` 文件夹作为知识库 | 递归扫描 Markdown 文件，不依赖具体笔记软件 | Python, pathlib |
| 本地优先 | 笔记内容默认保留在本地 | 本地解析、本地向量库、本地模型推理 | Ollama, Milvus |
| RAG 问答 | 基于用户笔记回答问题并附带引用 | 向量检索 + Prompt 约束 + LLM 生成 | LangChain, Milvus |
| Agent 化 | 支持搜索、阅读、总结、分析等工具调用 | 定义 Agent Tools，由 Agent 自动调度 | LangChain / LangGraph, MCP |
| 可评估 | 量化检索和回答质量 | 构造测试集，计算 Hit@K、忠实度、拒答准确率 | Python, LangSmith / 自研 Eval |
| 可展示 | 可作为求职项目展示 | 提供 Web UI、API、评估报告和 Demo | React, FastAPI, Redis |

## 3. 目标用户

| 用户类型 | 需求 |
|---|---|
| 学生 | 检索课程笔记、复习知识点、生成问答卡片 |
| 开发者 | 查询技术笔记、总结项目经验、辅助写博客 |
| 研究者 | 管理论文笔记、主题归纳、引用溯源 |
| 知识工作者 | 整理长期知识资产、发现重复或孤立笔记 |
| AI 项目学习者 | 通过真实个人数据实践 RAG、Agent、MCP 和评估系统 |

## 4. 用户场景

| 场景 | 用户需求 | 实现方式 | 技术栈 |
|---|---|---|---|
| 知识问答 | “我以前关于 RAG 评估写过什么？” | 检索相关 chunk，生成带引用回答 | RAG, Milvus, LangChain |
| 语义搜索 | “找和实习项目规划相关的笔记” | embedding 相似度检索 + metadata 过滤 | Ollama Embedding, Milvus |
| 笔记总结 | “总结这个文件夹下所有 Agent 笔记” | 按目录聚合，分层总结 | LangChain, Prompt Engineering |
| 写作辅助 | “基于我的笔记生成一篇博客大纲” | 检索材料，生成结构化大纲 | LLM, RAG |
| 学习复习 | “根据这些笔记生成 10 道复习题” | 抽取知识点并生成题目 | Prompt Engineering |
| 知识维护 | “找重复、孤立、缺少标签的笔记” | 文件图分析 + 相似度聚类 | Python, NetworkX |
| 外部调用 | 让其他 Agent 调用笔记库 | 暴露 MCP Server 工具 | MCP, FastAPI |
| 游戏扩展 | Godot NPC 使用 Markdown 世界观设定回答玩家 | 游戏调用后端 RAG API | Godot, FastAPI, Ollama |

## 5. 功能需求

### 5.1 数据接入与解析

| 模块 | 需求 | 实现方式 | 技术栈 | 优先级 |
|---|---|---|---|---|
| 文件导入 | 支持选择一个或多个 Markdown 文件夹 | 配置数据源路径，递归扫描 `.md` 文件 | Python, FastAPI | P0 |
| 文件过滤 | 排除缓存、附件、隐藏目录 | 支持 ignore 规则，如 `.obsidian/`、`node_modules/` | pathlib, glob | P0 |
| Markdown 解析 | 提取标题、正文、代码块、表格、引用 | Markdown AST 解析，必要时正则辅助 | markdown-it-py / mistune | P0 |
| 元数据解析 | 解析 YAML frontmatter、tags、aliases | 将元数据写入 chunk metadata | PyYAML, python-frontmatter | P0 |
| 双链解析 | 识别 `[[note]]`、`[[note#heading]]` | 建立 note graph | Python, NetworkX | P1 |
| Chunk 切分 | 按标题层级和 token 长度切分 | 优先保留语义结构，避免粗暴固定长度 | LangChain TextSplitter | P0 |

### 5.2 索引与检索

| 模块 | 需求 | 实现方式 | 技术栈 | 优先级 |
|---|---|---|---|---|
| 向量化 | 将 chunk 转为 embedding | 支持本地 embedding 模型 | Ollama, bge-m3, nomic-embed-text | P0 |
| 向量存储 | 存储 chunk、embedding、metadata | 建立 collection，支持增删改查 | Milvus | P0 |
| 增量索引 | 文件变化后只更新变更笔记 | 计算 file hash / mtime | Python, Redis | P1 |
| 关键词检索 | 支持精确词搜索 | BM25 与向量检索混合 | rank-bm25 / Elasticsearch 可选 | P1 |
| 混合检索 | 提升召回质量 | vector topK + BM25 topK + rerank | Milvus, BM25, Reranker | P1 |
| 图谱扩展 | 检索后扩展 backlinks/outlinks | 命中笔记后补充相邻笔记上下文 | NetworkX | P2 |

### 5.3 RAG 与 Agent

| 模块 | 需求 | 实现方式 | 技术栈 | 优先级 |
|---|---|---|---|---|
| RAG 问答 | 基于笔记内容回答用户问题 | 检索相关 chunk，拼接上下文后生成 | LangChain, Ollama / API Model | P0 |
| 引用溯源 | 回答必须附带来源文件和段落 | metadata 保存 file、heading、line | FastAPI, React | P0 |
| 拒答机制 | 笔记中没有依据时拒答 | Prompt 约束 + 相似度阈值 | Prompt Engineering | P0 |
| Agent 工具调用 | 根据任务选择搜索、阅读、总结等工具 | 定义 tools，由 Agent 调度 | LangChain / LangGraph | P0 |
| Memory | 记住当前会话上下文和用户偏好 | 短期 memory 存 Redis，长期偏好入库 | Redis, LangChain Memory | P1 |
| Prompt 管理 | 不同任务使用不同 Prompt 模板 | 模板版本化、变量化 | Jinja2, YAML | P1 |

### 5.4 后端、前端与任务系统

| 模块 | 需求 | 实现方式 | 技术栈 | 优先级 |
|---|---|---|---|---|
| 后端 API | 提供问答、搜索、索引、评估接口 | REST API + SSE 流式输出 | FastAPI | P0 |
| Web UI | 聊天、搜索、引用预览、索引状态 | 单页应用 | React, Vite | P0 |
| 异步任务 | 后台构建索引、批量评估 | 队列执行长任务 | Redis Queue / Celery | P1 |
| 日志追踪 | 记录检索结果、Prompt、回答和耗时 | 请求日志和 trace 记录 | FastAPI, Redis, LangSmith 可选 | P1 |

### 5.5 扩展功能

| 模块 | 需求 | 实现方式 | 技术栈 | 优先级 |
|---|---|---|---|---|
| MCP Server | 暴露笔记工具给外部 Agent | 提供 search/read/summarize/open tools | MCP, Python | P1 |
| 评估系统 | 评估检索和回答质量 | 测试集 + 自动打分 | Python, LangSmith / 自研 Eval | P1 |
| 微调数据导出 | 从问答日志导出 SFT 数据 | 清洗高质量问答样本 | Python, JSONL, Hugging Face | P2 |
| Godot Demo | NPC 从 Markdown 世界观设定中检索回答 | Godot 调用 FastAPI RAG 接口 | Godot, FastAPI, Ollama | P2 |

## 6. Agent 工具设计

| Tool | 功能 | 实现方式 | 技术栈 |
|---|---|---|---|
| `search_notes` | 语义搜索笔记 | 查询 Milvus，返回 topK chunks | Milvus, LangChain |
| `read_note` | 读取完整笔记 | 根据文件路径读取 `.md` | Python |
| `summarize_note` | 总结单篇笔记 | LLM 总结正文 | Ollama / API Model |
| `summarize_folder` | 总结某个目录 | map-reduce 总结 | LangChain |
| `find_related_notes` | 查找相关笔记 | 向量相似度 + 双链图 | Milvus, NetworkX |
| `find_duplicate_notes` | 找重复内容 | embedding 聚类 | Python, scikit-learn |
| `generate_review_cards` | 生成复习卡片 | Prompt 模板生成 Q&A | Prompt Engineering |
| `open_note` | 打开原始笔记 | 返回本地路径或软件 URI | FastAPI |

## 7. 技术架构

```text
Markdown Folders
  ↓
File Scanner
  ↓
Markdown Parser + Metadata Parser + Link Parser
  ↓
Chunk Builder
  ↓
Embedding Service
  ↓
Milvus Vector DB + Metadata Store
  ↓
Retriever
  ↓
Agent Tools
  ↓
FastAPI Backend
  ↓
React Frontend / MCP Server / Godot Demo
```

## 8. 技术栈

| 层级 | 技术 |
|---|---|
| Agent 框架 | LangChain / LangGraph，后续可对比 AutoGen |
| 后端 | Python, FastAPI |
| 向量数据库 | Milvus |
| 缓存与队列 | Redis, RQ / Celery |
| 本地模型 | Ollama |
| Embedding 模型 | bge-m3, nomic-embed-text |
| Markdown 解析 | markdown-it-py / mistune, PyYAML, python-frontmatter |
| 前端 | React, Vite |
| MCP | Python MCP SDK |
| 评估 | 自研 Eval + LangSmith 可选 |
| 数据分析 | pandas, scikit-learn |
| 游戏扩展 | Godot |
| 微调扩展 | Hugging Face TRL, PEFT, LoRA |
| 部署 | Docker Compose |

## 9. 评估体系

| 指标 | 说明 | 实现方式 | 技术栈 |
|---|---|---|---|
| Hit@K | 正确笔记是否出现在前 K 个结果 | 人工标注 query 到 expected note | Python |
| MRR | 正确结果排名是否靠前 | 计算 reciprocal rank | Python |
| 引用准确率 | 回答引用是否真实支撑结论 | LLM Judge + 人工抽查 | LangSmith / 自研 |
| 忠实度 | 回答是否脱离笔记内容胡编 | 对比 answer 与 context | LLM-as-Judge |
| 拒答准确率 | 无资料问题是否正确拒答 | 构造 out-of-scope 测试集 | Python |
| 响应延迟 | 问答接口耗时 | 接口日志统计 | FastAPI, Redis |

## 10. MVP 范围

第一阶段只实现核心闭环：

| 功能 | 是否必须 |
|---|---|
| 导入 Markdown 文件夹 | 必须 |
| Markdown 解析和 chunk | 必须 |
| Milvus 向量索引 | 必须 |
| Ollama 本地 embedding / chat | 必须 |
| RAG 问答 | 必须 |
| 引用来源 | 必须 |
| React 聊天界面 | 必须 |
| FastAPI 后端 | 必须 |
| Redis 异步索引 | 建议 |
| MCP Server | 第二阶段 |
| Agent 评估 | 第二阶段 |
| 微调数据导出 | 第三阶段 |
| Godot NPC Demo | 第三阶段 |

## 11. 版本规划

### V0.1 MVP

- 支持导入本地 Markdown 文件夹。
- 支持 Markdown 解析、chunk、embedding 和 Milvus 入库。
- 支持基础 RAG 问答。
- 支持回答引用来源。
- 提供 FastAPI 后端和 React 聊天界面。

### V0.2 Agent 增强

- 增加 Agent Tools。
- 支持笔记总结、相关笔记推荐、复习卡片生成。
- 增加 Redis 异步索引任务。
- 支持基础 Memory。

### V0.3 MCP 与评估

- 提供 MCP Server。
- 支持检索评估和回答评估。
- 支持日志回放和 Prompt 版本管理。

### V0.4 扩展应用

- 支持微调数据导出。
- 支持 Godot NPC Demo。
- 支持更完整的图谱检索和重复笔记检测。

## 12. 非功能需求

| 需求 | 标准 | 实现方式 | 技术栈 |
|---|---|---|---|
| 隐私 | 默认本地处理笔记 | 本地 embedding、本地 LLM 可选 | Ollama |
| 可扩展 | 支持多种 Markdown 风格 | parser 层做适配 profile | Python |
| 可恢复 | 索引可重建 | 保存原始文件 hash，不修改源文件 | SQLite / JSON / Redis |
| 安全 | 默认只读，不自动改笔记 | 写入操作必须用户确认 | FastAPI 权限控制 |
| 可观测 | 记录每次检索和生成过程 | trace、日志、评估样本回放 | LangSmith / 日志系统 |
| 易部署 | 本地一键启动 | Docker Compose | FastAPI, Milvus, Redis |

## 13. 风险与应对

| 风险 | 影响 | 应对 |
|---|---|---|
| Markdown 格式不统一 | 解析效果不稳定 | 先支持通用 Markdown，再逐步兼容 Obsidian / Logseq 特性 |
| 笔记质量参差不齐 | 检索和回答质量下降 | 对短文本、草稿、模板设置低权重或过滤规则 |
| 检索结果碎片化 | 回答缺少完整上下文 | 使用标题层级 chunk、上下文窗口和图谱扩展 |
| 本地模型效果不稳定 | 回答质量受模型限制 | 支持本地模型和 API 模型可切换 |
| Milvus 部署复杂 | 新手启动成本高 | 提供 Docker Compose 和启动脚本 |

## 14. 简历描述

项目名称：

> MindNote：基于 Markdown 文件夹的本地优先个人知识库 RAG Agent

项目描述：

> 构建面向 Obsidian、Logseq、Typora 等 Markdown 笔记库的通用个人知识库 Agent，支持 Markdown 解析、YAML 元数据提取、双链识别、Milvus 向量检索、Ollama 本地推理、LangChain Agent 工具调用、引用溯源、异步索引、MCP 接入和 RAG 质量评估。项目使用 FastAPI + React 实现交互界面，并通过 Hit@K、MRR、引用准确率和拒答准确率评估系统效果。

## 15. 一句话介绍

MindNote 是一个 Markdown-native 的个人知识库 RAG Agent，让任何本地 Markdown 笔记文件夹都能变成可检索、可问答、可评估、可扩展的智能知识系统。
