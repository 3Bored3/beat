# 辰光Agent平台 — 项目说明书与全量需求文档 V3（PRD）

> 本文档整合自 `docs/PROJECT_SPEC.md`（V1 项目说明书）与 `docs/prd/PROJECT_SPEC_V2.md`（V2 RBAC 增量 PRD，已评审通过）。目的是帮助开发者快速理解项目全貌，同时作为 V2 版本 RBAC（基于角色的访问控制）认证与授权需求的全量需求依据。
>
> - V1 已描述且未被 V2 变更的内容原样保留（第一～九章）；
> - V2 的 RBAC 需求以**第十章**完整收录（FR 编号与 V2 原文一致），相关章节处加"V2 增量/变更/扩展"标注（3.1、3.2、3.5、3.6、4.2、4.3、4.5、4.6、4.7、5.1、6.1、九、十二）；
> - 智能助手为预留功能，见**第十一章**占位说明；
> - V3 整合时对 V2 原文带入的个别表述不一致与口径缺失做了修订（operator 角色描述、"全量权限码"口径、端点映射缺口等），逐条见十四章"V3 编辑修正"清单；
> - 各章交叉引用按 V3 新编号（§10.x 指 RBAC 章节内的子节）。

---

## 一、项目概述

辰光Agent平台是一个**企业级AI Agent管理平台**，提供Agent全生命周期管理、知识库(RAG)管理、Prompt工程、模型管理、工具编排、对话日志分析等能力。

项目采用**前后端分离**架构：
- **后端**：Python 3.13 + FastAPI（异步），位于根目录 `src/`
- **前端**：React 19 + TypeScript + Vite，位于 `app/` 目录
- **数据库**：MySQL（通过 SQLAlchemy 异步 ORM）
- **缓存**：Redis（验证码存储等）
- **数据库迁移**：Alembic

### 当前开发状态

> V1 时刻（约 2026-03）的状态切片，按决策原样保留，不代表 V3 撰写时（2026-12）的最新状态。其中"RBAC 模块已实现"指数据维护侧（三张表的 ORM/CRUD 与 JWT 登录）；"业务模块待实现"为 V1 时刻的规划状态——当前代码库中 agent/model/provider/prompt/knowledge/tool 后端模块已完成实现（全库共 76 个端点，口径见 §10.6 端点数量口径），仅 conversation/analytics 尚未落地。V2 RBAC 需求（第十章）落地的是**授权拦截**（接口级权限校验）与**认证全覆盖**，其目标态验收标准见 §10.10。

| 层 | 状态 |
|---|---|
| 后端 — RBAC模块（用户/角色/权限/认证/验证码） | ✅ 已实现 |
| 后端 — Agent/模型/Prompt/知识库/工具等业务模块 | ❌ 待实现 |
| 前端 — 全部页面UI + Mock数据 | ✅ 已实现 |
| 前端 — 对接真实后端API | ❌ 待实现（已预留API层） |

---

## 二、目录结构

```
chenguang-agent-platform/
├── .env / .env.example          # 后端环境变量
├── alembic.ini                  # Alembic配置
├── alembic/                     # 数据库迁移脚本
│   ├── env.py                   # 迁移环境（异步引擎）
│   └── versions/                # 迁移版本文件
├── requirements.txt             # Python依赖
├── src/                         # ===== 后端源码 =====
│   ├── main.py                  # FastAPI入口，注册路由/中间件/异常处理
│   ├── core/                    # 核心基础设施
│   │   ├── config.py            # 配置管理（pydantic-settings）
│   │   ├── base_model.py        # ORM基类（id + created_at + updated_at）
│   │   ├── base_repository.py   # 通用Repository（CRUD + 分页搜索）
│   │   ├── base_schema.py       # 通用响应Schema（ResponseSchema + PageResult）
│   │   ├── deps.py              # FastAPI依赖注入（get_current_user, PageParams）
│   │   ├── exceptions.py        # 业务异常 + 全局异常处理器
│   │   └── logger.py            # Loguru日志配置
│   ├── infra/                   # 基础设施
│   │   ├── database.py          # SQLAlchemy异步引擎 + 会话工厂
│   │   └── redis_cache.py       # Redis异步客户端
│   ├── middlewares/
│   │   └── logging.py           # 请求日志中间件
│   ├── modules/                 # ===== 业务模块 =====
│   │   ├── auth/                # 认证模块
│   │   ├── captcha/             # 验证码模块
│   │   ├── user/                # 用户模块
│   │   ├── role/                # 角色模块
│   │   └── permission/          # 权限模块
│   └── utils/
│       ├── jwt_utils.py         # JWT编解码
│       └── password_utils.py    # bcrypt密码加密
├── app/                         # ===== 前端源码 =====
│   ├── .env                     # 前端环境变量（VITE_USE_MOCK=true）
│   ├── package.json             # 前端依赖
│   ├── src/
│   │   ├── main.tsx             # 入口
│   │   ├── App.tsx              # 路由定义
│   │   ├── layouts/
│   │   │   └── DashboardLayout.tsx  # 主布局（侧边栏+面包屑+内容区）
│   │   ├── pages/               # 页面组件（按模块分目录）
│   │   ├── components/ui/       # Shadcn UI组件
│   │   ├── services/            # 数据服务层（核心抽象）
│   │   └── hooks/               # 自定义Hooks
│   └── docs/                    # 前端设计文档（各模块详细设计）
└── README.md
```

---

## 三、后端架构详解

### 3.1 启动入口 (`src/main.py`)

```python
# 启动命令
uvicorn src.main:app --port 8080 --reload
```

`create_app()` 函数中：
1. 创建 FastAPI 实例
2. 注册 `LoggingMiddleware`（请求耗时日志）
3. 注册全局异常处理器（`BizException` → 200 + 错误码，`Exception` → 500）
4. 注册路由（所有模块统一 `/api/v1` 前缀）
5. `lifespan` 上下文管理器负责启动/关闭时的资源管理

> **V2 变更**：全局异常处理器需支持 `HTTPException(401/403)` 的认证/授权失败语义，响应体保持 `{"code":..., "message":...}` 结构，详见第十章 §10.3 / §10.4（FR-A4 / FR-R2）。

### 3.2 已注册的API路由

| 前缀 | 模块 | 关键接口 |
|------|------|---------|
| `/api/v1/auth` | 认证 | `POST /login` |
| `/api/v1/captcha` | 验证码 | `GET /`（获取）、`POST /`（验证） |
| `/api/v1/users` | 用户 | CRUD、`GET /me`、`GET /search`、`PUT /{id}/roles` |
| `/api/v1/roles` | 角色 | CRUD、`GET /search`、`PUT /{id}/permissions` |
| `/api/v1/permissions` | 权限 | CRUD、`GET /search` |

> 业务模块（agent、model、provider、prompt、knowledge、tool）路由随模块落地注册，其端点 ↔ 权限码映射见 §10.8（端点 ↔ 权限码映射）。

### 3.3 分层架构（每个模块统一结构）

```
modules/<module_name>/
├── api.py          # 路由层：接收请求 → 调用Service → 封装ResponseSchema返回
├── service.py      # 业务层：业务逻辑 + 校验 → 调用Repository
├── repository.py   # 数据层：继承BaseRepository，提供特定查询方法
├── model.py        # ORM模型：继承BaseModel（自带id/created_at/updated_at）
└── schema.py       # Pydantic模型：请求体(Create/Update) + 响应体(Read)
```

**依赖注入链**：
```
API层 ← Depends(get_xxx_service)
  └── Service ← __init__(db: AsyncSession)
        └── Repository ← __init__(Model, db)
              └── BaseRepository（通用CRUD + 分页搜索）
```

### 3.4 核心基类

**BaseModel** (`src/core/base_model.py`)：
- 所有ORM模型继承此类
- 自带字段：`id`(BigInteger, 自增主键)、`created_at`、`updated_at`（数据库自动维护）

**BaseRepository** (`src/core/base_repository.py`)：
- 泛型类 `BaseRepository[T]`，T 必须是 BaseModel 子类
- 提供：`get_by_id`、`get_all`、`create`、`update`、`delete`、`delete_by_id`
- 核心方法 `get_page(offset, limit, keyword, search_fields)` → 通用分页 + 模糊搜索

**ResponseSchema** (`src/core/base_schema.py`)：
```python
class ResponseSchema(BaseModel, Generic[T]):
    code: int = 200
    message: str = "success"
    data: Optional[T] = None

class PageResult(BaseModel, Generic[T]):
    items: list[T] = []
    total: int = 0
    page: int = 1
    page_size: int = 20
```

### 3.5 认证机制

1. **登录流程**：`POST /api/v1/auth/login`
   - 前端提交 `{username, password, captcha_key, captcha_code}`
   - 后端先验证验证码（Redis存储，5分钟过期）
   - 再校验用户名/密码（bcrypt）
   - 成功返回 JWT token（30分钟有效期，HS256算法）

2. **接口鉴权**：通过 `Depends(get_current_user)` 注入
   - 从 `Authorization: Bearer <token>` 提取token
   - 解码JWT获取 `user_id`
   - 查询数据库返回完整 User 对象（含角色信息，lazy="selectin"立即加载）

3. **验证码**：`GET /api/v1/captcha`
   - 生成4位随机字符 + UUID key
   - 存入Redis（`captcha:{uuid}` → code，5分钟过期）
   - 返回 base64 图片 + key

> **V2 扩展**：本章描述的是 V1 时刻的认证实现。V2 将认证扩展为**全局强制**（所有业务接口 401 语义），并叠加**接口级授权**（`require_permission` 依赖、403 语义、`GET /users/me` 响应扩展），完整需求见**第十章**（§10.3 认证 FR-A1~FR-A5、§10.4 授权 FR-R1~FR-R5、§10.5 前端权限感知 FR-F1~FR-F5）。

### 3.6 数据库模型关系

```
Users ──M:N──> Roles ──M:N──> Permissions
       (user_roles)     (role_permissions)
```

- `user_roles`：用户-角色关联表（复合主键 user_id + role_id）
- `role_permissions`：角色-权限关联表（复合主键 role_id + permission_id）
- 关联关系使用 `lazy="selectin"` 立即加载

> **V2 变更**：`permissions` 表从"仅管理页面维护"升级为"请求级校验依据"（权限码字典与种子数据见 §10.7、§10.9）。

### 3.7 配置管理

通过 `.env` 文件 + `pydantic-settings` 管理：

```env
APP_NAME=辰光Agent
APP_ENV=dev
APP_DEBUG=true
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=123456
DB_NAME=chenguang
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=123456
REDIS_DB=0
LOG_LEVEL=DEBUG
LOG_DIR=logs
```

数据库连接串自动拼接：`mysql+asyncmy://{user}:{password}@{host}:{port}/{db}?charset=utf8mb4`

### 3.8 数据库迁移（Alembic）

```bash
# 生成迁移脚本
alembic revision --autogenerate -m "描述本次变更"
# 执行迁移
alembic upgrade head
# 回滚
alembic downgrade -1
```

`alembic/env.py` 已配置异步引擎，从 `.env` 读取数据库URL。

---

## 四、前端架构详解

### 4.1 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| 框架 | React + TypeScript | React 19, TS 5.9 |
| 构建 | Vite | 7.x |
| 路由 | React Router | v7 |
| UI组件库 | Shadcn UI (Radix UI) | 最新 |
| 样式 | Tailwind CSS | v4 |
| 图标 | Lucide React | 最新 |
| 状态管理 | React useState（无全局状态库） | - |
| HTTP客户端 | 原生 fetch 封装 | - |

### 4.2 启动方式

```bash
cd app
npm install
npm run dev          # Mock模式（默认）

# 连接真实后端
VITE_USE_MOCK=false VITE_API_BASE=http://localhost:8080/api npm run dev
```

> **V3 补注（API_BASE 前缀）**：后端全部路由挂载在 `/api/v1` 前缀下。真实 API 模式下 `VITE_API_BASE` 需带 `/v1` 后缀（当前 `app/.env.local` 配置为 `http://localhost:8080/api/v1`，`VITE_USE_MOCK=false`）；上例与代码默认值（`http://localhost:8080/api`）为 V1 时期写法，实际以 `.env.local` 为准。

> **V2 说明**：前端权限相关验收（菜单/按钮显隐、403 提示）以真实 API 模式（`VITE_USE_MOCK=false`）为准，Mock 模式下无真实 403。见 §10.5（FR-F1~FR-F4）与 §10.11 风险与约束。

### 4.3 路由结构 (`App.tsx`)

```
/login                          → Login（独立页面，无侧边栏）
/                               → DashboardLayout 包裹
  ├── /                         → Dashboard（工作台）
  ├── /profile                  → Profile（个人信息）
  ├── /settings                 → Settings（个人设置）
  ├── /agents                   → AgentList
  ├── /agents/create            → AgentCreate
  ├── /agents/:id               → AgentDetail
  ├── /agents/:id/edit          → AgentCreate（复用）
  ├── /agents/:id/test          → AgentTest
  ├── /agents/:id/versions      → AgentVersions
  ├── /agents/:id/monitor       → AgentMonitor
  ├── /models                   → ModelList
  ├── /models/providers         → ModelProviders
  ├── /prompts                  → PromptList
  ├── /prompts/create           → PromptCreate
  ├── /prompts/:id              → PromptCreate（复用）
  ├── /prompts/:id/versions     → PromptVersions
  ├── /knowledge                → KnowledgeList
  ├── /knowledge/create         → KnowledgeCreate
  ├── /knowledge/:id            → KnowledgeDetail
  ├── /knowledge/:id/documents  → KnowledgeDocuments
  ├── /knowledge/:id/segments   → KnowledgeSegments
  ├── /knowledge/:id/test       → KnowledgeTest
  ├── /tools                    → ToolList
  ├── /tools/create             → ToolCreate
  ├── /tools/:id                → ToolDetail
  ├── /conversations            → ConversationList
  ├── /conversations/:id        → ConversationDetail
  ├── /analytics                → AnalyticsUsage
  ├── /analytics/costs          → AnalyticsCosts
  ├── /analytics/evaluation     → AnalyticsEvaluation
  ├── /system/users             → SystemUsers
  ├── /system/roles             → SystemRoles
  ├── /system/permissions       → SystemPermissions
  ├── /system/api-keys          → SystemApiKeys
  ├── /system/audit             → SystemAudit
  ├── /system/alerts            → SystemAlerts
  └── /system/settings          → SystemSettings
```

> **V2 说明**：路由级守卫（`AuthGuard`）只管登录态，不额外做权限级路由守卫；手输 URL 访问无权限页面时，页面接口 403 提示（§10.5 FR-F5）。

### 4.4 数据服务层（核心设计）

这是前端最重要的架构设计——**Mock/API无缝切换**。

```
app/src/services/
├── config.ts              # USE_MOCK 开关 + API_BASE
├── agent.ts               # 对外暴露：export const agentService = USE_MOCK ? mock : api
├── model.ts               # 同上模式
├── prompt.ts
├── knowledge.ts
├── tool.ts
├── conversation.ts
├── analytics.ts
├── dashboard.ts
├── system.ts
├── types/                 # TypeScript类型定义（所有接口的数据结构）
│   ├── common.ts          # ApiResponse, PaginatedResponse, PaginationParams
│   ├── agent.ts           # Agent, AgentConfig, AgentVersion, AgentStats
│   ├── model.ts           # Model, ModelProvider, ModelCapability
│   ├── prompt.ts          # Prompt, PromptVariable, PromptVersion
│   ├── knowledge.ts       # KnowledgeBase, Document, Segment, RetrievalResult
│   ├── tool.ts            # Tool, ToolDetail, HttpApiConfig, FunctionDefinition
│   ├── conversation.ts    # Conversation, ConversationTurn, TurnTrace
│   ├── analytics.ts       # AnalyticsOverview, DailyStats, CostAnalysis, Evaluation
│   ├── dashboard.ts       # DashboardStats, TrendData, AgentRanking, Alert
│   └── system.ts          # User, Role, Permission, ApiKey, AuditLog, AlertRule
├── mock/                  # Mock实现（带模拟延迟，内存数据操作）
│   ├── agent.ts
│   ├── model.ts
│   ├── ...
│   └── data/              # Mock静态数据（中文内容，15-20条/列表）
└── api/                   # 真实API实现（调用apiClient）
    ├── client.ts          # fetch封装（GET/POST/PUT/DELETE，自动解析data字段）
    ├── agent.ts
    ├── model.ts
    └── ...
```

**切换原理**：
```typescript
// services/config.ts
export const USE_MOCK = import.meta.env.VITE_USE_MOCK !== 'false'
export const API_BASE = import.meta.env.VITE_API_BASE || 'http://localhost:8080/api'

// services/agent.ts（每个模块都是这个模式）
import { USE_MOCK } from './config'
import { mockAgentService } from './mock/agent'
import { apiAgentService } from './api/agent'
export const agentService = USE_MOCK ? mockAgentService : apiAgentService
```

**页面调用方式**（所有页面统一）：
```typescript
import { agentService } from '@/services/agent'
const data = await agentService.getAgentList({ page: 1, pageSize: 20 })
```

### 4.5 API客户端 (`services/api/client.ts`)

基于原生 `fetch` 封装的 `ApiClient` 类：
- 支持 `get`、`post`、`put`、`delete` 方法
- GET 请求自动拼接 query params
- 自动解析响应中的 `data` 字段
- 统一 `Content-Type: application/json`
- **自动注入 `Authorization: Bearer <token>`**（从 `localStorage` 读取）
- **401 自动跳转 `/login`**（token 过期处理）
- 业务错误码（`code !== 200`）自动抛出 `Error`

Token 管理通过 `tokenStorage` 工具统一操作：
```typescript
import { tokenStorage } from '@/services/api/client'
tokenStorage.set(token)   // 登录后存储
tokenStorage.get()        // 读取
tokenStorage.remove()     // 退出时清除
```

> **V2 变更**：
> - **401 分支修正**：现状 `get_current_user` 抛 `BizException(code=401)`，经全局异常处理器后 HTTP 恒为 200，前端 `res.status === 401` 分支是死代码。V2 将认证/授权失败改为抛 `HTTPException(401/403)`（响应体保持 `{"code":..., "message":...}` 结构），前端 401 分支才真正生效（§10.3 FR-A4）。
> - **403 处理**：`apiClient` 收到 403 时统一提示"无权限执行该操作"，不跳转登录页（§10.5 FR-F4）。
> - **权限码获取**：登录成功后（真实 API 模式）调用 `GET /users/me`，把权限码列表（新响应中的 `permissions` 字段）存入应用内单一状态（模块级单例即可）；Mock 模式下返回全量权限码（§10.5 FR-F1）。

### 4.5.1 认证服务 (`services/auth.ts`)

新增认证服务，统一管理登录/登出/验证码：

```typescript
import { authService } from '@/services/auth'

// 获取验证码（返回 { key, image } ）
const captcha = await authService.getCaptcha()

// 登录（成功后自动存储 token）
await authService.login({ username, password, captcha_key, captcha_code })

// 退出（清除 token）
authService.logout()

// 检查是否已登录
authService.isLoggedIn()
```

Mock 模式下：验证码前端自生成（4位随机字符），登录不校验密码强度，直接生成 mock token。

### 4.6 主布局 (`layouts/DashboardLayout.tsx`)

- 左侧固定侧边栏：导航菜单（工作台/Agent管理/模型管理/...）+ 系统管理子菜单
- 顶部面包屑导航（根据路由自动生成）
- 右上角用户头像下拉菜单（个人信息/设置/退出）
- 内容区通过 `<Outlet />` 渲染子路由

> **V2 扩展**：侧边栏菜单项与操作按钮按权限码显隐，显示条件见 §10.8 "前端菜单 ↔ 权限对照"表。

### 4.7 页面组件结构

每个模块的页面文件位于 `app/src/pages/<module>/`，通过 `index.ts` 统一导出：

```typescript
// pages/agent/index.ts
export { default as AgentList } from './List'
export { default as AgentCreate } from './Create'
export { default as AgentDetail } from './Detail'
// ...
```

页面组件的通用模式：
1. `useState` 管理本地状态
2. `useEffect` 中调用 service 加载数据
3. 使用 Shadcn UI 组件（Card, Table, Badge, Button 等）构建UI
4. 列表页支持搜索、筛选、分页
5. 详情页支持编辑、删除确认对话框

> **V2 扩展**：列表/详情页操作按钮按权限码控制显隐（如 新增 `:create`、编辑 `:update`、删除 `:delete`、发布/启停等），无权限则不渲染按钮，403 是兜底而非交互（§10.5 FR-F3）。

---

## 五、数据模型速查

### 5.1 后端ORM模型（已实现）

| 表名 | 模型类 | 关键字段 |
|------|--------|---------|
| `users` | `User` | username, email, hashed_password, is_active, is_superuser, last_login, roles(M:N) |
| `roles` | `Role` | code, name, description, permissions(M:N) |
| `permissions` | `Permission` | code, name, description |
| `user_roles` | 关联表 | user_id, role_id（复合主键） |
| `role_permissions` | 关联表 | role_id, permission_id（复合主键） |

> **V2 说明**：`users.is_superuser = true` 的超级管理员拥有全部权限，授权检查直接放行，不受角色分配影响；内置角色 admin/operator/viewer 的权限绑定见 §10.9（数据与种子数据）。

### 5.2 前端类型定义（完整，对应未来后端模型）

**Agent** (`types/agent.ts`)：
- `Agent`：id, name, description, type(conversation/tool/analysis/creative/workflow), status(active/inactive/error/draft), modelId, config(AgentConfig), successRate, callCount7d, version, ...
- `AgentConfig`：model(模型参数), prompt(系统提示词), rag(知识库检索配置), tools(工具列表), advanced(欢迎语/建议问题/超时)
- `AgentVersion`：版本管理，含 changelog, isCurrent

**Model** (`types/model.ts`)：
- `Model`：id, name, modelId, providerId, capabilities[], contextLength, status, inputPrice, outputPrice, callCount7d, isDefault
- `ModelProvider`：id, name, type(openai/anthropic/aliyun/azure/local/custom), status, endpoint, modelCount

**Prompt** (`types/prompt.ts`)：
- `Prompt`：id, name, description, category, tags[], content, variables(PromptVariable[]), version, status(draft/published), usageCount
- `PromptVariable`：name, type(string/number/boolean/text), description, defaultValue, required

**KnowledgeBase** (`types/knowledge.ts`)：
- `KnowledgeBase`：id, name, description, status(ready/indexing/error/empty), documentCount, segmentCount, vectorCount, storageSize, embeddingModel
- `Document`：id, fileName, fileType(pdf/docx/md/txt/html/csv), status(pending/processing/completed/failed), segmentCount, wordCount
- `Segment`：id, content, wordCount, tokenCount, keywords[], hitCount

**Tool** (`types/tool.ts`)：
- `Tool`：id, name, description, type(builtin/http_api/custom_function), status, callCount7d, successRate, avgLatency
- `ToolDetail`：extends Tool + config(HttpApiConfig | CustomFunctionConfig) + functionDefinition

**Conversation** (`types/conversation.ts`)：
- `Conversation`：id, agentId, agentName, turnCount, totalTokens, totalCost, satisfaction
- `ConversationTurn`：role(user/assistant), content, trace(TurnTrace)
- `TurnTrace`：steps[](receive/retrieval/tool_call/prompt_build/llm_call/response), inputTokens, outputTokens

**System** (`types/system.ts`)：
- `User`：id, username, name, email, roleId, roleName, status（⚠️ 这是 V1 Mock 时代类型，角色为单值；后端实际为 M:N 多角色，真实 API 模式下以 §10.3 FR-A5 的 `roles` 列表与 `UserWithRolesRead` 为准）
- `Role`：id, name, description, permissions[], userCount, isSystem
- `ApiKey`：id, name, key, permissions, status, rateLimit, callCount
- `AuditLog`：id, userId, action, module, targetId, detail, ipAddress
- `AlertRule`：id, name, condition(metric/operator/threshold/duration), status
- `SystemSettings`：systemName, defaultModel, defaultTemperature, smtpServer, ...

---

## 六、开发约定与规范

### 6.1 后端开发规范

**新增业务模块的标准步骤**：
1. 在 `src/modules/` 下创建模块目录
2. 创建 `model.py`（继承 `BaseModel`）
3. 创建 `schema.py`（Pydantic: XxxCreate, XxxUpdate, XxxRead）
4. 创建 `repository.py`（继承 `BaseRepository[Model]`，定义 `SEARCH_FIELDS`）
5. 创建 `service.py`（注入 Repository，实现业务逻辑）
6. 创建 `api.py`（定义路由，通过 `Depends` 注入 Service）
7. 在 `src/main.py` 中注册路由：`app.include_router(router, prefix="/api/v1")`
8. 在 `alembic/env.py` 中导入新模型
9. 执行 `alembic revision --autogenerate -m "xxx"` + `alembic upgrade head`

**API响应格式**（统一）：
```json
{
  "code": 200,
  "message": "success",
  "data": { ... }
}
```

**分页响应**：
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "items": [...],
    "total": 100,
    "page": 1,
    "page_size": 20
  }
}
```

**业务异常**：
```python
raise BizException(code=10001, message="验证码不存在或已过期")
# 返回 HTTP 200，body: {"code": 10001, "message": "...", "data": null}
```

> **V2 例外**：认证失败（401）与授权失败（403）**不使用** `BizException`（避免被全局处理器压成 HTTP 200），改为抛出 `HTTPException(status_code=401/403)`，响应体保持 `{"code":..., "message":...}` 结构；其余业务异常维持 `BizException` → HTTP 200 的既有约定不变（§10.3 FR-A4 / §10.4 FR-R2）。

### 6.2 前端开发规范

**新增页面的标准步骤**：
1. 在 `app/src/pages/<module>/` 下创建页面组件
2. 在 `index.ts` 中导出
3. 在 `App.tsx` 中添加路由
4. 在 `DashboardLayout.tsx` 中添加导航菜单项（如需要）

**新增服务接口的标准步骤**：
1. 在 `services/types/<module>.ts` 中定义类型
2. 在 `services/mock/<module>.ts` 中实现Mock版本
3. 在 `services/api/<module>.ts` 中实现API版本
4. 在 `services/<module>.ts` 中做 Mock/API 切换导出

**文件命名**：
- 页面组件：PascalCase（`AgentList.tsx`）
- 服务文件：camelCase（`agent.ts`）
- 类型文件：camelCase（`agent.ts`）

**路径别名**：`@/` 映射到 `app/src/`

---

## 七、环境搭建

### 后端

```bash
# 1. 创建Python环境
conda create -n chenguang python=3.13
conda activate chenguang

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env，填入MySQL和Redis连接信息

# 4. 执行数据库迁移
alembic upgrade head

# 5. 启动
uvicorn src.main:app --port 8080 --reload
```

### 前端

```bash
cd app
npm install
npm run dev    # 默认Mock模式，访问 http://localhost:5173
```

### 健康检查

- 后端：`GET http://localhost:8080/health`（公开端点，无需登录）
- 前端：浏览器访问 `http://localhost:5173`

---

## 八、关键依赖清单

### 后端 (Python)

| 包 | 用途 |
|---|---|
| fastapi | Web框架 |
| uvicorn | ASGI服务器 |
| sqlalchemy | 异步ORM |
| asyncmy | MySQL异步驱动 |
| alembic | 数据库迁移 |
| pydantic / pydantic-settings | 数据校验 / 配置管理 |
| redis | 异步Redis客户端 |
| PyJWT | JWT编解码 |
| bcrypt | 密码加密 |
| captcha + pillow | 图片验证码生成 |
| loguru | 日志 |

### 前端 (Node.js)

| 包 | 用途 |
|---|---|
| react / react-dom | UI框架 |
| react-router-dom | 路由 |
| radix-ui | 无样式UI原语（Shadcn底层） |
| tailwindcss | 原子CSS |
| lucide-react | 图标库 |
| class-variance-authority + clsx + tailwind-merge | 样式工具 |
| vite | 构建工具 |
| typescript | 类型系统 |

---

## 九、待实现功能清单

### 后端待实现模块

以下模块前端UI和Mock数据已就绪，需要后端实现对应的 API → Service → Repository → Model：

1. **Agent管理**：Agent CRUD、版本管理、启动/停止、发布、测试、监控
2. **模型管理**：模型 CRUD、供应商管理、连接测试
3. **Prompt管理**：Prompt CRUD、版本管理、发布、测试
4. **知识库管理**：知识库 CRUD、文档上传/处理、分段管理、检索测试、重新索引
5. **工具管理**：工具注册/CRUD、测试、启用/禁用、调用日志
6. **对话日志**：对话列表/详情、标注、导出
7. **数据统计**：用量统计、费用分析、效果评估
8. **系统管理扩展**：API Key管理、审计日志、告警规则、系统配置

> **V2 追加**（见第十章）：
> 9. **RBAC 授权落地**：全局登录强制（401）、接口级权限校验（`require_permission` / 403）、`GET /users/me` 响应扩展、前端菜单/按钮权限显隐、`permissions` 种子数据与遗留清理（§10.3~§10.9）
> 10. **智能助手**：独立功能，后续版本实现（占位章节见第十一章），随模块落地再挂权限码

### 前端待完善

1. ~~**API客户端增强**：添加 Authorization header（JWT token注入）~~ ✅ 已完成
2. ~~**登录页对接**：调用真实 `/api/v1/auth/login`，存储token~~ ✅ 已完成
3. ~~**路由守卫**：未登录重定向到 `/login`~~ ✅ 已完成
4. ~~**错误处理**：统一处理 401（token过期）→ 跳转登录~~ ✅ 已完成（V2 修正 401/403 的 HTTP 状态语义，见 §10.3 FR-A4 / §10.5 FR-F4）
5. ~~**用户管理页对接**：`/system/users` 对接真实后端 CRUD + 分配角色 + 分页~~ ✅ 已完成
6. ~~**角色管理页对接**：`/system/roles` 对接真实后端 CRUD + 分配权限 + 分页~~ ✅ 已完成
7. ~~**权限管理页**：`/system/permissions` 完整 CRUD + 分页 + 模块分类~~ ✅ 已完成
8. ~~**业务模块页面对接**：Agent/Prompt/Knowledge/Tool 的创建、详情、版本管理页面全部使用新 API 类型~~ ✅ 已完成
9. **表单校验**：集成 React Hook Form + Zod
10. **图表集成**：集成 Recharts 展示趋势图
11. **权限感知**（V2 新增）：登录后拉取 `GET /users/me` 权限码列表并本地保存；侧边栏菜单与操作按钮按权限码显隐；403 统一提示（§10.5 FR-F1~FR-F5）

---

## 十、RBAC 需求（V2 增量，已评审通过）

> 本章完整收录 `docs/prd/PROJECT_SPEC_V2.md`（V2.0，2026-12-17 评审通过，含一轮独立审查 + 需求方复审）的 RBAC 认证与授权需求。V1 中已描述且未变更的内容不再重复，本章为对 V1 规格的功能增量。V2 文末附录"与 V1 规格（PROJECT_SPEC.md）的对应关系"表未单独收录，其实质内容已由本文档各章的"V2 增量/扩展"标注与十四章"整合说明"表覆盖。

### 10.1 背景与目标

**现状**：V1 已完成用户/角色/权限三张表的 ORM 与 CRUD 接口（`src/modules/user`、`role`、`permission`）、JWT 登录认证（`src/modules/auth`、`captcha`）、前端登录页与路由守卫。但存在两个缺口：

1. **认证未全覆盖**：`get_current_user` 依赖在 V1 时刻仅挂在用户、知识库两个模块上，Agent、模型、Prompt、工具、供应商等其余业务接口未登录即可调用（V1 时刻"知识库模块"指其后端实现；各模块端点的当前鉴权覆盖以 §10.8 映射表逐端点核对为准）。
2. **授权未落地**：角色-权限分配接口（`PUT /roles/{id}/permissions`）已存在，但没有任何接口检查当前用户是否拥有某权限码，"授权"只是数据维护，无实际拦截。

**本期目标**：
- **认证（Authentication）**：所有业务接口强制登录校验，未登录/登录失效统一返回 401。
- **授权（Authorization）**：接口级权限控制——每个业务端点绑定一个权限码（如 `agent:delete`），无权限返回 403；超管账号豁免检查。
- **前端权限感知**：登录态下拉取当前用户权限码列表，侧边栏菜单与操作按钮按权限显隐；后端 403 是最终防线。

**非目标（本期不做）**：

| 项 | 说明 |
|----|------|
| 智能助手 | 独立功能，后续版本实现（占位章节见第十一章） |
| Refresh Token / 长期会话 | JWT 保持 30 分钟有效期，过期重新登录 |
| 数据行级权限 | 只做"能否操作"（功能级），不做"能看哪些数据"（数据级） |
| API Key 管理、审计日志、告警规则、系统配置 | V1 待实现清单（第九章）中的系统扩展，与 RBAC 解耦 |
| 多因子认证（MFA） | 不做 |
| 权限变更的实时推送 | 权限以每次请求查库结果为准，改完下一次请求即生效，无需推送 |

### 10.2 术语与角色模型

RBAC 模型沿用 V1 数据模型（见 3.6）：

```
User ──M:N── Role ──M:N── Permission
        (user_roles)    (role_permissions)
```

- **权限码（Permission Code）**：格式 `<模块>:<操作>`，如 `agent:delete`、`system:role`。权限码是前后端共用的唯一标识。
- **超级管理员**：`users.is_superuser = true`。超管拥有全部权限，授权检查直接放行，不受角色分配影响。
- **内置角色**：`admin`（拥有全部权限码，is_superuser 用户不依赖该角色）、`operator`（六个业务模块 agent/model/provider/prompt/knowledge/tool 的全部权限码，共 26 个，**不含**任何 `system:*` 权限）、`viewer`（全部 `:read` 权限）。具体角色初始化见 §10.9（数据与种子数据）。

### 10.3 功能需求 — 认证

| 编号 | 需求 | 说明 |
|------|------|------|
| FR-A1 | 登录 | 保持 V1 流程：获取验证码 → 提交 `{username, password, captcha_key, captcha_code}` → 校验通过返回 JWT（30 分钟，HS256）。验证码存 Redis，5 分钟过期 |
| FR-A2 | 全局登录强制 | **所有** `/api/v1` 下的业务接口（user、role、permission、agent、model、provider、prompt、knowledge、tool）必须携带 `Authorization: Bearer <token>`。缺失/无效/过期 → **HTTP 401**。公开接口仅：`POST /auth/login`、`GET /captcha`、`POST /captcha`、`/health` |
| FR-A3 | 登出 | 前端清除本地 token（服务端无状态，不做 token 黑名单）。前端登出后回到 `/login` |
| FR-A4 | 401 处理 | 前端 `apiClient` 收到 **HTTP 状态 401** 时清除 token 并跳转 `/login`。⚠️ 现状 `get_current_user` 抛 `BizException(code=401)`，经全局异常处理器后 HTTP 恒为 200（`src/core/exceptions.py`），前端 401 分支（`client.ts` 判断 `res.status === 401`）实际是死代码。**本期必须修正**：认证失败（401）与授权失败（403）改为抛出 `HTTPException(status_code=401/403)`（响应体为 `{"code": 401/403, "message": "...", "data": null}`，code 与 HTTP 状态码一致），其余业务异常维持 `BizException` → HTTP 200 的既有约定不变 |
| FR-A5 | 当前用户信息 | `GET /api/v1/users/me`（已存在，现状仅返回 `UserRead`，**不含角色与权限**）响应替换为新 schema：用户信息 + **`roles`**（角色列表，`RoleRead` 结构，与 `PUT /users/{id}/roles` 响应中的角色结构一致）+ **`permissions`**（权限码字符串列表，如 `["agent:read", "agent:delete"]`）。前端登录后立即调用一次，本地保存 |

### 10.4 功能需求 — 授权

| 编号 | 需求 | 说明 |
|------|------|------|
| FR-R1 | 权限码字典 | 以 §10.7 的 31 个权限码为唯一字典（V1 前端 Mock 25 条中 24 条进字典——`system:settings` 因模块未实现被排除——另新增 7 个：`provider:read/create/update/delete`、`prompt:publish`、`tool:update`、`system:permission`）。数据库 `permissions` 表种子数据与字典关系见 §10.9 |
| FR-R2 | 接口级检查 | 后端提供可复用的权限校验依赖 `require_permission(code)`：挂在端点上，校验当前用户的权限码集合是否包含 `code`，不满足 → **HTTP 403**（`HTTPException(403)`，响应体 `{"code": 403, "message": "无权限执行该操作", "data": null}`，与 FR-A4 的 401 处理方式一致；不使用 `BizException`，避免被全局处理器压成 HTTP 200）。每个端点显式声明所需权限码，与 §10.8 映射表一一对应 |
| FR-R3 | 超管豁免 | `is_superuser = true` 的用户通过所有权限检查，无需角色分配 |
| FR-R4 | 动态生效 | 权限判定以请求时刻查库结果为准（用户 → 角色 → 权限，selectin 加载）。管理员调整角色权限或用户角色后，该用户**下一次请求即生效**，无需重新登录 |
| FR-R5 | 端点映射 | 各端点与权限码的对应关系见 §10.8，实现时逐端点核对 |

### 10.5 功能需求 — 前端权限感知

| 编号 | 需求 | 说明 |
|------|------|------|
| FR-F1 | 权限码获取与存储 | 登录成功（真实 API 模式）后调用 `GET /users/me`，把权限码列表存入应用内单一状态（模块级单例即可，无需全局状态库）。Mock 模式下返回全量权限码（**口径：§10.7 字典中的全部 31 个权限码**，非 V1 Mock 数据中的 25 条 mockPermissions） |
| FR-F2 | 菜单显隐 | `DashboardLayout` 侧边栏：菜单项与权限码对应（见 §10.8 前端对照列），用户不具备某模块任一相关权限时隐藏该菜单。"工作台"对任何登录用户可见 |
| FR-F3 | 按钮显隐 | 列表/详情页的操作按钮按权限码控制显隐，典型：新增（`:create`）、编辑（`:update`）、删除（`:delete`）、发布/启停（`agent:publish`、`tool:update`、`prompt:publish`）、重试文档（`knowledge:update`）。无权限则不渲染按钮（403 是兜底，不是交互） |
| FR-F4 | 403 提示 | `apiClient` 收到 403 时统一提示"无权限执行该操作"（toast 或现有错误提示机制），不跳转登录页 |
| FR-F5 | 路由 | 不额外做路由级守卫（`AuthGuard` 只管登录态）。用户手输 URL 访问无权限页面时，页面加载接口 403 给出提示；本期可接受 |

### 10.6 方案选型（Approaches）

授权检查的三种实现路线：

| 方案 | 说明 | 取舍 |
|------|------|------|
| **A. 每端点显式依赖（选定）** | 依赖工厂 `require_permission(code)`，端点签名中 `Depends(require_permission("agent:create"))` | 每个接口需要什么权限一目了然，可精确到"读/写分离"（同前缀 GET 用 `:read`、DELETE 用 `:delete`），OpenAPI 文档可描述。代价是样板代码多（全库 76 个模块端点中 72 个需逐个挂，见下方口径说明） |
| B. 路由前缀统一拦截 | 中间件按 URL 前缀推权限 | 样板少，但无法表达同前缀下不同操作的权限差异，与"接口级粒度"目标冲突，弃 |
| C. 权限编码进 JWT | 登录时把权限码写入 token payload，校验不查库 | 性能好，但角色权限调整后需重新登录才生效，违背 FR-R4，弃 |

选定 **A**。判定开销为每请求一次"用户 → 角色 → 权限" selectin 查询，本项目规模下可接受；若日后成为瓶颈，再加短 TTL 缓存，不在本期。

> **端点数量口径**（V3 补注）："全库 76 个端点"指当前 `src/modules/*/api.py` 中已实现的端点总数（user 8、role 7、permission 6、agent 10、model 5、provider 6、prompt 8、knowledge 15、tool 8、auth 1、captcha 2，合计 76）。其中 3 个公开端点（login、captcha ×2；第 4 个公开端点 `GET /health` 为顶层路由，不在此 76 内）与 1 个仅登录端点（`GET /users/me`）无需挂权限依赖，故需挂 `require_permission` 的端点为 76 − 3 − 1 = **72 个**（V2 原文"约 71"按此口径修正为 72；实现时以逐端点核对 §10.8 映射表为准）。

### 10.7 权限码字典（31 个）

标记说明：`〔沿〕` = V1 Mock 字典已有；`〔新〕` = V2 新增。

| 权限码 | 名称 | 描述 | 标记 |
|--------|------|------|------|
| `agent:read` | Agent查看 | 查看Agent列表、详情、版本、监控 | 〔沿〕 |
| `agent:create` | Agent创建 | 创建新Agent | 〔沿〕 |
| `agent:update` | Agent编辑 | 编辑Agent配置 | 〔沿〕 |
| `agent:delete` | Agent删除 | 删除Agent | 〔沿〕 |
| `agent:publish` | Agent发布 | 启动/停止/发布/回滚Agent | 〔沿〕 |
| `model:read` | 模型查看 | 查看模型列表与详情 | 〔沿〕 |
| `model:create` | 模型创建 | 添加模型 | 〔沿〕 |
| `model:update` | 模型编辑 | 编辑模型配置 | 〔沿〕 |
| `model:delete` | 模型删除 | 删除模型 | 〔沿〕 |
| `provider:read` | 供应商查看 | 查看模型供应商 | 〔新〕 |
| `provider:create` | 供应商创建 | 添加供应商 | 〔新〕 |
| `provider:update` | 供应商编辑 | 编辑供应商、测试连接 | 〔新〕 |
| `provider:delete` | 供应商删除 | 删除供应商 | 〔新〕 |
| `prompt:read` | Prompt查看 | 查看Prompt列表、详情、版本 | 〔沿〕 |
| `prompt:create` | Prompt创建 | 创建Prompt | 〔沿〕 |
| `prompt:update` | Prompt编辑 | 编辑Prompt内容/变量 | 〔沿〕 |
| `prompt:delete` | Prompt删除 | 删除Prompt | 〔沿〕 |
| `prompt:publish` | Prompt发布 | 发布/回滚Prompt版本 | 〔新〕 |
| `knowledge:read` | 知识库查看 | 查看知识库、文档、分段、检索测试 | 〔沿〕 |
| `knowledge:create` | 知识库创建 | 创建知识库 | 〔沿〕 |
| `knowledge:update` | 知识库编辑 | 编辑知识库/配置、上传/删除/重试文档、编辑分段 | 〔沿〕 |
| `knowledge:delete` | 知识库删除 | 删除知识库 | 〔沿〕 |
| `tool:read` | 工具查看 | 查看工具列表与详情 | 〔沿〕 |
| `tool:create` | 工具创建 | 注册工具 | 〔沿〕 |
| `tool:update` | 工具编辑 | 编辑工具、启用/禁用、测试调用 | 〔新〕 |
| `tool:delete` | 工具删除 | 删除工具 | 〔沿〕 |
| `conversation:read` | 对话日志查看 | 查看对话记录（后端模块未实现，权限码预置） | 〔沿〕 |
| `analytics:read` | 数据统计查看 | 查看统计报表（后端模块未实现，权限码预置） | 〔沿〕 |
| `system:user` | 用户管理 | 用户 CRUD 与角色分配 | 〔沿〕 |
| `system:role` | 角色管理 | 角色 CRUD 与权限分配 | 〔沿〕 |
| `system:permission` | 权限管理 | 权限 CRUD | 〔新〕 |

> `system:settings`（〔沿〕）保留在 V1 Mock 字典中，但后端系统配置模块未实现，本期不进字典、不进种子数据；待该模块实现时启用。
>
> 字典共 31 条：〔沿〕24 条 + 〔新〕7 条（`provider:read`、`provider:create`、`provider:update`、`provider:delete`、`prompt:publish`、`tool:update`、`system:permission`）。

### 10.8 端点 ↔ 权限码映射

**公开端点（无需登录）**：`POST /auth/login`、`GET /captcha`、`POST /captcha`、`GET /health`

**仅需登录（任何有效用户）**：`GET /users/me`

| 模块 | 端点 | 权限码 |
|------|------|--------|
| user | `POST /users`、`GET /users`、`GET /users/search`、`GET /users/{id}`、`GET /users/{id}/roles`、`PUT /users/{id}/roles`、`DELETE /users/{id}` | `system:user` |
| role | `POST/PUT/DELETE /roles/**`、`PUT /roles/{id}/permissions`、`GET /roles/**` | `system:role` |
| permission | `POST/PUT/DELETE /permissions/**`、`GET /permissions/**` | `system:permission` |
| agent | `POST /agents` | `agent:create` |
| | `GET /agents`、`GET /agents/{id}`、`GET /agents/{id}/versions` | `agent:read` |
| | `PUT /agents/{id}` | `agent:update` |
| | `DELETE /agents/{id}` | `agent:delete` |
| | `POST /agents/{id}/start`、`/stop`、`/publish`、`/rollback` | `agent:publish` |
| model | `POST /models` | `model:create` |
| | `GET /models`、`GET /models/{id}` | `model:read` |
| | `PUT /models/{id}` | `model:update` |
| | `DELETE /models/{id}` | `model:delete` |
| provider | `POST /providers` | `provider:create` |
| | `GET /providers`、`GET /providers/{id}` | `provider:read` |
| | `PUT /providers/{id}`、`POST /providers/{id}/test` | `provider:update` |
| | `DELETE /providers/{id}` | `provider:delete` |
| prompt | `POST /prompts` | `prompt:create` |
| | `GET /prompts`、`GET /prompts/{id}`、`GET /prompts/{id}/versions` | `prompt:read` |
| | `PUT /prompts/{id}` | `prompt:update` |
| | `DELETE /prompts/{id}` | `prompt:delete` |
| | `POST /prompts/{id}/publish`、`/rollback` | `prompt:publish` |
| knowledge | `POST /knowledge-bases` | `knowledge:create` |
| | `GET /knowledge-bases`、`GET /knowledge-bases/{id}`、`GET .../documents`、`GET .../documents/{id}/segments`、`GET .../segments`、`POST .../retrieval-test` | `knowledge:read` |
| | `PUT /knowledge-bases/{id}`、`PUT .../config`、`POST .../documents`（上传）、`DELETE .../documents/{id}`、`POST .../retry`、`PUT/DELETE .../segments/{id}` | `knowledge:update` |
| | `DELETE /knowledge-bases/{id}` | `knowledge:delete` |
| tool | `POST /tools` | `tool:create` |
| | `GET /tools`、`GET /tools/{id}` | `tool:read` |
| | `PUT /tools/{id}`、`POST /tools/{id}/enable`、`/disable`、`/test` | `tool:update` |
| | `DELETE /tools/{id}` | `tool:delete` |

**预留（后端未实现，前端页面当前为 Mock 或端点尚未定义）**：
- 对话日志相关端点 → `conversation:read`；数据统计相关端点 → `analytics:read`。模块落地时按此映射接入。
- Agent 测试/监控：前端路由 `/agents/:id/test`、`/agents/:id/monitor` 已存在，但后端 agent 模块（当前 10 个端点）尚无对应端点。端点定义时按第九章待实现清单的规划归口 `agent:read`（监控/测试为只读观测，如后续引入写操作再评估）；
- 知识库重新索引、Prompt 测试：同为待实现端点，落地时重新索引归口 `knowledge:update`、Prompt 测试归口 `prompt:read`（只读探测，与 §10.12 检索测试归口决议同原则）。

**前端菜单 ↔ 权限对照**（FR-F2 依据）：

| 菜单 | 显示条件 |
|------|---------|
| 工作台、个人信息、个人设置 | 登录即可 |
| Agent管理 | `agent:read` |
| 模型管理 | `model:read` 或 `provider:read`（供应商管理是"模型管理"的子页 `/models/providers`，非独立侧边栏菜单；仅有 `provider:read` 无 `model:read` 时，模型列表/详情入口隐藏，供应商子页保留） |
| Prompt管理 | `prompt:read` |
| 知识库管理 | `knowledge:read` |
| 工具管理 | `tool:read` |
| 对话日志 | `conversation:read` |
| 数据统计 | `analytics:read` |
| 系统管理-用户 | `system:user` |
| 系统管理-角色 | `system:role` |
| 系统管理-权限 | `system:permission` |

（系统管理子菜单整体对无任何 `system:*` 权限的用户隐藏；API Key、审计、告警、设置等子项保留现状，随对应后端模块落地再挂权限。）

### 10.9 数据与种子数据

1. `permissions` 表种子数据：包含 §10.7 全部 **31 个**权限码。
2. 内置角色种子（与权限码的绑定关系）：
   - `admin` 角色：绑定全部 31 个权限码；
   - `operator` 角色：agent/model/provider/prompt/knowledge/tool 六个业务模块的全部权限码（共 26 个）+ 无 `system:*`；
   - `viewer` 角色：全部 `:read` 权限码（8 个）。
3. **遗留数据处置（重要）**：`init_data.py` 现状 `PERM_DEFS` 中存在一批与 §10.7 字典不重合的旧种子，共 12 条，明细如下（V3 依代码补全）：
   | # | 旧权限码 | 名称 |
   |---|---------|------|
   | 1 | `user:list` | 查看用户 |
   | 2 | `user:create` | 创建用户 |
   | 3 | `user:update` | 修改用户 |
   | 4 | `user:delete` | 删除用户 |
   | 5 | `role:list` | 查看角色 |
   | 6 | `role:assign` | 分配角色 |
   | 7 | `permission:list` | 查看权限 |
   | 8 | `agent:*` | Agent管理 |
   | 9 | `model:*` | 模型管理 |
   | 10 | `prompt:*` | Prompt管理 |
   | 11 | `knowledge:*` | 知识库管理 |
   | 12 | `tool:*` | 工具管理 |

   其中 `agent:*`、`model:*` 等为权限码字面值中含 `*` 的通配符形式（非"列举所有 agent 权限"的缩写）。且旧角色绑定为：admin→全部 12 条旧码、operator→仅 3 个 list 码（`user:list`、`role:list`、`permission:list`），无 `viewer` 角色。本期处置：
   - **删除**这 12 条旧权限码及其在 `role_permissions` 中的全部绑定；
   - 按本节第 2 条重新绑定 admin/operator，并**新建** viewer 角色；
   - 改造 `init_data.py` 的幂等逻辑：权限与角色种子不再被"库里已有用户"门禁整体跳过，须做到"按 code 幂等补种 + 按 code 清理非字典内的遗留码"。
4. 演示账号 `admin` 保持 `is_superuser = true`，走 FR-R3 豁免路径，不依赖角色。
5. Alembic 迁移：如需要，仅涉及种子数据（无表结构变更）；遗留清理建议放在 `init_data.py` 而非迁移脚本（可重复执行、幂等）。

### 10.10 验收标准

1. **认证覆盖**：任选一个非公开端点（如 `GET /api/v1/agents`）不带 token 请求 → **HTTP 401**（响应体 `code` 亦为 401）；带过期/伪造 token → HTTP 401。
2. **授权生效**：由 admin（超管豁免）为新建用户 U 创建并分配一个仅含 `agent:read` 的角色：U 调 `GET /agents` 通过；`POST /agents` → **HTTP 403**；`DELETE /agents/{id}` → HTTP 403。
3. **超管豁免**：`admin`（is_superuser）调用 §10.8 中任意端点均通过。
4. **动态生效**：给 U 的角色追加 `agent:create` 后（不重新登录），U 下一次 `POST /agents` 即通过。
5. **当前用户信息**：`GET /users/me` 响应含 `roles` 与 `permissions` 字段，且与 U 实际授权一致。
6. **前端显隐**：U 登录后，侧边栏只见"Agent管理"（有 agent:read）等已授权模块；Agent 列表页无"删除 Agent"按钮；直接调 API 强删收到 HTTP 403 并出现无权限提示而非登录跳转。
7. **种子数据**：执行 `init_data.py` 后，`permissions` 表恰好为 §10.7 的 31 个码（12 条旧遗留码已清理），operator 绑定 26 个业务码，viewer 存在且绑定 8 个 `:read` 码；重复执行幂等无副作用。
8. **回归**：V1 既有功能（登录、验证码、各模块 CRUD、前端 Mock 模式）不回归；`pytest` 全绿（测试统一使用 admin token fixture）。

### 10.11 风险与约束

- **存量调用方**：给原本无鉴权的接口加鉴权后，所有脚本/测试直连 API 的用法需要带 token（测试中统一用 admin token fixture）。属预期行为，需在提交说明中注明。
- **Mock 模式隔离**：前端 Mock 模式下无真实 403；权限相关验收以真实 API 模式（`VITE_USE_MOCK=false`）为准。
- **样板代码量**：全库 76 个模块端点中 72 个需挂权限依赖（扣除 3 个公开端点与仅登录的 `/users/me`；另有顶层路由 `GET /health` 公开，不在此 76 内，口径见 §10.6 端点数量口径），是机械工作但需逐端点核对 §10.8 表，建议实现时以映射表为 checklist。
- **遗留种子数据**：`init_data.py` 现存 12 条旧权限码与旧角色绑定，按 §10.9 处置（删除 + 重绑 + 改造幂等逻辑）；执行前建议先备份数据库。
- **conversation/analytics 前端仍为 Mock**：这两个菜单的权限码本期只预置，页面逻辑不改。

### 10.12 评审决议（2026-12-17 需求方确认）

1. `user` 模块管理操作统一用一个 `system:user` 码，本期不拆"用户查看 vs 用户管理"——**已接受**。
2. 检索测试（`POST .../retrieval-test`）归入 `knowledge:read`（只读探测，不修改数据）——**已接受**。
3. 工具测试调用（`POST /tools/{id}/test`）归入 `tool:update`（测试会真实执行工具）——**已接受**。

---

## 十一、预留功能：智能助手

> **占位章节**：智能助手为 V2 明确的非目标（独立功能，后续版本实现），V2 未定义其需求。本章仅作预留占位，后续版本立项时在此补全需求说明（目标、功能需求、与 RBAC 的权限码映射等）。
>
> 预留约定（待后续版本细化）：
> - 智能助手落地后，其菜单/端点需按 §10.8 的映射规则接入权限码（权限码字典届时扩展，不破坏现有 31 条）；
> - 前端路由与页面预留（`/assistant` 等）不在本期实现。

---

## 十二、前端API接口规范（后端实现参考）

前端已定义的完整API接口列表，后端实现时需遵循此规范。详见 `app/docs/10-API接口规范.md`。

> **V3 补注（code 口径）**：上方 TypeScript 定义中 `code: 0` 为 Mock 层历史约定；真实 API 模式下后端统一返回 `{"code": 200, "message": "success", "data": ...}`（见 3.4 / 6.1）。`apiClient` 在 `code` 非 200（且非 0，Mock 层成功码亦视为成功，见 `client.ts`）时抛出业务错误。两种模式下前端拿到的均为 `data` 部分，调用方无感。

通用响应格式：
```typescript
interface ApiResponse<T> {
  code: 0          // 成功
  message: 'success'
  data: T
}

interface PaginatedResponse<T> {
  data: T[]        // Mock层简化版
  total: number
  page: number
  pageSize: number
}
```

**注意**：前端 `apiClient` 会自动提取 `response.data`，所以后端返回 `{"code": 200, "message": "success", "data": {...}}` 即可，前端拿到的就是 `data` 部分。

> **V2 扩展**：
> - **401/403 语义**：认证失败 → HTTP 401（`{"code": 401, "message": ...}`），前端清 token 跳 `/login`；授权失败 → HTTP 403（`{"code": 403, "message": "无权限执行该操作"}`），前端仅提示不跳转。其余业务异常维持 HTTP 200 + 业务错误码约定（见 6.1 与 §10.3 FR-A4 / §10.4 FR-R2）。
> - **`GET /users/me` 响应扩展**：在 `UserRead` 基础上新增 `roles`（角色列表）与 `permissions`（权限码字符串列表）字段（§10.3 FR-A5）。

---

## 十三、设计文档索引

前端详细设计文档位于 `app/docs/`：

| 文件 | 内容 |
|------|------|
| `00-架构总览.md` | 系统架构、路由、技术栈、数据服务层设计、开发约定 |
| `01-工作台.md` | Dashboard数据大盘设计 |
| `02-Agent管理.md` | Agent全生命周期管理设计 |
| `03-模型管理.md` | 模型和供应商管理设计 |
| `04-Prompt管理.md` | Prompt工程化管理设计 |
| `05-知识库管理.md` | RAG知识库全流程设计 |
| `06-工具管理.md` | 工具注册和编排设计 |
| `07-对话日志.md` | 对话记录和链路追踪设计 |
| `08-数据统计.md` | 用量、费用、效果评估设计 |
| `09-系统管理.md` | 用户、角色、安全、审计设计 |
| `10-API接口规范.md` | 完整接口定义、Mock层设计、切换方案 |

**需求文档**：

| 文件 | 内容 |
|------|------|
| `docs/PROJECT_SPEC.md` | V1 项目说明书（本文档的基础版本） |
| `docs/prd/PROJECT_SPEC_V2.md` | V2 增量 PRD（RBAC 认证与授权，已整合进本文档第十章） |
| `docs/prd/PROJECT_SPEC_V3.md` | 本文档（V1 + V2 全量整合版） |

---

## 十四、变更记录

### 2026-12-18 — V3 全量整合：V1 项目说明书 + V2 RBAC 增量 PRD

**涉及文件**：

| 文件 | 变更内容 |
|------|---------|
| `docs/prd/PROJECT_SPEC_V3.md` | 新增：全量整合文档。V1 各章（一～九）原样保留；V2 RBAC 需求完整收录为第十章；智能助手单列预留章节（第十一章）；原 V1 十/十一/十二章顺延为十二/十三/十四；各章追加 V2 增量标注（3.1、3.2、3.5、3.6、4.2、4.3、4.5、4.6、4.7、5.1、6.1、九、十二） |

**V3 编辑修正**（修订 V2 原文表述不一致与口径缺失，均已在正文落点标注"V3 补注"或直接修正）：

| 位置 | 修正内容 |
|------|---------|
| §1 状态表引注 | 原引注"V2 RBAC 落地进度见第十章验收标准与十四章变更记录"指向断裂，改为自解释（数据维护侧 vs 授权拦截的区别 + 业务模块现状已落地 76 端点） |
| §4.2 | 补注 `VITE_API_BASE` 需带 `/v1` 前缀（依 `app/.env.local` 实际配置） |
| §5.2 | 前端 `User` 类型单值 `roleId` 加 M:N 冲突警示 |
| §10.1 | "get_current_user 仅挂在用户、知识库两个模块"标注为 V1 时刻现状 |
| §10.2 | operator 角色描述由"业务全读写 + 系统只读"修正为"六业务模块 26 个权限码，不含 `system:*`"（与 §10.9/§10.10 一致；"系统只读"在 31 码字典中无对应权限码，为 V2 原文残留错误） |
| §10.3 FR-A4/FR-A5 | 401/403 响应体补 `data: null` 字段；`roles` 字段形态定义为 `RoleRead` 列表 |
| §10.4 FR-R2 | 403 响应体补 `data: null` |
| §10.5 FR-F1 | Mock 模式"全量权限码"明确口径为 §10.7 字典 31 条（非 V1 Mock 数据 25 条） |
| §10.6 | 补"端点数量口径"注并修正 V2 原文算术：76 = 当前各模块 api.py 端点合计，需挂权限依赖 72 = 76−3（模块内公开端点）−1（/users/me），顶层路由 `/health` 不在 76 内（V2 原文"约 71"为误） |
| §10.8 | 预留段补全 Agent 测试/监控、知识库重新索引、Prompt 测试的端点缺口与归口预案 |
| §10.9 第 3 条 | 12 条旧种子权限码逐条列明（依 `init_data.py` PERM_DEFS），并说明 `*` 为权限码字面值 |
| §10.11 | 样板代码量口径与 §10.6 同步修正为 72（原"约 71"） |
| §12 | 补注 Mock 层 `code: 0` 与真实模式 `code: 200` 的口径差异（`apiClient` 对 0/200 均视为成功） |
| §10.6 标题 | 恢复 V2 原标题"方案选型（Approaches）"与引言句（V3 初稿误删） |

**整合说明**（V3 章节编号 → V1/V2 来源对照）：

| V3 章节 | 来源与变化 |
|---------|------------|
| 一 ~ 八 | V1 原样（"当前开发状态"表按决策保留 V1 时刻原样，加注释） |
| 九 待实现功能清单 | V1 原样 + V2 追加第 9/10 条（RBAC 授权落地、智能助手）与前端第 11 条（权限感知） |
| 十 RBAC 需求 | V2 §1~§10 全量收录（FR 编号不变），子节按 §10.x 重编号 |
| 十一 预留功能：智能助手 | V3 新增占位章节 |
| 十二 前端API接口规范 | V1 十 + V2 401/403 语义与 `GET /users/me` 扩展标注 |
| 十三 设计文档索引 | V1 十一 + 需求文档索引 |
| 十四 变更记录 | V1 十二 + 本条目 |

### 2026-03-19 — 前端对接真实后端（认证 + 系统管理）

**涉及文件**：

| 文件 | 变更内容 |
|------|---------|
| `app/src/services/api/client.ts` | 重写：自动注入 JWT token、401 自动跳转登录、业务错误码处理 |
| `app/src/services/api/auth.ts` | 新增：对接 `/api/v1/captcha`、`/api/v1/auth/login` |
| `app/src/services/mock/auth.ts` | 新增：Mock 认证服务（前端自生成验证码） |
| `app/src/services/auth.ts` | 新增：Mock/API 切换入口 |
| `app/src/services/api/system.ts` | 重写：对接真实后端用户/角色/权限 CRUD 接口 |
| `app/src/services/system.ts` | 更新：导出真实后端类型 |
| `app/src/components/AuthGuard.tsx` | 新增：路由守卫，未登录跳转 `/login` |
| `app/src/App.tsx` | 更新：所有受保护路由包裹 `AuthGuard` |
| `app/src/pages/Login.tsx` | 重写：对接真实验证码图片 + 登录接口，Mock 模式兼容 |
| `app/src/pages/system/Users.tsx` | 重写：支持真实后端分页搜索、创建用户、分配角色 |
| `app/src/pages/system/Roles.tsx` | 重写：支持真实后端 CRUD、分配权限 |
| `app/src/layouts/DashboardLayout.tsx` | 更新：退出登录调用 `authService.logout()` |

**接口对应关系**：

| 功能 | 前端调用 | 后端接口 |
|------|---------|---------|
| 获取验证码 | `authService.getCaptcha()` | `GET /api/v1/captcha` |
| 用户登录 | `authService.login(...)` | `POST /api/v1/auth/login` |
| 用户列表（分页） | `apiSystemService.getUsers(...)` | `GET /api/v1/users/search` |
| 创建用户 | `apiSystemService.createUser(...)` | `POST /api/v1/users` |
| 删除用户 | `apiSystemService.deleteUser(id)` | `DELETE /api/v1/users/{id}` |
| 分配用户角色 | `apiSystemService.assignUserRoles(...)` | `PUT /api/v1/users/{id}/roles` |
| 角色列表 | `apiSystemService.getRoles()` | `GET /api/v1/roles/` |
| 创建角色 | `apiSystemService.createRole(...)` | `POST /api/v1/roles` |
| 更新角色 | `apiSystemService.updateRole(...)` | `PUT /api/v1/roles/{id}` |
| 删除角色 | `apiSystemService.deleteRole(id)` | `DELETE /api/v1/roles/{id}` |
| 分配角色权限 | `apiSystemService.assignRolePermissions(...)` | `PUT /api/v1/roles/{id}/permissions` |
| 权限列表 | `apiSystemService.getPermissions()` | `GET /api/v1/permissions/` |
| 创建权限 | `apiSystemService.createPermission(...)` | `POST /api/v1/permissions` |
| 更新权限 | `apiSystemService.updatePermission(...)` | `PUT /api/v1/permissions/{id}` |
| 删除权限 | `apiSystemService.deletePermission(id)` | `DELETE /api/v1/permissions/{id}` |

**切换到真实后端**：
```bash
cd app
VITE_USE_MOCK=false VITE_API_BASE=http://localhost:8080/api npm run dev
```

### 2026-03-20 — 业务模块页面全面对接新API类型

**涉及文件**：

| 文件 | 变更内容 |
|------|---------|
| `app/src/pages/agent/Create.tsx` | 重写：支持创建/编辑模式，使用 snake_case 字段（`model_id`, `config.system_prompt` 等），加载已有 Agent 数据回填 |
| `app/src/pages/agent/Detail.tsx` | 重写：使用 `AgentRead` 类型，展示 `call_count_7d`/`success_rate`，内嵌版本历史列表 |
| `app/src/pages/agent/Versions.tsx` | 重写：调用真实 `getAgentVersions` + `rollbackAgent` API，支持回滚操作 |
| `app/src/pages/prompt/Create.tsx` | 重写：支持创建/编辑/发布，使用 `PromptVariableSchema` 类型，变量管理 + 预览 |
| `app/src/pages/prompt/Versions.tsx` | 重写：调用真实 `getPromptVersions` + `rollbackPrompt` API，点击版本查看内容 |
| `app/src/pages/knowledge/Create.tsx` | 重写：调用真实 `createKnowledgeBase` API，创建后跳转详情页 |
| `app/src/pages/tool/Create.tsx` | 重写：调用真实 `createTool` API，自动生成 `function_definition` |
| `app/src/pages/tool/Detail.tsx` | 重写：使用 `ToolRead` 类型，展示统计数据，支持 JSON 参数测试工具 |

**关键变化**：
- 所有页面不再引用旧 `@/services/types/` 目录下的类型，改用各模块 API 服务导出的类型
- 字段名全部改为 snake_case（`model_id`, `call_count_7d`, `success_rate`, `avg_latency` 等）
- 版本管理页面（Agent/Prompt）均支持真实回滚操作
- Tool Detail 支持 JSON 格式参数输入并调用 `testTool` API

### 2026-03-19（二）— 用户/角色/权限分页 + 权限管理完整页面

**变更内容**：

| 文件 | 变更内容 |
|------|---------|
| `app/src/components/Pagination.tsx` | 新增：通用分页组件，支持省略号、页码跳转 |
| `app/src/pages/system/Users.tsx` | 重写：加入分页（PAGE_SIZE=10），搜索时自动重置页码 |
| `app/src/pages/system/Roles.tsx` | 重写：加入分页，支持关键词搜索，编辑/删除/分配权限 |
| `app/src/pages/system/Permissions.tsx` | 新增：权限完整 CRUD 页面，含分页、模块分类标签、创建/编辑/删除弹窗 |
| `app/src/pages/system/index.ts` | 更新：导出 `SystemPermissions` |
| `app/src/App.tsx` | 更新：注册 `/system/permissions` 路由 |
| `app/src/layouts/DashboardLayout.tsx` | 更新：侧边栏加入「权限管理」菜单项 |
| `app/src/services/mock/system.ts` | 更新：新增 `getRolesPaged`、`getPermissionsPaged`、`createPermission`、`updatePermission`、`deletePermission` |
| `app/src/services/mock/data/system.ts` | 更新：新增 25 条 `mockPermissions` 数据 |

**分页组件使用方式**：
```tsx
import Pagination from '@/components/Pagination'

<Pagination page={page} total={total} pageSize={10} onChange={setPage} />
```

**权限页面功能**：
- 列表展示：ID、模块标签（颜色区分）、权限编码（code 格式）、名称、描述
- 搜索：按编码/名称关键词过滤，搜索时自动回到第1页
- 创建：填写编码（格式建议 `模块:操作`）、名称、描述
- 编辑：可修改名称和描述（编码不可改）
- 删除：二次确认，提示影响范围
- 统计卡片：总权限数 + 当前页前3个模块的权限数

### 2026-03-20（二）— 知识库管理完整功能（MinIO + 配置 + 分段预览）

**涉及文件**：

| 文件 | 变更内容 |
|------|---------|
| `app/src/services/api/knowledge.ts` | 扩展类型：`KnowledgeBaseRead` 新增分段策略/检索策略字段；`DocumentRead` 新增 `minio_path`；新增 `KnowledgeBaseConfig`、`RetrievalTestResult` 类型；新增 `updateKnowledgeBaseConfig`、`retryDocument`、`getDocumentSegments`、`testRetrieval` 接口 |
| `app/src/services/mock/knowledge.ts` | 对应补充所有新接口的 Mock 实现 |
| `app/src/services/knowledge.ts` | 重新导出新类型和方法 |
| `app/src/pages/knowledge/Create.tsx` | 重写：左右两栏，左=基本信息+Embedding，右=分段策略+检索策略 |
| `app/src/pages/knowledge/Detail.tsx` | 重写：文档管理Tab（表格+分页+Sheet分段预览）、概览Tab、配置Tab（可编辑） |
| `app/src/pages/knowledge/Documents.tsx` | 重写：文档列表分页，"查看分段"打开 Sheet 抽屉，支持重试失败文档 |
| `app/src/pages/knowledge/Segments.tsx` | 重写：新增文档下拉过滤，支持 `document_id` 参数 |
| `app/src/pages/knowledge/Test.tsx` | 重写：左右两栏，调用真实 `testRetrieval` API |
| `app/docs/知识库后端开发流程.md` | 新增：后端完整开发流程文档（MinIO、异步分段处理、pgvector） |

**新增 API 接口**：

| 接口 | 说明 |
|------|------|
| `PUT /knowledge-bases/{id}/config` | 更新分段策略/检索策略配置 |
| `POST /knowledge-bases/{kb_id}/documents/{doc_id}/retry` | 重试失败文档 |
| `GET /knowledge-bases/{kb_id}/documents/{doc_id}/segments` | 按文档查询分段 |
| `GET /knowledge-bases/{kb_id}/segments?document_id=` | 按文档过滤分段 |
| `POST /knowledge-bases/{kb_id}/retrieval-test` | 检索测试 |
