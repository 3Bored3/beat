# 辰光Agent平台 — 认证与授权模块设计文档（Authentication & Authorization）

> 依据：`docs/prd/PROJECT_SPEC_V2.md`（已评审通过）
> 姊妹文档（同目录）：`auth-plan.md`、`rbac-plan.md`、`seed-data-plan.md`、`frontend-permission-plan.md`、`agent-plan.md`（5 份模块计划书，已按 CLAUDE.md 产物交付流程完成双审）
> 本文档定位：模块级**设计文档**（需求分析/审核、总体架构、模块设计、页面设计、数据库概念+物理模型、实施计划）；计划书为模块级**任务拆分**，二者互为索引
> 日期：2026-12-17　状态：待评审

| 项目 | 内容 |
|------|------|
| 模块 | 认证（auth）+ 授权执行层（RBAC）+ 种子数据 + 前端权限感知 |
| 文档版本 | V1.0 |
| 非代码声明 | 本文档只做设计，不含实现代码（mermaid 图、契约描述、任务拆分除外） |

---

## 1. 需求分析

从 PRD `PROJECT_SPEC_V2.md` 提取本模块需求全集：

### 1.1 功能需求（FR 编号沿用 PRD）

**认证（§3.1）：**

| 编号 | 需求 | 分析结论 |
|------|------|---------|
| FR-A1 | 登录（验证码 + bcrypt + JWT 30 分钟 HS256，验证码 Redis 5 分钟） | V1 已实现，本期保持 |
| FR-A2 | 全部 `/api/v1` 业务接口强制登录，未登录/失效 → 真实 HTTP 401 | **本期核心**：全库 76 个 `/api/v1` 路由端点中，3 个公开（`/auth/login`、`/captcha`×2；`/health` 在 `main.py` 根级、不在此 76 内）、1 个仅需登录不挂权限码（`/users/me`），其余 **72 个端点**按 PRD §6 映射逐端点挂权限码（`get_current_user` + `require_permission`，`76 − 3 − 1 = 72`）；其中知识库文档上传 1 处现状已挂 `get_current_user`（挂载时只补权限码、不重复挂） |
| FR-A3 | 登出 = 前端清 token，服务端无状态、无黑名单 | 前端 `authService.logout()` 已具备，保持 |
| FR-A4 | 401/403 必须走 `HTTPException`（真实状态码 + `code/message/data` 响应体）；其余业务异常维持 `BizException` → HTTP 200 | **现状阻塞项**：`deps.py` 三处 401 走 `BizException` 被全局处理器压成 200，前端 `client.ts` 的 401 分支是死代码；本期修正 |
| FR-A5 | `GET /users/me` 响应扩展为 `MeResponse`（用户信息 + `roles` + `permissions`） | 现状仅返回 `UserRead`（id/username/email/is_active），需扩展；权限汇总口径须与 `require_permission` 同源 |

**授权（§3.2）：**

| 编号 | 需求 | 分析结论 |
|------|------|---------|
| FR-R1 | 权限码字典：31 码（沿 24 + 新 7：`provider:read/create/update/delete`、`prompt:publish`、`tool:update`、`system:permission`）；`system:settings` 排除 | 与前端 Mock 字典（25 条）对照后转正；种子数据需换血 |
| FR-R2 | `require_permission(code)` 依赖工厂，接口级 403（`HTTPException(403)`，禁用 BizException） | 全新组件，放 `src/core/deps.py`；72 端点按 §6 映射挂载 |
| FR-R3 | 超管（`is_superuser=true`）豁免全部检查，判定必须在查权限之前 | `User.is_superuser` 字段已存在，无需加列 |
| FR-R4 | 动态生效：每请求实时查库（selectin），禁止登录时快照进 JWT、禁止模块级缓存 | ORM 关系 `lazy="selectin"` 已具备，直接可用 |
| FR-R5 | 端点 ↔ 权限码映射以 PRD §6 为唯一基准，实现逐端点核对 | 72 行映射表已核对无遗漏无错码 |

**前端权限感知（§3.3）：**

| 编号 | 需求 | 分析结论 |
|------|------|---------|
| FR-F1 | 登录后拉权限码存模块级单例（无全局状态库）；Mock 模式返回 31 码全量 | 新建 `app/src/services/permission.ts` |
| FR-F2 | 侧边栏菜单按权限码显隐（对照表见 §5.2） | 改 `DashboardLayout.tsx` 的 `menuItems`(8 项)/`systemMenuItems`(7 项) |
| FR-F3 | 操作按钮**不渲染**（非置灰）：create/update/delete/publish 类按钮按码显隐 | 改各 `pages/` List/Detail 页 |
| FR-F4 | `apiClient` 403 统一 toast"无权限执行该操作"，不跳登录页 | 改 `client.ts`（403 分支插在 401 判断后、`!res.ok` 通用分支前） |
| FR-F5 | 不做路由级权限守卫（AuthGuard 只管登录态）；手输 URL 由接口 403 承接 | 保持现状 |

### 1.2 非目标（PRD §1.3，明确排除）

智能助手（后续版本）；Refresh Token / 长期会话；数据行级权限；API Key / 审计 / 告警 / 系统配置；MFA；权限变更实时推送。

### 1.3 现状差距（代码事实已核实）

| 缺口 | 代码事实 | 本期处置 |
|------|---------|---------|
| 认证未全覆盖 | `get_current_user` 仅挂 2 处（user/me、knowledge 上传） | 72 端点补齐 |
| 401/403 语义压平 | `exceptions.py`：BizException→HTTP 200；前端 401 分支死代码 | HTTPException 整形 + 改抛 |
| 授权无拦截 | 全库无权限判定代码 | `require_permission` + 挂载 |
| 权限字典错位 | `init_data.py` PERM_DEFS 12 条旧码（`user:list`、`agent:*` 通配符），ROLE_DEFS 无 viewer，operator 仅绑 3 条 list 码，`seed_auth` 有"库里有用户即整段跳过"门禁 | 31 码换血 + 门禁拆分 + 遗留清理 |
| me 响应不全 | 仅 `UserRead` | `MeResponse`（+roles +permissions） |

---

## 2. 需求审核（审查记录）

| 轮次 | 方式 | 结论 |
|------|------|------|
| 第 1 轮 | AI-Review-Agent（子代理对照代码独立审查 PRD） | 3 阻塞修复：① 401/403 走 HTTPException（原 BizException 被压 200）；② 种子数字口径 30/31 统一为"字典 31 / 种子 31"；③ `init_data.py` 12 条旧遗留码处置（删除 + 重绑 + 门禁改造）；5 建议修复（端点数、`/users/me` 现状描述、菜单 OR 条件等） |
| 第 2 轮 | 需求方（用户）复审 | **通过**；§10 三个开放问题确认：`system:user` 不拆、检索测试归 `knowledge:read`、工具测试归 `tool:update` |
| 第 3 轮 | AI-Review-Agent 审查 5 份计划书 | 2 阻塞已修复：① FR-A5 落点补入 auth-plan（新增 Task 4 `/users/me` 扩展）；② 前端 me 调用文件修正为 `api/system.ts`（`api/user.ts` 不存在）；3 建议已修：端点计数 71→72（以 rbac-plan 挂载总表 72 行为唯一基准）、`menuItems` 8 项、403 分支插入位置显式提示 |

**残留风险（实现期盯防，见 §8 Review Focus）：** 公开端点误挂死锁、超管豁免短路顺序、缓存禁令、MeResponse 与判定口径漂移、SQLite 级联差异。

---

## 3. 总体架构设计（前后端分离）

技术栈（既定，不讨论替代方案）：

- **前端**：React 19 + TypeScript（strict）+ Vite 7 + shadcn/Radix，PC Web（无移动端/小程序）；`VITE_USE_MOCK` 切换 Mock/真实 API
- **后端**：Python 3.13 + FastAPI（异步）+ SQLAlchemy 2.0 async + Pydantic v2；模块五件套（model/schema/repository/service/api），路由统一 `/api/v1`
- **基础设施**：本地免 Docker（sqlite + fakeredis）；可选 Docker MySQL 8.4 / Redis / MinIO

### 3.1 鉴权链路（请求级，PRD 方案 A：端点显式依赖）

```
浏览器 (app/)                          FastAPI (src/, /api/v1)
┌─────────────────────────┐           ┌──────────────────────────────────┐
│ 页面组件：按钮/菜单按码显隐 │           │ 端点: Depends(get_current_user)     │
│ permission.ts 权限单例   │ ──JWT───► │        + Depends(require_perm(X))  │
│ client.ts: 401→清token跳登录│ ◄──JSON── │   判定: 超管放行 → selectin 汇总码 →   │
│        403→toast 不跳转   │           │   缺失 → HTTPException(403)        │
└─────────────────────────┘           │   业务异常: BizException → HTTP 200   │
                                      └──────────────────────────────────┘
```

**判定顺序**（每个受保护端点）：
1. `get_current_user`：Bearer token → `verify_jwt`（过期/伪造 → **HTTP 401**）→ 查库取 User（不存在/禁用 → 401）
2. `require_permission(code)`：`is_superuser` 直接放行 → 否则 selectin 汇总 `user.roles[].permissions[].code` → 不含 `code` → **HTTP 403**
3. 业务逻辑

**异常语义约定（FR-A4 修正后）：**

| 场景 | 异常 | HTTP | 响应体 |
|------|------|------|--------|
| 未登录 / token 无效 / 过期 / 用户不存在 / 禁用 | `HTTPException(401)` | 401 | `{"code":401,"message":"未登录或 token 已过期","data":null}` |
| 无权限码 | `HTTPException(403)` | 403 | `{"code":403,"message":"无权限执行该操作","data":null}` |
| 其余业务错误 | `BizException(code, msg)` | **200**（不变） | `{"code":<业务码>,"message":...,"data":null}` |

实现要点：`src/core/exceptions.py` 需为 `HTTPException` 增响应体整形（FastAPI 默认 401/403 响应体是 `{"detail":...}`，须同构为 `code/message/data`）；`BizException` 处理器零改动。

### 3.2 公开端点白名单（唯一例外）

`POST /auth/login`、`GET /captcha`、`POST /captcha`、`GET /health` 不挂任何鉴权；`GET /users/me` 仅挂 `get_current_user`（不挂权限码）。

### 3.3 认证时序（登录 + 权限拉取）

```
Login.tsx           后端                                Redis
  │ GET /captcha     │ 生成 4 位码 + UUID key             │
  │─────────────────►│── captcha:{uuid}=code ────────────►│  (5min 过期)
  │◄──── {key,image} │                                   │
  │ POST /auth/login │ 验码(一次性) + bcrypt + is_active   │
  │─────────────────►│ 更新 last_login，签 JWT(sub/username/email, 30min) │
  │◄── {access_token}│                                   │
  │ tokenStorage.set │                                   │
  │ loadPermissions: GET /users/me                       │
  │─────────────────►│ selectin: user→roles→permissions   │
  │◄── MeResponse ───│  permissions=码字符串列表           │
  │ 单例缓存，渲染菜单/按钮                                 │
登出：tokenStorage.remove()（服务端无状态）；token 过期任一请求 401 → 清 token 跳 /login
```

---

## 4. 功能模块设计

### 4.1 认证模块（auth + 全局登录强制）

| 项 | 设计 |
|----|------|
| 改动文件 | `src/core/exceptions.py`（HTTPException 整形）、`src/core/deps.py`（三处 401 改 HTTPException）、9 模块 `api.py`（72 端点挂 `get_current_user`）、`src/modules/user/schema.py`+`service.py`+`api.py`（`MeResponse`） |
| 登录 | 流程不变（FR-A1）；验证码一次性、Redis 5 分钟 |
| 401 语义 | 真实 HTTP 401；前端 `client.ts` 既有分支（清 token → `/login`）复活 |
| 登出 | 前端清 token，无黑名单（FR-A3） |
| MeResponse | `{ id, username, email, is_active, is_superuser, roles: RoleRead[], permissions: string[] }`；`permissions` 与 `require_permission` **同源**（同一 service 方法汇总 selectin 路径），杜绝"me 有权、接口 403" |
| 前端 | 无代码改动（登录页、401 分支沿用），仅回归验证 |

### 4.2 授权执行层（RBAC）

| 项 | 设计 |
|----|------|
| 核心组件 | `src/core/deps.py` 新增 `require_permission(code: str)`：工厂返回 async 依赖；端点写法 `Depends(require_permission("agent:create"))` |
| 判定顺序 | 当前用户 → 超管放行 → selectin 码集合 → 缺失 403；**禁止**任何缓存/快照（FR-R4） |
| 挂载 | 72 端点按 PRD §6 映射总表（`rbac-plan.md` 72 行 checklist）；高频易错点：`POST /providers/{id}/test`→`provider:update`、`POST /tools/{id}/test`→`tool:update`、agent start/stop/publish/rollback 四个 POST→`agent:publish`、`POST .../retrieval-test`→`knowledge:read` |
| 字典 | 31 码（§1.1 FR-R1）；`system:settings` 不入字典 |
| 前端 | 见 4.4 |

### 4.3 种子数据与遗留清理（seed-data）

| 项 | 设计 |
|----|------|
| 字典换血 | `init_data.py` PERM_DEFS → 31 码（code/name/description 与 PRD §5 逐行一致） |
| 角色 | `admin` 绑 31；`operator` 绑 26 业务码（agent5+model4+provider4+prompt5+knowledge4+tool4，**不含任何 `system:*`**）；新增 `viewer` 绑 8 个 `:read` |
| 遗留清理 | 删除 12 条旧码及其 `role_permissions` 绑定（**显式先删绑定再删权限行**，兼容 SQLite 级联差异） |
| 门禁拆分 | `seed_auth` 中用户创建保留"库里有用户即跳过"门禁；权限/角色种子**移出**该门禁，按 code 幂等补种 + 按 code 清理非字典遗留 |
| 演示账号 | admin/123456 保持 `is_superuser=True`，重跑不删不重建 |

### 4.4 前端权限感知（frontend-permission）

| 项 | 设计 |
|----|------|
| 权限单例 | 新建 `app/src/services/permission.ts`：`loadPermissions()`（真实模式调 `GET /users/me`；Mock 返回 31 码全量）、`hasPermission(code)`、`hasAnyPermission(codes[])`；模块级变量缓存，登录成功时拉取，401 重登后重拉（缓存不得跨登录复用） |
| me 对接 | 改 `app/src/services/api/system.ts` 的 `getCurrentUser()` 返回类型扩展 `MeResponse`（**不新建 `api/user.ts`**，该文件不存在） |
| 菜单过滤 | `DashboardLayout.tsx`：`menuItems`(8 项)/`systemMenuItems`(7 项) 加 `perm` 字段渲染前过滤；系统管理三子项全不满足则整个子菜单隐藏 |
| 按钮显隐 | 各 pages List/Detail 操作按钮按 §5.3 对照条件渲染，**不渲染**（非置灰） |
| 403 提示 | `client.ts handleResponse` 在 401 判断**之后**、`!res.ok` 通用分支**之前**插入 403 分支：抛 `Error('无权限执行该操作')`，不碰 token/跳转 |
| 路由 | `AuthGuard` 只管登录态，不加权限路由守卫（FR-F5） |

---

## 5. 页面设计（UI 静态原型设计）

布局/视觉零变更，仅"可见性"。原型基准：`docs/ui/v1_dashboard.html`（登录 + 侧边栏）、`docs/ui/v9_system.html`（系统管理）、`docs/ui/v2_agents.html`（Agent 列表操作区）；实现阶段用 HTML+CSS+JS 静态原型（沿用 `docs/ui/` 既有样式体系）出三张验收形态图。

### 5.1 登录页（沿用 V1）

```
┌──────────────────────────────┐
│          辰光Agent平台          │
│  用户名  [____________]       │
│  密  码  [____________]       │
│  验证码  [______] [A3BX ⟳]    │  ← 点击图片刷新
│        [ 登 录 ]              │
└──────────────────────────────┘
登录失败提示 = 响应 message（用户不存在/密码错误/验证码不存在或已过期）
token 过期任一请求 401 → 自动清 token 跳本页（本需求使其真正生效）
```

### 5.2 侧边栏权限视角（U = 仅持 `agent:read`）

```
U 视角                          admin 超管视角
┌──────────────────┐          ┌──────────────────┐
│ ● 工作台           │          │ 工作台 / Agent管理  │
│ ● Agent管理        │          │ 模型管理 / Prompt   │
│ （余 6 项模块菜单   │          │ 知识库 / 工具      │
│  + 系统管理：隐藏）  │          │ 对话日志 / 数据统计  │
└──────────────────┘          │ 系统管理▸ 全显     │
                              └──────────────────┘
菜单 ↔ 权限码（PRD §6）：Agent管理=agent:read；模型管理=model:read OR provider:read
（仅 provider:read 时模型列表/详情入口隐藏、供应商子页 /models/providers 保留）；
Prompt/知识库/工具/对话日志/数据统计=各自 :read；系统管理-用户/角色/权限=system:user/role/permission
（三者全不满足 → 子菜单整体隐藏；API密钥/审计/告警/系统配置保留现状）
```

### 5.3 操作区按钮显隐（Agent 列表页，U 视角）

```
搜索框 [____] 筛选[状态▼]        （+ 新增Agent：隐藏，需 agent:create）
┌──────────────────────────────────────────────┐
│ 名称      类型   状态     版本    操作         │
│ 客服助手  对话   active  v1.2   （空）         │
└──────────────────────────────────────────────┘
行操作按钮对照（全部模块同构）：
新增/:create　编辑/:update　删除/:delete
Agent 启动/停止/发布/回滚=agent:publish；Prompt 发布/回滚=prompt:publish
工具 启用/禁用/测试=tool:update；供应商 测试连接=provider:update；文档 重试=knowledge:update
直接调 API 强删 → HTTP 403 → toast "无权限执行该操作"，停留当前页（不跳登录）
```

---

## 6. 数据库设计

RBAC 域**无表结构变更**（V1 已建好，Alembic 无新迁移）；本节为全项目 RBAC 域 ER 唯一基准。

### 6.1 概念模型（类图）

```mermaid
classDiagram
    class BaseModel {
        <<abstract>>
        +BigInteger id PK 自增
        +datetime created_at "DB 自动维护"
        +datetime updated_at "DB 自动维护"
    }
    class User {
        +str username (unique)
        +str email (unique)
        +str hashed_password "bcrypt"
        +bool is_active
        +bool is_superuser "超管豁免标志"
        +datetime last_login
    }
    class Role {
        +str code (unique)
        +str name
        +str description
    }
    class Permission {
        +str code (unique) "<模块>:<操作>"
        +str name
        +str description
    }
    BaseModel <|-- User
    BaseModel <|-- Role
    BaseModel <|-- Permission
    User "1" -- "0..*" Role : user_roles
    Role "1" -- "0..*" Permission : role_permissions
```

### 6.2 物理模型（ER 图，MySQL 8.4 / SQLite 双兼容）

```mermaid
erDiagram
    users {
        BIGINT id PK "自增"
        VARCHAR(50) username UK "unique, index"
        VARCHAR(100) email UK "unique, index"
        VARCHAR(255) hashed_password "bcrypt"
        BOOLEAN is_active "default true"
        BOOLEAN is_superuser "default false"
        DATETIME last_login
        DATETIME created_at
        DATETIME updated_at
    }
    roles {
        BIGINT id PK "自增"
        VARCHAR(100) code UK "unique"
        VARCHAR(100) name
        VARCHAR(200) description "nullable"
        DATETIME created_at
        DATETIME updated_at
    }
    permissions {
        BIGINT id PK "自增"
        VARCHAR(100) code UK "unique"
        VARCHAR(100) name
        VARCHAR(200) description "nullable"
        DATETIME created_at
        DATETIME updated_at
    }
    user_roles {
        BIGINT user_id PK,FK "ondelete CASCADE"
        BIGINT role_id PK,FK "ondelete CASCADE"
    }
    role_permissions {
        BIGINT role_id PK,FK "ondelete CASCADE"
        BIGINT permission_id PK,FK "ondelete CASCADE"
    }
    users ||--o{ user_roles : "1:N"
    roles ||--o{ user_roles : "1:N"
    roles ||--o{ role_permissions : "1:N"
    permissions ||--o{ role_permissions : "1:N"
```

**物理事实与约束：**

- 两张关联表**复合主键**（user_id+role_id / role_id+permission_id）天然防重复，种子"按 code 补种"重复写入不报错
- 外键 `ondelete=CASCADE`，但 SQLite 级联依赖 pragma —— 遗留清理**显式先删 `role_permissions` 绑定再删 `permissions` 行**
- 种子规格（PRD §7）：permissions 恰好 31 行；角色绑定 admin=31 / operator=26 / viewer=8（`:read` 全 8 个）；演示 admin 用户 `is_superuser=True` 不受重跑影响

---

## 7. 模块拆分

按"模块独立成册"原则，本需求拆为 5 份计划书（均在 `docs/design/plans/`，已按 CLAUDE.md 产物交付流程完成双审）：

| 计划书 | 交付物 | 依赖 |
|--------|--------|------|
| `auth-plan.md` | 401/403 响应体整形、`get_current_user` 改 HTTPException、72 端点挂登录、`/users/me` → `MeResponse`（FR-A5）、前端认证回归 | 先行 |
| `rbac-plan.md` | `require_permission` 依赖工厂 + 72 端点权限挂载总表（72 行为唯一计数基准）、RBAC 类图 | auth-plan 完成 |
| `seed-data-plan.md` | 31 码字典换血、12 条旧码清理、admin/operator/viewer 绑定、门禁拆分幂等；**RBAC 域 ER 基准** | 与 rbac 并行，验收前完成 |
| `frontend-permission-plan.md` | 权限单例、`api/system.ts` me 对接、菜单/按钮显隐、client.ts 403 分支 | auth + rbac |
| `agent-plan.md` | Agent 模块 RBAC 对齐示例（10 端点 5 码 + agents/agent_versions 业务表 ER + 页面显隐）；智能助手明确不在本期 | 复用前四份 |

拆分原则：横切层（认证/授权/种子/前端）各自独立可验收；业务模块（agent 为样板）只写"挂载 + 显隐 + 表文档"，不重复横切层内容。其余业务模块（model/prompt/knowledge/tool）实现期按 agent-plan 同构照做，不单出计划书。

---

## 8. 实施计划

### 8.1 执行顺序与验收

| 序 | 任务 | 完成判据（对应 PRD 验收） |
|----|------|--------------------------|
| 1 | auth-plan T1-T2：HTTPException 整形 + `get_current_user` 401 语义 | 抽 3 模块端点无 token → HTTP 401（验收 #1） |
| 2 | seed-data-plan：31 码换血 + 遗留清理 + 门禁拆分 | 旧库执行后 permissions 恰好 31 行无旧码，operator 26 / viewer 8，重跑幂等（验收 #7） |
| 3 | rbac-plan T1-T2：`require_permission` + 72 端点挂载 | 仅 `agent:read` 的 U：GET /agents 通过、POST 403；admin 全通过；追加 `agent:create` 后不重登即通过（验收 #2/#3/#4） |
| 4 | auth-plan T4：`/users/me` → MeResponse | 响应含 roles/permissions 且与实际授权一致（验收 #5） |
| 5 | frontend-permission-plan T1-T6：单例/菜单/按钮/403/toast | U 视角显隐正确；强删 403 toast 停留页；Mock 视角与 V1 无差异（验收 #6） |
| 6 | agent-plan：Agent 模块挂载 + 页面显隐 + 版本快照回归 | agent 5 码抽查通过；publish/rollback 后 `agent_versions.is_current` 唯一 |
| 7 | 全量回归 + 提交推送 | `pytest` 全绿（admin token fixture）；`npm run lint/build` 通过（验收 #8）；commit 消息由需求方指定 → push `github`（被 auto mode 拦截交用户手动执行） |

### 8.2 Review Focus（实现期盯防项）

1. **处理器覆盖面**：HTTPException 整形不得波及 `BizException` 路径（HTTP 200 + 业务码零变化）
2. **挂载遗漏/错码**：以 rbac-plan 72 行总表为 checklist；高频错点 = §4.2 所列 4 处
3. **公开端点误挂**：`/auth/login` 挂登录依赖即死锁；`/users/me` 不挂权限码
4. **超管豁免短路顺序**：`is_superuser` 判定先于查权限集合
5. **缓存禁令**：任何"登录时快照/模块级缓存"都破坏验收 #4
6. **口径漂移**：`MeResponse.permissions` 与 `require_permission` 必须同一汇总路径
7. **SQLite 级联**：清理遗留显式先删绑定再删权限行
8. **403 插入位置**：`client.ts` 403 分支若落在 `!res.ok` 之后即被短路成 "API Error: 403"
9. **范围边界**：触及智能助手运行时（对话/会话/流式）即越出本期，停手另立项

### 8.3 交付流程（CLAUDE.md「产物交付流程」）

各任务产物走 `rongchuang-review-commit-push`：AI-Review-Agent + 需求方双审 → 用户指定 commit 消息 → 提交 → push `github`（`3Bored3/beat`）。
