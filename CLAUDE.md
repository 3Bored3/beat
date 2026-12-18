# 项目记忆

> 本文件与 `AGENTS.md` 保持同步，是 Claude Code 自动加载的核心项目记忆。

## 仓库指南

### 项目结构与模块组织

**后端 (FastAPI + Python 3.13)** 位于 `src/`：
- `core/` — 共享基础设施：配置 (pydantic-settings)、依赖注入 (`deps.py`：`get_db`、`get_current_user`、`PageParams`)、异常、日志、基类 (Model、Repository、Schema)
- `infra/` — 数据库 (SQLAlchemy 2.0 async)、缓存、MinIO 客户端。本地开发免 Docker：`config.py:DATABASE_URL` 硬编码 `sqlite+aiosqlite:///./chenguang.db`，缓存用 fakeredis（内存实现，接口与 Redis 一致）；`docker/docker-compose.yaml` 仅提供可选的 MySQL/Redis/MinIO 真实服务
- `modules/` — 功能模块 (user、auth、captcha、permission、role、provider、model、prompt、knowledge、tool、agent)，每个模块五件套：`model.py` (ORM)、`schema.py` (Pydantic)、`repository.py`、`service.py`、`api.py`；全部路由挂载在 `/api/v1` 前缀下
- `middlewares/` (LoggingMiddleware)、`utils/` (jwt_utils、password_utils)、`main.py` (应用工厂：lifespan、CORS、路由注册、异常处理器)

**前端 (React 19 + TypeScript + Vite)** 位于 `app/`：
- `src/pages/` 模块页面、`src/services/` API 层 (`VITE_USE_MOCK` 切换 mock/真实)、`src/components/ui/` shadcn/Radix 组件、`src/layouts/` DashboardLayout；路径别名 `@/*` → `./src/*`

**引导脚本** (根目录)：`start.bat` 一键启动、`bootstrap_db.py` 建库/迁移/损坏时备份重建、`init_data.py` 演示数据 (幂等)。演示账号 `admin` / `123456`。`start.bat` 必须保持 **GBK 编码 + CRLF 换行**，否则 CMD 解析错乱。

### 构建、测试与开发命令

| 任务 | 命令 |
|------|------|
| 一键启动 (前后端+数据库) | `start.bat` |
| 后端开发服务器 | `uvicorn src.main:app --port 8080 --reload` |
| 前端开发服务器 | `cd app && npm run dev`（本机执行策略禁 npm.ps1 时用 `npm.cmd run dev`） |
| 前端构建 | `cd app && npm run build` |
| 前端代码检查 | `cd app && npm run lint` |
| 运行后端测试 | `pytest` |
| 运行单个测试 | `pytest test/test_jwt.py::test_encode_jwt` |
| 生成数据库迁移 | `alembic revision --autogenerate -m "msg"` |
| 应用数据库迁移 | `alembic upgrade head`（`env.py` 复用 `settings.DATABASE_URL`） |
| 启动可选基础设施 | `docker compose -f docker/docker-compose.yaml up -d` |

### 代码风格与命名约定

**后端 (Python)**：
- 遵循 PEP 8 / PEP 257，必须使用类型提示 (Pydantic v2、SQLAlchemy 2.0 类型化)
- 通过 `Depends` 依赖注入；自定义异常 `BizException(code, message)` (core/exceptions.py)

**前端 (TypeScript/React)**：
- ESLint 扁平配置 (`eslint.config.js`)：`js.configs.recommended`、`tseslint.configs.recommended`、`react-hooks`、`react-refresh`
- TypeScript 严格模式 (`tsconfig.app.json`)：`strict`、`noUnusedLocals`、`noUnusedParameters` 均为 true
- 组件 PascalCase、单文件一组件；服务文件导出单例；API 类型镜像后端 Pydantic Schema

### 测试指南

- 后端：pytest + pytest-asyncio，测试在 `test/`；异步测试需 `@pytest.mark.asyncio` 装饰器（无全局 pytest 配置文件）
- 前端：暂未配置测试运行器 (Vitest/Jest 尚未引入)

### 提交与 PR 规范

提交为单行中文摘要（如 "知识库文件上传完成"、"rbac 模块基础功能完成"）。分支命名 `Feat_xxx`；PR 流程：Fork → 功能分支 → 提交 → 创建 PR。

### 产物交付流程：`rongchuang-review-commit-push`

**本项目所有生成产物（代码、文档、脚本等）交付时必须走此流程。用户说 "rongchuang-review-commit-push" 即执行以下三步：**

1. **双审查（两个子智能体并行）**：
   - `AI-Review-Agent`（general-purpose 子智能体）：由 AI 对产物做独立审查（事实核对、与代码/文档一致性、内部自洽、遗漏项），产出分级审查报告（阻塞/建议/无误）；
   - `My-Review-Agent`：由用户本人审查——子智能体负责整理并呈现待审内容（产物清单、变更摘要、审查关注点），交由用户逐条确认，以用户答复为准。
   - 两个子智能体并行派发，结果汇总后把阻塞项修掉再进入下一步。
2. **审查通过后提交本地 git**：commit 消息**由用户指定**（执行时若用户未随命令给出，先询问）；只提交本次产物相关文件，不带入无关改动。
3. **push 到 GitHub 远程**：远程名为 `github`（`https://github.com/3Bored3/beat.git`），执行 `git push github <当前分支>`。

**环境注意**：
- 本机 git 不在 PATH，用完整路径：`D:\1\work\Git\cmd\git.exe`
- 提交身份已设为本仓库级 `3Bored3 <3Bored3@users.noreply.github.com>`
- push 可能被 auto mode 安全分类器拦截（"数据外发"），此时停下把命令交给用户手动执行，不得换工具绕过

### 环境与配置

- 复制 `.env.example` → `.env`；设置经 `BaseSettings` 加载，`core/config.py:get_settings()` 为 `lru_cache` 单例
- 前端：`app/.env.local` 当前设 `VITE_API_BASE=http://localhost:8080/api/v1`、`VITE_USE_MOCK=false`（代码默认值为 `/api`，且 USE_MOCK 仅在显式为 `'false'` 时关闭）

### 关键模式

- **Repository 模式**：`BaseRepository[T]` 提供 CRUD + `get_page(offset, limit, keyword, search_fields)`
- **Service 模式**：Repository 之上的薄层，负责 ORM → Pydantic Schema 转换
- **版本控制**：Agent 用语义化版本字符串 (`v1.0`)；发布创建 `AgentVersion` 快照
- **认证**：JWT 置于 `Authorization: Bearer <token>`，在 `deps.py:get_current_user()` 验证
- **分页**：`PageParams` → `PageResult<T>` (items、total、page、page_size)

## Claude Code 配置

- 配置模板：`settings.example.json`，本地生效需 `cp settings.example.json settings.json`
- `settings.example.json` 定义了：
  - `permissions.deny`：拒绝危险操作、读取 `.venv/` `.idea/`
  - `permissions.allow`：允许运行项目解释器、包管理器、git 只读命令
  - `env`：项目所需环境变量（如 PYTHONPATH、NODE_PATH）
- 本地覆盖：编辑 `settings.json`，已在 `.gitignore` 忽略

## 记忆层级

| 优先级 | 文件 | 用途 |
|--------|------|------|
| 1 (最高) | `CLAUDE.md` (根目录) | 项目核心记忆，Claude Code 自动加载 |
| 2 | `.claude/CLAUDE.md` | 扩展记忆 |
| 3 | `~/.claude/CLAUDE.md` | 用户级记忆 |
| 4 | 企业级记忆 | 组织级配置 |

## 相关文件

- `README.md`：项目说明
- `AGENTS.md`：仓库指南（与本文件同步维护，改动需两边一致）
- `settings.example.json`：Claude Code 配置模板
