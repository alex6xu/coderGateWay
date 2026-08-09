# CodeGateway 记忆系统设计（融合 OpenClaw + Hermes）

**日期：** 2026-08-09  
**状态：** 设计草案（未实现）  
**范围：** Agent Chat / Coder 的短期上下文、长期记忆、按需检索与后台策展；不含网关 `/v1/chat/completions` 透传路径的服务端记忆。  
**关联：** [`2026-08-04-coder-context-control-design.md`](./2026-08-04-coder-context-control-design.md)、[`docs/agent-architecture-comparison.md`](../../agent-architecture-comparison.md)

---

## 1. 问题与动机

### 1.1 现状（CodeGateway）

| 能力 | 现状 |
|------|------|
| 全量对话 | `sessions` / `messages` 落库 ✅ |
| 会话 checkpoint | `memory_fts` 中 `type=checkpoint`，extractive 折叠 🚧 |
| FTS 检索 | `memory_fts` + bm25，`SearchRelevant(session→project→global)` ✅ |
| 标签 | `question_tags` / `message_tags`（关键词）✅，未进记忆晋升 |
| 注入路径 | `promptctx.Build`：system → checkpoint → history →（tree/FTS + user） |
| 缺口 | **无硬顶策展核心**；**原始消息未入 FTS**；**无后台晋升**；**大脑与图书馆未分离** |

当前更像「有库、无小脑」：对话与 FTS 在，但缺少 Hermes 式永远在线的精炼画像，也缺少 OpenClaw 式「情节→长期」的门禁晋升。

### 1.2 借鉴来源

| 来源 | 可借思想 | 不直接照搬 |
|------|----------|------------|
| **Hermes** | `MEMORY.md`/`USER.md` 硬顶；冻结快照保 prefix cache；`memory` 工具自策展；会话 SQLite FTS 按需搜；大脑 vs 图书馆分离 | Python 外挂 provider 全家桶；硬编码 char 数字可本地化 |
| **OpenClaw** | 分层（指令 / 策展 / 情节）；Dreaming 后台晋升；来源 provenance；检索失败不堵主路径；Markdown 可检视 | 强依赖 workspace 文件布局；sqlite-vec 与当前 `CGO_ENABLED=0` 冲突，向量放二期 |

### 1.3 目标

1. **三级记忆协调可落地**：短期窗口 / 模型 context 预算 / 长期可检索库职责清晰。  
2. **小而硬的策展核心**每会话注入；海量情节只按需检索。  
3. **后台策展（Dreaming）**把有价值内容晋升到核心，而不是无限膨胀 checkpoint。  
4. **与现有 A/B/C prompt 布局兼容**，不破坏 prefix cache。  
5. **纯 Go + SQLite 主路径**；Obsidian / graphify 仅作可选适配器。

### 1.4 非目标（本设计一期）

- 把 graphify / Obsidian 嵌进主二进制。  
- sqlite-vec / 外部 embedding API（二期可选）。  
- 完整实体知识图谱遍历 UI（可先做边表 + 导出）。  
- 多 agent 共享大脑的分布式一致性。

---

## 2. 设计原则

1. **无隐藏状态**：策展核心与情节笔记均可导出为 Markdown；DB 为权威存储，文件为视图/导出。  
2. **大脑 ≠ 图书馆**：核心永远小；会话原文与日记无限大，只通过工具/检索进入 context。  
3. **写比搜更难**：晋升走门禁 + 预算；检索可先 FTS，后续再加向量。  
4. **冻结快照（Hermes）**：核心注入在 session/run 开始时固定，中途写入不污染当前 prefix cache。  
5. **失败降级（OpenClaw）**：记忆子系统超时/故障只降低召回质量，不阻断用户回合。  
6. **确定性门禁 + 模型判断**：谁有资格晋升由代码决定；如何合并措辞由模型完成。

---

## 3. 分层模型

```text
┌──────────────────────────────────────────────────────────────┐
│ L0 指令 Instructions（人写，少变）                              │
│   system prompt / skills / Coder 规则                         │
│   → 始终在 A 段                                                │
├──────────────────────────────────────────────────────────────┤
│ L1 策展核心 Curated Core（硬顶，冻结注入）  ← Hermes MEMORY/USER │
│   USER.md 等价：偏好、沟通风格                                  │
│   MEMORY.md 等价：环境、惯例、项目事实、决策                     │
│   → session/run 开始注入 A 段；有字符/ token 硬顶               │
├──────────────────────────────────────────────────────────────┤
│ L2 会话工作记忆 Working（当前对话）                             │
│   messages 滑窗 + session checkpoint（上下文压缩产物）          │
│   → A 中 checkpoint + B 段近期轮次（见上下文管控设计）           │
├──────────────────────────────────────────────────────────────┤
│ L3 情节库 Episodic（海量，按需） ← OpenClaw daily + Hermes FTS   │
│   全量 messages；daily notes；tool 教训；标签；project 笔记     │
│   → 绝不整库注入；仅 memory_search / session_search 进 C 段     │
├──────────────────────────────────────────────────────────────┤
│ L4 适配器 Adapters（可选）                                      │
│   Obsidian vault 导出/导入 · graphify 代码图 sidecar            │
│   → 不在主请求路径                                              │
└──────────────────────────────────────────────────────────────┘
```

与现有 A/B/C 对齐：

| Prompt 段 | 放入内容 |
|-----------|----------|
| **A 稳定前缀** | L0 system/tools · **L1 冻结核心** · L2 checkpoint |
| **B 可压缩中段** | L2 最近完整对话轮（含 tool 闭环） |
| **C 可变后缀** | tree hint · **L3 检索命中** · 当前 user |

---

## 4. 数据模型（落地到本项目）

### 4.1 新表：`memory_core`（L1）

替代「只有 checkpoint、没有用户/环境画像」的缺口。

```sql
CREATE TABLE memory_core (
  id           TEXT PRIMARY KEY,
  user_id      INTEGER NOT NULL,
  kind         TEXT NOT NULL,          -- 'user' | 'agent'
  entry_key    TEXT NOT NULL,          -- 稳定短键，便于 replace
  content      TEXT NOT NULL,
  chars        INTEGER NOT NULL,
  origin       TEXT NOT NULL DEFAULT 'agent', -- owner|agent|system|import
  supersedes   TEXT,                   -- 被替代的旧 id
  created_at   DATETIME NOT NULL,
  updated_at   DATETIME NOT NULL,
  UNIQUE(user_id, kind, entry_key)
);

CREATE INDEX idx_memory_core_user_kind ON memory_core(user_id, kind);
```

**硬顶（可配置，默认对齐 Hermes 量级）：**

| kind | 默认字符上限 | 用途 |
|------|-------------|------|
| `user` | 1400 | 用户画像 |
| `agent` | 2200 | 环境/项目/决策笔记 |

超限时 API/工具返回错误 + 当前条目列表，由 agent **同轮 consolidate**（Hermes 行为），禁止静默截断。

### 4.2 新表：`memory_episodic`（L3 结构化笔记）

与 `messages` 并存：messages 是对话真相；episodic 是「值得检索的笔记切片」。

```sql
CREATE TABLE memory_episodic (
  id            TEXT PRIMARY KEY,
  user_id       INTEGER NOT NULL,
  session_id    TEXT,
  workspace_id  TEXT,
  path          TEXT NOT NULL,     -- 逻辑路径，如 episodic/2026-08-09.md#e3
  typ           TEXT NOT NULL,     -- daily|lesson|decision|project|import
  content       TEXT NOT NULL,
  origin        TEXT NOT NULL,     -- owner|agent|untrusted|system
  session_kind  TEXT,              -- interactive|cron|task|subagent
  promo_eligible INTEGER NOT NULL DEFAULT 1,
  created_at    DATETIME NOT NULL
);
```

同步写入 / 维护 `memory_fts`（`scope=episodic|projects|global`，`type` 与上表一致）。  
**checkpoint 继续排除在 FTS 命中之外**（现状已做）。

### 4.3 复用现有表

| 现有 | 角色 |
|------|------|
| `messages` / `sessions` | L2/L3 对话原文；Hermes `session_search` 数据源 |
| `memory_fts` | L3 检索索引（扩展 type/scope，不替换） |
| `question_tags` / `message_tags` | 晋升候选信号 + 导出 Obsidian `[[tags]]` |
| `session_runs` | `session_kind` / 是否允许晋升的依据 |
| checkpoint（`sessions/{id}/checkpoint.md`） | **仅 L2 上下文压缩**，不充当 L1 长期大脑 |

### 4.4 导出视图（文件不是主存储）

| 逻辑文件 | 生成自 |
|----------|--------|
| `USER.md` | `memory_core WHERE kind='user'` |
| `MEMORY.md` | `memory_core WHERE kind='agent'` |
| `memory/YYYY-MM-DD.md` | 当日 `memory_episodic` |
| Obsidian vault | 上述 + 会话摘要页 + tag 链接 |

权威在 SQLite；Markdown 用于人读、Git 备份、Obsidian。

---

## 5. 运行时行为

### 5.1 Session / Run 开始：冻结注入（Hermes）

```text
snapshot = RenderCore(user_id)   -- USER + MEMORY，含用量百分比
注入 A 段 system 之后、checkpoint 之前
本 run 内 snapshot 不变
```

中途 `memory` 工具写入立即落库；**下一 run** 才进入 A。Tool 回包始终反映 live 状态。

### 5.2 回合内：工具面

| 工具 | 作用 | 对应 |
|------|------|------|
| `memory` | add/replace/remove（target=user\|agent） | Hermes memory tool |
| `memory_search` | 搜 L3 episodic + project FTS | OpenClaw memory_search |
| `session_search` | 搜 `messages` FTS/SQL | Hermes session_search |
| （已有）代码工具 | 读工作区 | 与记忆正交 |

`memory_search` / `session_search` 结果只进入 **C 段**或 tool_result，禁止写回 A。

### 5.3 回合后：轻量记笔记（可选）

交互回合结束后，异步（不阻塞 SSE done）：

1. 从本回合抽取 ≤N 条候选笔记 → `memory_episodic`（`origin=agent`）。  
2. 可配置 `write_approval`：入 pending 表，UI/API 审批后再可见可晋升（Hermes）。  
3. cron / 后台 task / subagent：**默认 `promo_eligible=0`**（OpenClaw session-kind 门禁）。

### 5.4 后台 Dreaming（OpenClaw）

定时或 `summarize_every_turns` / 日界触发，三阶段：

```text
1) Collect  — 拉取 promo_eligible 且未晋升的 episodic + 高权重 tags
2) Gate     — 确定性过滤：
              · 排除 untrusted/system
              · 排除「本自记忆注入再抽出」的召回环
              · 分数/新鲜度/重复检测
3) Consolidate — 一次（或廉价 auxiliary）模型调用：
              · 合并进 MEMORY/USER 草案
              · 遵守硬顶；输出 supersession
              · 乐观并发：写 core 前比对版本哈希，冲突则 abort+append 回退
```

产物：更新 `memory_core`；可选写 `DREAMS.md` 等价审阅记录（`memory_dream_reports` 表）给人看。  
**主聊天路径零依赖 Dreaming**；关掉则降级为「仅工具手写核心 + FTS」。

### 5.5 与上下文管控的关系

- L1 占用计入 A，需从 `context_budget_tokens` 预留（建议默认预留 800–1200 tokens）。  
- Checkpoint（L2）仍按 75% compaction 设计工作，**不得**把 L3 检索结果折进 checkpoint。  
- 触顶 `max_iterations` 时，可用 L1+已有 tool 结果做收束，不另开记忆写路径（避免失败回合污染）。

---

## 6. API / UI（一期最小面）

### 6.1 Admin / Agent API

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/v1/agent/memory/core` | 当前 USER+MEMORY 渲染与用量 |
| PUT/PATCH | `/v1/agent/memory/core` | 人工编辑条目 |
| GET | `/v1/agent/memory/episodic` | 列表/按日 |
| POST | `/v1/agent/memory/search` | 统一搜（episodic + optional session） |
| GET | `/v1/agent/memory/pending` | 待审批写入 |
| POST | `/v1/agent/memory/pending/:id/approve` | 审批 |
| POST | `/v1/agent/memory/dream` | 手动触发一轮 Dreaming |
| GET | `/v1/agent/memory/export?format=obsidian` | 导出 zip/目录说明 |

### 6.2 Web

- 设置/记忆页：编辑 USER/MEMORY、查看用量条、pending 审批。  
- Sessions：保留消息时间线；增加「相关记忆」侧栏（search 结果）。  
- 可选「学习轨迹」时间线（轻量版 Hermes journey）：core 条目按 `updated_at` 排列。

---

## 7. 配置

扩展 `codegateway.yaml`：

```yaml
agent:
  memory:
    enabled: true
    # L1 硬顶（字符）
    user_char_limit: 1400
    agent_char_limit: 2200
    # 注入
    inject_core: true              # 冻结快照进 A
    core_budget_tokens: 1000       # 从 context 预算预留
    # L3 检索
    score_floor: 0.15
    max_snippets: 5
    index_messages: true           # 将消息切片写入 FTS（新增）
    # 写入与晋升
    write_approval: false
    dream_enabled: true
    dream_cron: "0 3 * * *"        # 依赖 Cron 落地；此前可手动/启动时触发
    dream_auxiliary_model: ""      # 空 = 主模型；可填廉价模型名
    # 适配器
    export_obsidian_dir: ""        # 非空则 dream 后同步导出
```

---

## 8. 分阶段落地（可认领）

### Phase 0 — 文档与观测（本 PR）

- [x] 本设计文档  
- [ ] 在 README 能力矩阵挂「记忆分层 📋→🚧」链接到本文

### Phase 1 — 策展核心（Hermes 小脑）★ 优先

1. 迁移：`memory_core` 表 + CRUD。  
2. `promptctx.Build`：在 system 后注入冻结 RenderCore。  
3. Agent 工具 `memory`（add/replace/remove）+ 硬顶错误协议。  
4. 简单 Web/API 查看编辑。  
5. 测试：超限、冻结快照不随中途写入变化、多租户隔离。

### Phase 2 — 情节库与检索（图书馆）

1. `memory_episodic` + 写入路径（回合结束可选 extract）。  
2. **消息/笔记入 FTS**（修现状「几乎只索引 tree/checkpoint」）。  
3. `memory_search` + `session_search` 工具；结果只进 C/tool。  
4. tags 作为检索加权信号。

### Phase 3 — Dreaming 晋升（OpenClaw）

1. Gate 管道 + consolidate prompt。  
2. 手动触发 + 挂钩未来 Cron。  
3. provenance / promo_eligible / 召回环防护。  
4. dream report 可审阅。

### Phase 4 — 适配器

1. Obsidian 导出（Markdown + wiki links from tags）。  
2. graphify：对 `workspaces/{id}` 可选 sidecar，产物路径写入 project memory 指针（不解析进主库）。  
3. （可选）sqlite-vec 混合检索，需解决 CGO/扩展与 Docker 策略。

---

## 9. 与「知识图谱」的关系

| 需求 | 本设计中的位置 |
|------|----------------|
| 个人对话知识网 | L1 核心 + L3 episodic + Obsidian 导出（**优先**） |
| 代码结构图 | graphify sidecar → project 指针（**可选**） |
| 一阶关系查询 | Phase 2/3 用 SQL：message–tag、episodic–session、core supersession；无需先上图数据库 |

不把「图谱可视化」当作记忆正确性的前提；**先保证策展与检索**，图是投影。

---

## 10. 风险与缓解

| 风险 | 缓解 |
|------|------|
| L1 污染（错事实进每轮 prompt） | write_approval；Dreaming 门禁；owner 可编辑删除 |
| 核心膨胀挤占 A | 硬顶 + consolidate；预留 `core_budget_tokens` |
| Dreaming 费用 | auxiliary 廉价模型；低频 cron；可关 |
| 与 checkpoint 职责混淆 | 文档+代码分层：checkpoint 只服务 L2 压缩 |
| CGO/向量 | 一期纯 FTS；二期 sidecar 或可选 build tag |
| 多端同时写 core | 按 `user_id` 隔离 + 乐观哈希 |

---

## 11. 验收标准（Phase 1–2）

1. 新会话 system 中可见冻结 USER/MEMORY，且用量百分比正确。  
2. 会话中 `memory add` 成功落库，但**当前 run** 的 A 段不变；新 run 可见。  
3. 超硬顶返回可操作错误，agent/用户可 consolidate 后重试。  
4. `memory_search` 能命中昨日 episodic / 历史消息切片；不出现整库倾倒进 prompt。  
5. 关闭 `memory.enabled` 时行为回退到当前 checkpoint+FTS（兼容）。  
6. 现有上下文 75% compaction 测试仍通过。

---

## 12. 建议的代码落点

| 模块 | 职责 |
|------|------|
| `internal/agent/memory/core.go` | L1 CRUD、硬顶、Render、快照 |
| `internal/agent/memory/episodic.go` | L3 笔记 + FTS 同步 |
| `internal/agent/memory/dream.go` | Gate + consolidate |
| `internal/agent/memory/export_obsidian.go` | 导出 |
| `internal/agent/promptctx/builder.go` | 注入 L1 快照到 A |
| `cmd/server/memory_handlers.go` | REST |
| `cmd/server/coder_agent.go` / tool registry | `memory*` 工具 |
| `web/src/pages/MemoryPage.tsx` | 编辑与 pending |
| `internal/db/migrations.go` | 新表 |

---

## 13. 一句话摘要

> **用 Hermes 的硬顶冻结小脑做每轮必带的身份与偏好，用 OpenClaw 的情节层 + Dreaming 做可晋升的本地知识库；对话原文与 FTS 当图书馆，Obsidian/graphify 当导出与代码 sidecar——全部落在现有 Go + SQLite + `promptctx` A/B/C 布局上。**
