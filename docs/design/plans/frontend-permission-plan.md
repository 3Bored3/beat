# 前端权限感知 实施计划书

> 模块：前端权限感知（Frontend Permission Awareness）
> 依据 PRD：`docs/prd/PROJECT_SPEC_V2.md` §3.3（FR-F1 ~ FR-F5）
> 日期：2026-12-17
> 状态：待评审
> 前置依赖：`auth-plan.md`（401 生效）与后端 `GET /users/me` 新 schema（FR-A5）；`rbac-plan.md`（403 语义）

**Goal:** 登录后拉取当前用户权限码并做单例存储；侧边栏菜单与操作按钮按权限码显隐；403 统一提示；后端 403 作为最终防线可被前端优雅承接。

**Architecture:** 前后端分离，本模块全部改动在前端（React 19 + TS 严格模式）：`services/` 层加一个权限单例，`layouts/DashboardLayout.tsx` 菜单过滤，各 `pages/` 操作按钮条件渲染；`apiClient` 增加 403 分支。权限数据来自后端 `GET /users/me`（新增 `roles` + `permissions` 字段）。

**Tech Stack:** React 19、TypeScript strict、Vite 7、shadcn/Radix；状态管理沿用 useState + 模块级单例（PRD FR-F1 明确"无需全局状态库"）。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md`

## 全局约束（摘自 PRD，逐字）

- 登录成功（真实 API 模式）后调用 `GET /users/me`，把权限码列表存入应用内单一状态（模块级单例即可，无需全局状态库）；Mock 模式下返回全量权限码
- 菜单显隐按 PRD §6 前端菜单对照表：工作台/个人信息/个人设置登录即可见；各模块菜单按 `:read` 码；系统管理子菜单对无任何 `system:*` 权限的用户整体隐藏
- 无权限则**不渲染按钮**（403 是兜底，不是交互）
- `apiClient` 收到 HTTP 403 时统一提示"无权限执行该操作"（toast 或现有错误提示机制），**不跳转登录页**
- 不做路由级守卫（`AuthGuard` 只管登录态）；手输 URL 访问无权限页面由接口 403 提示承接

## 现状与差距（已核实前端源码）

| 项 | 现状（代码事实） | PRD 要求 | 差距 |
|---|---|---|---|
| 权限数据源 | `GET /users/me` 仅返回 `UserRead`（无 roles/permissions） | FR-A5 新 schema | 后端改造（auth-plan），前端消费 |
| 权限存储 | 无。`auth.ts` 仅 mock/api 切换 + 类型导出；`tokenStorage` 只管 token | FR-F1 权限码单例 | 需新建权限单例（如 `services/permission.ts`） |
| 菜单显隐 | `DashboardLayout.tsx:34-52`：`menuItems`（8 项，含"对话日志"）与 `systemMenuItems`（7 项）静态数组全量渲染 | FR-F2 按权限过滤 | 需给菜单项加权限码字段 + 过滤逻辑 |
| 按钮显隐 | 各 `pages/` 操作按钮无条件渲染 | FR-F3 按权限码条件渲染 | 逐页面改造 |
| 403 处理 | `client.ts:handleResponse` 无 403 分支——`!res.ok` 走通用 `API Error: 403` | FR-F4 统一提示不跳登录 | 需加 403 分支（401 分支已存在且正确） |
| 路由守卫 | `AuthGuard.tsx` 仅查 `isLoggedIn()`（token 存在即放行） | FR-F5 保持不动 | 无差距 |

**关键核实点**：`client.ts` 的 401 分支（清 token → `window.location.href = '/login'`）现状即 PRD 要求形态，auth-plan 后端修正后自动生效，本模块**只加 403 分支**，401 不动。

## 架构设计（改动面）

**前端改动文件：**

| 文件 | 职责 |
|---|---|
| `app/src/services/permission.ts`（新建） | 权限单例：`loadPermissions()`（调 `GET /users/me`，Mock 模式返回全量码）、`hasPermission(code)`、`hasAnyPermission(codes[])`；模块级变量缓存，登录调用一次。Mock 全量码 = PRD §5 的 31 码 |
| `app/src/services/api/system.ts`（修改） | 现有 `getCurrentUser(): Promise<BackendUser>`（`api/system.ts:59-60`，调 `/users/me`）返回类型扩展为 `MeResponse`（用户信息 + `roles[]` + `permissions[]`），镜像后端新 schema；**不新建 `api/user.ts`**（该文件不存在，me 调用现状在 system.ts） |
| `app/src/services/api/client.ts`（修改） | `handleResponse` 增加 403 分支：抛 `Error('无权限执行该操作')` 且不触碰 token/跳转；调用侧用现有错误提示机制（`toast`）承接 |
| `app/src/pages/Login.tsx`（修改） | 登录成功后（真实模式）调 `loadPermissions()` 再跳转 |
| `app/src/layouts/DashboardLayout.tsx`（修改） | `menuItems`/`systemMenuItems` 每项加 `perm` 字段（对照下表），渲染前 `hasPermission` 过滤；系统管理子菜单整体无 `system:*` 时隐藏 |
| 各 `app/src/pages/<module>/List.tsx`、`Detail.tsx`（修改） | 操作按钮条件渲染：新增/编辑/删除/发布/启停/重试对应权限码 |

**菜单 ↔ 权限码对照（执行 FR-F2，与 PRD §6 一致）：**

| 菜单项（现有 label） | 权限条件 |
|---|---|
| 工作台、个人信息、个人设置 | 无条件（登录即可） |
| Agent管理 | `agent:read` |
| 模型管理 | `model:read` 或 `provider:read`（仅 `provider:read` 时模型列表/详情入口隐藏，供应商子页保留——PRD 修订口径） |
| Prompt管理 | `prompt:read` |
| 知识库 | `knowledge:read` |
| 工具管理 | `tool:read` |
| 对话日志 | `conversation:read` |
| 数据统计 | `analytics:read` |
| 系统管理-用户/角色/权限 | `system:user` / `system:role` / `system:permission`；三个子项全不满足时"系统管理"整个子菜单隐藏 |
| API密钥/审计日志/告警规则/系统配置 | 保留现状（对应后端模块未落地，随后续版本挂权限） |

**按钮 ↔ 权限码对照（执行 FR-F3 的典型映射）：**

| 按钮/操作 | 权限码 |
|---|---|
| 各模块"新增/创建" | 对应 `:create` |
| 各模块"编辑" | 对应 `:update` |
| 各模块"删除"（含确认对话框触发） | 对应 `:delete` |
| Agent 启动/停止/发布/回滚 | `agent:publish` |
| Prompt 发布/回滚 | `prompt:publish` |
| 工具 启用/禁用/测试 | `tool:update` |
| 文档重试 | `knowledge:update` |
| 供应商测试连接 | `provider:update` |

## UI 设计（页面设计）

本模块不改页面布局与视觉，只改"可见性"。静态原型基准：`docs/ui/v1_dashboard.html` 侧边栏（显隐前后对比基准）与 `docs/ui/v9_system.html` 系统管理子菜单。

验收形态（以仅持 `agent:read` 的用户 U 为例）：

```
侧边栏（U 登录）                    操作区（Agent 列表页，U 视角）
┌──────────────────────┐            搜索框 [____]        (+ 新增Agent 按钮：隐藏)
│ 工作台               │            ┌─────────────────────────────┐
│ Agent管理            │            │ 名称   状态   操作(每行)     │
│ 模型管理(仅供应商子页)│            │ ...  [编辑:隐藏][删除:隐藏]  │
│ 知识库              │            └─────────────────────────────┘
│ 工具管理             │
│ (Prompt/对话/统计/系统管理: 隐藏) │
└──────────────────────┘
直接调 API 强删 → HTTP 403 → 页面 toast "无权限执行该操作"（不跳登录）
```

交互规则：

- 按钮"不渲染"而非"置灰禁用"（PRD 原文：无权限则不渲染按钮）
- 403 toast 文案固定"无权限执行该操作"，样式沿用现有错误提示机制，不新增视觉组件
- Mock 模式（全量权限）下所有菜单与按钮全显，行为与 V1 完全一致——保证回归

## 数据库设计

本模块**无数据库改动**。权限码消费方视角的"表"仅为后端 `permissions` 表（31 码，由 `seed-data-plan.md` 保证），ER 基准见该计划书 §数据库设计。

## 任务清单（无代码，仅步骤与验收）

### Task 1: 权限单例 + me 接口对接（services 层）

- 新建 `app/src/services/permission.ts`：`loadPermissions()`、`hasPermission(code)`、`hasAnyPermission(codes[])`；`api/system.ts` 的 `getCurrentUser()` 返回类型扩展为 `MeResponse`（`roles[]`、`permissions[]` 镜像后端 schema；不新建 `api/user.ts`，该文件不存在）
- Mock 分支返回 31 码全量；真实分支拉 `GET /users/me`
- **验证：** `npm run lint` + `npm run build` 通过；Mock 模式 `hasPermission('agent:read')` 为 true

### Task 2: 登录链路接入（Login.tsx）

- 登录成功后调用 `loadPermissions()`（真实模式），再执行既有跳转逻辑；失败提示沿用现状
- **验证（PRD 验收 #6 前半）：** 真实模式以 U（仅 `agent:read`）登录 → 侧边栏仅显示"工作台/Agent管理/知识库/工具管理"中 U 有权的项（U 只有 agent:read，则仅 Agent管理 一个模块菜单 + 工作台）

### Task 3: 侧边栏菜单过滤（DashboardLayout.tsx）

- 按"菜单 ↔ 权限码对照"给 `menuItems`/`systemMenuItems` 加 `perm` 字段并过滤；系统管理子菜单全不满足时整体隐藏（含子菜单展开按钮）
- **验证（PRD 验收 #6）：** U 视角侧边栏形态与上方验收形态一致；admin（超管，全量权限）视角全显，与 V1 无差异

### Task 4: 操作按钮条件渲染（各 pages）

- 按"按钮 ↔ 权限码对照"改造 agent/model/provider/prompt/knowledge/tool 模块的 List/Detail 页操作按钮（含删除确认对话框的触发按钮）
- **验证（PRD 验收 #6）：** U 的 Agent 列表页无"新增 Agent"/"编辑"/"删除"按钮；强删（直接 curl API）得 403，页面出现"无权限执行该操作"提示且**停留当前页**

### Task 5: 403 统一提示（client.ts）

- `handleResponse` 加 403 分支：`throw new Error('无权限执行该操作')`，不清 token、不跳登录；确认现有 toast/错误承接机制能显示该文案
- 插入位置必须显式遵守：在 401 判断**之后**、`if (!res.ok)` 通用分支**之前**（`client.ts` 现状为 401 分支直接接 `!res.ok` 通用 throw，403 会被后者短路成 "API Error: 403"）
- 401 分支保持原样（清 token → `/login`）
- **验证：** 构造 403 响应（后端 rbac 生效后用无权限账号触发），前端 toast 文案正确；401 行为回归（无效 token → 跳登录页）

### Task 6: 回归与提交推送

- Mock 模式全流程回归（登录、菜单、各页面操作全显，行为与 V1 一致）；`npm run lint` 与 `npm run build` 通过（TS strict）
- commit 消息由需求方指定；推送 `github` 远程；被 auto mode 拦截时交由用户手动执行

## Review Focus（审查重点）

1. **权限单例缓存时机**：`loadPermissions` 必须在登录成功后调用；若用户 token 过期被 401 清掉再重新登录，需重新拉取（缓存不得跨登录复用旧权限）
2. **"或"条件菜单**：模型管理菜单的 `model:read OR provider:read` 与子入口分别控制，是最容易实现成"全有或全无"的点
3. **401/403 分支互扰**：403 分支里误清 token 会导致无权限用户被误踢去登录页（PRD 明确 403 不跳转）；401 分支不得被 403 逻辑短路
4. **TS strict 兼容**：`MeResponse` 新增可选/必有字段与既有 `UserRead` 前端类型的关系（镜像后端新 schema），`noUnusedLocals` 下改造旧引用不得留死代码
5. **Mock 回归**：Mock 全量权限码必须是 31 码（与 PRD §5 一致），少一个码对应按钮在 Mock 下就会异常隐藏
