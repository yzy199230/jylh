# XM MT5 黄金团队量化交易系统设计文档

版本：0.4  
日期：2026-06-27  
目标品种：XM MT5 黄金，实际交易符号以终端为准，常见为 `GOLD` 或 `GOLD#`  
系统定位：团队现货黄金/黄金 CFD 交易执行、风控、审计与监控平台

## 1. 背景与目标

本系统面向使用 XM MT5 交易黄金的团队，目标不是单独写一个自动下单 EA，而是建设一套可控、可审计、可扩展的团队交易系统。

核心目标：

- 统一接入多个 XM MT5 账户。
- 支持人工信号、策略信号和后续量化策略统一进入风控流程。
- 所有交易指令必须先经过中心风控，再由 EA 执行。
- 每个账户的 EA 保留本地兜底风控，防止中心服务异常、网络异常或指令异常导致失控交易。
- 后台可以查看账户状态、持仓、订单、盈亏、风险占用和拒单原因。
- 支持团队级熔断，例如禁止开仓、全部平仓、暂停某个账户、暂停某个策略。
- 提供 AI 交易建议与风险预警，辅助交易员判断市场状态、持仓风险和事件风险。

非目标：

- 第一版不直接接入 MT5 Manager API。
- 第一版不做高频交易。
- 第一版不做复杂多策略组合优化。
- AI agent 不自动下单、不直接调用 EA、不绕过人工确认和中心风控。
- 第一版不承诺自动盈利，本系统是执行与风控基础设施，不是收益保证系统。

## 2. 关键业务假设

- 券商：XM。
- 交易终端：MetaTrader 5。
- 交易品种：黄金。EA 中不能写死 `XAUUSD`，必须允许配置 `TradeSymbol`，并从终端动态读取合约规格。
- 账户组织方式：每个交易账户对应一个 MT5 终端实例，每个终端挂载一个执行 EA。
- 中心服务不直接持有 MT5 登录密码，账户登录由 MT5 终端本地完成。
- 中心服务只下发交易指令，EA 负责最终执行与回报。
- 团队成员分为管理员、风控员、交易员、观察员。

## 3. 总体架构

```mermaid
flowchart TD
    A[人工交易员/策略服务] --> B[中心交易 API]
    B --> C[中心风控引擎]
    C --> D[交易指令队列]
    D --> E1[MT5 终端 1 + 执行 EA]
    D --> E2[MT5 终端 2 + 执行 EA]
    D --> E3[MT5 终端 N + 执行 EA]
    E1 --> F1[XM MT5 账户 1]
    E2 --> F2[XM MT5 账户 2]
    E3 --> F3[XM MT5 账户 N]
    E1 --> G[成交/持仓/心跳回传]
    E2 --> G
    E3 --> G
    G --> H[交易数据库]
    H --> I[后台管理面板]
    C --> J[告警服务]
    E1 --> J
    E2 --> J
    E3 --> J
    K[行情/经济日历数据源] --> L[AI Advisor 建议与预警]
    G --> L
    H --> L
    L --> I
    L --> J
```

推荐采用模块化单体架构起步：

- 第一阶段用一个后端服务承载账户、风控、指令、审计、后台 API。
- 数据库使用 PostgreSQL。
- Redis 用于短期状态、指令锁、心跳缓存和轻量队列。
- AI Advisor 作为独立业务模块接入同一个后端工程，第一版只生成建议、预警和复盘记录，不生成交易指令。
- 后续账户数量、策略数量、并发压力上来后，再拆分交易执行网关、风控服务、策略服务和行情服务。

### 3.1 技术栈声明

| 组件 | 选型 | 说明 |
|------|------|------|
| 后端框架 | Python 3.11+ / FastAPI | 异步支持好、Pydantic 模型与信号格式直接映射、自动 OpenAPI 文档 |
| ORM | SQLAlchemy 2.0+ (async) | 与 FastAPI 生态无缝配合、支持 async session |
| 数据库 | PostgreSQL 15+ | 事务一致性、`SELECT ... FOR UPDATE SKIP LOCKED` 指令锁 |
| 缓存/轻量队列 | Redis 7+ | 心跳缓存、短期状态、SETNX 分布式锁 |
| 任务队列 | Celery / ARQ | 异步告警、报告生成等后台任务 |
| 前端 | React + Ant Design | 后台管理面板，第一版用 React |
| EA 语言 | MQL5 | MT5 原生 EA，编译为 `.ex5` |
| 策略引擎 | Python | 与后端同语言，共享数据模型和配置 |
| 行情数据 | iTick / Infoway | 用于 AI Advisor 的实时行情、K 线、盘口、点差和历史数据 |
| AI 分析 | 可插拔 LLM Provider | 第一版只输出建议、预警、风险解释和复盘，不直接下单 |
| 部署 | Docker Compose | 后端 + PG + Redis 容器化，EA 运行在 Windows MT5 终端 |
| 告警 | 企业微信 / 飞书 / Telegram | 按团队偏好配置 webhook |

**关键约束**：
- EA 与中心服务通过 HTTP 通信，利用 MQL5 `WebRequest` 函数（需在 MT5 工具→选项→EA 交易中配置允许的 URL 白名单）。
- `WebRequest()` 是**同步阻塞调用**，且**无法在策略测试器（Strategy Tester）中执行**。因此：
  - 所有网络调用放在 `OnTimer()` 调度，不放在 `OnTick()`，避免阻塞行情事件处理。
  - 每次 `WebRequest` 设置明确超时上限（建议拉取/回传 ≤ 3000ms，心跳 ≤ 2000ms）。
  - 失败采用指数退避重试（如 1s→2s→4s→8s，封顶 30s），连续失败进入本地熔断：只允许保护性操作。
  - `PollIntervalSeconds` 默认提高到 ≥ 2，网络抖动时按退避自动拉长，避免每秒阻塞。
  - EA 验收必须在真实 demo 终端进行，**不依赖策略测试器**（测试器无法发起 WebRequest）。
  - 拉取到的指令、待回传的执行结果需本地缓存（文件/全局变量），断网恢复后补传。
- 所有内部时间统一使用 **UTC 时间戳**，EA 上报时附带 `terminal_time` 和 `terminal_timezone` 供审计参考。
- API 路径统一使用版本前缀 `/api/v1/...`（含 EA 网关、信号、风控全部接口），确保前后兼容。

## 4. 核心模块

### 4.1 后台管理面板

功能：

- 登录与权限管理。
- 账户列表、账户净值、余额、保证金、可用保证金。
- 持仓列表、订单列表、成交历史。
- 创建人工交易指令。
- 查看策略信号。
- 查看风控审批结果。
- 一键暂停开仓。
- 一键恢复开仓。
- 一键平仓，需二次确认和权限校验。
- 查看 EA 在线状态、最后心跳时间、终端版本、交易符号规格。
- 查看 AI 建议卡片：市场状态、方向倾向、关键价位、失效条件、风险提示。
- 查看 AI 预警列表：点差异常、波动放大、持仓浮亏、保证金下降、重大事件临近。
- 查看 AI 建议复盘：建议生成时的数据快照、模型版本、触发规则和后续市场表现。

第一版使用 React + Ant Design 实现。

### 4.2 中心交易 API

职责：

- 接收交易员或策略服务提交的交易信号。
- 标准化指令字段。
- 调用中心风控引擎。
- 通过风控后生成待执行交易指令。
- 接收 EA 回传的执行结果。
- 记录完整审计日志。

典型指令字段：

```json
{
  "signal_id": "sig_20260627_000001",
  "strategy_id": "manual",
  "account_group_id": "xm_gold_team_01",
  "symbol": "GOLD",
  "side": "BUY",
  "order_type": "MARKET",
  "risk_percent": 0.5,
  "stop_loss_price": 2300.00,
  "take_profit_price": 2320.00,
  "max_spread_points": 300,
  "expire_at": "2026-06-27T15:30:00+08:00",
  "created_by": "trader_001"
}
```

### 4.3 中心风控引擎

中心风控是系统核心，所有信号必须经过中心风控。

账户级风控：

- 单账户最大持仓数量。
- 单账户最大总手数。
- 单笔最大风险百分比。
- 单日最大亏损百分比。
- 单周最大亏损百分比。
- 连续亏损次数达到阈值后暂停开仓。
- 保证金水平低于阈值时禁止开仓。
- 账户净值低于阈值时进入保护模式。

品种级风控：

- 只允许交易白名单品种，例如 `GOLD`、`GOLD#`。
- 禁止在点差过高时开仓。
- 禁止在交易时间异常或临近休市时开仓。
- 最小止损距离必须满足券商限制。
- 最大止损距离和最大亏损金额受控。

策略级风控：

- 每个策略每日最大亏损。
- 每个策略最大同时持仓。
- 每个策略最大下单频率。
- 禁止多个策略在同一账户上互相对冲，除非明确允许。

团队级风控：

- 团队总敞口限制。
- 团队总日亏损限制。
- 团队回撤达到阈值后全局暂停开仓。
- 风控员可手动熔断全部账户。

多单与对冲风控：

- 允许同一账户同一品种持有多个同向仓位，受单账户最大持仓数量和最大总手数双重限制。
- 允许锁仓（同一品种同时持有 BUY 和 SELL），但需明确账户 MT5 为 hedging 模式，netting 模式下 MT5 本身不支持锁仓。
- 锁仓状态下团队级敞口必须同时按以下口径计算并分别设限，**不能只看净敞口**：
  - 净敞口（net）：`abs(BUY 总量 − SELL 总量)`，反映方向性风险。
  - 总敞口（gross）：`BUY 总量 + SELL 总量`，反映总开仓规模与对冲腿数量。
  - 保证金占用：以 EA 上报的实际 `account_margin` 为准。hedging 模式下不同券商可能按较大单边、双边或特定 hedged margin 计算，不能用净敞口推算保证金，参见 MQL5 Symbol Properties 中 `SYMBOL_MARGIN_*` 与 hedged margin 相关属性。
  - 浮亏风险：锁仓两腿可能同时存在浮亏（点差/隔夜费/不对称止损），按两腿浮亏之和评估，不因方向对冲而抵消。
- 团队级既要限制净敞口上限，也要限制总敞口上限和保证金占用上限，避免锁仓账户用"净敞口接近 0"绕过规模限制。
- 禁止同一策略在同一账户上自对冲（同一 strategy_id 的 BUY 与 SELL 互抵），除非策略声明为对冲策略并经过审批。
- 风控引擎对锁仓仓位分别计算盈亏，不因对冲而放宽单日/单周亏损限制。

风险参数配置矩阵：

所有风控参数支持通过后台面板和 API 动态修改，修改后实时生效，变更前后值写入审计日志。

| 参数层级 | 可设参数 | 默认值 | 可修改角色 |
|---------|---------|--------|-----------|
| 账户级 | 最大持仓数量 | 3 单 | 风控员、管理员 |
| 账户级 | 最大总手数 | 3.0 lot | 风控员、管理员 |
| 账户级 | 单笔风险百分比 | 0.5% | 风控员、管理员 |
| 账户级 | 单日最大亏损百分比 | 2.0% | 风控员、管理员 |
| 账户级 | 单周最大亏损百分比 | 5.0% | 风控员、管理员 |
| 账户级 | 连续亏损暂停阈值 | 5 次 | 风控员、管理员 |
| 账户级 | 保证金水平最低阈值 | 200% | 管理员 |
| 账户级 | 净值保护阈值 | 初始净值 × 70% | 管理员 |
| 品种级 | 交易品种白名单 | `GOLD`, `GOLD#` | 管理员 |
| 品种级 | 最大点差（points） | 300 | 风控员、管理员 |
| 品种级 | 最小止损距离（points） | 50（不低于券商要求） | 管理员 |
| 品种级 | 休市前禁止开仓（分钟） | 5 min | 管理员 |
| 策略级 | 每日最大亏损 | 随策略设定 | 风控员、管理员 |
| 策略级 | 最大同时持仓数 | 随策略设定 | 风控员、管理员 |
| 策略级 | 最大下单频率 | 随策略设定 | 风控员、管理员 |
| 策略级 | 是否允许对冲 | 默认禁止 | 风控员、管理员 |
| 团队级 | 总净敞口上限（net） | 10.0 lot | 风控员、管理员 |
| 团队级 | 总敞口上限（gross） | 16.0 lot | 风控员、管理员 |
| 团队级 | 总保证金占用上限 | 随账户净值设定 | 风控员、管理员 |
| 团队级 | 总日亏损百分比 | 5.0% | 风控员、管理员 |
| 团队级 | 回撤熔断线 | 初始总净值 × 85% | 管理员 |

### 4.4 MT5 执行 EA

EA 是交易执行代理，不是策略核心。

EA 主要职责：

- 定时向中心 API 发送心跳。
- 上报账户信息：余额、净值、保证金、可用保证金、当前持仓。
- 上报品种规格：最小手数、最大手数、手数步长、tick size、tick value、stops level。
- 拉取当前账户待执行指令。
- 执行本地风控。
- 调用 MQL5 交易函数下单、改 SL/TP、平仓。
- 回传成交结果、错误码、拒单原因。

EA 必须包含的本地风控：

- 禁止执行过期指令。
- 禁止执行重复指令。
- 禁止无止损开仓，除非中心指令明确允许且账户配置允许。
- 禁止超过最大手数。
- 禁止点差超过限制。
- 禁止交易符号和配置不一致。
- 禁止在自动交易关闭时误判为已执行。
- 中心服务超过指定时间不可达时，只允许保护性操作，不允许新开仓。

EA 推荐输入参数：

```text
ApiBaseUrl = http://127.0.0.1:8000
ApiToken = account_specific_token
TradeSymbol = GOLD
AccountAlias = xm_gold_001
MagicNumber = 2026062701
PollIntervalSeconds = 2
HeartbeatIntervalSeconds = 5
WebRequestTimeoutMs = 3000
MaxBackoffSeconds = 30
ApiUnreachableProtectiveOnlySeconds = 30
MaxSpreadPoints = 300
MaxPositions = 1
MaxVolumeLots = 1.0
RequireStopLoss = true
EmergencyCloseEnabled = true
DryRun = true
```

### 4.5 策略服务

策略服务是量化交易的核心产出层，与人工信号共用 `POST /api/v1/trade-signals` 接口进入风控链路。以下策略类型按阶段交付：

阶段 1 交付（基础策略接入）：

- Python 策略引擎骨架：统一的策略基类，定义 `on_tick()` / `on_bar()` / `generate_signal()` 接口。
- 策略配置热加载：策略参数通过后台面板修改，无需重启服务。
- 人工信号创建 API（已有），策略信号同接口、同链路。
- CSV/JSON 信号导入：支持外部系统通过文件批量提交信号。

阶段 2 交付（策略扩展）：

- 均线交叉、突破、震荡区间等基础策略。
- TradingView webhook 信号桥接。
- 策略版本管理：每个策略入库时记录版本号，每笔交易可追溯到策略版本。
- 新闻时间过滤器：对接经济日历，非农/利率决议等事件前后暂停开仓。

阶段 3 交付（策略运营）：

- 策略级盈亏统计、胜率、盈亏比、回撤分析。
- 模拟盘与实盘双通道，模拟盘验证后审批上线实盘。
- 多策略组合：同一账户可运行多个策略，按优先级或分配权重。

硬约束（所有阶段生效）：

- 策略服务**只能提交信号**，绝对不能绕过中心风控直接下单。
- 策略信号与人工信号走完全相同的 `pending → risk_check → command → execution` 链路。
- 每个策略账号独立，权限为 `strategy_service`，只能提交信号和查询自己的统计。

### 4.6 AI Advisor 建议与预警

AI Advisor 是辅助决策模块，不是自动交易模块。第一版只生成建议、预警和复盘记录，不创建交易信号、不调用 EA、不生成交易指令。

核心职责：

- 接入 iTick / Infoway 行情数据，读取黄金实时价格、K 线、盘口、点差和历史波动。
- 读取系统内账户状态、持仓、浮动盈亏、保证金水平、团队敞口和风控阈值。
- 计算基础特征：均线、ATR、波动率、支撑阻力、趋势强弱、价格偏离、点差异常。
- 现货黄金聚合盘口仅作为点差、报价质量和流动性粗略参考，不用于 footprint、delta、吸收/失衡等微观结构判断；如需真实订单流分析，必须另接 CME 等授权订单流数据源。
- 对接经济日历和重要新闻事件，识别非农、CPI、FOMC、利率决议等高风险窗口。
- 生成建议卡片：方向倾向、建议动作、关键价位、失效条件、理由、风险等级。
- 生成预警事件：账户风险、持仓风险、市场波动、点差异常、事件风险、系统异常。
- 向后台面板和告警渠道推送建议与预警。
- 保存每次建议的输入数据快照、特征值、模型版本、提示词版本、输出文本和后续复盘结果。

硬边界：

- AI Advisor **不得**调用 `/api/v1/trade-signals` 自动创建信号。
- AI Advisor **不得**调用 `/api/v1/ea/...` 或任何交易指令接口。
- AI Advisor **不得**拥有 `strategy_service` 或 `ea_agent` 权限。
- AI 输出必须标记为"建议/预警"，不能标记为"指令"、"订单"或"审批通过"。
- 如果后续增加"采纳为人工信号"按钮，必须由 `trader` 在后台手动确认，并进入人工信号与中心风控链路。
- 实盘环境下，AI 建议必须带风险提示和数据时间戳；数据过期或行情源异常时只能输出"数据不足/暂停建议"。

建议类型：

| 类型 | 示例 | 触发来源 |
|------|------|----------|
| 市场状态建议 | 当前黄金处于震荡，追多胜率下降，建议等待突破确认 | K 线、均线、ATR、支撑阻力 |
| 风险预警 | 当前持仓浮亏接近日内亏损阈值 80%，建议降低风险暴露 | 持仓、净值、风控参数 |
| 点差预警 | 当前点差超过历史均值 3 倍，建议暂停短线开仓 | 实时报价、点差统计 |
| 事件预警 | CPI 公布前 30 分钟，波动风险升高，建议暂停新开仓 | 经济日历 |
| 系统预警 | 行情源延迟超过阈值，AI 建议降级为不可用 | 行情采集器、任务监控 |

AI 建议卡片字段建议：

```json
{
  "symbol": "GOLD",
  "market_regime": "trend_up / range / volatile / unclear",
  "bias": "bullish / bearish / neutral",
  "suggestion": "wait / cautious_long / cautious_short / reduce_risk / avoid_trading",
  "confidence": 0.62,
  "risk_level": "low / medium / high",
  "key_levels": {
    "support": [2310.5, 2302.0],
    "resistance": [2325.0, 2338.0]
  },
  "invalidation": "跌破 2310.5 后当前偏多判断失效",
  "reason_summary": "价格在短周期均线之上，但 ATR 放大且临近事件窗口，追多风险偏高",
  "data_timestamp": "2026-06-27T07:30:00Z"
}
```

### 4.7 审计与日志

所有关键行为必须入库：

- 用户登录。
- 创建交易信号。
- 风控通过/拒绝。
- 指令下发。
- EA 拉取指令。
- EA 拒单。
- EA 下单请求。
- MT5 返回结果。
- 成交、平仓、修改 SL/TP。
- 手动熔断。
- 参数修改。
- AI 建议生成。
- AI 预警触发与解除。
- AI 建议被人工查看、忽略或手动采纳为人工信号。
- AI Provider、行情源、经济日历源异常。

AI 建议的查看、忽略、采纳等用户行为由通用 `audit_logs` 记录完整行为流水；`ai_advisor_recommendations` 只保存建议当前状态和关键关联 ID，避免把多次查看行为压成单字段。

每笔交易建议用以下链路串起来：

```text
signal_id -> risk_check_id -> trade_command_id -> ea_execution_id -> mt5_order_ticket -> mt5_deal_ticket
```

## 5. 交易与风控流程

### 5.1 开仓流程

```mermaid
sequenceDiagram
    participant U as 交易员/策略
    participant API as 中心交易 API
    participant R as 中心风控
    participant Q as 指令队列
    participant EA as MT5 执行 EA
    participant MT5 as XM MT5

    U->>API: 提交交易信号
    API->>R: 请求风控审批
    R-->>API: 通过或拒绝
    API->>Q: 生成待执行指令
    EA->>API: 心跳并拉取指令
    API-->>EA: 返回待执行指令
    EA->>EA: 本地风控检查
    EA->>MT5: 下单
    MT5-->>EA: 返回订单结果
    EA->>API: 回传执行结果
```

### 5.2 拒单流程

拒单必须记录明确原因，例如：

- `SYMBOL_NOT_ALLOWED`
- `SPREAD_TOO_HIGH`
- `STOP_LOSS_REQUIRED`
- `DAILY_LOSS_LIMIT_REACHED`
- `MAX_POSITION_LIMIT_REACHED`
- `MARGIN_LEVEL_TOO_LOW`
- `COMMAND_EXPIRED`
- `DUPLICATE_COMMAND`
- `MT5_TRADE_DISABLED`
- `BROKER_REJECTED`

### 5.3 熔断流程

熔断分三级：

- 一级：禁止新开仓，保留平仓和修改止损权限。
- 二级：禁止新开仓，并把所有持仓止损收紧到保护价。
- 三级：全部平仓，并锁定账户，需管理员和风控员共同恢复。

## 6. 手数计算原则

黄金必须按实际合约规格动态计算，不能写死点值。

基本公式：

```text
单笔风险金额 = 账户净值 * 风险百分比
止损距离(价格) = abs(入场价 - 止损价)
止损距离(ticks) = 止损距离(价格) / SYMBOL_TRADE_TICK_SIZE
每手亏损(账户币种) = 止损距离(ticks) * 每 tick 价值(账户币种)
理论手数 = 单笔风险金额 / 每手亏损(账户币种)
最终手数 = 按 SYMBOL_VOLUME_STEP 向下取整，并限制在 SYMBOL_VOLUME_MIN 与 SYMBOL_VOLUME_MAX 之间
```

EA 启动时必须读取（含币种与方向相关属性）：

```mql5
SYMBOL_TRADE_CONTRACT_SIZE
SYMBOL_POINT
SYMBOL_TRADE_TICK_SIZE
SYMBOL_TRADE_TICK_VALUE          // 通用 tick value
SYMBOL_TRADE_TICK_VALUE_PROFIT   // 盈利方向 tick value
SYMBOL_TRADE_TICK_VALUE_LOSS     // 亏损方向 tick value（手数计算按 LOSS 取值更保守）
SYMBOL_VOLUME_MIN
SYMBOL_VOLUME_MAX
SYMBOL_VOLUME_STEP
SYMBOL_TRADE_STOPS_LEVEL         // 最小止损/止盈距离
SYMBOL_TRADE_FREEZE_LEVEL        // 冻结距离，距现价过近不可改单
SYMBOL_DIGITS
SYMBOL_ORDER_MODE                // 允许的订单类型
SYMBOL_FILLING_MODE              // 允许的成交模式（FOK/IOC/RETURN）
SYMBOL_CURRENCY_PROFIT           // 利润币种
SYMBOL_CURRENCY_MARGIN           // 保证金币种
```

手数计算与下单校验要点：

- **不要只用 `SYMBOL_TRADE_TICK_VALUE`**。黄金 CFD 不同服务器规格差异大，应优先使用 `SYMBOL_TRADE_TICK_VALUE_LOSS` 计算风险（更保守），并在 `SYMBOL_CURRENCY_PROFIT` 与账户币种不一致时做币种换算。
- 价格→盈亏换算优先用 `OrderCalcProfit()` 反推每手亏损，比手工乘除更贴近券商实际计价。
- 下单前必须调用 `OrderCheck()`：校验保证金充足、手数合法、止损距离满足 `SYMBOL_TRADE_STOPS_LEVEL`、改单距离满足 `SYMBOL_TRADE_FREEZE_LEVEL`。
- 成交模式必须按 `SYMBOL_FILLING_MODE` 选择 FOK/IOC/RETURN，错误的 filling type 会被券商直接拒单。
- 止损距离小于 `SYMBOL_TRADE_STOPS_LEVEL` 时，EA 本地拒单并回传 `INVALID_STOPS`，不向券商发送注定失败的请求。
- 中心服务保存 EA 上报的完整规格快照（含上述全部属性），用于风控审批前的二次校验和事后审计，券商改规格后能对账发现。

## 7. 数据模型草案

### 7.1 accounts

| 字段 | 说明 |
|---|---|
| id | 内部账户 ID |
| broker | 固定为 XM 或后续扩展 |
| mt5_login | MT5 登录号，可脱敏展示 |
| alias | 团队内账户别名 |
| status | active / paused / locked |
| max_daily_loss_percent | 最大日亏损百分比 |
| max_risk_per_trade_percent | 单笔最大风险 |
| max_total_volume | 最大总手数 |
| created_at | 创建时间 |

### 7.2 trade_signals

| 字段 | 说明 |
|---|---|
| id | 信号 ID |
| source | manual / strategy / webhook |
| adopted_from_ai_recommendation_id | 采纳 AI 建议生成的人工信号来源，可为空；`source` 仍为 manual，用该字段区分纯人工与 AI 启发的人工 |
| strategy_id | 策略 ID |
| symbol | 交易品种 |
| side | BUY / SELL |
| order_type | MARKET / LIMIT / STOP |
| entry_price | 入场价，可为空 |
| stop_loss_price | 止损价 |
| take_profit_price | 止盈价 |
| risk_percent | 风险百分比 |
| status | pending / approved / rejected / expired |
| created_by | 创建人 |

### 7.3 risk_checks

| 字段 | 说明 |
|---|---|
| id | 风控检查 ID |
| signal_id | 信号 ID |
| account_id | 账户 ID |
| result | approved / rejected |
| reason_code | 拒绝原因 |
| reason_detail | 详细说明 |
| calculated_volume | 计算手数 |
| risk_amount | 风险金额 |
| checked_at | 检查时间 |

### 7.4 trade_commands

`trade_commands` 必须覆盖文档承诺的全部操作（开仓、平仓、改 SL/TP、一键平仓、紧急平仓），不能只支持开仓。

| 字段 | 说明 |
|---|---|
| id | 指令 ID |
| signal_id | 信号 ID，保护性/熔断指令可为空 |
| account_id | 账户 ID |
| command_type | `OPEN` / `CLOSE` / `CLOSE_PARTIAL` / `MODIFY_SLTP` / `CLOSE_ALL` / `EMERGENCY_CLOSE` |
| symbol | 交易品种 |
| side | BUY / SELL（OPEN 必填；CLOSE 类可空，按 position_ticket 定向） |
| order_type | MARKET / LIMIT / STOP |
| volume | 手数（OPEN/CLOSE_PARTIAL 用） |
| target_position_ticket | 目标持仓 ticket（CLOSE / CLOSE_PARTIAL / MODIFY_SLTP 用） |
| target_order_ticket | 目标挂单 ticket（撤改挂单用） |
| stop_loss_price | 止损价 |
| take_profit_price | 止盈价 |
| max_slippage_points | 允许滑点（points） |
| execution_mode | 成交模式偏好 FOK / IOC / RETURN，最终以 `SYMBOL_FILLING_MODE` 为准 |
| magic_number | 指令对应的 MagicNumber，用于 EA 识别归属 |
| status | `pending` / `locked` / `acked` / `executed` / `partially_executed` / `rejected` / `expired` / `failed` / `reconcile_pending` |
| lease_token | 本次租约令牌，EA 回传 ack/结果时必须带回 |
| locked_by | 锁定该指令的 EA 标识（account_id + ea_instance_id） |
| lease_expires_at | 租约到期时间，超时未 ack 则可回收 |
| retry_count | 已重试次数 |
| idempotency_key | 幂等键，券商侧建议映射到 order comment / magic 以便对账 |
| expire_at | 业务过期时间 |
| created_at | 创建时间 |

command_type 语义：

- `OPEN`：开新仓，需 side / volume / SL，受全部开仓风控约束。
- `CLOSE`：按 `target_position_ticket` 全平指定持仓。
- `CLOSE_PARTIAL`：按 `target_position_ticket` + `volume` 部分平仓，剩余仓位保留。
- `MODIFY_SLTP`：修改指定持仓的 SL/TP，受 `SYMBOL_TRADE_FREEZE_LEVEL` 约束。
- `CLOSE_ALL`：平掉该账户全部持仓（熔断二级/三级、一键平仓使用），无 signal_id 也可下发。
- `EMERGENCY_CLOSE`：紧急平仓，忽略点差/滑点软限制（仍受券商硬限制），最高优先级，绕过非保护性的本地软风控。

> 保护性指令（`CLOSE` / `CLOSE_ALL` / `MODIFY_SLTP` / `EMERGENCY_CLOSE`）在"中心 API 不可达只允许保护性操作"窗口内仍可由 EA 本地触发或执行已缓存的保护指令。

### 7.5 ea_heartbeats

| 字段 | 说明 |
|---|---|
| id | 心跳 ID |
| account_id | 账户 ID |
| account_balance | 余额 |
| account_equity | 净值 |
| margin | 已用保证金 |
| free_margin | 可用保证金 |
| margin_level | 保证金水平 |
| terminal_build | MT5 build |
| ea_version | EA 版本 |
| last_error | 最近错误 |
| received_at | 接收时间 |

### 7.6 executions

| 字段 | 说明 |
|---|---|
| id | 执行记录 ID |
| command_id | 指令 ID |
| account_id | 账户 ID |
| mt5_order_ticket | MT5 订单号 |
| mt5_deal_ticket | MT5 成交号 |
| requested_volume | 请求手数 |
| executed_volume | 成交手数 |
| requested_price | 请求价格 |
| executed_price | 成交价格 |
| result_code | MT5 返回码 |
| result_message | 返回信息 |
| executed_at | 执行时间 |

### 7.7 positions（当前持仓对账）

EA 每次心跳上报完整持仓快照，后端 upsert 维护当前持仓，用于团队敞口、保证金占用、日亏损和重启恢复计算。

| 字段 | 说明 |
|---|---|
| id | 内部 ID |
| account_id | 账户 ID |
| position_ticket | MT5 持仓 ticket（账户内唯一） |
| symbol | 交易品种 |
| side | BUY / SELL |
| volume | 当前手数 |
| open_price | 开仓均价 |
| current_sl | 当前止损 |
| current_tp | 当前止盈 |
| profit | 浮动盈亏（账户币种） |
| swap | 隔夜利息 |
| margin | 该仓位占用保证金 |
| magic_number | 归属策略/EA |
| opened_at | 开仓时间 |
| origin_command_id | 关联开仓指令（如可追溯） |
| last_synced_at | 最近同步时间 |
| state | open / closing / closed（closed 由对账标记） |

### 7.8 orders（挂单对账）

| 字段 | 说明 |
|---|---|
| id | 内部 ID |
| account_id | 账户 ID |
| order_ticket | MT5 挂单 ticket |
| symbol | 交易品种 |
| type | BUY_LIMIT / SELL_LIMIT / BUY_STOP / SELL_STOP |
| volume | 手数 |
| price | 触发价 |
| sl / tp | 止损/止盈 |
| state | placed / filled / canceled / expired |
| origin_command_id | 关联指令 |
| last_synced_at | 最近同步时间 |

### 7.9 deals（成交流水对账）

成交是最权威的账本来源，部分成交、部分平仓、隔夜费、佣金都落到 deals，盈亏统计与对账以此为准。

| 字段 | 说明 |
|---|---|
| id | 内部 ID |
| account_id | 账户 ID |
| deal_ticket | MT5 成交 ticket |
| order_ticket | 关联订单 ticket |
| position_ticket | 关联持仓 ticket |
| symbol | 交易品种 |
| entry | IN / OUT / INOUT（开/平/反手） |
| side | BUY / SELL |
| volume | 成交手数 |
| price | 成交价 |
| profit | 该笔成交盈亏 |
| commission | 佣金 |
| swap | 隔夜费 |
| deal_time | 成交时间（券商时间，附 UTC 换算） |
| origin_command_id | 关联指令（如可追溯） |

### 7.10 position_snapshots（持仓快照，用于重启恢复与审计）

| 字段 | 说明 |
|---|---|
| id | 内部 ID |
| account_id | 账户 ID |
| snapshot_at | 快照时间 |
| equity / balance / margin / free_margin | 账户资金面 |
| net_exposure_lots | 净敞口 |
| gross_exposure_lots | 总敞口 |
| positions_json | 当时全部持仓的结构化快照 |
| source | heartbeat / reconcile / restart_recovery |

> 对账原则：以 EA 上报的 positions/deals 为现场真相，与后端 trade_commands/executions 做差异比对。出现"后端有 executed 指令但现场无对应持仓/成交"或反之时，标记 `reconcile_pending` 并告警，禁止自动重发开仓类指令。

### 7.11 market_data_snapshots（行情数据快照）

AI Advisor 使用的行情数据必须可追溯。实时数据可短期保存在 Redis，但生成建议或预警时必须把当时关键输入固化到数据库。

| 字段 | 说明 |
|---|---|
| id | 内部 ID |
| provider | itick / infoway / manual_import |
| symbol | 行情品种，例如 GOLD / XAUUSD 映射后的内部品种 |
| bid / ask / last | 当前报价 |
| spread_points | 点差 points |
| timeframe | M1 / M5 / M15 / H1 / D1 |
| candles_json | 最近 K 线窗口 |
| orderbook_json | 盘口数据，供应商支持时保存；现货聚合盘口仅作点差/流动性参考，不作 footprint、delta、吸收/失衡类分析 |
| indicators_json | 均线、ATR、波动率、支撑阻力等特征 |
| provider_timestamp | 数据源时间 |
| received_at | 系统接收时间 |
| quality_status | fresh / delayed / stale / provider_error |
| raw_payload_hash | 原始载荷哈希，用于审计去重 |

### 7.12 ai_advisor_recommendations（AI 建议记录）

AI 建议是辅助判断，不是交易信号。该表不得被 EA 或指令队列消费。

| 字段 | 说明 |
|---|---|
| id | 建议 ID |
| symbol | 交易品种 |
| account_group_id | 适用账户组，可为空表示全局市场建议 |
| recommendation_type | market_view / risk_review / event_warning / system_warning |
| market_regime | trend_up / trend_down / range / volatile / unclear |
| bias | bullish / bearish / neutral |
| suggestion | wait / cautious_long / cautious_short / reduce_risk / avoid_trading |
| confidence | 0 到 1 的模型置信度 |
| risk_level | low / medium / high / critical |
| key_levels_json | 支撑、压力、失效价位 |
| reason_summary | 给交易员看的简短理由 |
| full_reasoning | 完整解释文本，内部审计使用 |
| data_snapshot_ids | 关联 market_data_snapshots |
| account_snapshot_json | 生成建议时的账户、持仓、风控阈值快照 |
| event_context_json | 经济日历/新闻事件上下文 |
| model_provider | LLM 供应商 |
| model_name | 模型名称 |
| prompt_version | 提示词版本 |
| status | active / superseded / expired / dismissed / manually_adopted |
| adopted_trade_signal_id | 人工采纳后生成的 trade_signals ID，可为空 |
| last_viewed_at | 最近一次被查看时间，完整查看流水以 audit_logs 为准 |
| dismissed_by | 忽略建议的用户 ID，可为空 |
| dismissed_at | 忽略建议时间，可为空 |
| expires_at | 建议失效时间 |
| created_at | 生成时间 |

如果交易员把 AI 建议手动采纳为人工信号，只能生成一条 `source = manual` 的 `trade_signals`，并在人工信号中记录 `adopted_from_ai_recommendation_id` 供复盘追溯。

### 7.13 ai_alert_events（AI 预警事件）

预警事件用于后台列表和外部通知，不等同于交易指令。

| 字段 | 说明 |
|---|---|
| id | 预警 ID |
| alert_type | spread / volatility / position_loss / margin / drawdown / event / data_quality / system |
| severity | info / warning / critical |
| symbol | 关联品种，可为空 |
| account_id | 关联账户，可为空 |
| account_group_id | 关联账户组，可为空 |
| title | 预警标题 |
| message | 预警内容 |
| trigger_rule | 触发规则标识 |
| trigger_value_json | 触发时的指标值 |
| recommendation_id | 关联 AI 建议，可为空 |
| status | open / acknowledged / resolved / expired |
| acknowledged_by | 确认人 |
| resolved_at | 解除时间 |
| created_at | 触发时间 |

### 7.14 audit_logs（通用审计日志）

所有关键行为进入通用审计日志，尤其是 AI 建议被查看、忽略、采纳为人工信号等行为。普通用户不能删除审计日志。

| 字段 | 说明 |
|---|---|
| id | 审计日志 ID |
| actor_user_id | 操作用户 ID，可为空 |
| actor_service | 操作服务，例如 backend / ai_advisor_service / ea_agent |
| action | 行为类型，例如 ai_recommendation_viewed / ai_recommendation_dismissed / ai_recommendation_adopted / trade_signal_created |
| entity_type | 对象类型，例如 ai_advisor_recommendation / trade_signal / trade_command |
| entity_id | 对象 ID |
| request_id | 请求链路 ID |
| before_json | 变更前摘要，可为空 |
| after_json | 变更后摘要，可为空 |
| metadata_json | IP、User-Agent、模型版本、数据快照 ID 等附加信息 |
| created_at | 发生时间 |

## 8. API 草案

所有接口统一使用 `/api/v1/` 前缀。EA 网关接口归并到 `/api/v1/ea/...`。

### 8.0 EA 身份鉴权契约（所有 EA 接口共用）

EA 鉴权**不依赖请求参数里的 `account_alias`**。alias 仅用于人类可读日志，绝不能作为身份依据。

- 每个 EA 持有账户专属 Bearer Token。后端从 Token 解析出绑定的 `account_id` / `mt5_login` / `environment`（local/demo/live）。
- 请求里若携带 `account_alias`，后端只做"是否与 Token 绑定账户一致"的校验，不一致直接拒绝并告警；任何情况下都以 Token 解析结果为准，忽略 alias 选择账户。
- 防重放：请求头携带 `X-Timestamp`（UTC）与 `X-Nonce`，并对请求体做 HMAC 签名（密钥与 Token 绑定）。后端校验时间戳在允许窗口内（如 ±30s）且 nonce 未用过。
- Token 与环境强绑定：demo Token 不能操作 live 账户，反之亦然。
- Token 支持吊销与轮换，轮换设置重叠窗口（新旧 Token 同时有效一段时间）避免切换瞬间掉线。
- 实盘（live）EA 额外要求 IP 白名单或 mTLS 客户端证书。
- 鉴权失败、签名不符、时间戳过期、nonce 重放、跨账户/跨环境访问全部计入安全审计并触发 P2 告警。

### 8.1 EA 心跳

`POST /api/v1/ea/heartbeat`

用途：EA 上报账户状态、**完整持仓快照**、品种规格和在线状态（账户由 Token 解析，不靠 alias）。

### 8.2 EA 拉取指令

`GET /api/v1/ea/commands`

用途：EA 拉取本账户待执行指令（账户由 Token 解析）。

要求：

- 后端在返回前用 `SELECT ... FOR UPDATE SKIP LOCKED` 将指令置为 `locked`，写入 `lease_token`、`locked_by`、`lease_expires_at`，避免重复执行。
- 指令必须有过期时间（`expire_at`）和幂等键（`idempotency_key`）。
- 返回的每条指令都带 `lease_token`，EA 后续 ack 与回传结果必须带回同一 token。

### 8.3 EA 确认收到指令（ack）

`POST /api/v1/ea/commands/ack`

用途：EA 拉到指令并通过本地风控、准备执行前，先 ack，将指令从 `locked` 置为 `acked`，刷新租约。区分"EA 没拉到"和"拉到但还没执行"两种状态，是断点恢复的关键。

### 8.4 EA 回传执行结果

`POST /api/v1/ea/executions`

用途：EA 回传下单、拒单、平仓、修改止损等结果，必须带 `lease_token` 与 `idempotency_key`。后端据此把指令置为 `executed` / `partially_executed` / `rejected` / `failed`，并写入 executions / deals。

### 8.5 创建交易信号

`POST /api/v1/trade-signals`

用途：交易员、策略服务或 webhook 创建信号。

### 8.6 全局熔断

`POST /api/v1/risk/circuit-breaker`

用途：管理员或风控员触发暂停开仓、全部平仓、锁定账户等动作。

### 8.7 AI Advisor 建议列表

`GET /api/v1/ai-advisor/recommendations`

用途：后台查询 AI 建议卡片，支持按品种、账户组、状态、风险等级和时间范围筛选。

要求：

- 只读接口，不产生交易信号。
- 返回建议生成时的数据时间戳和过期时间。
- 数据源状态不是 `fresh` 时，前端必须显示数据质量提示。

### 8.8 AI Advisor 建议详情

`GET /api/v1/ai-advisor/recommendations/{recommendation_id}`

用途：查看单条建议详情，包括关键价位、理由、数据快照、模型版本和后续复盘字段。

### 8.9 AI 预警列表

`GET /api/v1/ai-advisor/alerts`

用途：后台查询 AI 预警事件，支持按严重级别、账户、品种、状态筛选。

### 8.10 AI 预警确认

`POST /api/v1/ai-advisor/alerts/{alert_id}/ack`

用途：交易员、风控员或管理员确认已读预警。确认只改变预警状态，不影响交易指令。

### 8.11 人工采纳 AI 建议

`POST /api/v1/ai-advisor/recommendations/{recommendation_id}/adopt`

用途：交易员在后台把 AI 建议转为人工信号草稿或人工信号。

要求：

- 只能由 `trader`、`risk_manager` 或 `admin` 手动触发。
- 默认生成草稿，不自动提交风控；若配置允许直接提交，也必须作为 `source = manual` 的人工信号进入 `/api/v1/trade-signals` 链路。
- 请求必须包含交易员确认后的入场、止损、止盈、风险百分比和有效期，不能直接照搬 AI 输出。
- 生成的 `trade_signals` 记录 `adopted_from_ai_recommendation_id`。
- 该接口不得被 AI 服务账号调用。

### 8.12 AI Advisor 内部生成接口

`POST /api/v1/internal/ai-advisor/evaluate`

用途：后台任务触发 AI 建议与预警生成，仅内网或任务队列调用。

要求：

- 使用内部服务鉴权。
- 只允许写入 `ai_advisor_recommendations` 和 `ai_alert_events`。
- 不允许写入 `trade_signals`、`risk_checks`、`trade_commands`。
- 行情数据过期、账户快照过期或数据源异常时，只允许生成 `data_quality` / `system` 预警，不允许生成方向性交易建议。

## 9. 权限设计

角色：

- admin：系统管理员，管理账户、用户、系统参数。
- risk_manager：风控员，审批风控参数、触发熔断、恢复账户。
- trader：交易员，创建人工信号、查看自己权限范围内账户。
- viewer：观察员，只读查看。
- strategy_service：策略服务账号，只能提交信号，不能直接改风控参数。
- ai_advisor_service：AI Advisor 服务账号，只能读取授权数据、写入 AI 建议和预警，不能创建交易信号或交易指令。
- ea_agent：EA 账号，只能心跳、拉取自身账户指令、回传执行结果。

敏感操作需要二次确认：

- 全部平仓。
- 修改最大日亏损。
- 修改单笔最大风险。
- 解锁账户。
- 切换实盘模式。
- 删除账户绑定。
- 采纳 AI 建议为人工信号。

AI Advisor 权限边界：

- `viewer` 可查看建议和预警。
- `trader` 可确认预警、忽略建议、手动采纳建议为人工信号。
- `risk_manager` 可配置 AI 预警阈值、事件黑名单窗口、数据过期阈值。
- `admin` 可配置 AI Provider、行情源密钥、模型开关和服务账号。
- `ai_advisor_service` 不得拥有 `/api/v1/trade-signals` 写权限，不得访问 `/api/v1/ea/...`。

## 10. 部署方案

### 10.1 MVP 部署

- Windows VPS：运行多个 MT5 终端，每个账户一个终端，一个终端挂一个 EA。
- Linux VPS：运行后端 API、PostgreSQL、Redis、后台前端。
- 告警：Telegram、飞书、企业微信或邮件。

### 10.2 目录建议

```text
server/
  app/
    accounts/
    risk/
    trading/
    ea_gateway/
    market_data/
    ai_advisor/
    audit/
  migrations/
  tests/
web/
  src/
ea/
  XmGoldRiskBridgeEA.mq5
docs/
  architecture/
  adr/
```

### 10.3 环境隔离

至少分三套环境：

- local：本地开发。
- demo：XM 模拟盘。
- live：XM 实盘。

实盘必须默认禁用 `DryRun` 之外的危险操作，首次开启实盘需要管理员确认。

## 11. 可靠性与异常处理

必须处理的异常：

- 后端服务不可达。
- EA 无法访问 API。
- MT5 自动交易被关闭。
- 账户掉线。
- 交易品种不可交易。
- 点差异常扩大。
- 下单返回 requote / off quotes / no money / invalid stops。
- 指令重复拉取。
- 指令执行结果回传失败。
- VPS 重启后状态恢复。

关键策略：

- 所有指令使用幂等键。
- EA 本地保存最近已执行指令 ID 和 `idempotency_key`，避免重启后重复下单。
- 后端指令状态机带租约（lease）与确认（ack），见下方 11.1。
- 心跳超时后账户显示离线，并禁止新指令分配到该账户。
- 中心 API 不可达时，EA 不允许新开仓，只允许保护性平仓或移动止损。

### 11.1 指令 lease/ack 状态机与恢复语义

仅有 `pending → locked → executed/rejected/expired` 不足以应对"EA 拉到指令后崩溃 / 断网 / 回传失败"——指令会长期卡在 `locked`，无法判断该重发、过期还是人工介入。完整状态机：

```text
pending
  -> locked            (拉取时占用，写 lease_token / locked_by / lease_expires_at)
  -> acked             (EA 确认收到并通过本地风控，刷新租约)
  -> executed          (回传成交，写 executions/deals)
  -> partially_executed(部分成交，记录已成交手数，剩余按策略决定补单或取消)
  -> rejected          (EA 本地或券商拒单，记原因码)
  -> failed            (执行异常但明确未成交)
  -> expired           (超过 expire_at 仍未执行)
  -> reconcile_pending (lease 超时回收时无法确认是否已下单，转人工对账)
```

租约与超时规则：

- 拉取即占用：`locked` 时写入 `lease_token`、`locked_by`（account_id + ea_instance_id）、`lease_expires_at`（如 now + 30s）。
- 租约到期处理（后台定时巡检）：
  - 状态仍是 `locked`（EA 拉到但从未 ack）：可安全回收为 `pending` 重新分配，因为 EA 还没准备执行。`retry_count` +1，超过上限转 `failed` 并告警。
  - 状态是 `acked`（EA 已准备执行但租约到期且无结果）：**不能直接重发开仓类指令**，因为可能已在券商侧下单。转 `reconcile_pending`，由对账流程比对 deals/positions：
    - 对账发现已成交 → 补登记 executed/deals，指令标 `executed`。
    - 对账确认未成交 → 标 `expired` 或按业务重发。
    - 无法判定 → 保持 `reconcile_pending` + P1 告警，人工介入。
- EA ack 时携带 `lease_token`，token 不匹配（指令已被回收重分配）则拒绝该 EA 继续执行，防止双重下单。
- `CLOSE_ALL` / `EMERGENCY_CLOSE` 等保护性指令可放宽重发限制（重复平仓是安全的），但仍需幂等键去重。
- "可能已下单但未回传"是最高危场景：默认倾向于**不重发开仓**、转人工对账，宁可漏单不可重单。

## 12. 安全设计

- EA 使用账户专属 API Token。
- API Token 支持吊销和轮换。
- 后台使用 MFA。
- 所有公网通信使用 HTTPS。
- 不在中心服务保存 MT5 主密码。
- 审计日志不可由普通用户删除。
- 风控参数变更必须记录变更前后值。
- 实盘环境和模拟盘环境必须隔离。
- 数据库定期备份。
- AI Provider、iTick、Infoway、经济日历等外部 API Key 只能放在服务端密钥管理或环境变量中，不能下发到前端或 EA。
- AI Advisor 的系统提示词、工具权限和输出 schema 必须版本化，变更写入审计。
- AI Advisor 只接收结构化行情、账户和事件摘要，不把用户 Token、EA Token、数据库连接串等敏感密钥放入模型上下文。
- AI 输出必须经过结构化校验，禁止把模型自由文本直接当作系统动作执行。
- AI 建议和预警保留数据快照，避免事后只剩自然语言解释而无法复盘。

## 13. 监控与告警

核心监控：

- EA 心跳超时。
- 账户净值异常下降。
- 日亏损达到 50%、80%、100% 阈值。
- 点差超过阈值。
- 下单失败率升高。
- 账户保证金水平过低。
- 中心 API 错误率。
- 数据库连接异常。
- 指令长时间处于 locked 状态。
- 行情源延迟、断流、返回异常值。
- AI Advisor 生成失败率、超时率、模型拒答率。
- AI 建议数据快照过期或缺失。
- AI 预警长时间未确认。
- 经济日历同步失败。

告警等级：

- P1：实盘账户失控风险，例如熔断失败、无法平仓、净值急跌。
- P2：交易能力受影响，例如 EA 离线、API 不可达。
- P3：普通异常，例如单笔拒单、点差过高。

## 14. MVP 里程碑

### 阶段 1：单账户闭环 + 基础策略接入

交付：

- 后端账户表、信号表、风控表、指令表、执行表。
- 人工创建交易信号 API。
- Python 策略引擎骨架（基类 + `on_tick()` / `on_bar()` / `generate_signal()`）。
- CSV/JSON 信号批量导入 API。
- 中心风控：最大手数、必须止损、最大点差、单笔风险百分比、多单上限、锁仓检测。
- EA 心跳、拉取指令、下单、回传结果。
- AI Advisor 行情源选型与数据质量验证：第一版公开文档选型优先使用 Infoway，iTick 作为备选/补充；上线前需用 API Key 实测黄金品种映射、报价延迟、点差、K 线连续性和盘口质量边界。
- AI Advisor MVP：接入 Infoway 或已通过实测的备选行情源，生成市场状态建议、点差预警、持仓风险预警。
- 后台展示 AI 建议卡片和 AI 预警列表。
- 模拟盘测试。

验收：

- 可以在 XM 模拟盘上完成一笔黄金开仓和平仓（人工 + CSV 导入各一单）。
- 策略信号与人工信号走同一链路，审计链可区分 `source` 字段。
- 后台能看到完整链路：signal → risk_check → command → execution → deal。
- 无止损指令会被拒绝。
- 超最大点差指令会被拒绝。
- 重复指令不会重复下单。
- 同一账户可持有多个同向仓位，受最大持仓数和最大手数限制。
- 锁仓仓位可正常持有，净敞口正确计算。
- AI Advisor 能在行情数据新鲜时生成建议卡片，在行情数据过期时只生成数据质量预警。
- AI Advisor 第一版行情源已完成 iTick / Infoway 公开文档对比记录，默认优先 Infoway；上线前必须补齐 API Key 实测记录，明确黄金 symbol 映射、数据延迟阈值、点差统计口径和盘口不可用于订单流分析的限制。
- AI Advisor 服务账号无法调用 `/api/v1/trade-signals` 和 `/api/v1/ea/...`。
- 后台可以查看 AI 建议的数据快照、模型版本和理由摘要。

### 阶段 2：团队账户管理 + 策略扩展

交付：

- 多账户绑定、账户组。
- 按账户净值比例分配手数。
- 账户级暂停开仓。
- 团队级日亏损限制、回撤熔断。
- 一键禁止开仓、一键平仓。
- 均线交叉、突破策略等基础策略。
- TradingView webhook 信号桥接。
- 新闻时间过滤器（经济日历集成）。
- AI Advisor 接入经济日历，生成重大事件前后风险预警。
- AI 建议可由交易员手动采纳为人工信号草稿，并保留 `adopted_from_ai_recommendation_id`。
- 策略版本管理。

验收：

- 同一个信号可以分发到多个账户。
- 任一账户触发日亏损限制后不再开仓。
- 团队熔断后所有 EA 停止新开仓。
- TradingView alert → webhook → 中心信号 → EA 下单，完整链路可运行。
- 非农等重大事件前后自动暂停开仓，事件结束后恢复。
- CPI、非农、FOMC 等事件前后可触发 AI 风险预警。
- 交易员采纳 AI 建议后，仍以人工信号身份进入中心风控链路。
- 每笔交易可追溯到策略名称和版本号。

### 阶段 3：策略运营与复盘

交付：

- 策略级盈亏统计：收益、回撤、胜率、盈亏比、夏普比率。
- 每日交易报告（自动生成 PDF/飞书推送）。
- AI 建议复盘：建议发出后的价格路径、是否触发失效条件、后续最大有利/不利波动。
- 模拟盘到实盘审批流程。
- 多策略组合：同账户多策略按优先级/权重运行。
- 策略 A/B 对比和绩效排名。

验收：

- 可以按账户、策略、交易员三个维度查看收益、回撤、胜率、盈亏比。
- 可以按建议类型、风险等级、模型版本统计 AI 建议命中率、误报率和人工采纳率。
- 模拟盘策略运行 ≥1 周且风险指标达标后，可通过审批上线实盘。
- 日报自动推送到指定群/频道。

## 15. 关键 ADR

### ADR-001：使用 EA Bridge 而不是第一版接入 MT5 Manager API

状态：Accepted

背景：

普通团队通常没有 MT5 Server/Manager 权限。EA Bridge 可以直接运行在已登录的 MT5 终端上，部署门槛低，适合 MVP。

决策：

第一版采用 MT5 执行 EA 作为交易网关。中心服务通过 HTTP API 与 EA 通信。

正面影响：

- 开发和部署更快。
- 不需要券商级权限。
- 每个账户独立运行，隔离性好。

负面影响：

- 多账户需要多个 MT5 终端。
- 终端稳定性和 VPS 运维变得重要。
- EA 与中心服务之间需要处理轮询、幂等和断线恢复。

替代方案：

- MT5 Python 包：适合本地控制终端，但团队化多账户和长期运行仍需额外封装。
- MT5 Manager API：更强，但获取权限难，适合后期或券商合作场景。

### ADR-002：第一版使用模块化单体而不是微服务

状态：Accepted

背景：

当前系统的最大风险不是吞吐量，而是交易正确性、风控完整性和审计可靠性。

决策：

第一版后端采用模块化单体。账户、风控、交易、EA 网关、审计放在同一个后端工程内，通过模块边界隔离。

正面影响：

- 开发快。
- 调试简单。
- 事务一致性更容易保证。

负面影响：

- 后续规模变大时需要拆分。
- 单服务故障会影响多个功能。

替代方案：

- 微服务：过早增加运维复杂度。
- 纯脚本系统：缺少权限、审计和长期维护能力。

### ADR-003：所有策略必须经过中心风控

状态：Accepted

背景：

团队交易最怕策略绕过风控直接下单，导致超手数、无止损、连续亏损后继续交易。

决策：

策略只能产生信号，不允许直接访问 EA 下单接口。中心风控通过后才生成交易指令。

正面影响：

- 风险规则统一。
- 审计链完整。
- 可以随时熔断策略。

负面影响：

- 下单链路增加一次审批延迟。
- 中心服务需要高可用。

替代方案：

- 策略直接控制 EA：速度快，但风险不可控。
- 每个 EA 内置完整策略和风控：分散难维护，团队级风控弱。

### ADR-004：AI Advisor 只提供建议和预警，不自动交易

状态：Accepted

背景：

用户明确要求 AI agent 不做自动交易，只提供交易建议和风险预警。黄金交易存在高杠杆、高波动和数据延迟风险，AI 输出如果直接进入下单链路，会放大模型幻觉、数据过期、提示词注入和权限配置错误的影响。

决策：

AI Advisor 作为辅助决策模块，只能读取授权数据、生成建议卡片、触发预警、记录复盘。AI Advisor 不允许自动创建交易信号，不允许调用 EA 接口，不允许写入交易指令队列。交易员可以在后台手动采纳 AI 建议，但采纳后必须作为人工信号进入中心风控链路。

正面影响：

- AI 功能能尽早落地，用于市场观察、风险提示和复盘。
- 交易执行边界清晰，避免 AI 绕过人工确认和中心风控。
- 建议、预警、数据快照、模型版本可审计，便于后续评估 AI 质量。
- 后续如果升级为更自动化的策略，也必须通过新的 ADR 和权限审查。

负面影响：

- AI 无法直接提升执行速度。
- 交易员仍需要人工判断和确认。
- AI 建议质量需要通过持续复盘评估，不能只看单次解释是否合理。

替代方案：

- AI 直接提交策略信号：自动化程度高，但与当前"非自动交易"要求冲突，且风险边界过宽。
- AI 只做聊天问答：实现简单，但缺少结构化数据快照、预警和复盘能力。
- 纯规则预警不用 LLM：稳定可控，但对复杂市场解释、复盘摘要和多因素归因能力弱。

## 16. 官方文档参考

- MQL5 WebRequest: https://www.mql5.com/en/docs/network/webrequest
- MQL5 SocketCreate: https://www.mql5.com/en/docs/network/socketcreate
- MQL5 Symbol Properties: https://www.mql5.com/en/docs/constants/environment_state/marketinfoconstants
- MQL5 Python Integration: https://www.mql5.com/en/docs/python_metatrader5
- MetaTrader 5 Algorithmic Trading: https://www.metatrader5.com/en/terminal/help/algotrading/trade_robots_indicators
- XM Precious Metals: https://www.xm.com/precious-metals
- iTick API Docs: https://docs.itick.io/zh-cn
- iTick MCP Server: https://docs.itick.io/zh-cn/sdk/mcp-server
- Infoway API Docs: https://docs.infoway.io/
- Infoway Futures Data API: https://docs.infoway.io/readme/future-realtime-market-data-api.md
- Infoway Depth API: https://docs.infoway.io/rest-api/http-endpoints/get-depth.md
- Infoway Candles API: https://docs.infoway.io/rest-api/http-endpoints/get-candles.md

## 17. 待确认问题

### 已确认（已写入设计）

- ~~XM MT5 黄金实际品种名~~ → 以终端 `SymbolSelect` / MarketWatch 实测为准（常见 `GOLD` 或 `GOLD#`），EA 启动时动态读取并保存规格快照，不在代码中写死。
- ~~MT5 账户模式~~ → 确认为 hedging 模式，多单+锁仓规则全部适用。
- ~~是否只做手动信号执行，还是第一版就接策略~~ → 第一版（阶段 1）即接入基础策略引擎，参见第 4.5 节和第 14 节。
- ~~单笔默认风险百分比~~ → 0.5%。
- ~~单账户最大日亏损~~ → 2.0%。
- ~~团队最大日亏损~~ → 5.0%。
- ~~是否允许同账户多单~~ → 允许，受最大持仓数和最大总手数限制。
- ~~是否允许锁仓或对冲~~ → 允许（需 hedging 模式），策略自对冲默认禁止。
- ~~是否需要新闻时间过滤~~ → 是，阶段 2 交付，对接经济日历。
- ~~AI agent 是否自动交易~~ → 不自动交易，只提供建议、预警和复盘；不得自动创建交易信号或调用 EA。
- ~~AI Advisor 第一版公开文档选型~~ → 默认优先 Infoway，iTick 作为备选/补充；依据是 Infoway 文档明确覆盖商品/贵金属行情（现货 + 期货，具体合约待实测确认）、实时/历史 K 线、成交和 Depth，且给出 XAGUSD 这类现货贵金属示例；iTick 文档也覆盖外汇/期货的报价、盘口、K 线和 WebSocket，但黄金 symbol、合约类型与质量仍需 API Key 实测。
- ~~告警使用 Telegram、飞书、微信还是邮件~~ → 企业微信 / 飞书 / Telegram，按团队偏好配置。

### 仍待确认

- 第一版具体接入几个账户（架构已支持多账户，阶段 1 先跑通单账户闭环，后续平滑扩展）。
- AI Advisor 行情源实测验证：基于 API Key 对 Infoway 默认源和 iTick 备选源做黄金 symbol 映射、报价延迟、点差稳定性、K 线连续性、异常值处理和聚合盘口质量边界验证；实测失败时再考虑双源校验或替换供应商。
- AI Advisor 第一版使用哪个 LLM Provider、模型名称、调用预算和超时阈值。
- 经济日历/新闻源选型，以及重大事件前后暂停建议的默认时间窗口。
- AI 建议是否允许在阶段 2 直接生成"人工信号草稿"，还是只在建议卡片中展示。
