# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.


## 基本规则

1. 永远使用中文回答和思考。
2. 所有文件创建、修改都需要经过项目中的规则过滤。
3. 不是大的变更，不要生成文档，总结一下就行，生成文档需要人工明确提出。
4. 所有需求都需要经过确认再实施。
5. 需求文档生成在 `docs/requirement`，变更文档生成在 `docs/change`，总结文档生成在 `docs/summary`，分析文档生成在 `docs/analyze`。
6. 编码时尽量多使用 subagent 来加快进度。
7. 遵循 DDD 领域驱动设计，保证代码可扩展性。
8. 所有配置尽可能使用动态配置，不要写死在配置文件中。

## 仓库现状

本仓库目前**只有设计文档**，尚无任何实现代码、构建脚本或测试。唯一内容是
[xm_gold_mt5_team_quant_design.md](xm_gold_mt5_team_quant_design.md)（版本 0.3），它是整个系统的权威设计来源。

因此：

- 还没有 build / lint / test 命令。开始实现某个模块时，按下方"技术栈"为对应语言生态建立标准工具链。
- 任何架构决策以设计文档为准；与文档冲突时，先确认是否要更新文档，而不是默默偏离。
- 文档第 17 节列出"已确认"与"仍待确认"事项——动到相关设计前先核对。

## 系统是什么

面向使用 **XM MetaTrader 5 交易黄金**的团队，构建一套**交易执行 + 中心风控 + 审计 + 监控**的基础设施。
它**不是**单体自动下单 EA，也不承诺盈利——核心价值是让人工信号、策略信号统一进入**中心风控**后再由 EA 执行。

目标品种符号不写死（常见 `GOLD` / `GOLD#`），EA 启动时从终端动态读取合约规格。

## 架构总览（理解全局的关键）

数据流是单向且强制经过风控的闭环：

```
人工交易员 / 策略服务
   └─ POST /api/v1/trade-signals
        └─ 中心交易 API → 中心风控引擎（账户级/品种级/策略级/团队级）
             └─ 通过 → 生成 trade_commands（pending）
                  └─ MT5 执行 EA 轮询拉取 → 本地兜底风控 → 下单
                       └─ 回传成交/拒单 → 数据库对账 → 后台面板 + 告警
```

**不可违背的硬约束（见 ADR-003）**：策略服务只能提交信号，绝不能绕过中心风控直接调用 EA 下单接口。
人工信号与策略信号走**完全相同**的 `pending → risk_check → command → execution` 链路。

部署形态：每个 MT5 账户 = 一个 Windows 终端实例 = 挂一个执行 EA。后端（API+PG+Redis+前端）跑在 Linux，
EA 跑在 Windows VPS。中心服务不持有 MT5 登录密码。

## 技术栈（实现时遵循）

- 后端：Python 3.11+ / FastAPI，SQLAlchemy 2.0+ (async)
- 存储：PostgreSQL 15+（事务一致性、指令锁），Redis 7+（心跳缓存、分布式锁）
- 后台任务：Celery / ARQ（告警、报告）
- 前端：React + Ant Design
- EA：MQL5，编译为 `.ex5`
- 部署：Docker Compose（后端侧）；EA 在 Windows MT5 终端
- 目录约定（设计文档 10.2）：`server/app/{accounts,risk,trading,ea_gateway,audit}`、`web/src`、`ea/`、`docs/{architecture,adr}`
- 后端是**模块化单体**而非微服务（ADR-002）——按模块边界隔离，但同一工程内，优先保证事务一致性与风控完整性。

## 实现时最容易踩坑的设计要点

这些是跨多个文件才能理解、且极易做错的部分：

**EA 与中心服务通信（MQL5 WebRequest 的硬限制）**

- `WebRequest()` 是**同步阻塞**且**无法在策略测试器中运行**。所有网络调用放 `OnTimer()`，**绝不放 `OnTick()`**。
- EA 验收必须在真实 demo 终端进行，不依赖 Strategy Tester。
- 每次调用设超时（拉取/回传 ≤3000ms，心跳 ≤2000ms），失败用指数退避（1→2→4→8s，封顶 30s）。
- 拉取的指令与待回传结果需本地缓存（文件/全局变量），断网恢复后补传。
- MT5 工具→选项需把 API URL 加入白名单。

**指令 lease/ack 状态机（断点恢复的核心，设计文档 11.1）**

- 状态：`pending → locked → acked → executed/partially_executed/rejected/failed/expired/reconcile_pending`。
- 拉取用 `SELECT ... FOR UPDATE SKIP LOCKED` 占用并写 `lease_token`/`locked_by`/`lease_expires_at`，防重复执行。
- EA ack 与回传结果**必须带回同一 `lease_token`**；token 不匹配（指令已被回收重分配）则拒绝执行，防双重下单。
- 租约超时回收：`locked`（未 ack）可安全重分配；`acked`（可能已在券商下单）**不能直接重发开仓**，转 `reconcile_pending` 由对账判定。
- 最高危场景"可能已下单但未回传"：默认**不重发开仓、转人工对账，宁可漏单不可重单**。
- 所有指令带 `idempotency_key`。保护性指令（`CLOSE`/`CLOSE_ALL`/`MODIFY_SLTP`/`EMERGENCY_CLOSE`）放宽重发（重复平仓安全），仍需幂等去重。

**EA 鉴权（设计文档 8.0）**

- 身份**只认账户专属 Bearer Token**，后端从 Token 解析 `account_id`/`mt5_login`/`environment`。
- `account_alias` 仅用于人类可读日志，**绝不作为身份依据**；带了 alias 只校验是否与 Token 一致。
- 防重放：`X-Timestamp`(UTC) + `X-Nonce` + 请求体 HMAC 签名，时间窗 ±30s。
- Token 与环境强绑定：demo Token 不能操作 live 账户。live EA 额外要求 IP 白名单或 mTLS。

**黄金手数计算（设计文档 6，绝不能写死点值）**

- 优先用 `SYMBOL_TRADE_TICK_VALUE_LOSS`（更保守）而非通用 `TICK_VALUE`；价格→盈亏换算优先用 `OrderCalcProfit()` 反推。
- 下单前必须 `OrderCheck()`：校验保证金、手数合法、止损距离满足 `SYMBOL_TRADE_STOPS_LEVEL`、改单距离满足 `SYMBOL_TRADE_FREEZE_LEVEL`。
- filling type 按 `SYMBOL_FILLING_MODE` 选 FOK/IOC/RETURN，选错会被券商直接拒单。
- 默认参数：单笔风险 0.5%，单账户日亏损上限 2.0%，团队日亏损上限 5.0%。

**多单与锁仓（确认为 hedging 模式）**

- 允许同账户同品种多个同向仓位（受最大持仓数 + 最大总手数双重约束），允许锁仓（同时持 BUY+SELL）。
- 团队敞口必须**同时**按净敞口 `abs(BUY−SELL)` 和总敞口 `BUY+SELL` 两个口径分别设限，不能只看净敞口。
- 策略自对冲默认禁止。

**审计链**：每笔交易用 `signal_id → risk_check_id → trade_command_id → ea_execution_id → mt5_order_ticket → mt5_deal_ticket` 串联，所有关键行为入库且不可由普通用户删除。

## 约定

- 所有 API 路径统一前缀 `/api/v1/`，EA 网关归并到 `/api/v1/ea/...`。
- 所有内部时间用 **UTC 时间戳**；EA 上报附带 `terminal_time` 与 `terminal_timezone`。
- 三套环境隔离：`local` / `demo` / `live`。实盘默认禁用 `DryRun` 之外的危险操作，首次开启实盘需管理员确认。
- 角色权限：`admin` / `risk_manager` / `trader` / `viewer` / `strategy_service` / `ea_agent`。敏感操作（全部平仓、改风控参数、解锁账户、切实盘）需二次确认。

## 交付阶段（设计文档 14）

- 阶段 1：单账户闭环 + 基础策略引擎骨架（统一策略基类 `on_tick`/`on_bar`/`generate_signal`）。
- 阶段 2：团队多账户 + 均线/突破/震荡策略、TradingView webhook、经济日历新闻过滤、策略版本管理。
- 阶段 3：策略级盈亏统计、模拟/实盘双通道、多策略组合。
