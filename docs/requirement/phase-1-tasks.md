# Phase 1 单账户交易闭环 + 策略引擎骨架 + AI Advisor MVP — 详细任务分解

版本：0.1
日期：2026-06-29
对应计划：`xm_gold_mt5_implementation_plan.md`（v0.5）第 2 节"阶段 1"
对应设计：`xm_gold_mt5_team_quant_design.md`（v0.4）第 4.1~4.6、5、6、7、8、11、14 章
前置：Gate 0 通过（见 `phase-0-foundation-tasks.md`）

## 目标与边界

构建系统**核心闭环**：人工/策略信号 → 中心风控 → 指令 → EA 执行 → 回传对账 → 后台展示。这是整个系统价值与风险最集中的阶段，按并行度拆为七条工作流（A~G），验收拆成 Gate 1A / 1B / 1C 三个递进子闸门。

铁律（贯穿本阶段，来自 CLAUDE.md 与设计 ADR-003）：
- 人工信号与策略信号走**完全相同**的 `pending → risk_check → command → execution` 链路。
- 策略服务只能提交信号，**绝不能绕过中心风控直连 EA**。
- 所有 API 路径统一 `/api/v1/...`，EA 网关归 `/api/v1/ea/...`。
- 所有内部时间用 UTC；EA 上报附带 `terminal_time` / `terminal_timezone`。
- 最高危场景"可能已下单但未回传"：默认**不重发开仓**，转人工对账，宁可漏单不可重单。

边界：本阶段单账户；多账户/团队风控/具体策略/经济日历在 Phase 2；绩效/日报/实盘审批在 Phase 3。

## 工作流与任务总览

### 工作流 A — 数据模型落库（2.1，阻塞大部分后续）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.1 | 核心交易表 | `accounts/trade_signals/risk_checks/trade_commands/executions` 迁移 | M | Gate 0 |
| 1.2 | 对账表 | `positions/orders/deals/position_snapshots` 迁移 | M | 1.1 |
| 1.3 | 心跳表 | `ea_heartbeats` 迁移 | S | 1.1 |
| 1.4 | AI 表 | `market_data_snapshots/ai_advisor_recommendations/ai_alert_events` 迁移 | M | 1.1 |

### 工作流 B — 中心交易 API + 风控引擎（2.2，系统大脑）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.5 | 创建信号 API | `POST /api/v1/trade-signals` | M | 1.1 |
| 1.6 | 风控引擎 v1 | 账户级 + 品种级规则 | L | 1.5 |
| 1.7 | 手数计算 | 设计第 6 章公式，消费 EA 规格快照 | M | 1.6, 1.12 |
| 1.8 | 多单 + 锁仓检测 | 净/总敞口双口径、策略自对冲拦截 | M | 1.6 |
| 1.9 | 拒单原因码 | 设计 5.2 全部 reason_code | S | 1.6 |
| 1.10 | CSV/JSON 信号导入 | 批量走同一风控链路 | S | 1.5 |

### 工作流 C — EA 网关 + 指令 lease 状态机（2.3，最易出错，重点测试）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.11 | EA 鉴权契约 | Token 解析账户 + HMAC + 时间戳 + nonce + 环境绑定 | L | Gate 0 |
| 1.12 | 心跳接口 | `POST /api/v1/ea/heartbeat` | M | 1.2, 1.3, 1.11 |
| 1.13 | 拉取指令 + 占用 | `GET /api/v1/ea/commands`，FOR UPDATE SKIP LOCKED + 写 lease | L | 1.1, 1.11 |
| 1.14 | ack 接口 | `POST /api/v1/ea/commands/ack`，locked→acked | M | 1.13 |
| 1.15 | 回传结果 | `POST /api/v1/ea/executions`，落 executions/deals | M | 1.13 |
| 1.16 | 租约巡检 + 对账 | 后台任务：超时回收、reconcile_pending、差异告警 | L | 1.13, 1.14, 1.15 |

### 工作流 D — MT5 执行 EA（2.4，MQL5 独立工作流）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.17 | EA 骨架 + WebRequest 封装 | OnTimer 调度、超时、指数退避、URL 白名单 | M | 1.11 协议确定 |
| 1.18 | 规格读取与上报 | 读 SYMBOL_* 全属性，随心跳上报 | M | 1.17 |
| 1.19 | 本地风控 | 过期/重复/无止损/超手数/点差/符号不一致/自动交易关闭 | M | 1.17 |
| 1.20 | 下单与执行 | OrderCheck → 按 FILLING_MODE 下单/改 SL-TP/平仓 | L | 1.18, 1.19 |
| 1.21 | 断线恢复 | 本地缓存已执行指令 ID + 待回传结果，重启不重单 | M | 1.20 |
| 1.22 | 离线保护模式 | 中心不可达时只允许保护性操作 | S | 1.20 |
| 1.22b | EA 构建验证 | .mq5→.ex5 可重复编译 + 产物可追溯 | S | 1.20 |

### 工作流 E — AI Advisor MVP + 行情源（2.5，并行，不阻塞交易闭环）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.23 | 行情源实测验证 | Infoway(默认)/iTick(备选) API Key 实测 | M | Gate 0 |
| 1.24 | 行情采集器 | 固化 market_data_snapshots，质量分级 | M | 1.23, 1.4 |
| 1.25 | 特征计算层 | 确定性代码算均线/ATR/波动率/支撑阻力/点差（非 LLM） | M | 1.24 |
| 1.26 | AI 生成接口 | `POST /api/v1/internal/ai-advisor/evaluate`，结构化建议+预警 | L | 1.25 |
| 1.27 | 数据降级逻辑 | 数据过期/源异常 → 只出 data_quality/system 预警 | S | 1.26 |
| 1.28 | 只读查询 API | 建议列表/详情、预警列表/确认 | M | 1.26 |

### 工作流 F — 策略引擎骨架 + 热加载（2.5b）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.34 | 策略引擎骨架 + 热加载 + strategy_service 权限边界 | 策略基类 + 调度框架 + 参数热加载 + 权限隔离 | M | Gate 0, 1.5 |

### 工作流 G — 后台面板（2.6，前端）

| 任务 | 名称 | 产出 | 工期 | 依赖 |
|---|---|---|---|---|
| 1.29 | 登录 + 账户列表 | 净值/余额/保证金/EA 在线状态 | M | 1.12 |
| 1.30 | 信号/风控/链路视图 | 全链路展示 | M | 1.15 |
| 1.31 | 持仓/订单/成交 | 三张对账表只读 | M | 1.2 |
| 1.32 | AI 建议卡片 + 预警列表 | 含时间戳/质量/模型版本 | M | 1.28 |
| 1.33 | 人工创建信号表单 | 交易员手动下单入口（Gate 1B 范围） | S | 1.5 |

### 验收闸门

| 闸门 | 名称 | 涉及任务 | 证据 |
|---|---|---|---|
| Gate 1A | 单账户交易闭环 + lease 可靠性 | 1.1~1.16、1.17~1.22b、1.34 | `docs/gates/gate-1a-demo-trade.md` |
| Gate 1B | 后台链路展示 + 对账 | 1.29~1.31、1.33 | `docs/gates/gate-1b-backend-link.md` |
| Gate 1C | AI Advisor MVP | 1.23~1.28、1.32 | `docs/gates/gate-1c-ai-advisor.md` |

---

## 工作流 A — 数据模型落库

### 1.1 核心交易表

| # | 内容 | 产出 |
|---|---|---|
| 1.1.1 | `accounts`：account_id、mt5_login、environment(local/demo/live)、alias、状态、风控参数引用 | 迁移 |
| 1.1.2 | `trade_signals`：含 `source`(**manual/strategy/webhook**)、品种、方向、手数/风险、止损止盈、`adopted_from_ai_recommendation_id`(可空，AI 采纳生成的人工信号来源标记；`source` 仍为 manual)、UTC 时间 | 迁移 |
| 1.1.3 | `risk_checks`：关联 signal、通过/拒绝、reason_code、判定快照 | 迁移 |
| 1.1.4 | **`trade_commands` 一次按设计 7.4 完整字段建**：command_type、lease_token、locked_by、lease_expires_at、retry_count、idempotency_key、expire_at、状态字段 | 迁移 |
| 1.1.5 | `executions`：关联 command、成交/拒单结果、mt5_order_ticket、mt5_deal_ticket、lease_token、idempotency_key | 迁移 |
| 1.1.6 | 审计链外键贯通：signal_id→risk_check_id→trade_command_id→ea_execution_id→ticket | 关联约束 |

验收标准：
- [ ] `trade_commands` 字段一次建全（含 lease/幂等/重试/过期），**不留待补**。
- [ ] `trade_signals.source` 能区分 manual/strategy/webhook；AI 采纳的信号 `source` 仍为 manual，靠 `adopted_from_ai_recommendation_id` 区分。
- [ ] 审计链字段可从 signal 串到 deal ticket。
- [ ] 迁移可 upgrade/downgrade 往返。

关联：设计 7.4 指令字段、第 11.1 状态机、CLAUDE.md 审计链。

> **易错点**：`trade_commands` 必须一次按 7.4 完整字段建，先建简版再补会导致 lease 状态机和对账逻辑返工。

### 1.2 对账表

| # | 内容 | 产出 |
|---|---|---|
| 1.2.1 | `positions`：账户持仓快照（hedging 模式，同向多仓） | 迁移 |
| 1.2.2 | `orders` / `deals`：订单与成交明细 | 迁移 |
| 1.2.3 | `position_snapshots`：心跳上报的持仓快照存档 | 迁移 |

验收标准：
- [ ] 支持 hedging 模式（同账户同品种多个同向仓位 + 锁仓 BUY/SELL 并存）。
- [ ] deals 可与 executions、command 对账关联。

关联：设计第 7 章、CLAUDE.md 多单与锁仓（hedging）。

### 1.3 心跳表

| # | 内容 | 产出 |
|---|---|---|
| 1.3.1 | `ea_heartbeats`：账户、最后心跳 UTC、终端 build、terminal_time/timezone、在线状态 | 迁移 |

验收标准：
- [ ] 含 terminal_time/terminal_timezone（审计参考）。

关联：设计 4.1、8.1。

### 1.4 AI 表

| # | 内容 | 产出 |
|---|---|---|
| 1.4.1 | `market_data_snapshots`：行情快照 + 质量分级(fresh/delayed/stale) | 迁移 |
| 1.4.2 | `ai_advisor_recommendations`：建议卡片、关键价位、数据快照、模型版本、过期时间 | 迁移 |
| 1.4.3 | `ai_alert_events`：预警事件、级别、状态 | 迁移 |

验收标准：
- [ ] 建议表含数据时间戳、过期时间、模型版本（可复盘）。

关联：设计 4.6、7.11、第 8.7~8.12。

---

## 工作流 B — 中心交易 API + 风控引擎

### 1.5 创建信号 API

| # | 内容 | 产出 |
|---|---|---|
| 1.5.1 | `POST /api/v1/trade-signals`：标准化字段，写入 trade_signals(pending) | 接口 |
| 1.5.2 | 来源标记 source（manual/strategy/webhook），权限按角色（trader/strategy_service 可提交；ai_advisor_service 不得提交）。AI 采纳生成的人工信号 source=manual + adopted_from_ai_recommendation_id（采纳接口在 Phase 2 的 2.12） | 鉴权集成 |
| 1.5.3 | 提交即触发风控链路（调用 1.6），返回 risk_check 结果 | 链路串联 |

验收标准：
- [ ] 人工与策略信号经同一接口、同一链路进入 pending→risk_check。
- [ ] source 正确落库，审计留痕。

关联：设计 4.2、8.5、ADR-003。

### 1.6 风控引擎 v1

| # | 内容 | 产出 |
|---|---|---|
| 1.6.1 | 账户级：最大手数、必须止损、单笔风险%（默认 0.5%）、最大持仓数 | 规则 |
| 1.6.2 | 品种级：白名单、最大点差、最小止损距离（结合 SYMBOL_TRADE_STOPS_LEVEL） | 规则 |
| 1.6.3 | 风控判定写 risk_checks，通过则生成 trade_commands(pending) | 落库 |
| 1.6.4 | 阈值走动态配置，不写死 | 配置化 |

验收标准：
- [ ] 无止损被拒、超最大手数被拒、超最大点差被拒。
- [ ] 通过的信号生成 trade_commands(pending) 且带 idempotency_key。
- [ ] 阈值可运行期配置。

关联：设计第 5 章、第 6 章、CLAUDE.md 默认参数。

### 1.7 手数计算

| # | 内容 | 产出 |
|---|---|---|
| 1.7.1 | 按设计第 6 章公式实现，**优先 `SYMBOL_TRADE_TICK_VALUE_LOSS`**（更保守）而非通用 TICK_VALUE | 计算模块 |
| 1.7.2 | 价格→盈亏换算优先用 `OrderCalcProfit()` 反推（消费 EA 上报规格快照） | 换算 |
| 1.7.3 | 消费 1.12 上报的 SYMBOL_* 规格快照，绝不写死点值 | 规格消费 |

验收标准：
- [ ] 使用 TICK_VALUE_LOSS / OrderCalcProfit 路径，未写死点值。
- [ ] 单笔风险% → 手数换算正确（demo 多服务器规格验证）。

关联：设计第 6 章、CLAUDE.md 黄金手数计算。

> **易错点**：绝不能写死点值；优先 TICK_VALUE_LOSS。

### 1.8 多单 + 锁仓检测

| # | 内容 | 产出 |
|---|---|---|
| 1.8.1 | 净敞口 abs(BUY−SELL) 与总敞口 BUY+SELL **双口径**分别校验 | 双口径 |
| 1.8.2 | 最大持仓数 + 最大总手数双重约束 | 约束 |
| 1.8.3 | 策略自对冲默认禁止（拦截） | 拦截 |

验收标准：
- [ ] 净/总敞口双口径计算正确。
- [ ] 锁仓（BUY+SELL 并存）受双口径限制。
- [ ] 策略自对冲被拒。

关联：CLAUDE.md 多单与锁仓。

### 1.9 拒单原因码

| # | 内容 | 产出 |
|---|---|---|
| 1.9.1 | 落地设计 5.2 全部 reason_code，结构化返回 | reason_code 枚举 |

验收标准：
- [ ] 每种拒绝场景返回对应 reason_code，可在后台展示。

关联：设计 5.2。

### 1.10 CSV/JSON 信号导入

| # | 内容 | 产出 |
|---|---|---|
| 1.10.1 | 批量导入接口，逐条走同一风控链路（复用 1.5/1.6） | 导入接口 |

验收标准：
- [ ] 批量提交与单条走完全相同链路，逐条风控。

关联：设计 4.5、8.5。

---

## 工作流 C — EA 网关 + 指令 lease 状态机（重点）

### 1.11 EA 鉴权契约

| # | 内容 | 产出 |
|---|---|---|
| 1.11.1 | 账户专属 Bearer Token，后端从 Token 解析 account_id/mt5_login/environment | Token 解析 |
| 1.11.2 | **alias 仅日志用，绝不作身份依据**；带 alias 仅校验是否与 Token 一致，不一致拒绝+告警 | alias 校验 |
| 1.11.3 | 防重放：`X-Timestamp`(UTC) + `X-Nonce` + 请求体 HMAC，时间窗 ±30s，nonce 去重 | 防重放 |
| 1.11.4 | Token 与环境强绑定：demo Token 不能操作 live | 环境绑定 |
| 1.11.5 | Token 吊销与轮换（重叠窗口）；live EA 额外要求 IP 白名单或 mTLS（live 阶段启用） | 轮换/IP |
| 1.11.6 | 鉴权失败/签名不符/时间戳过期/nonce 重放/跨账户跨环境 → 安全审计 + P2 告警 | 告警 |

验收标准：
- [ ] 身份只认 Token，伪造/篡改 alias 无法操作非绑定账户。
- [ ] 过期时间戳、重放 nonce 被拒并告警。
- [ ] demo Token 无法操作 live。

关联：设计 8.0、CLAUDE.md EA 鉴权。

### 1.12 心跳接口

| # | 内容 | 产出 |
|---|---|---|
| 1.12.1 | `POST /api/v1/ea/heartbeat`：落账户状态、**完整持仓快照**、SYMBOL_* 规格快照、在线状态（账户由 Token 解析） | 接口 |
| 1.12.2 | 规格快照入库供 1.7 手数计算消费 | 规格落库 |

验收标准：
- [ ] 心跳更新在线状态与持仓快照，账户来自 Token 非 alias。
- [ ] 规格快照可被手数计算消费。

关联：设计 8.1、第 6 章。

### 1.13 拉取指令 + 占用

| # | 内容 | 产出 |
|---|---|---|
| 1.13.1 | `GET /api/v1/ea/commands`：`SELECT ... FOR UPDATE SKIP LOCKED` 占用 | 拉取 |
| 1.13.2 | 置 locked，写 lease_token / locked_by / lease_expires_at | lease 写入 |
| 1.13.3 | 返回每条指令带 lease_token、expire_at、idempotency_key | 返回结构 |

验收标准：
- [ ] N 并发拉取无重复占用（SKIP LOCKED 验证）。
- [ ] 每条返回指令带 lease_token。

关联：设计 8.2、11.1、CLAUDE.md lease 状态机。

### 1.14 ack 接口

| # | 内容 | 产出 |
|---|---|---|
| 1.14.1 | `POST /api/v1/ea/commands/ack`：locked→acked，刷新租约 | 接口 |
| 1.14.2 | **必须带回同一 lease_token**，token 不匹配（已回收重分配）拒绝 | token 校验 |
| 1.14.3 | 重复 ack 幂等，状态不回退 | 幂等 |

验收标准：
- [ ] token 不匹配的 ack 被拒（防双重下单）。
- [ ] 重复 ack 幂等。

关联：设计 8.3、11.1。

### 1.15 回传结果

| # | 内容 | 产出 |
|---|---|---|
| 1.15.1 | `POST /api/v1/ea/executions`：必须带 lease_token + idempotency_key | 接口 |
| 1.15.2 | 落 executions / deals，置指令终态(executed/partially_executed/rejected/failed) | 落库 |
| 1.15.3 | 同 idempotency_key 重复回传幂等去重，只记一次 | 幂等去重 |

验收标准：
- [ ] token 不匹配拒绝；重复回传幂等（不重复落 deals/计盈亏）。
- [ ] 指令终态正确流转。

关联：设计 8.4、11.1。

### 1.16 租约巡检 + 对账

| # | 内容 | 产出 |
|---|---|---|
| 1.16.1 | 后台任务：`locked` 超时（未 ack）安全回收为 pending，retry_count+1，可重分配 | 回收 |
| 1.16.2 | `acked` 超时（可能已下单）**不直接重发开仓**，转 `reconcile_pending` + 告警 | 对账转移 |
| 1.16.3 | 对账：现场有成交后端无 → 补登 executed/deals；后端 executed 现场无 → 标记差异 + P1 告警，禁止自动补单 | 对账逻辑 |
| 1.16.4 | 保护性指令(CLOSE/CLOSE_ALL/MODIFY_SLTP/EMERGENCY_CLOSE)放宽重发，仍幂等去重 | 保护性放宽 |

验收标准：
- [ ] locked 超时安全回收、acked 超时转 reconcile_pending 不自动重发开仓。
- [ ] 对账两个方向（现场↔后端不一致）均有处理且告警，不自动补单。

关联：设计 11.1、CLAUDE.md 最高危场景。

> **易错点（最高危）**："可能已下单但未回传"默认不重发开仓、转人工对账，宁可漏单不可重单。

---

## 工作流 D — MT5 执行 EA（MQL5）

### 1.17 EA 骨架 + WebRequest 封装

| # | 内容 | 产出 |
|---|---|---|
| 1.17.1 | 所有网络调用放 `OnTimer()`，**绝不放 `OnTick()`** | 调度 |
| 1.17.2 | 每次调用设超时（拉取/回传 ≤3000ms、心跳 ≤2000ms） | 超时 |
| 1.17.3 | 失败指数退避 1→2→4→8s 封顶 30s；PollIntervalSeconds 默认 ≥2 | 退避 |
| 1.17.4 | TradeSymbol 可配置，不写死 XAUUSD | 符号配置 |
| 1.17.5 | 文档化"MT5 工具→选项需把 API URL 加白名单" | 白名单说明 |

验收标准：
- [ ] WebRequest 全在 OnTimer，OnTick 无网络调用。
- [ ] 超时与指数退避生效。
- [ ] 符号可配置。

关联：设计第 3 章（104 行 API 前缀、WebRequest 限制）、CLAUDE.md EA 通信。

### 1.18 规格读取与上报

| # | 内容 | 产出 |
|---|---|---|
| 1.18.1 | 读 SYMBOL_* 全属性（TICK_VALUE_LOSS、STOPS_LEVEL、FREEZE_LEVEL、FILLING_MODE、合约规格等） | 规格读取 |
| 1.18.2 | 随心跳上报规格快照 | 上报 |

验收标准：
- [ ] 规格完整读取并随心跳上报，供后端手数计算。

关联：设计第 6 章。

### 1.19 本地风控（兜底）

| # | 内容 | 产出 |
|---|---|---|
| 1.19.1 | 校验：指令过期/重复/无止损/超手数/点差超限/符号不一致/自动交易关闭 | 本地校验 |

验收标准：
- [ ] 各兜底校验命中即拒绝执行并回传原因。

关联：设计第 5 章、CLAUDE.md 本地兜底风控。

### 1.20 下单与执行

| # | 内容 | 产出 |
|---|---|---|
| 1.20.1 | 下单前必须 `OrderCheck()`：保证金、手数合法、止损距离满足 STOPS_LEVEL、改单距离满足 FREEZE_LEVEL | OrderCheck |
| 1.20.2 | filling type 按 `SYMBOL_FILLING_MODE` 选 FOK/IOC/RETURN | filling |
| 1.20.3 | 下单/改 SL-TP/平仓，回传结果带 lease_token + idempotency_key | 执行 |

验收标准：
- [ ] OrderCheck 强制校验通过才下单。
- [ ] filling type 选择正确（不被券商直接拒单）。

关联：设计第 6 章、CLAUDE.md 黄金手数计算。

### 1.21 断线恢复

| # | 内容 | 产出 |
|---|---|---|
| 1.21.1 | 本地缓存已执行指令 ID + 待回传结果（文件/全局变量） | 缓存 |
| 1.21.2 | 重启不重复下单，断网恢复后补传 | 恢复 |

验收标准：
- [ ] EA/VPS 重启后已执行指令不重复下单，待回传结果补传。

关联：设计 11.1、CLAUDE.md。

### 1.22 离线保护模式

| # | 内容 | 产出 |
|---|---|---|
| 1.22.1 | 中心不可达时只允许保护性操作（如平仓/改 SL），禁止新开仓 | 离线模式 |

验收标准：
- [ ] 中心不可达时实测只允许保护性操作。

关联：CLAUDE.md 本地兜底。

### 1.22b EA 构建验证

| # | 内容 | 产出 |
|---|---|---|
| 1.22b.1 | `XmGoldRiskBridgeEA.mq5 → .ex5` 可重复编译 | 编译 |
| 1.22b.2 | 归档：编译日志、源码版本(git commit/tag)、.ex5 hash、MetaEditor/terminal build 号 | 归档 |

验收标准：
- [ ] .ex5 可重复编译，验收所用 .ex5 与归档 hash 一致。

关联：计划 1.22b、Gate 1A 证据。

---

## 工作流 E — AI Advisor MVP + 行情源（不阻塞闭环）

### 1.23 行情源实测验证

| # | 内容 | 产出 |
|---|---|---|
| 1.23.1 | 用 API Key 实测 Infoway(默认)/iTick(备选)：黄金 symbol 映射、合约类型(现货/CME 期货)、延迟、点差、K 线连续性、盘口质量边界 | 实测记录 |
| 1.23.2 | 决策：若只有现货聚合盘口，AI 第一版只做价格/点差/事件类，**不做 footprint/delta/吸收类微观结构**（设计 7.11 锁定） | 范围决策 |

验收标准：
- [ ] 实测记录归档（symbol 映射、合约类型、延迟、盘口可用性边界）。
- [ ] 1.24~1.28 范围依此决策确定。

关联：设计 7.11、计划风险登记。

### 1.24 行情采集器

| # | 内容 | 产出 |
|---|---|---|
| 1.24.1 | 拉取并固化 market_data_snapshots，质量分级 fresh/delayed/stale | 采集器 |

验收标准：
- [ ] 行情入库并正确分级。

关联：设计 4.6、8.x。

### 1.25 特征计算层

| # | 内容 | 产出 |
|---|---|---|
| 1.25.1 | 确定性代码算均线/ATR/波动率/支撑阻力/点差统计（**非 LLM**） | 特征 |

验收标准：
- [ ] 特征为确定性计算，可复现。

关联：设计 4.6、7.11。

### 1.26 AI 生成接口

| # | 内容 | 产出 |
|---|---|---|
| 1.26.1 | `POST /api/v1/internal/ai-advisor/evaluate`：输出结构化建议卡片 + 预警，内部服务鉴权，仅内网/任务队列调用 | 接口 |
| 1.26.2 | 外部数据视为不可信，结构化校验 + 硬边界（**无下单权限**） | 边界 |

验收标准：
- [ ] 路径为 `/api/v1/internal/ai-advisor/evaluate`，内部鉴权。
- [ ] 输出结构化，无任何下单路径。

关联：设计 8.12、7.11、CLAUDE.md AI 边界。

### 1.27 数据降级逻辑

| # | 内容 | 产出 |
|---|---|---|
| 1.27.1 | 数据过期/源异常 → 只出 data_quality/system 预警，不出方向建议 | 降级 |

验收标准：
- [ ] 数据过期时只出 data_quality 预警，无方向建议。

关联：设计 4.6、8.7。

### 1.28 只读查询 API

| # | 内容 | 产出 |
|---|---|---|
| 1.28.1 | `GET /api/v1/ai-advisor/recommendations`(列表) / `{id}`(详情) | 接口 |
| 1.28.2 | `GET /api/v1/ai-advisor/alerts`(列表) / `POST /api/v1/ai-advisor/alerts/{id}/ack`(确认) | 接口 |
| 1.28.3 | 只读，不产生交易信号；返回数据时间戳与过期时间，非 fresh 显示质量提示 | 约束 |

验收标准：
- [ ] 全部只读，不产生信号。
- [ ] 返回含数据时间戳/过期/质量提示。

关联：设计 8.7~8.10。

---

## 工作流 F — 策略引擎骨架 + 热加载

### 1.34 策略引擎骨架 + 热加载 + strategy_service 权限边界

| # | 内容 | 产出 |
|---|---|---|
| 1.34.1 | 统一策略基类，定义 `on_tick()` / `on_bar()` / `generate_signal()` 接口 | 基类 |
| 1.34.2 | 策略注册/调度框架（不实现具体策略，具体策略在 2.7） | 调度框架 |
| 1.34.3 | **策略参数热加载框架**：参数后台改、无需重启（设计 4.5 阶段 1 交付） | 热加载 |
| 1.34.4 | strategy_service 角色只能提交 `POST /api/v1/trade-signals`，**无任何 `/api/v1/ea/...` 指令/下单权限**（越权测试） | 权限隔离 |
| 1.34.5 | 策略产出信号与人工信号走完全相同 `pending→risk_check→command→execution` 链路 | 同链路 |

验收标准：
- [ ] 策略基类与调度/热加载框架可用，参数改无需重启。
- [ ] strategy_service 提交信号成功、调用任何 EA 接口一律 403 + 留痕。
- [ ] 策略信号与人工信号同链路、审计可区分 source。

关联：设计 4.5、14 章、ADR-003、CLAUDE.md。

---

## 工作流 G — 后台面板

### 1.29 登录 + 账户列表

| # | 内容 | 产出 |
|---|---|---|
| 1.29.1 | 登录页 + 账户列表：净值/余额/保证金/EA 在线状态/最后心跳 | 页面 |

验收标准：
- [ ] 账户状态与 EA 在线状态正确展示。

关联：设计 4.1。

### 1.30 信号/风控/链路视图

| # | 内容 | 产出 |
|---|---|---|
| 1.30.1 | signal→risk_check→command→execution→deal 全链路展示 | 页面 |

验收标准：
- [ ] 全链路可见且可追溯。

关联：设计 4.1。

### 1.31 持仓/订单/成交

| # | 内容 | 产出 |
|---|---|---|
| 1.31.1 | 三张对账表只读展示 | 页面 |

验收标准：
- [ ] 与 demo 现场一致。

关联：设计 4.1。

### 1.32 AI 建议卡片 + 预警列表

| # | 内容 | 产出 |
|---|---|---|
| 1.32.1 | 建议卡片 + 预警列表，含数据时间戳、质量提示、模型版本 | 页面 |

验收标准：
- [ ] 展示数据快照/模型版本/理由摘要，非 fresh 显示质量提示。

关联：设计 4.1、4.6。

### 1.33 人工创建信号表单（Gate 1B 范围）

| # | 内容 | 产出 |
|---|---|---|
| 1.33.1 | 交易员手动下单入口，与 API 创建走同一链路 | 表单 |

验收标准：
- [ ] 表单创建信号与 API 创建走同一链路。

关联：设计 4.1、8.5。

---

## Gate 1A — 单账户交易闭环 + lease 可靠性（最高优先，全部在 XM demo 终端）

涉及任务：1.1~1.16、1.17~1.22b、1.34。**不依赖前端**——人工信号通过 API/脚本创建。证据：`docs/gates/gate-1a-demo-trade.md`

- [ ] demo 上完成一笔黄金开仓 + 平仓（API 人工信号 + CSV 导入各一单）。
- [ ] 无止损指令被拒、超最大点差被拒、重复指令不重复下单。
- [ ] 同账户多个同向仓位受最大持仓数和最大手数限制；锁仓净/总敞口计算正确。
- [ ] **lease 故障注入矩阵 L1~L8 全部通过**（脚本框架见 P0.5-2），结果归档。
- [ ] 数据库并发拉取无重复占用（FOR UPDATE SKIP LOCKED 验证）。
- [ ] EA 重启：本地缓存生效，已执行指令不重复下单；VPS 重启恢复演练通过。
- [ ] 鉴权：伪造/篡改 alias 无法操作非绑定账户；过期时间戳/重放 nonce 被拒并告警。
- [ ] 中心不可达时 EA 只允许保护性操作（实测）。
- [ ] **策略服务权限边界**：strategy_service 能提交 `/api/v1/trade-signals`，调用任何 `/api/v1/ea/...` 一律 403 并留痕。
- [ ] **策略信号同链路 + 审计可区分 source**：strategy_service 信号入库正确记录 source、与人工信号同链路、审计链可按 source 区分并留痕。
- [ ] **EA 构建验证归档**：.ex5 编译日志、源码版本、.ex5 hash、MT5 terminal build 已记录，验收所用 .ex5 与归档 hash 一致。

## Gate 1B — 后台链路展示 + 对账

涉及任务：1.29~1.31、1.33。证据：`docs/gates/gate-1b-backend-link.md`

- [ ] 全链路 signal→risk_check→command→execution→deal 在后台可见且可追溯。
- [ ] 持仓/订单/成交三张对账表正确展示，与 demo 现场一致。
- [ ] 对账差异场景能在后台体现并告警。
- [ ] 人工创建信号表单可用，与 API 创建走同一链路。

## Gate 1C — AI Advisor MVP（不阻塞 1A/1B）

涉及任务：1.23~1.28、1.32。证据：`docs/gates/gate-1c-ai-advisor.md`

- [ ] **行情源 API Key 实测记录已归档**（symbol 映射、合约类型、延迟、盘口可用性边界）。
- [ ] 行情新鲜时出建议卡片，数据过期时只出 data_quality 预警。
- [ ] AI 服务账号无法调用 `/api/v1/trade-signals` 和 `/api/v1/ea/...`（越权测试通过）。
- [ ] 后台可查看 AI 建议的数据快照、模型版本和理由摘要。

> 阶段 1 整体通过 = 1A + 1B + 1C 全部归档通过。

---

## 风险与注意

| 风险 | 影响 | 缓解 | 负责闸门 |
|---|---|---|---|
| lease 状态机边界处理不全 → 重单/丢单 | 资金损失 | P0.5-2 故障注入 L1~L8 全过；默认不自动重发开仓 | Gate 1A |
| 黄金规格 EA 读取错误 → 手数算错 | 超额风险 | OrderCheck 强制校验；规格快照入库双校验；demo 多服务器验证 | Gate 1A |
| 鉴权被绕过（alias 冒用/重放） | 越权操作账户 | Token 解析账户 + HMAC + nonce；越权测试纳入验收 | Gate 1A |
| 策略服务绕过风控直连 EA | 失控下单 | 1.34.4 权限隔离 + Gate 1A 越权测试 | Gate 1A |
| 行情源实测不达标（无 CME/盘口不可用） | AI 范围缩水 | 1.23 前置实测决定 1.24~1.28 范围；保留双源 | Gate 1C |
| AI 输出被当动作执行（提示词注入） | 失控下单 | 结构化校验 + 硬边界（无下单权限）+ 外部数据不可信 | Gate 1C |
| trade_commands 先建简版后补 | lease/对账返工 | 1.1.4 一次按 7.4 完整字段建 | Gate 1A |

## 完成定义（DoD）

七条工作流各任务验收标准全绿，Gate 1A / 1B / 1C 三份证据归档并 sign-off。其中 Gate 1A（含 lease L1~L8 全过）是最高优先、必须独立先过；1B/1C 不得作为 1A 前置。此后 Phase 2 可按任务依赖推进（2.1~2.9 依赖 1A，2.11/2.12 依赖 1C）。

---

> 本分解文档随计划文档演进同步更新。落地实现需在本分解经确认后再执行。设计 5.2 reason_code 全集、7.4 trade_commands 字段、第 6 章手数公式、8.0 鉴权契约、11.1 状态机以设计文档原文为准，实装前逐字核对。
