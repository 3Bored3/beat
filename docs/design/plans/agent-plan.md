# Agent 管理模块 实施计划书

> 模块：Agent 管理（Agent Management）
> 依据 PRD：`docs/prd/PROJECT_SPEC_V2.md`（RBAC 范围）+ `docs/PROJECT_SPEC.md` §5.2（Agent 数据模型）
> 日期：2026-12-17
> 状态：待评审（范围说明见"现状与差距"）

**Goal:** 使 Agent 管理模块的既有 CRUD/版本/启停/发布能力与 RBAC 对齐：端点按权限码挂校验（`agent:read/create/update/delete/publish` 五个码），前端页面按权限显隐；智能助手（对话执行）按 PRD §1.3 明确排除在本期之外。

**Architecture:** 前后端分离。Agent 模块 V1 已实现"五件套"（model/schema/repository/service/api，`src/modules/agent/`），本计划**不重写既有业务逻辑**，只做两件事：① 端点权限挂载（与 `rbac-plan.md` 共用同一张 checklist）；② 数据库模型与 UI 设计补齐文档（概念类图 + 物理 ER，本模块是 4 份 RBAC 计划书中唯一需要画业务表 ER 的）。

**Tech Stack:** Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；React 19 + TypeScript + shadcn。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md`（RBAC 增量）；`docs/PROJECT_SPEC.md`（Agent 既有功能基线）

## 全局约束（摘自 PRD，逐字）

- 端点权限码映射（PRD §6 agent 行）：`POST /agents` → `agent:create`；`GET /agents`、`GET /agents/{id}`、`GET /agents/{id}/versions` → `agent:read`；`PUT /agents/{id}` → `agent:update`；`DELETE /agents/{id}` → `agent:delete`；`POST /agents/{id}/start`、`/stop`、`/publish`、`/rollback` → `agent:publish`
- 版本控制沿用 V1 关键模式：Agent 用语义化版本字符串（`v1.0`）；发布创建 `AgentVersion` 快照
- 智能助手：独立功能，后续版本实现（PRD §1.3 非目标）——本计划书**不含**对话/会话执行链路设计

## 现状与差距

| 项 | 现状（代码事实） | PRD 要求 | 差距 |
|---|---|---|---|
| 业务实现 | `src/modules/agent/` 五件套已实现：CRUD、start/stop、publish、versions、rollback 共 10 个端点 | V1 基线保持 | 无差距 |
| 权限挂载 | 10 个端点均无 `require_permission`（全库 72 端点缺口的一部分，计数基准见 `rbac-plan.md` 挂载总表） | `agent:*` 5 码 | 挂依赖，见 `rbac-plan.md` 挂载总表 agent 行 |
| 数据库文档 | 无 ER/类图文档 | 本计划书要求补 | 见 §数据库设计 |
| 前端页面 | agent 页面 V1 已对接真实 API（`app/src/pages/agent/*`，snake_case 字段） | 按钮按权限显隐 | 见 `frontend-permission-plan.md` 按钮对照表 |

**范围说明（写给审查者）**：本计划书对 Agent 模块的交付 = RBAC 对齐（挂载 + 显隐）+ 设计文档补齐，**不含**智能助手运行时（Agent 对话执行、流式响应、会话管理），那部分待 PRD 的"后续版本"立项后另出计划书。

## 架构设计（本模块改动面）

Agent 模块改动收敛为：

| 位置 | 内容 |
|---|---|
| `src/modules/agent/api.py` | 10 个端点按"全局约束"映射追加 `Depends(get_current_user)` + `Depends(require_permission("<agent 码>"))`（依赖 auth-plan / rbac-plan 交付物） |
| `app/src/pages/agent/List.tsx` / `Detail.tsx` | 操作按钮按权限码条件渲染：新增（`agent:create`）、编辑（`agent:update`）、删除（`agent:delete`）、启动/停止/发布/回滚（`agent:publish`）；列表页"新增 Agent"按钮同码 |
| 其余（service/repository/model） | **不动** |

依赖顺序：auth-plan → rbac-plan Task 1-2 → 本计划 Task 1 → frontend-permission-plan Task 4。

## UI 设计（页面设计）

无布局/视觉变更，仅可见性。静态原型基准：`docs/ui/v2_agents.html`（Agent 列表页形态：搜索/筛选/分页表格 + 行操作列；`v2_agents.html` 中"创建/编辑/删除/启动/停止/发布/回滚"按钮为全权限视角）。

权限视角验收形态（U 仅持 `agent:read`）：

```
Agent 列表页（U 视角）
搜索框 [____]  筛选[状态▼]        (+ 新增Agent：隐藏)
┌────────────────────────────────────────────┐
│ 名称        类型    状态     版本   操作    │
│ 客服助手    对话    active  v1.2   (空——编辑/删除/启停/发布/回滚全隐藏) │
└────────────────────────────────────────────┘
详情/版本页：可看（agent:read）；发布/回滚按钮隐藏（无 agent:publish）
```

## 数据库设计

Agent 域表：`agents`、`agent_versions`（V1 已建，本计划书只补文档、不改结构）。

**概念模型（类图）：**

```mermaid
classDiagram
    class Agent {
        +BigInteger id
        +str name
        +str description
        +str type "conversation/tool/analysis/creative/workflow"
        +str status "active/inactive/error/draft"
        +int model_id FK
        +json config "AgentConfig: model参数/系统提示词/rag/tools/advanced"
        +float success_rate
        +int call_count_7d
        +str version "语义化版本 v1.0"
        +versions 一对多
    }
    class AgentVersion {
        +BigInteger id
        +int agent_id FK
        +str version
        +json config_snapshot "发布时快照"
        +str changelog
        +bool is_current
    }
    class LLMModel {
        +BigInteger id
        +str model_id
        +int provider_id FK
    }
    BaseModel <|-- Agent
    BaseModel <|-- AgentVersion
    LLMModel "1" -- "*" Agent : "model_id 外键"
    Agent "1" -- "*" AgentVersion : "发布产生快照, 同一 agent 的 is_current 互斥"
```

**物理模型（ER 图）：**

```mermaid
erDiagram
    agents {
        BIGINT id PK "自增, BaseModel"
        VARCHAR(100) name
        VARCHAR(500) description
        VARCHAR(20) type "enum 字符串"
        VARCHAR(20) status "enum 字符串"
        BIGINT model_id FK "→ models.id"
        JSON config "SQLite 存 TEXT, MySQL 存 JSON"
        DECIMAL success_rate "nullable"
        INT call_count_7d "default 0"
        VARCHAR(20) version
        DATETIME created_at
        DATETIME updated_at
    }
    agent_versions {
        BIGINT id PK "自增, BaseModel"
        BIGINT agent_id FK "ondelete CASCADE"
        VARCHAR(20) version
        JSON config_snapshot
        VARCHAR(500) changelog
        BOOLEAN is_current "同 agent 唯一"
        DATETIME created_at
        DATETIME updated_at
    }
    agents ||--o{ agent_versions : "1:N (agent_id)"
```

> 注：字段清单为文档化描述，实现以 `src/modules/agent/model.py` 实际 ORM 定义为准（本计划书不改表）；若两者出入，以代码为准并回填本文档。

## 任务清单（无代码，仅步骤与验收）

### Task 1: Agent 端点权限挂载（api.py）

- 10 端点按"全局约束"映射挂 `Depends(get_current_user)` + `Depends(require_permission(...))`；挂载后 `GET /agents` 无 token → 401、无 `agent:read` → 403 各抽测一遍
- **验证（PRD 验收 #2/#3）：** 仅 `agent:read` 的 U：`GET /agents`、`GET /agents/{id}`、`GET /agents/{id}/versions` 通过；`POST /agents`、`PUT /agents/{id}`、`DELETE /agents/{id}`、start/stop/publish/rollback 全部 403；admin（超管）全通过

### Task 2: 前端 Agent 页面按钮显隐

- 按 §UI 设计对照改造 `List.tsx`/`Detail.tsx`（按钮码见上表）；改造范围仅限条件渲染，不动表格/筛选/分页逻辑
- **验证（PRD 验收 #6）：** U 视角列表页无新增/编辑/删除/启停/发布/回滚按钮，行操作列为空但可进详情；admin 视角全显与 V1 一致

### Task 3: 版本快照回归

- admin 视角执行一次 publish → 确认 `agent_versions` 生成新快照且 `is_current` 唯一；rollback 到旧版本后 `agents.version` 与 config 恢复
- **验证（V1 基线不回归）：** 版本列表、回滚行为与改造前一致

### Task 4: 提交与推送

- commit 消息由需求方指定；推送 `github` 远程；被 auto mode 拦截时交由用户手动执行

## Review Focus（审查重点）

1. **挂载错码**：agent 模块 4 个 POST 子操作（start/stop/publish/rollback）全部归 `agent:publish` 而非 `agent:update`——PRD §6 与 rbac-plan 总表口径一致，审查时重点核对实现没写成 update
2. **is_current 互斥**：publish/rollback 若并发或连点，同一 agent 不得出现两个 `is_current=true` 版本（V1 已有逻辑，挂载改造不得破坏）
3. **按钮显隐码错配**：Agent 列表"新增"按钮用 `agent:create`，与详情页"编辑"用 `agent:update` 区分；易被统一写成 `agent:update`
4. **范围越界**：任何任务若开始设计"Agent 对话/智能助手运行时"（会话流、工具调用链路）即越出本期范围，应停止并另立项
5. **文档与代码漂移**：ER 图字段以 `src/modules/agent/model.py` 为准，审查时比对一次，防止文档写死后代码演进造成误导
