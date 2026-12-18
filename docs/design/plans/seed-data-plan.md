# 种子数据与遗留清理 实施计划书

> 模块：种子数据（Seed Data & Legacy Cleanup）
> 依据 PRD：`docs/prd/PROJECT_SPEC_V2.md` §5（权限码字典）、§7（数据与种子数据）
> 日期：2026-12-17
> 状态：待评审
> 前置依赖：无独立依赖；须在 `rbac-plan.md` 验收（403 判定）前完成，因判定依赖 31 码字典就位

**Goal:** 让 `permissions` 表成为 PRD §5 的 31 码唯一字典，内置角色 admin/operator/viewer 按 §7.2 绑定到位，12 条旧遗留权限码与其绑定被清理，且全流程幂等可重复执行。

**Architecture:** 前后端分离：改动全部在后端引导脚本 `init_data.py`（根目录，本地开发免 Docker 入口），无 ORM 模型变更、无 Alembic 结构迁移（PRD §7.5：遗留清理放 `init_data.py` 而非迁移脚本）。

**Tech Stack:** Python 3.13 + SQLAlchemy 2.0 async（本地 `sqlite+aiosqlite` / Docker 模式 MySQL 8.4）；`bootstrap_db.py` 负责建库/迁移/重建。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md`

## 全局约束（摘自 PRD，逐字）

- 字典共 31 条：〔沿〕24 条 + 〔新〕7 条（`provider:read/create/update/delete`、`prompt:publish`、`tool:update`、`system:permission`）；`system:settings` 不进字典、不进种子
- `admin` 角色绑定全部 31 码；`operator` 绑定六个业务模块全部 26 码（agent 5 + model 4 + provider 4 + prompt 5 + knowledge 4 + tool 4）+ 无 `system:*`；`viewer` 绑定全部 8 个 `:read` 码
- 遗留处置：删除 12 条旧权限码及其在 `role_permissions` 的全部绑定；改造幂等逻辑使权限与角色种子不再被"库里已有用户"门禁整体跳过，做到"按 code 幂等补种 + 按 code 清理非字典内的遗留码"
- 演示账号 `admin` 保持 `is_superuser = true`，走超管豁免路径，不依赖角色
- 执行前建议先备份数据库（PRD §9）

## 现状与差距（已核实 `init_data.py` 源码）

| 项 | 现状（`init_data.py:26-44, 458-497`） | PRD §7 要求 | 差距 |
|---|---|---|---|
| 权限种子 | `PERM_DEFS` 仅 12 条：`user:list/create/update/delete`、`role:list/assign`、`permission:list`、`agent:*`、`model:*`、`prompt:*`、`knowledge:*`、`tool:*`（通配符形式） | 31 码字典 | 12 条全部非字典码，需清理；31 码需补种 |
| 角色种子 | `ROLE_DEFS` 仅 `admin`、`operator` 两个 | admin/operator/viewer 三个 | 缺 `viewer` |
| 角色绑定 | admin→全部 12 旧码；operator→仅 3 条（`user:list`、`role:list`、`permission:list`，经 `viewer_perms` 集合） | 见"全局约束" | 两套绑定全部要重做 |
| 幂等门禁 | `seed_auth` 首行 `if await _count(db, User): return` —— 库里有用户即整段跳过 | 权限/角色种子须独立幂等 | 门禁拆掉：用户创建保持门禁，权限/角色改为按 code 幂等 |

## 架构设计（改动面）

**改动文件（1 处 + 1 处调用链确认）：**

| 文件 | 职责 |
|---|---|
| `init_data.py` | `PERM_DEFS` 替换为 31 码字典（code/name/description 与 PRD §5 表逐行一致）；`ROLE_DEFS` 增加 `viewer`；`seed_auth` 拆为"用户（保持门禁）+ 权限与角色（按 code 幂等，不受用户门禁影响）"两段；新增清理步骤：删除 `code NOT IN (31 码)` 的 `permissions` 行及其 `role_permissions` 绑定（外键 `ondelete=CASCADE` 已具备，删除权限行自动清绑定，仍建议显式删除以防环境差异） |
| `bootstrap_db.py` / `start.bat`（只读确认） | 确认调用链：`start.bat` → `bootstrap_db.py`（建库/迁移）→ `init_data.py`；改造后重复执行 `init_data.py` 无副作用（幂等验收，PRD 验收 #7） |

**种子数据规格（实现依据，逐行对照 PRD §5/§7）：**

- 31 码：agent×5（read/create/update/delete/publish）、model×4、provider×4（read/create/update/delete）、prompt×5（含 publish）、knowledge×4、tool×4（read/create/update/delete）、conversation:read、analytics:read、system:user、system:role、system:permission
- 角色绑定：admin = 全部 31；operator = 上述 26 个业务码；viewer = agent:read、model:read、provider:read、prompt:read、knowledge:read、tool:read、conversation:read、analytics:read（8 个）
- 演示用户 `admin`/`123456`：保持 `is_superuser=True`，维持绑定 admin 角色（现状行为，不破坏既有账号）

## UI 设计（页面设计）

本模块无页面变更。相关 UI 现状（供验收参照）：`docs/ui/v9_system.html` 中"权限管理"页表格展示的权限条目，在换血后应与 31 码字典一致（页面数据来自 `GET /permissions`，接口返回 31 码即可，无需改原型）。

## 数据库设计

**无表结构变更。** 本节给出 RBAC 域完整模型，作为本次种子换血的作用域说明，也是全项目数据库设计的唯一 ER 基准（其余计划书引用此处，不重复画）。

**概念模型（类图）：**

```mermaid
classDiagram
    class User {
        +BigInteger id
        +str username (unique)
        +str email (unique)
        +str hashed_password
        +bool is_active
        +bool is_superuser
        +datetime last_login
        +roles 多对多
    }
    class Role {
        +BigInteger id
        +str code (unique)
        +str name
        +str description
        +permissions 多对多
    }
    class Permission {
        +BigInteger id
        +str code (unique)
        +str name
        +str description
    }
    class BaseModel {
        <<abstract>>
        +BigInteger id PK 自增
        +datetime created_at
        +datetime updated_at
    }
    BaseModel <|-- User
    BaseModel <|-- Role
    BaseModel <|-- Permission
    User "*" -- "0..*" Role : user_roles(user_id, role_id 复合PK)
    Role "*" -- "0..*" Permission : role_permissions(role_id, permission_id 复合PK)
```

**物理模型（ER 图，MySQL 8.4 / SQLite 双兼容）：**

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
        DATETIME created_at "BaseModel 自动维护"
        DATETIME updated_at "BaseModel 自动维护"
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

关键物理事实（与 `src/modules/*/model.py` 一致，种子清理可依赖）：

- `user_roles`、`role_permissions` 均为复合主键，天然防重复插入（"按 code 幂等补种"时重复绑定不报错）
- 两张关联表外键均 `ondelete=CASCADE`：删除旧 permission 行时，其 role_permissions 绑定自动级联删除——但 `init_data.py` 中仍应显式先删绑定再删权限，兼容 SQLite 级联行为差异

## 任务清单（无代码，仅步骤与验收）

### Task 1: 字典与角色定义替换（init_data.py）

- `PERM_DEFS` 整体替换为 31 码（code/name/description 逐行对照 PRD §5 表）
- `ROLE_DEFS` 增加 `viewer`（"只读用户"，描述"仅查看权限"）
- 新增绑定定义数据：admin→31、operator→26 业务码、viewer→8 个 `:read` 码（数据形式与现有 `ROLE_DEFS`/`PERM_DEFS` 同风格即可）
- **验证：** 静态检查——文件内不再出现 12 条旧码任何一条（`user:list` 等 grep 为零）；31 码计数正确

### Task 2: seed_auth 门禁改造与遗留清理

- 用户创建段保留 `if await _count(db, User): return` 门禁（避免重复建 admin 账号）
- 权限/角色段移出用户门禁：按 code 查缺补种（复合主键天然防重复）；绑定段先按新规格显式删除旧 `role_permissions` 行再写入，确保 admin/operator 绑定"纠正"而非"追加"
- 新增清理步骤：`DELETE FROM permissions WHERE code NOT IN (31 码)`，并记录删除条数到运行日志
- **验证（PRD 验收 #7）：** 在**已有** 12 条旧数据的库上执行 `init_data.py`：permissions 表恰好 31 行、无旧码；operator 绑定 26 行、viewer 存在且绑 8 行；重复执行第二遍：三张表行数不变、无报错（幂等）

### Task 3: 全链路回归与备份约定

- `bootstrap_db.py` 建库 → 迁移 → `init_data.py` 种子 全流程走通；`start.bat` 一键启动不回归
- 在计划书执行说明中固化：对已有生产数据的环境，执行前备份 `chenguang.db`（SQLite）或 `chenguang` 库（MySQL）
- **验证（PRD 验收 #8）：** `pytest` 全绿；`start.bat` 启动后以 admin/123456 登录、进入权限管理页，页面列出 31 条权限

### Task 4: 提交与推送

- commit 消息由需求方指定；推送至 `github` 远程；被 auto mode 拦截时交由用户手动执行（流程见 CLAUDE.md「产物交付流程」）

## Review Focus（审查重点）

1. **门禁拆分副作用**：`seed_auth` 拆段后，"已有用户"的库重跑 `init_data.py` 不得跳过权限换血——这是 PRD 验收 #7 的核心场景，也是现状（`init_data.py:460-461`）必然失败的点
2. **绑定"纠正"而非"追加"**：旧库 operator 已绑 3 条 list 码，新规格下 operator 不得残留 `user:list` 等旧码绑定——只写不删会导致 26+3 混杂
3. **级联差异**：SQLite 与 MySQL 对 `ondelete=CASCADE` 行为依赖外键 pragma/配置，显式先删 `role_permissions` 再删 `permissions` 是双兼容写法，实现者图省事只删 permissions 在 SQLite 上可能残留孤儿绑定
4. **31 码与 PRD §5 逐字一致**：`prompt:publish`、`provider:*`、`system:permission` 这 7 个新码在 `PERM_DEFS` 里漏一条，rbac-plan 的对应端点即全部 403 死锁（无角色能持有该码）
5. **不动演示账号**：admin 用户行（`is_superuser=True`、绑定 admin 角色）在重跑时不得被删除或重建
