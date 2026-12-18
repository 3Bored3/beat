# 授权模块（RBAC 执行层）实施计划书

> 模块：授权（Authorization）
> 依据 PRD：`docs/prd/PROJECT_SPEC_V2.md` §3.2（FR-R1 ~ FR-R5）、§4（方案选型）、§6（端点映射）
> 日期：2026-12-17
> 状态：待评审
> 前置依赖：`auth-plan.md`（401/403 语义修正 + 全局登录挂载）先行完成

**Goal:** 交付可复用的接口级权限校验依赖 `require_permission(code)`，按 PRD §6 映射表挂在全部 72 个业务端点上（挂载总表 72 行为唯一计数基准），无权限返回真实 HTTP 403；超管（is_superuser）豁免；权限判定每请求实时查库、动态生效。

**Architecture:** 前后端分离，本模块为纯后端横切层：新增依赖工厂挂到各模块 `api.py` 端点；权限集合沿"用户 → 角色 → 权限"selectin 关联每请求查库（PRD 方案 A，非 JWT 内嵌、非前缀拦截）。

**Tech Stack:** Python 3.13 + FastAPI + SQLAlchemy 2.0 async；JWT 认证（既有）。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md`

## 全局约束（摘自 PRD，逐字）

- 权限码字典：§5 的 31 个权限码为唯一字典（V1 Mock 25 条中 24 条进字典——`system:settings` 排除——另新增 7 个：`provider:read/create/update/delete`、`prompt:publish`、`tool:update`、`system:permission`）
- `require_permission(code)`：校验当前用户权限码集合是否包含 `code`，不满足 → **HTTP 403**（`HTTPException(403)`，响应体 `{"code": 403, "message": "无权限执行该操作"}`；不使用 `BizException`）
- 超管豁免：`is_superuser = true` 通过所有权限检查，无需角色分配
- 动态生效：权限判定以请求时刻查库结果为准（用户 → 角色 → 权限，selectin 加载），改完下一次请求即生效，无需重新登录
- 端点映射：与 PRD §6 映射表一一对应，实现时逐端点核对

## 现状与差距

| 项 | 现状（代码事实） | PRD 要求 | 差距 |
|---|---|---|---|
| 权限码字典 | `permissions` 表仅有 12 条旧种子（`user:list`、`agent:*` 通配符形式等，见 `init_data.py`） | §5 的 31 码字典 | 需换血，由 `seed-data-plan.md` 负责 |
| 权限校验依赖 | 不存在 | `require_permission(code)` | 需新建 |
| 端点权限挂载 | 72 个业务端点均无权限检查 | §6 映射表逐个挂载 | 需逐端点挂依赖 |
| 权限查询路径 | `User.roles`（selectin）、`Role.permissions`（selectin）已具备 | 每请求查库 | 无需改 ORM，直接可用 |
| 超管豁免 | `User.is_superuser` 字段已存在 | 检查前直接放行 | 需在依赖中实现 |

## 架构设计（本模块改动面）

**后端改动文件（2 类）：**

| 文件 | 职责 |
|---|---|
| `src/core/deps.py`（新增依赖） | `require_permission(code: str)` 依赖工厂：先取当前用户（复用 `get_current_user`）→ 超管直接放行 → 否则取用户 roles 的 permissions 权限码集合 → 不含 `code` 抛 `HTTPException(403)`。签名与实现要点：`require_permission("agent:create")` 返回一个 async 依赖函数，端点写法 `Depends(require_permission("agent:create"))` |
| `src/modules/*/api.py`（9 模块） | 各端点签名追加 `Depends(require_permission("<码>"))`；挂载清单见下表，权限码与 PRD §6 逐行一致 |

**端点挂载总表（72 个业务端点 ↔ 权限码，即 PRD §6 的执行 checklist，本表 72 行为唯一计数基准）：**

| 模块 | 端点 | 权限码 |
|---|---|---|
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
| | `PUT /knowledge-bases/{id}`、`PUT .../config`、`POST .../documents`、`DELETE .../documents/{id}`、`POST .../retry`、`PUT/DELETE .../segments/{id}` | `knowledge:update` |
| | `DELETE /knowledge-bases/{id}` | `knowledge:delete` |
| tool | `POST /tools` | `tool:create` |
| | `GET /tools`、`GET /tools/{id}` | `tool:read` |
| | `PUT /tools/{id}`、`POST /tools/{id}/enable`、`/disable`、`/test` | `tool:update` |
| | `DELETE /tools/{id}` | `tool:delete` |

**不挂载的端点（与 auth-plan 共用口径）：** 公开 4 端点（`/auth/login`、`/captcha`×2、`/health`）；`GET /users/me` 仅登录、不挂权限码。

**依赖顺序：** auth-plan（Task 1-3）→ 本计划 Task 1-3 → 授权回归。种子数据（seed-data-plan）与本计划并行可，验收前须完成。

## UI 设计（页面设计）

本模块无页面变更（前端按钮/菜单显隐由 `frontend-permission-plan.md` 负责）。静态原型基准：`docs/ui/v9_system.html`（用户/角色/权限管理页，展示"分配角色""分配权限"入口的形态）。验收口径：

```
┌─ 有权限用户 ─ 正常调接口，行为与现状一致 ┐
┌─ 无权限用户 ─ 调接口 → HTTP 403，响应体     │
│  {"code":403,"message":"无权限执行该操作"}  │
└─ 超管 ─ 任意端点通过，不查权限码 ───────────┘
```

## 数据库设计

**本模块无表结构变更。** 所需表（users/roles/permissions、user_roles、role_permissions）V1 已建好，权限码换血与角色绑定由 `seed-data-plan.md` 负责。

RBAC 关系模型示意（概念层，字段级 ER 见 `seed-data-plan.md`）：

```mermaid
classDiagram
    class User {
        +int id
        +str username
        +bool is_active
        +bool is_superuser
    }
    class Role {
        +int id
        +str code
        +str name
    }
    class Permission {
        +int id
        +str code
        +str name
    }
    User "1" --> "*" Role : 多对多 (user_roles)
    Role "1" --> "*" Permission : 多对多 (role_permissions)
```

## 任务清单（无代码，仅步骤与验收）

### Task 1: require_permission 依赖工厂（deps.py）

- 在 `src/core/deps.py` 新增 `require_permission(code)`：工厂返回 async 依赖；逻辑顺序：`get_current_user` → `user.is_superuser` 放行 → 汇总 `user.roles[].permissions[].code` 集合 → 不含 `code` 抛 `HTTPException(403, detail="无权限执行该操作")`
- 权限集合直接读 ORM selectin 关系，不新增查询接口、不加缓存（PRD §4 明确"若日后成为瓶颈再加短 TTL 缓存，不在本期"）
- **验证（PRD 验收 #2/#4）：** 仅含 `agent:read` 的角色用户 U：`GET /agents` 通过；`POST /agents` → HTTP 403；给 U 角色追加 `agent:create` 后不重登，下次 `POST /agents` 通过

### Task 2: 按挂载总表逐个挂依赖（9 模块 api.py）

- 上文"端点挂载总表"72 个端点逐端点追加 `Depends(require_permission("<码>"))`，以该表为 checklist 打勾
- 挂完自查：公开 4 端点与 `/users/me` 未被误挂；每端点权限码与 PRD §6 一致
- **验证（PRD 验收 #3）：** admin（超管）遍历总表抽查各模块端点均 200；无权限用户按总表逐模块抽查 403

### Task 3: 403 响应体与既有约定回归

- 确认 403 响应体为 `{"code":403,"message":"无权限执行该操作","data":null}`（依赖 auth-plan Task 1 的 HTTPException 整形器）；`BizException` 路径（HTTP 200 + 业务码）零变化
- **验证（PRD 验收 #8）：** `pytest` 全绿（测试统一用 admin token fixture）；V1 既有 CRUD 流程在 admin 账号下不回归

### Task 4: 提交与推送

- commit 消息由需求方指定；推送至 `github` 远程；被 auto mode 拦截时交由用户手动执行（流程见 CLAUDE.md「产物交付流程」）

## Review Focus（审查重点）

1. **挂载遗漏/错码**：72 端点逐一对照 PRD §6，重点易错位：`POST /providers/{id}/test` → `provider:update`（非 `provider:read`）、`POST /tools/{id}/test` → `tool:update`（PRD §10 决议 3）、agent 的 start/stop/publish/rollback 四个 POST → `agent:publish`（非 `agent:update`）
2. **误挂公开端点**：`/auth/login` 挂了 `get_current_user` 会死锁；`/users/me` 不得挂权限码（任何登录用户可访问）
3. **超管豁免短路**：`is_superuser` 判定必须在查权限之前，否则超管未分配角色时全 403（PRD 验收 #3）
4. **动态生效**：不得引入"登录时快照权限"的局部变量/模块级缓存，破坏 PRD 验收 #4
5. **403 不走 BizException**：若实现者图省事抛 `BizException(code=403)`，会被全局处理器压成 HTTP 200，前端 403 提示分支失效（FR-A4 明确禁用）
