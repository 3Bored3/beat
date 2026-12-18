# 认证模块（auth）实施计划书

> 模块：认证（Authentication）
> 依据 PRD：`docs/prd/PROJECT_SPEC_V2.md` §3.1（FR-A1 ~ FR-A4）
> 日期：2026-12-17
> 状态：待评审

**Goal:** 让 `/api/v1` 下所有业务接口强制登录校验，认证失败返回真实的 HTTP 401，使前端既有的 401 分支（清 token → 跳登录页）从死代码变为可用路径。

**Architecture:** 前后端分离：认证是横切关注点，后端改造 `src/core/deps.py` 的 `get_current_user` 与 `src/core/exceptions.py` 的异常处理链；前端不改登录流程本身（`authService`、`tokenStorage` 已具备），仅确认 401 行为与后端一致。

**Tech Stack:** Python 3.13 + FastAPI + Pydantic v2；JWT（HS256，30 分钟）；React 19 + Vite（前端）。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md`

## 全局约束（摘自 PRD，逐字）

- 登录流程不变：获取验证码 → 提交 `{username, password, captcha_key, captcha_code}` → 返回 JWT（30 分钟，HS256）；验证码存 Redis，5 分钟过期
- 公开接口仅 4 个：`POST /auth/login`、`GET /captcha`、`POST /captcha`、`GET /health`
- 认证失败与授权失败必须抛出 `HTTPException(401/403)`，响应体保持 `{"code": ..., "message": ...}` 结构；**其余业务异常维持 `BizException` → HTTP 200 的既有约定不变**（FR-A4）
- 登出：前端清本地 token，服务端无状态、不做 token 黑名单（FR-A3）
- 不实现：Refresh Token、长期会话、MFA（PRD §1.3 非目标）

## 现状与差距

| 项 | 现状（代码事实） | PRD 要求 | 差距 |
|---|---|---|---|
| 登录接口 | `POST /auth/login` 已可用（验证码 + bcrypt + JWT） | FR-A1 保持 | 无差距 |
| 登录校验挂载 | `get_current_user` 仅挂在 user（`/users/me`）与 knowledge（文档上传）两个端点 | FR-A2 全部业务接口强制 | 全库 76 个 `/api/v1` 路由端点中，3 个公开（`/auth/login`、`/captcha`×2；`/health` 在 `main.py` 根级）、1 个仅需登录（`/users/me`），**72 个端点**需挂 `get_current_user` + 权限码 |
| 当前用户信息 | `GET /users/me` 现状仅返回 `UserRead`（不含角色与权限） | FR-A5 响应含 `roles` + `permissions` | 需扩展 schema（本计划 Task 4） |
| 401 语义 | `get_current_user` 抛 `BizException(code=401)`，全局异常处理器压成 HTTP 200 | FR-A4 真实 HTTP 401 | 需改为 `HTTPException(401)` |
| 前端 401 处理 | `api/client.ts` 判断 `res.status === 401` → 清 token 跳 `/login`（现状是死代码） | FR-A4 保持 | 后端修正后自动生效，仅需回归验证 |

## 架构设计（本模块改动面）

**后端改动文件（5 处）：**

| 文件 | 职责 |
|---|---|
| `src/core/exceptions.py` | 保持 `BizException` → HTTP 200 处理器不变；新增对 `HTTPException` 的响应体整形：FastAPI 默认 401/403 响应体是 `{"detail": ...}`，需统一为 `{"code": 401, "message": "未登录或 token 已过期"}` 结构（前端 `apiClient` 读的是 `code`/`message` 字段） |
| `src/core/deps.py` | `get_current_user` 内部三处 `BizException(code=401)` 改抛 `HTTPException(status_code=401, detail=...)`；函数签名与返回类型（`User`）不变 |
| `src/modules/*/api.py`（9 个模块） | 各端点函数签名增加 `current_user: User = Depends(get_current_user)` 参数（挂载明细见 `rbac-plan.md`，本计划只负责认证维度） |
| `src/modules/user/api.py` + `schema.py` + `service.py` | `/users/me` 响应 schema 扩展为 `MeResponse`（用户信息 + `roles` + `permissions`，FR-A5），见 Task 4 |

**前端改动：** 无代码改动。`app/src/services/api/client.ts`（401 分支）与 `app/src/services/auth.ts`（登出清 token）沿用现状，作为回归验证对象。

**依赖顺序：** 本模块先行（401 语义 + 挂载）→ 授权模块（`rbac-plan.md`）在同一批端点上追加 `require_permission` 依赖 → 前端回归。

## UI 设计（页面设计）

本模块无页面变更。认证交互沿用 V1 登录页（`app/src/pages/Login.tsx`）：验证码图片点击刷新、登录失败按响应 `message` 提示（"用户不存在"/"密码错误"等）。静态原型基准：`docs/ui/v1_dashboard.html` 侧边栏顶部用户区（头像下拉：个人信息/个人设置/退出）。

验收口径（无新 UI）：

```
┌─ 未登录访问受保护路由 ──────────────────────────────┐
│  AuthGuard 检测无 token → 重定向 /login（V1 已有）    │
│  已登录但 token 过期 → apiClient 收到 HTTP 401        │
│  → 清 token → 跳转 /login（本模块使其真正生效）        │
└──────────────────────────────────────────────────────┘
```

## 数据库设计

本模块**无表结构变更**、无种子数据变更。RBAC 表（users/roles/permissions 及两张关联表）的物理 ER 图在 `seed-data-plan.md` §数据库设计 中给出，本模块不涉及。

## 任务清单（无代码，仅步骤与验收）

### Task 1: 401/403 响应体整形（exceptions.py）

- 在 `register_exception_handlers` 中为 `HTTPException` 注册处理器：响应体为 `{"code": <status_code>, "message": <detail 字符串>, "data": null}`，HTTP 状态码保持原值（401/403）
- 不改动 `BizException` 处理器（HTTP 200 + 业务码约定）
- **验证：** 手工起服务后，构造任一 401 请求，观察响应体字段与 `{"code":200,"message":"success","data":...}` 通用结构对齐；`pytest` 全绿

### Task 2: get_current_user 改抛 HTTPException（deps.py）

- 三处分支（token 无效/过期、用户不存在、账号禁用）改抛 `HTTPException(401, detail=...)`，message 文案保持现状（"未登录或 token 已过期"等）
- 签名不变：仍返回 `User`；`oauth2_scheme` 提取 token 的行为不变
- **验证：** 不带 token 请求 `GET /api/v1/agents` → 得到 **HTTP 401**（非 200）；伪造 token、过期 token 同样 401；正常 token 通过

### Task 3: 全部业务端点挂载登录校验（9 模块 api.py）

- 在 9 个业务模块（user、role、permission、agent、model、provider、prompt、knowledge、tool）的 72 个业务端点签名上追加 `Depends(get_current_user)`；明细映射以 `rbac-plan.md` 的端点清单为准（两处共用同一张 checklist，以该表行数为计数基准）
- 公开 4 端点与 `GET /users/me`（仅需登录、无需权限码）不在授权计划范围内额外处理
- **验证（对应 PRD 验收 #1）：** 抽 3 个不同模块的非公开端点（如 `GET /agents`、`DELETE /models/{id}`、`PUT /prompts/{id}`）不带 token 请求，均 HTTP 401

### Task 4: /users/me 响应 schema 扩展（FR-A5，user 模块）

- `GET /api/v1/users/me`（`src/modules/user/api.py:46-51`）响应替换为新 schema：用户信息 + `roles`（角色列表）+ `permissions`（权限码字符串列表，如 `["agent:read", "agent:delete"]`）；配套改 `src/modules/user/schema.py`（新增 `MeResponse` 类）与 `src/modules/user/service.py`（汇总 `user.roles[].permissions[].code`，与 `require_permission` 的判定口径同源，保证一致）
- 该端点本身仅挂 `get_current_user`（登录即可，不挂权限码）
- **验证（对应 PRD 验收 #5）：** 以仅持 `agent:read` 的用户 U 调 `GET /users/me`，响应含 `roles` 与 `permissions` 字段且与实际授权一致

### Task 5: 前端认证回归（无代码改动）

- 真实模式（`VITE_USE_MOCK=false`）走完整登录：验证码 → 登录 → 进入工作台
- 手动把 localStorage 中 token 改无效 → 触发任一页面数据请求 → 观察自动跳转 `/login`
- 登出 → token 清除 → 访问受保护路由被拦截
- **验证（对应 PRD 验收 #8 回归项）：** 上述三条路径均正常；Mock 模式登录/页面不回归

### Task 6: 提交与推送

- commit 消息由需求方指定；推送至 `github` 远程（`3Bored3/beat`）；若被 auto mode 拦截则交由用户手动执行（流程见 CLAUDE.md「产物交付流程」）

## Review Focus（审查重点）

1. 异常处理器新增后，**既有 `BizException` 行为零变化**（HTTP 200 + 业务码）——实现者误改处理器顺序或覆盖面即回归事故
2. `HTTPException` 响应体字段必须与 `apiClient` 解析的 `code`/`message` 对齐——字段名写错（如残留 `detail`）前端提示语会显示异常
3. 72 个端点挂载是否**漏挂**——以 `rbac-plan.md` 挂载总表逐端点核对，重点易漏：`GET /users`（列表）与 `GET /users/search`、知识库的文档/分段 GET 端点
4. 公开 4 端点是否被误挂——`/auth/login`、`/captcha`、`/health` 挂了 `get_current_user` 会形成"登录需要已登录"死锁
5. FR-A5 的 `MeResponse.permissions` 汇总口径须与 `require_permission` 判定同源（同一 selectin 查询路径）——两处口径不一致会导致"me 显示有权、接口却 403"
