# EchoMind — 多 Agent 客服编排运行时

面向金融理财与会员权益场景的企业级多 Agent 智能客服系统。它**不是单轮问答机器人**，而是把「意图识别 → 结构化路由 → 多 Agent 编排 → 知识检索 → 分层记忆 → 在线评测」串成闭环的 LLM 应用运行时。

## 30 秒速览

| 维度 | 内容 |
| --- | --- |
| 解决的问题 | 传统规则客服：规则硬、维护重、专业能力边界弱、上下文不连续、质量不可持续评估 |
| 核心方案 | 7 类领域 Agent + 1 个人工升级节点，配合 8 类 Skills 动态注入 + 分层记忆 + RAG 工具循环 + 监控评测闭环 |
| 关键指标 | 意图识别准确率 **91.3%** / 宏平均 **F1 0.89**；RAG 回答准确率 **88.7%** / 召回率 **91.2%** |
| 工程能力 | 高风险操作拦截、请求级工具轨迹可观测、单实例降权回退、LLM-as-Judge 回归检测、Docker 一键部署 |
| 技术栈 | Python / FastAPI / Claude · DeepSeek / Redis / ChromaDB / Docker / Prometheus / Vue 3 |
| 代码规模 | 15 个 Python 文件、约 5,957 行（含测试），前端 Vue 3 + 完整部署配置 |
| 架构图 | 本页首屏大图 · [一页式架构图册](ARCHITECTURE.md) · [完整 PDF（3 页 / 5 图）](docs/EchoMind架构图.pdf) |

## 架构总览

**下图为总体架构（点击图片进入完整图册）：** 上半部分是传统规则客服的四大痛点，下半部分是本项目方案 —— 用户请求 → API 网关 → 记忆与 RAG → Agent 编排 → Skills 注入 → 监控评测，并由「监控发现问题 → 评测检测回归 → 动态降权优化路由」构成质量闭环。

[![EchoMind 总体架构：传统规则客服痛点与本项目 Agent 运行时方案](docs/architecture/01-overall-architecture.jpg)](ARCHITECTURE.md)

**一次 `/chat` 请求的主链路（同步 8 步 + 异步 2 步）：**

[![EchoMind /chat 主链路架构：请求、记忆、RAG、意图识别、Agent 路由、Skills 注入、模型回复、画像更新](docs/architecture/02-chat-flow.jpg)](ARCHITECTURE.md)

> **看图 / 下载**：[一页式架构图册（5 张图 + 解读）](ARCHITECTURE.md) ｜ [完整架构图 PDF 下载](docs/EchoMind架构图.pdf) ｜ [SVG 矢量原图（6 张）](backend/wiki/架构图.md) ｜ [业务流程图（5 张 PNG）](backend/wiki/业务流程说明.md)

<details>
<summary>纯文字版链路（点击展开）</summary>

```
用户消息
   │
   ▼
意图识别（LLM 0.7 / Embedding 0.2 / 规则 0.1 加权投票）
   │
   ▼
路由层（27 类业务意图 × 4 级紧急度 → 高风险拦截 → 人工坐席升级）
   │
   ▼
Agent 池（7 类领域 Agent + 人工升级节点，角色契约 + 工具白名单）
   │  ├── 分层记忆（Redis 工作记忆 / ChromaDB 情景记忆）
   │  ├── RAG 工具（按需触发，多路召回 + 重排）
   │  └── Skills 热加载
   │
   ▼
结果合成 → 合规披露 → 响应
```

</details>

## 导航

| 想看什么 | 去哪里 |
| --- | --- |
| 一眼看懂架构 | [ARCHITECTURE.md](ARCHITECTURE.md)（5 张图 + 逐图解读） |
| 项目文档总入口 | [文档中心](backend/wiki/文档中心.md) |
| 技术亮点与实现细节 | [技术亮点](backend/wiki/技术亮点.md) · [EchoMind 定位与技术亮点](backend/wiki/EchoMind定位与技术亮点.md) |
| 核心代码走读 | [重点代码](backend/wiki/重点代码.md) |
| 完整使用 / 部署 | [完整使用指南](backend/wiki/完整使用指南.md) |
| 场景扩展（售前导购等） | [场景扩展指南](<backend/wiki/EchoMind 场景扩展指南.md>) |
| 后端接口说明 | [backend/README.md](backend/README.md) |
| 前端说明 | [frontend/README.md](frontend/README.md) |

## 核心亮点

- **多 Agent 编排**：7 类领域 Agent 池化并发执行（另设 1 个人工升级交接节点），主辅 Agent 并行协作与结果合成；每个 Agent 通过「角色契约 + 工具白名单」限定可用工具，实现权限隔离，可无缝升级人工坐席。
- **三路融合意图识别**：LLM / Embedding / 规则三路加权投票（0.7 / 0.2 / 0.1），组级聚合 + 组内细化，覆盖 **27 类业务意图（含 18 类细粒度意图）**（基金赎回、账户冻结、合规投诉、会员权益等）与 4 级紧急度；约 500 条评测用例下准确率 **91.3%**、宏平均 **F1 0.89**。
- **高风险操作拦截**：路由层解析金额实体，赎回超 5 万元 / 账户冻结 / 全额赎回直接转人工核验；理财产品输出强制合规披露；会员积分涉钱场景由 BillingAgent 协作兜底。
- **分层记忆 + RAG 工具循环**：Redis 24h 工作记忆 + ChromaDB 情景记忆与用户画像，15 条消息自动压缩；知识检索由 Agent 工具循环按需触发，查询改写 + 多路并行召回 + 重排，回答准确率 **88.7%**、检索召回率 **91.2%**。
- **动态 Skills**：8 类 Skills 热加载（计费、投诉、会员、售前、产品咨询、风险告警、技术支持、通用客服），按意图动态注入 `system_prompt`，避免不同领域规范互相污染。
- **可观测与评测闭环**：请求级工具轨迹可观测（request_id 串联 + `/trace/tool` 接口）；Monitor 在线监控 + 单实例降权回退；LLM-as-Judge 四维评测闭环（5 组端到端、0.75 通过线、指标退化 5% 自动标记回归）；工具层 300s 缓存、30s 超时、熔断降级。

## 技术栈

Python / FastAPI / Anthropic Claude / DeepSeek / Redis / ChromaDB / Docker / Prometheus / Vue 3（前端）

## 目录结构

```
EchoMind/
├── README.md                     # 项目首页（本页）
├── ARCHITECTURE.md               # 一页式架构图册：5 张图 + 逐图解读
├── LICENSE
├── docs/
│   ├── EchoMind架构图.pdf        # 完整架构图册（3 页 / 5 图，可直接下载）
│   └── architecture/            # 5 张架构图图片版（README 直接引用）
├── backend/
│   ├── agents/                  # Agent 编排（orchestrator + 工具）
│   ├── api/                     # FastAPI 入口（含 /trace/tool 观测接口）
│   ├── core/                    # 意图识别、LLM 工具、Skill 加载
│   ├── evaluation/              # LLM-as-Judge 评测闭环
│   ├── mcp/                     # 知识库 / 工具管理器
│   ├── memory/                  # 分层记忆
│   ├── monitor/                 # 在线监控与降权
│   ├── skills/                  # 8 类 Skills（SKILL.md）
│   ├── tests/                   # 单元与端到端测试
│   ├── config/ data/            # Prometheus / Nginx 配置、示例知识库
│   ├── wiki/                    # 项目文档 + SVG 矢量图 + PNG 流程图
│   ├── Dockerfile / docker-compose.yml / *.sh
│   └── .env.example             # 环境变量模板（真实 .env 不入库）
└── frontend/                    # Vue 3 前端 + Nginx 网关配置
```

## 快速开始

### 1. 准备

- Docker + Docker Compose
- Anthropic 协议兼容的模型 API Key（支持 Claude 或 DeepSeek 等兼容服务）

### 2. 配置环境变量

```bash
cp backend/.env.example backend/.env
# 编辑 backend/.env，填入你的 API Key
```

### 3. 启动

```bash
cd backend
docker compose up -d
```

服务启动后：

- API 文档：`http://localhost:8000/docs`
- 工具轨迹观测：`GET /trace/tool`
- 监控指标：`http://localhost:9090`

### 4. 运行测试与评测

```bash
cd backend
pytest tests/

# 运行评测（需服务已启动）；首次运行后自动生成 data/eval/baseline.json 作为基线
curl -X POST http://localhost:8000/eval/run
```

## 评测结果

- 意图识别：约 500 条自建评测用例，准确率 91.3%，宏平均 F1 0.89（首次运行 `POST /eval/run` 后自动生成基线文件）
- RAG 问答：回答准确率 88.7%，检索召回率 91.2%
- LLM-as-Judge 四维评测：5 组端到端用例，0.75 通过线，指标退化 5% 自动标记回归

> 说明：500 条意图评测用例为本地自建数据集，仓库内置 41 条示例用例与 5 组对话用例，可直接运行 `POST /eval/run` 复现评测流程；完整用例集与基线报告未随开源仓库公开。

## License

MIT
