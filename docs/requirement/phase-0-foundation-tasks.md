# Phase 0 工程地基 — 详细任务分解

版本：0.1
日期：2026-06-29
对应计划：`xm_gold_mt5_implementation_plan.md`（v0.5）第 1 节"阶段 0"
对应设计：`xm_gold_mt5_team_quant_design.md`（v0.4）第 3 章架构、第 9 章权限、第 10 章部署、第 12 章安全
前置：Phase 0.5 三项前提已归档（见 `phase-0.5-pre-implementation-tasks.md`）

## 目标与边界

把"能安全开发、能验证、能回滚"的底座搭好，再写业务。本阶段**不产出任何交易功能**，但决定后面所有阶段的质量。交付物：可一键拉起的本地栈、迁移框架、配置/密钥管理、RBAC 骨架、审计基础设施、CI 流水线、结构化日志。

边界：
- 不实现信号/风控/EA/AI 任何业务逻辑，相关接口只留占位（如"改风控参数的占位接口"仅用于验证审计留痕）。
- 所有配置走动态配置，不写死在配置文件（CLAUDE.md 第 8 条）。
- 三套环境 `local` / `demo` / `live` 从地基阶段就隔离。
- 所有内部时间用 UTC。

## 任务总览

| 任务 | 名称 | 产出 | 工期 | 依赖 | 负责人 |
|---|---|---|---|---|---|
| P0-1 | 仓库与目录骨架 | 按设计 10.2 建目录 + git 初始化 | S | — | ___ |
| P0-2 | Docker Compose 本地栈 | FastAPI + PG15 + Redis7 一键起 | S | P0-1 | ___ |
| P0-3 | 数据库迁移框架 | Alembic 接入 + 空迁移基线 | S | P0-2 | ___ |
| P0-4 | 配置与密钥管理 | `.env` + 密钥加载，三环境隔离 | M | P0-2 | ___ |
| P0-5 | 鉴权与角色骨架 | 用户表 + JWT/会话 + 7 角色 RBAC 中间件 | M | P0-3 | ___ |
| P0-6 | 审计日志基础设施 | `audit_logs` 表 + 统一写审计装饰器/中间件 | M | P0-3, P0-5 | ___ |
| P0-7 | CI 流水线 | lint + 单测 + 迁移检查，PR 必过 | S | P0-1 | ___ |
| P0-8 | 结构化日志与错误处理 | 统一日志格式 + 请求 ID + 异常上报 | S | P0-2 | ___ |
| P0-G | Gate 0 验收归档 | 四条验收全过 + sign-off | S | P0-1~P0-8 | ___ |

P0-1 与（P0-7 部分）可较早并行；P0-4 与 P0-5/P0-6 可在 P0-3 后并行推进。

---

## P0-1 仓库与目录骨架

**目标**：按设计 10.2 建立工程目录，初始化 git，确立模块化单体的物理边界。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 1.1 | 建后端目录 `server/app/{accounts,risk,trading,ea_gateway,audit}`，每模块含 `__init__.py` 与占位 README（注：`server/tests/lease_injection/` 已由 P0.5-2 先行创建，此处不重复建，仅确认其与 `server/` 结构兼容） | 后端骨架 |
| 1.2 | 建 `web/src` 前端骨架（React + Ant Design 脚手架占位，可后置实装） | 前端骨架 |
| 1.3 | 建 `ea/` 目录（MQL5 源码位，含 README 说明编译产物 .ex5 不入库或入库策略） | EA 目录 |
| 1.4 | 建 `docs/{architecture,adr}`（设计/ADR 归档位）与已有 `docs/{requirement,change,summary,analyze,gates}` 对齐 | 文档目录 |
| 1.5 | git 初始化校验（仓库已是 git repo，补 `.gitignore`：`.env`、`__pycache__`、`*.ex5` 视策略、node_modules 等） | `.gitignore` |
| 1.6 | 根 README：项目定位、模块边界、如何起本地栈（占位，指向 P0-2） | 根 README |

### 验收标准

- [ ] 目录结构与设计 10.2 一致，模块边界清晰（accounts/risk/trading/ea_gateway/audit 分离）。
- [ ] `.gitignore` 覆盖密钥、缓存、构建产物，`.env` 不会被提交。
- [ ] 仓库可正常 `git status`，无误提交的密钥或大文件。

### 关联

- 设计 10.2 目录约定；CLAUDE.md 目录约定与"模块化单体非微服务（ADR-002）"。

---

## P0-2 Docker Compose 本地栈

**目标**：一条命令拉起后端 + PostgreSQL 15 + Redis 7，奠定本地开发与验证基础。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 2.1 | 编写 `docker-compose.yml`：FastAPI(app) + postgres:15 + redis:7 三服务，含网络与依赖顺序 | compose 文件 |
| 2.2 | 后端基础镜像 Dockerfile（Python 3.11+），装 FastAPI/SQLAlchemy 2.0 async/asyncpg | Dockerfile |
| 2.3 | PG/Redis 数据卷持久化 + 健康检查（healthcheck），app 等待 DB 就绪再启动 | 卷与健康检查 |
| 2.4 | FastAPI 健康探针 `GET /api/v1/health`（仅探活，无业务） | 健康接口 |
| 2.5 | 本地起栈文档：端口、默认连接串、如何 reset 数据 | 起栈说明 |

### 验收标准

- [ ] `docker compose up` 一键拉起后端 + PG + Redis，三者健康。
- [ ] `GET /api/v1/health` 返回 200。
- [ ] 重启后 PG/Redis 数据按预期持久化或可一键 reset。

### 关联

- CLAUDE.md 技术栈与部署；设计第 10 章部署。

---

## P0-3 数据库迁移框架

**目标**：接入 Alembic，建立空迁移基线，确立"schema 改动一律走迁移"的纪律。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 3.1 | 接入 Alembic，配置异步引擎（SQLAlchemy 2.0 async）连接 PG | Alembic 配置 |
| 3.2 | 建空迁移基线（base revision），确认 `upgrade`/`downgrade` 可往返 | 基线迁移 |
| 3.3 | 迁移命名与目录规范、环境变量驱动连接串（不写死） | 迁移规范 |
| 3.4 | 在 CI 中加"迁移可应用 + 无未生成迁移漂移"检查（与 P0-7 协同） | 迁移检查脚本 |

### 验收标准

- [ ] `alembic upgrade head` 与 `downgrade base` 可往返无报错。
- [ ] 连接串来自环境/动态配置，未硬编码。
- [ ] CI 能检测"模型改了但没生成迁移"的漂移。

### 关联

- 设计存储（PostgreSQL 事务一致性）；CLAUDE.md 动态配置。

---

## P0-4 配置与密钥管理

**目标**：统一配置加载，区分 local/demo/live 三套环境，密钥与代码分离、不入库。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 4.1 | 配置加载层（如 pydantic-settings），按 `ENVIRONMENT` 切 local/demo/live | 配置模块 |
| 4.2 | `.env.example` 模板（不含真实密钥）+ 真实 `.env` 仅本地、入 .gitignore | 模板 |
| 4.3 | 密钥加载约定：DB/Redis/JWT 密钥、外部 API Key（AI Provider/行情源）仅服务端，**绝不下发前端/EA** | 密钥约定文档 |
| 4.4 | 动态配置原则落地：风控阈值、符号、超时等可运行期配置而非写死（先建配置项骨架与读取入口） | 动态配置入口 |
| 4.5 | 环境强隔离校验：demo 配置不可指向 live 资源，启动时断言 | 环境断言 |

### 验收标准

- [ ] 切换 `ENVIRONMENT` 能加载对应环境配置，三套隔离。
- [ ] 真实密钥不出现在仓库；`.env.example` 不含敏感值。
- [ ] 关键阈值/符号/超时通过动态配置读取，未写死在代码。
- [ ] 启动时对环境错配（demo 指向 live）有断言阻断。

### 关联

- CLAUDE.md 三套环境隔离、动态配置、外部 API Key 仅服务端；设计第 12 章安全。

---

## P0-5 鉴权与角色骨架

**目标**：建用户体系与 JWT/会话，落地第 9 章七种角色的 RBAC 中间件，越权一律 403 并可被审计。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 5.1 | `users` 表与角色模型，支持完整 7 角色：`admin` / `risk_manager` / `trader` / `viewer` / `strategy_service` / `ai_advisor_service` / `ea_agent`（设计第 9 章） | 用户/角色迁移 |
| 5.2 | JWT 或会话签发与校验，登录接口 `POST /api/v1/auth/login`（占位级，可后续增强 MFA） | 鉴权接口 |
| 5.3 | RBAC 中间件/依赖：按角色对路由授权，越权返回 403 | RBAC 中间件 |
| 5.4 | 权限矩阵骨架：标注哪些角色可访问哪类接口（strategy_service 只能提交信号、**ai_advisor_service 只能读授权数据 + 写 AI 建议/预警，不得写 `/api/v1/trade-signals`、不得访问 `/api/v1/ea/...`**、ea_agent 只走 `/api/v1/ea/...`、viewer 只读），具体接口在 Phase 1 实装 | 权限矩阵草案 |
| 5.5 | 越权自动化测试用例骨架（与 P0.5-1 测试矩阵的"权限越权测试"对接），**含 ai_advisor_service 无下单/无 EA 权限用例** | 越权测试骨架 |

### 验收标准

- [ ] 能创建用户、按角色登录、命中 RBAC。
- [ ] 越权访问返回 403，且触发审计写入（与 P0-6 联动）。
- [ ] 权限矩阵覆盖完整 7 角色边界，strategy_service/ai_advisor_service/ea_agent/viewer 的限制有明确占位（含 ai_advisor_service 不得写 `/api/v1/trade-signals`、不得访问 `/api/v1/ea/...`）。

### 关联

- 设计第 9 章权限；CLAUDE.md 角色权限与"敏感操作二次确认"；ADR-003（strategy_service 不能绕过风控，权限上先隔离）。

---

## P0-6 审计日志基础设施

**目标**：建 `audit_logs` 表与统一写审计的装饰器/中间件，关键行为可留痕、含变更前后值、普通用户不可删。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 6.1 | `audit_logs` 表：actor、role、action、target、before/after、ip、UTC 时间戳、request_id | 审计表迁移 |
| 6.2 | 统一写审计装饰器/中间件：敏感操作自动落审计（先用占位接口验证） | 审计装饰器 |
| 6.3 | 变更前后值记录机制（before/after diff） | diff 机制 |
| 6.4 | 删除保护：审计日志普通用户/普通角色不可删，仅受控流程可归档 | 删除保护策略 |
| 6.5 | 一个"改风控参数的占位接口"用于演示审计留痕（无真实风控逻辑） | 占位接口 + 审计样例 |

### 验收标准

- [ ] 任一敏感操作（如占位的改风控参数）在 `audit_logs` 留痕，含变更前后值与 request_id。
- [ ] 越权操作（P0-5）也产生审计记录。
- [ ] 普通角色无法删除审计日志。

### 关联

- CLAUDE.md 审计链与"所有关键行为入库且不可由普通用户删除"；设计第 12 章安全。

---

## P0-7 CI 流水线

**目标**：PR 必过的 lint + 单测 + 迁移检查，守住基线质量。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 7.1 | CI 配置（GitHub Actions 或等价）：触发于 PR | CI 配置 |
| 7.2 | lint（ruff/black 或等价）+ 类型检查（可选 mypy） | lint 阶段 |
| 7.3 | 单元测试（pytest）+ 覆盖率报告（口径见 P0.5-1.4） | 测试阶段 |
| 7.4 | 迁移检查（应用迁移 + 漂移检测，承接 P0-3.4） | 迁移检查阶段 |
| 7.5 | PR 必过门禁（required checks），失败阻断合并 | 分支保护 |

### 验收标准

- [ ] PR 上自动跑通 lint + 测试 + 迁移检查。
- [ ] 任一项失败阻断合并。
- [ ] CI 运行记录可作为 Gate 0 证据（截图/日志链接）。

### 关联

- 计划"贯穿铁律：任何代码改动后先跑构建与测试"；P0.5-1 测试矩阵。

---

## P0-8 结构化日志与错误处理

**目标**：统一结构化日志、请求 ID 贯穿、异常统一上报，便于排障与审计关联。

### 子任务

| # | 内容 | 产出 |
|---|---|---|
| 8.1 | 结构化日志（JSON 格式），含 level、UTC 时间、request_id、module | 日志配置 |
| 8.2 | 请求 ID 中间件：每请求生成/透传 request_id，贯穿日志与审计 | request_id 中间件 |
| 8.3 | 统一异常处理：业务异常 → 标准错误响应（含错误码），未捕获异常 → 500 且记录栈 | 异常处理器 |
| 8.4 | 敏感字段脱敏：日志不打印密钥/Token/密码明文 | 脱敏规则 |

### 验收标准

- [ ] 日志为结构化格式，含 request_id 且可与审计关联。
- [ ] 异常有统一响应结构与错误码。
- [ ] 日志中无明文密钥/Token。

### 关联

- CLAUDE.md UTC 时间、安全；设计第 12 章。

---

## P0-G Gate 0 验收归档

**目标**：核对计划 Gate 0 四条验收，归档证据与 sign-off，解锁 Phase 1。

### 验收标准（= 计划 Gate 0）

- [ ] 本地 `docker compose up` 一键拉起后端 + PG + Redis。
- [ ] 能创建用户、按角色登录、命中 RBAC（越权返回 403 并写审计）。
- [ ] 任意一次敏感操作（如改风控参数占位接口）能在 `audit_logs` 留痕，含变更前后值。
- [ ] CI 在 PR 上自动跑通 lint + 测试 + 迁移。
- [ ] 以上证据归档到 `docs/gates/gate-0-foundation.md`，含责任人与时间，sign-off 在案。

---

## 风险与注意

| 风险 | 缓解 |
|---|---|
| 配置写死导致后续无法动态调风控/符号 | P0-4.4 从地基起就建动态配置入口，阈值/符号/超时不进代码 |
| 三环境未隔离，demo 误连 live 资源 | P0-4.5 启动断言；Token 与环境绑定留到 Phase 1（1.11） |
| 审计基设事后补，导致早期操作无留痕 | P0-6 在业务前先就位，占位接口先验证留痕 |
| RBAC 角色定义与设计第 9 章不一致 | P0-5.1 以设计第 9 章为准核对完整 7 角色（admin/risk_manager/trader/viewer/strategy_service/**ai_advisor_service**/ea_agent），勿凭记忆漏角色 |
| 密钥误入库 | P0-1.5 `.gitignore` + P0-4 密钥分离 + P0-8.4 日志脱敏三重防护 |

## 完成定义（DoD）

P0-1~P0-8 各自验收标准全绿，P0-G Gate 0 四条验收归档并 sign-off。此后 Phase 1（单账户交易闭环）方可启动。

---

> 本分解文档随计划文档演进同步更新。落地实现（建目录、写 compose/迁移/中间件）需在本分解经确认后再执行。第 9 章角色清单与 10.2 目录约定以设计文档原文为准，实装前请逐字核对。
