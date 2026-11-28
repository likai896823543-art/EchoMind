# EchoMind 架构图册（一页看懂）

本页把 EchoMind 的 **5 张核心架构图**集中在一处，按顺序看完即可掌握整个系统：从「为什么要做」到「一次请求怎么走」，再到「Agent 怎么协作、数据存哪里、质量怎么闭环」。

- [下载完整架构图 PDF（3 页 / 5 图）](docs/EchoMind架构图.pdf)
- [SVG 矢量原图（6 张，可无损放大）](backend/wiki/架构图.md)
- [业务流程图（5 张 PNG）](backend/wiki/业务流程说明.md)
- [图片版图册（同源，含裁切说明）](backend/wiki/架构图册.md)
- [返回项目首页](README.md)

---

## 1. 总体架构：从传统规则客服到 Agent 运行时

![EchoMind 总体架构](docs/architecture/01-overall-architecture.jpg)

上半部分列出传统智能客服的四个痛点（规则维护成本高、专业能力边界弱、上下文不连续、质量不可持续评估）；下半部分是本项目方案：用户请求 → API 网关 → 记忆与 RAG → Agent 编排 → Skills 注入 → 监控评测，并说明「监控发现问题、评测检测回归、动态降权并优化后续路由」的闭环。

## 2. `/chat` 主链路架构

![EchoMind /chat 主链路架构](docs/architecture/02-chat-flow.jpg)

同步主链路 8 步：用户请求 → 读取记忆上下文 → RAG 知识库检索 → 意图识别 → Agent 路由 → 动态 Skills 注入 → 调用大模型 → 返回回复；异步后处理 2 步：写入工作记忆 → 异步更新用户画像。

## 3. 多 Agent 与 Skills 注入关系

![EchoMind 多 Agent 与 Skills 注入关系](docs/architecture/03-agent-skills.jpg)

用户消息经意图识别与结构化路由决策后，生成主 Agent 与辅助 Agent，并按 Agent 类型与关键词把对应客服规范注入 `system_prompt`，避免不同领域规则互相污染。

## 4. 数据与存储架构

![EchoMind 数据与存储架构](docs/architecture/04-data-storage.jpg)

Redis 管短期工作记忆，ChromaDB 管知识库、情景记忆与用户画像，文件目录管理可热加载的 Skills 与评测基线，形成短期 / 长期 / 配置三层。

## 5. 监控与评测闭环

![EchoMind 监控与评测闭环](docs/architecture/05-monitor-eval.jpg)

在线监控链路采集成功率、延迟与路由评分并写回路由惩罚；端到端评测链路用 LLM-as-Judge 发现回复质量退化并输出优化建议。

---

## 对应代码位置

| 图中模块 | 代码 / 文档 |
| --- | --- |
| API 网关与接口 | `backend/api/main.py` |
| 意图识别 | `backend/core/intent_recognizer.py` |
| Agent 编排与路由 | `backend/agents/agent_orchestrator.py`、`backend/agents/tools.py` |
| Skills 热加载 | `backend/core/skill_loader.py`、`backend/skills/` |
| RAG 与工具管理 | `backend/mcp/knowledge_base.py`、`backend/mcp/tool_manager.py` |
| 分层记忆 | `backend/memory/conversation_memory.py` |
| 在线监控 | `backend/monitor/performance_monitor.py` |
| 评测闭环 | `backend/evaluation/evaluator.py`、`backend/tests/` |
| 部署 | `backend/Dockerfile`、`backend/docker-compose.yml`、`frontend/docker-compose.yml` |
