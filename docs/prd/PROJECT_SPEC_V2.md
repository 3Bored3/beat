# 辰光Agent平台 — 需求文档 V2（PRD）：RBAC 认证与授权

> 基于 `docs/PROJECT_SPEC.md` 修订。本文档定义 V2 版本新增的 RBAC（基于角色的访问控制）需求，是对 V1 规格的功能增量；V1 中已描述且未变更的内容不在此重复。

| 项目 | 内容 |
|------|------|
| 文档版本 | V2.0 |
| 状态 | 已评审通过（含一轮独立审查 + 需求方复审，见 §10） |
| 日期 | 2026-12-17 |
| 适用范围 | 辰光Agent平台（前后端） |

---

## 1. 背景与目标

### 1.1 现状

项目 V1 已完成：用户/角色/权限三张表的 ORM 与 CRUD 接口（`src/modules/user`、`role`、`permission`）、JWT 登录认证（`src/modules/auth`、`captcha`）、前端登录页与路由守卫。

但存在两个缺口：

1. **认证未全覆盖**：`get_current_user` 依赖仅挂在用户、知识库两个模块上，Agent、模型、Prompt、工具、供应商等其余业务接口未登录即可调用。
2. **授权未落地**：角色-权限分配接口（`PUT /roles/{id}/permissions`）已存在，但没有任何接口检查当前用户是否拥有某权限码，"授权"只是数据维护，无实际拦截。

### 1.2 本期目标

- **认证（Authentication）**：所有业务接口强制登录校验，未登录/登录失效统一返回 401。
- **授权（Authorization）**：接口级权限控制——每个业务端点绑定一个权限码（如 `agent:delete`），无权限返回 403；超管账号豁免检查。
- **前端权限感知**：登录态下拉取当前用户权限码列表，侧边栏菜单与操作按钮按权限显隐；后端 403 是最终防线。

### 1.3 非目标（本期不做）

| 项 | 说明 |
|----|------|
| 智能助手 | 独立功能，后续版本实现 |
| Refresh Token / 长期会话 | JWT 保持 30 分钟有效期，过期重新登录 |
| 数据行级权限 | 只做"能否操作"（功能级），不做"能看哪些数据"（数据级） |
| API Key 管理、审计日志、告警规则、系统配置 | V1 待实现清单中的系统扩展，与本 PRD 解耦 |
| 多因子认证（MFA） | 不做 |
| 权限变更的实时推送 | 权限以每次请求查库结果为准，改完下一次请求即生效，无需推送 |

---

## 2. 术语与角色模型

RBAC 模型沿用 V1 数据模型：

```
User ──M:N── Role ──M:N── Permission
        (user_roles)    (role_permissions)
```

- **权限码（Permission Code）**：格式 `<模块>:<操作>`，如 `agent:delete`、`system:role`。权限码是前后端共用的唯一标识。
- **超级管理员**：`users.is_superuser = true`。超管拥有全部权限，授权检查直接放行，不受角色分配影响。
- **内置角色**：`admin`（拥有全部权限码，is_superuser 用户不依赖该角色）、`operator`（业务模块全部读写权限 + 系统只读）、`viewer`（全部 `:read` 权限）。具体角色初始化见 §7。

---

## 3. 功能需求

### 3.1 认证

| 编号 | 需求 | 说明 |
|------|------|------|
| FR-A1 | 登录 | 保持 V1 流程：获取验证码 → 提交 `{username, password, captcha_key, captcha_code}` → 校验通过返回 JWT（30 分钟，HS256）。验证码存 Redis，5 分钟过期 |
| FR-A2 | 全局登录强制 | **所有** `/api/v1` 下的业务接口（user、role、permission、agent、model、provider、prompt、knowledge、tool）必须携带 `Authorization: Bearer <token>`。缺失/无效/过期 → **HTTP 401**。公开接口仅：`POST /auth/login`、`GET /captcha`、`POST /captcha`、`/health` |
| FR-A3 | 登出 | 前端清除本地 token（服务端无状态，不做 token 黑名单）。前端登出后回到 `/login` |
| FR-A4 | 401 处理 | 前端 `apiClient` 收到 **HTTP 状态 401** 时清除 token 并跳转 `/login`。⚠️ 现状 `get_current_user` 抛 `BizException(code=401)`，经全局异常处理器后 HTTP 恒为 200（`src/core/exceptions.py`），前端 401 分支（`client.ts` 判断 `res.status === 401`）实际是死代码。**本期必须修正**：认证失败（401）与授权失败（403）改为抛出 `HTTPException(status_code=401/403)`（响应体保持 `{"code":..., "message":...}` 结构），其余业务异常维持 `BizException` → HTTP 200 的既有约定不变 |
| FR-A5 | 当前用户信息 | `GET /api/v1/users/me`（已存在，现状仅返回 `UserRead`，**不含角色与权限**）响应替换为新 schema：用户信息 + **`roles`**（角色列表）+ **`permissions`**（权限码字符串列表，如 `["agent:read", "agent:delete"]`）。前端登录后立即调用一次，本地保存 |

### 3.2 授权

| 编号 | 需求 | 说明 |
|------|------|------|
| FR-R1 | 权限码字典 | 以 §5 的 31 个权限码为唯一字典（V1 前端 Mock 25 条中 24 条进字典——`system:settings` 因模块未实现被排除——另新增 7 个：`provider:read/create/update/delete`、`prompt:publish`、`tool:update`、`system:permission`）。数据库 `permissions` 表种子数据与字典关系见 §7 |
| FR-R2 | 接口级检查 | 后端提供可复用的权限校验依赖 `require_permission(code)`：挂在端点上，校验当前用户的权限码集合是否包含 `code`，不满足 → **HTTP 403**（`HTTPException(403)`，响应体 `{"code": 403, "message": "无权限执行该操作"}`，与 FR-A4 的 401 处理方式一致；不使用 `BizException`，避免被全局处理器压成 HTTP 200）。每个端点显式声明所需权限码，与 §6 映射表一一对应 |
| FR-R3 | 超管豁免 | `is_superuser = true` 的用户通过所有权限检查，无需角色分配 |
| FR-R4 | 动态生效 | 权限判定以请求时刻查库结果为准（用户 → 角色 → 权限，selectin 加载）。管理员调整角色权限或用户角色后，该用户**下一次请求即生效**，无需重新登录 |
| FR-R5 | 端点映射 | 各端点与权限码的对应关系见 §6，实现时逐端点核对 |

### 3.3 前端权限感知

| 编号 | 需求 | 说明 |
|------|------|------|
| FR-F1 | 权限码获取与存储 | 登录成功（真实 API 模式）后调用 `GET /users/me`，把权限码列表存入应用内单一状态（模块级单例即可，无需全局状态库）。Mock 模式下返回全量权限码 |
| FR-F2 | 菜单显隐 | `DashboardLayout` 侧边栏：菜单项与权限码对应（见 §6 前端对照列），用户不具备某模块任一相关权限时隐藏该菜单。"工作台"对任何登录用户可见 |
| FR-F3 | 按钮显隐 | 列表/详情页的操作按钮按权限码控制显隐，典型：新增（`:create`）、编辑（`:update`）、删除（`:delete`）、发布/启停（`agent:publish`、`tool:update`、`prompt:publish`）、重试文档（`knowledge:update`）。无权限则不渲染按钮（403 是兜底，不是交互） |
| FR-F4 | 403 提示 | `apiClient` 收到 403 时统一提示"无权限执行该操作"（toast 或现有错误提示机制），不跳转登录页 |
| FR-F5 | 路由 | 不额外做路由级守卫（`AuthGuard` 只管登录态）。用户手输 URL 访问无权限页面时，页面加载接口 403 给出提示；本期可接受 |

---

## 4. 方案选型（Approaches）

授权检查的三种实现路线：

| 方案 | 说明 | 取舍 |
|------|------|------|
| **A. 每端点显式依赖（选定）** | 依赖工厂 `require_permission(code)`，端点签名中 `Depends(require_permission("agent:create"))` | 每个接口需要什么权限一目了然，可精确到"读/写分离"（同前缀 GET 用 `:read`、DELETE 用 `:delete`），OpenAPI 文档可描述。代价是样板代码多（全库 76 个端点中约 71 个需逐个挂） |
| B. 路由前缀统一拦截 | 中间件按 URL 前缀推权限 | 样板少，但无法表达同前缀下不同操作的权限差异，与"接口级粒度"目标冲突，弃 |
| C. 权限编码进 JWT | 登录时把权限码写入 token payload，校验不查库 | 性能好，但角色权限调整后需重新登录才生效，违背 FR-R4，弃 |

选定 **A**。判定开销为每请求一次"用户 → 角色 → 权限" selectin 查询，本项目规模下可接受；若日后成为瓶颈，再加短 TTL 缓存，不在本期。

---

## 5. 权限码字典（31 个）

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

---

## 6. 端点 ↔ 权限码映射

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

**预留（后端未实现，前端页面当前为 Mock）**：对话日志相关端点 → `conversation:read`；数据统计相关端点 → `analytics:read`。模块落地时按此映射接入。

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

---

## 7. 数据与种子数据

1. `permissions` 表种子数据：包含 §5 全部 **31 个**权限码。
2. 内置角色种子（与权限码的绑定关系）：
   - `admin` 角色：绑定全部 31 个权限码；
   - `operator` 角色：agent/model/provider/prompt/knowledge/tool 六个业务模块的全部权限码（共 26 个）+ 无 `system:*`；
   - `viewer` 角色：全部 `:read` 权限码（8 个）。
3. **遗留数据处置（重要）**：`init_data.py` 现状存在一批与 §5 字典不重合的旧种子——`user:list/create/update/delete`、`role:list`、`role:assign`、`permission:list` 及 `agent:*`、`model:*` 等通配符形式的权限码（共 12 条），且旧角色绑定为 admin→全部旧码、operator→仅 3 个 list 码，也无 `viewer` 角色。本期处置：
   - **删除**这 12 条旧权限码及其在 `role_permissions` 中的全部绑定；
   - 按本 §7.2 重新绑定 admin/operator，并**新建** viewer 角色；
   - 改造 `init_data.py` 的幂等逻辑：权限与角色种子不再被"库里已有用户"门禁整体跳过，须做到"按 code 幂等补种 + 按 code 清理非字典内的遗留码"。
4. 演示账号 `admin` 保持 `is_superuser = true`，走 FR-R3 豁免路径，不依赖角色。
5. Alembic 迁移：如需要，仅涉及种子数据（无表结构变更）；遗留清理建议放在 `init_data.py` 而非迁移脚本（可重复执行、幂等）。

---

## 8. 验收标准

1. **认证覆盖**：任选一个非公开端点（如 `GET /api/v1/agents`）不带 token 请求 → **HTTP 401**（响应体 `code` 亦为 401）；带过期/伪造 token → HTTP 401。
2. **授权生效**：由 admin（超管豁免）为新建用户 U 创建并分配一个仅含 `agent:read` 的角色：U 调 `GET /agents` 通过；`POST /agents` → **HTTP 403**；`DELETE /agents/{id}` → HTTP 403。
3. **超管豁免**：`admin`（is_superuser）调用 §6 中任意端点均通过。
4. **动态生效**：给 U 的角色追加 `agent:create` 后（不重新登录），U 下一次 `POST /agents` 即通过。
5. **当前用户信息**：`GET /users/me` 响应含 `roles` 与 `permissions` 字段，且与 U 实际授权一致。
6. **前端显隐**：U 登录后，侧边栏只见"Agent管理"（有 agent:read）等已授权模块；Agent 列表页无"删除 Agent"按钮；直接调 API 强删收到 HTTP 403 并出现无权限提示而非登录跳转。
7. **种子数据**：执行 `init_data.py` 后，`permissions` 表恰好为 §5 的 31 个码（12 条旧遗留码已清理），operator 绑定 26 个业务码，viewer 存在且绑定 8 个 `:read` 码；重复执行幂等无副作用。
8. **回归**：V1 既有功能（登录、验证码、各模块 CRUD、前端 Mock 模式）不回归；`pytest` 全绿（测试统一使用 admin token fixture）。

---

## 9. 风险与约束

- **存量调用方**：给原本无鉴权的接口加鉴权后，所有脚本/测试直连 API 的用法需要带 token（测试中统一用 admin token fixture）。属预期行为，需在提交说明中注明。
- **Mock 模式隔离**：前端 Mock 模式下无真实 403；权限相关验收以真实 API 模式（`VITE_USE_MOCK=false`）为准。
- **样板代码量**：全库 76 个端点中约 71 个需挂权限依赖（扣除 4 个公开端点与仅登录的 `/users/me`），是机械工作但需逐端点核对 §6 表，建议实现时以映射表为 checklist。
- **遗留种子数据**：`init_data.py` 现存 12 条旧权限码与旧角色绑定，按 §7.3 处置（删除 + 重绑 + 改造幂等逻辑）；执行前建议先备份数据库。
- **conversation/analytics 前端仍为 Mock**：这两个菜单的权限码本期只预置，页面逻辑不改。

---

## 10. 评审决议（2026-12-17 需求方确认）

1. `user` 模块管理操作统一用一个 `system:user` 码，本期不拆"用户查看 vs 用户管理"——**已接受**。
2. 检索测试（`POST .../retrieval-test`）归入 `knowledge:read`（只读探测，不修改数据）——**已接受**。
3. 工具测试调用（`POST /tools/{id}/test`）归入 `tool:update`（测试会真实执行工具）——**已接受**。

---

## 附录：与 V1 规格（PROJECT_SPEC.md）的对应关系

| V1 章节 | V2 变化 |
|---------|---------|
| 3.5 认证机制 | 扩展为 FR-A2 全局强制；新增 FR-A5 `permissions` 字段 |
| 3.6 数据模型关系 | 不变；`permissions` 从"仅管理页面维护"升级为"请求级校验依据" |
| 九、待实现功能清单 | 追加 RBAC 授权落地；智能助手保持"后续" |
| 十、API 接口规范 | 新增 401/403 语义；新增 `GET /users/me` 响应扩展 |
