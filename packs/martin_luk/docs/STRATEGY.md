# Martin Luk 交易风格：完整规格与模拟盘移交包｜更新至 2026-12-08

本文分三部分，读者是要按 Martin Luk 风格交易或实现策略的 agent：

- **第一部分：交易风格完整规格。** 写清楚他怎么选标的、判断环境、入场、止损、定仓、加仓、退出、重入和控制情绪，并给出加密永续上的对应做法。按这一部分执行，就是在模拟他的交易风格。
- **第二部分：现行代码与规格的差距。** `MartinLukPullback.py` 只是一个代理版本，只实现了规格的一小部分。这一部分逐项列出差距，以及每项能用哪个框架钩子实现。
- **第三部分：现行测试盘移交包（2026-12-04 原文保留）。** 写的是两套测试盘**正在运行**的代码、配置和部署方法。

> **必须先读的边界**
> 1. 第一部分是**目标规格**，不是测试盘正在运行的行为。两者不一致时，测试盘以第三部分和源码为准。
> 2. Martin Luk 本人从未公布过完整的机械规则。下面的规格综合自他的访谈和第三方整理，每条都标了证据等级。"模型推断"和"示例值"都没有经过验证。
> 3. 他的原始战绩来自美股现货（不用期权、不用期货），加上 IBKR 组合保证金。迁移到加密永续后，任何收益结论都要重新检验。本文**不包含任何回测结果**。
> 4. 风险上限以框架为准（见 A7）。任何放大杠杆或总敞口的操作，都必须先得到用户批准，不能由 agent 自行决定。

---

# 第一部分：交易风格完整规格

## A0. 来源与证据等级

| 代号 | 来源 | 性质 |
|---|---|---|
| S1 | Reddit r/swingtrading，u/JamesMuninn《How To Trade Like Future Market Wizard Martin Luk (#1 USIC winner, 969.8% verified return)》 | 第三方回看 112 场直播（211 小时），重建了 2026 年的 461 个交易战役（604 笔成交），并称已与 Luk 的 Discord 日志盲核对。数据最新、最细。 |
| S2 | Financial Wisdom《Martin Luk's 1358% Swing Trading Strategy》（2026-02-12 发布，11-05 更新） | 教育网站的二手总结，主要反映 2024–2025 年的做法；包含它自家选股器的"Martin Luk - B"预设。 |
| S3 | Luk 在 TraderLion 的长访谈（字幕），见 `RESEARCH.md` | 本人陈述。 |
| S4 | USIC 官方榜单：2025 年股票组（2 万美元以上账户）全年 +969.8%，11 月底 +1358.2% | 已核实的事实。 |

证据等级标签：**【实】** 已核实或本人陈述；**【源】** 来源 S1/S2 的整理或观点；**【推】** 本文为迁移到加密市场所做的推断，是待检验的示例；**【未】** 未知。

**时间演变【源 S1/S3】：** 2024 年以前，他以日线箱体突破和开盘区间突破为主，在 +2R~+3R 卖掉 30–50%。2024 年以后，他觉得突破后被洗盘的情况变多，于是改为以回撤入场为主，并把首次卖出降到 10–15%。**两者冲突时，以 2025–2026 年的做法为准**（S1 优先于 S2）。

## A1. 核心逻辑与收益结构

一句话概括：**只做强势标的的顺势动量；在离"这笔交易错了"的位置很近时入场；接受大量小额止损；用极少数持有 1–2 周的大趋势单赚取几乎全部利润。**

| 统计 | 2026（S1，461 个战役） | 2025（S1，940 笔） | 2024（S2） |
|---|---|---|---|
| 胜率 | 19.3%（Kinfo 显示 20.4%） | 22.2% | 23%（按 104 胜 / 319 负计算为 24.6%） |
| 平均盈利 / 平均亏损（股价 %） | +10.4% / −1.3% | +14.1% / −2.1% | +15% / −3% |
| 盈亏比 | 8.0 | 6.8 | 5 |
| 止损距离中位数 | 1.28% | — | — |
| 以完整 −1R 结束的比例 | 66.2%（305/461） | — | — |
| 入场当天就止损的比例 | 45.8%，常在入场后 15–90 分钟 | — | — |
| 前 10 笔占全年净 R | 73.5%（220.6R / 300.1R） | — | — |
| 最长连亏 | 33 笔 | 直播中提到 18–20 笔 | — |
| 持有时间 | 多头赢家 7–9 个交易日；空头赢家 7–9 天，抛物线做空 2–3 天；亏损单平均 0.5 天 | — | — |
| 空单占比 / 空单贡献 | 42% 的交易；贡献一半以上净 R；空单胜率 23.5%，多单 16.9% | — | — |

**推论【推】：** 这种风格的期望值几乎全部来自右侧肥尾。凡是会截断大赢家的规则（固定目标价全部平仓、过早大比例止盈、盘中一跌破均线就卖），都会直接破坏它。

## A2. 标的池与扫描

### 美股原版【源 S1/S2】
- 热门板块里走势快的股票，平均日内振幅（ADR）大于 5%。
- 三种扫描：
  - 盘前扫描：放量跳空的股票，为催化跳空交易做准备。
  - Potent 扫描：前一日涨幅最强的股票，用来观察板块轮动和主题（加密、量子、AI）。
  - Leader 扫描：按周相对强度排名，取前 2%。
- 每天浏览约 100 只动量股。
- 四类观察名单：
  - **Leading：** EMA9 > EMA21 > EMA50 的上升趋势股
  - **Mediocre：** 方向不明的股票
  - **Lagging：** 下降趋势股
  - **Pillar：** 影响指数的超大市值股
- 用这些名单的扩张和收缩判断市场健康度。

### 加密永续映射【推】
- **候选池：** 只用配置文件 `exchange.pair_whitelist` 里列出的合约。不得自行加入白名单之外的合约。
- **可交易性过滤**（每天 UTC 00:00 后用已收盘的日线计算）：
  - 30 日成交额中位数排名在白名单前 N 名，N 的示例值为 50
  - 20 日 ADR ≥ 4%（示例值）。ADR = mean((high/low − 1) × 100)
  - 上线满 60 天
- **领涨排序：** 按 20 日和 60 日收益率的等权排名，取前 10% 作为 Leader 名单（示例值）。S2 的"前 2%"在 150–450 个合约里只剩 3–9 个，太少，所以放宽。
- **四类名单：**
  - Leading：日线 EMA9 > EMA21 > EMA50
  - Lagging：日线 EMA9 < EMA21 < EMA50
  - Mediocre：其余
  - Pillar：BTC、ETH 永续
- **板块共振：** 同一主题（L1、Meme、AI、DeFi 等，需要人工维护的映射表）同时有 3 个以上进入 Leader 名单时，优先交易该主题中最强的币【推】。

## A3. 市场环境与多空切换

【源 S1/S2】Luk 用两项依据决定做多还是做空：
1. **自己的交易反馈（最重要）。** 优质的多头形态在领涨股上连续止损时，立即停止硬做多。
2. **观察名单广度。** 约 100 只动量股中有 90 只走坏（跳空下跌、突破失败、跌到下行的 9/21 EMA 之下）时，转向做空。

另外，回撤期间他会降低敞口，资金曲线顺利时提高敞口。

**加密映射【推】（每天 UTC 00:00 用已收盘日线计算一次，当天固定不变）：**

| 状态 | 条件（示例阈值） | 允许 |
|---|---|---|
| 多头 | Leading 占比 ≥ 40%，且 BTC 日线收盘 > EMA21 | 只做多；做空只允许抛物线空单 S-B |
| 空头 | Leading 占比 ≤ 15%，或 Lagging 占比 ≥ 50%，且 BTC 日线收盘 < EMA21 | 只做空；做多只允许催化跳空 L-C |
| 中性 | 其余 | 多空都可以，单笔风险降一档（见 A7） |

**反馈闸门【推】：** 最近 10 笔已平仓交易中，同一方向 ≥ 7 笔在入场当天止损时，该方向暂停 48 小时，下一笔风险降一档。

## A4. 形态

每个形态都分为三层：**背景**（日线）、**触发**（盘中，见 A5）、**止损**（见 A6）。三层都满足才能入场。每笔交易必须在 `enter_tag` 里记录形态代码。

### L-A 日线回撤到上行均线（主力形态，2026 年多头的 65.9%）【源 S1】
- **背景：**
  - 此前有明显上涨，标的在 Leading 名单中。
  - 回撤 3–7 根日线，回落到**上行的** EMA9、EMA21 或 AVWAP（见 A5）附近。日线 EMA21 必须仍在上升。
  - 回撤过程不应放量大跌。
- **1 小时补充条件：** 1 小时图上 EMA9、EMA21、EMA50 收敛时入场，止损可以比"等前日高点突破"小约一半。他本人的研究：止损 1.78%，比前日高点方案收紧 50%，仓位因此大一倍。
- **案例（S1）：** IONQ 突破 49.44 后连续回撤 7 天。他在 21 EMA 与 AVWAP 重合处的 49.35 收复时买入，止损 2%，之后沿 9 EMA 一直持有到 73.65，赚 +29.9% / +25R。
- **加密映射【推】：**
  - 日线：过去 20 日收益排名在 Leader 名单内；最近 3–7 根日线里至少 2 根收阴；当日最低价 ≤ max(EMA9, AVWAP) × 1.005，且收盘价 ≥ EMA21 × 0.99；EMA21 高于 5 天前的值。
  - 触发：从 A5 里选。

### L-B 均线收敛突破（S2 选股器"Martin Luk - B"预设；S1 显示 2026 年水平箱体突破只占 2.3%）
- **规则【源 S2，可以直接机械化】：**
  - 已过 Leader 过滤。
  - 至少 5 根已完成的整理日线，最高价与最低价之间的振幅 ≤ 6%。
  - 9/21/50 EMA 的间距（三条线最大值 − 最小值）比前一根已完成日线更窄。
  - 收盘价在三条 EMA 之上。
  - 当日最高价突破前一日最高价。
  - 止损 = 突破日最低价，且必须在收盘价下方 4% 以内；太宽就改用 5 分钟入场 K 线的最低价。
  - 偏好内包日（inside day）。
- **注意：** Luk 在 2024 年后发现这类突破经常先洗盘，所以 2026 年很少用。实现时应和 L-A 分开统计，不要合并。
- **加密映射【推】：** 规则原样照搬，日线以 UTC 00:00 为界。"突破前日高点"用盘中价格实时判断，触发后按 A5 执行。

### L-C 催化跳空 / Episodic Pivot（2026 年多头的 10.6%）【源 S1/S2】
- **背景：** 有重大消息，价格跳空，成交量创历史级别。
- **触发：** 1 分钟开盘区间突破。
- **止损：** 开盘区间低点，GME 案例是 3%。
- **案例：** GME 2024-05-13 在 26.30 买入、止损 25.47。次日跳空走强时在 48.70 卖出一半（+12R），第三天在 76.00 的停牌冲高中卖出剩余（+54R）。
- **加密映射【推】：**
  - 事件来源：框架已有的新闻文件（Odaily、EQN），例如上线现货、大额资金或融资、主网事件。
  - 条件：消息发出后 1 小时内，1 小时成交额 ≥ 过去 30 天 1 小时成交额的 99 分位，且价格较消息前上涨 ≥ 8%（示例值）。
  - 触发：消息后形成的第一个 15 分钟区间被向上突破。止损放在区间低点。
  - 注意：框架的事件窗口会在宏观事件前后拒绝新开仓，两者的关系要在实现时写清楚。

### S-A 弱反弹做空（空头主力形态）【源 S1】
- **背景：**
  - 曾经的领涨标的放量跌破日线 EMA21。
  - 之后出现 2–4 天缩量弱反弹，回到**下行的** EMA9、EMA21 或跌破点 AVWAP 附近。
- **触发：** 盘中出现失败形态，例如 15 分钟跌破、VWAP 被拒。
- **止损：** 失败 K 线的高点，或反弹高点。
- **案例：** SNDK 7 月 7 日跌破 9/21 EMA，17 日跌到 1,325，之后弱反弹 4 天。23 日第一次做空被止损；24 日在日线 21 EMA、60 分钟 150 EMA 和 15 分钟跌破共振处重新做空，入场约 1,560。27 日到 1,300 的支撑时他没有减仓，理由是指数才刚开始下跌。28 日在跌破 1,100 整数关口的恐慌中回补，跌幅约 29.5%。
- **加密映射【推】：**
  - 跌破日：收盘 < EMA21，成交额 ≥ 20 日均值 × 1.5。
  - 反弹：之后 2–4 根日线的成交额都低于跌破日，最高价 ≥ EMA9 × 0.995，且 EMA9、EMA21 都低于 5 天前的值。

### S-B 抛物线做空【源 S1】
- **背景：** 领涨标的连续 5–10 天垂直上涨，之后跳空到远高于 EMA9 的高潮位。
- **触发：** 第一个 1 分钟或 5 分钟的开盘区间跌破，或 VWAP 失败。
- **止损：** 盘中最高价上方，止损极窄。
- **持有：** 通常 2–3 天。
- **加密映射【推】：**
  - 条件：连续 ≥ 5 根阳线日线，收盘价 ≥ EMA9 + 3 × ATR(14)，当天最高价创新高。
  - 触发：UTC 00:00 后第一个 15 分钟区间被向下跌破，或 1 小时 VWAP 失守。止损放在当天最高价上方。
  - 风险：加密市场轧空和插针都更剧烈，单笔风险固定用 A7 的最低一档。资金费通常对空头有利，但不能作为入场理由。

## A5. 盘中入场触发

2026 年多头触发方式的占比【源 S1】：

| 触发 | 占比 | 定义 | 加密映射【推】 |
|---|---|---|---|
| AVWAP / VWAP 收复或拒绝 | 29.6% | 价格跌到锚定 VWAP 下方后重新收回（做多），或反弹到它下方后被压回（做空） | 锚点只能用机械规则（见下），在 5 分钟或 15 分钟图上判断收盘 |
| 楔形 / 微趋势线突破 | 19.2% | 回撤中的下降小趋势线被向上突破 | 用最近 N 根 15 分钟 K 线高点做线性回归，收盘突破回归线并创出局部新高（N 的示例值为 12） |
| 1 / 5 / 15 分钟开盘区间突破 | 17.1% | 突破开盘后前 1、5 或 15 分钟的高点 | 加密市场没有统一的开盘时间。测试两个候选时点：UTC 00:00，以及美股开盘（13:30 / 14:30 UTC）。两者都没有天然优势，需要检验 |
| 开盘急跌下破再收回 | 10.4% | 开盘先跌破前低，随后收回 | 在上面的候选时点，先跌破前一日低点，再收回到它上方 |
| 其他 | 约 23.7% | 未细分 | — |

**AVWAP 锚点规则【推】：** 必须事先写死，不能事后挪动。锚点只能从以下三种里选：
1. 最近一次 20 日新高的那一天
2. 最近一根成交额 ≥ 20 日均值 × 3 的日线
3. 做空时，用跌破日作为锚点

AVWAP = Σ(典型价格 × 成交量) / Σ成交量，从锚点日的 UTC 00:00 开始累计，典型价格 = (high + low + close) / 3。

**时间周期【源 S2】：** 在日线、1 小时、5 分钟之间切换，目的是把止损收窄。**加密执行周期建议用 15 分钟【推】：** 5 分钟在 0.8% 以内的止损下噪声太大，手续费占比也太高。

## A6. 止损

- **原则【实 S3】：** 先找到结构失效点，再算距离，最后定仓位。不能为了让止损变小，就把止损随便挪近。
- **位置【源 S1/S2】：**
  - 优先用盘中结构（入场 K 线低点、VWAP / AVWAP 下方）。
  - 突破形态用突破日最低价；太宽时改用 5 分钟入场 K 线的最低价。
  - 入场价到止损的距离：S2 写 < 3%，S1 的中位数是 1.28%。
- **加密规则【推】：**
  - 止损距离必须同时满足：框架的 0.8% ≤ 距离 ≤ 3%；距离 ≥ 1 × ATR(14)（按入场周期计算）；距离 ≥ 往返成本的 8 倍。不满足就放弃这笔交易，**不缩小止损去凑**。
  - 止损必须以只减仓的止损单挂在交易所端（框架已实现）。
- **止损一旦设定，只能朝有利方向移动。** 不允许放宽。他以前的三大弱点之一就是违反止损【源 S2】。

## A7. 定仓与风险

**公式【实】：** 仓位占权益比例 = 单笔账户风险 ÷ 止损距离。框架还会把往返成本和资金费预留算进去。

| 项目 | Luk 原版 | 加密执行（以框架为准） |
|---|---|---|
| 单笔风险 | 2025 年 0.5%，2026 年 0.3%【源 S1/S2】 | 正常档 0.5%（框架 `risk_per_trade`） |
| 连亏期 | 降到 0.15–0.25%【源 S1】 | 降档到 0.25%，再降到 0.15%【推】 |
| 高确信度 | 一年只有一两次，1.0–1.5%【源 S1】 | **不实现**。超过 0.5% 需要用户批准 |
| 资金曲线顺利 | 提高敞口【源 S2】 | 只能回到正常档，不能超过【推】 |
| 单只仓位 | 通常 20–30%，上限 35%【源 S1】 | 由框架决定：名义价值 ≤ 1 倍权益，强平距离 ≥ 3 倍止损距离 |
| 总在险风险 | < 2.5%【源 S1】 | ≤ 1.5%（框架 `max_open_risk`） |
| 同时持仓 | 4–10 个以上，总敞口 200–350%，一半以上收益来自保证金【源 S1】 | 最多 3 个（现行配置）。**不复制 200–350%**：山寨币之间高度相关，极端行情会一起插针 |
| 相关性 | — | 与已有持仓相关性 > 0.8 时拒绝开仓（框架已实现） |

**降档和升档规则【推】：**
- 降档：最近 10 笔中 ≤ 1 笔盈利，或资金曲线从高点回撤 ≥ 5%，就降一档（0.5 → 0.25 → 0.15）。
- 升档：在当前档位至少盈利 +3R（按已实现净值），且没有触发降档条件，才升回上一档。
- **任何情况下都不允许因为刚亏了钱而提高风险。** 这是他的另一个弱点：亏损后加大风险【源 S2】。

## A8. 加仓（"赚得"新敞口）

- **原版【源 S1】：** 第 1 个仓位涨到 +3R~+5R（常在入场后第 1–2 天）时，卖出 10–15%，剩余仓位的止损上移到保本。这个仓位不再有风险后，才开下一个仓位。
- **加密执行【推】：**
  - 已经卖出第一笔、止损已移到保本的仓位，不计入"未保本仓位数"。
  - 同一时刻未保本的仓位最多 2 个。
  - 总持仓仍受 A7 的上限约束。
  - 同一标的不做金字塔加仓；只在不同标的之间增加敞口。

## A9. 退出

### 多头
1. **第一笔兑现（给止损买单）【源 S1/S2】：** 在 +3R~+5R 之间卖出 10–15%，同时把剩余仓位的止损移到保本。按 S1 的说法，在 +4R 卖 15%，就锁定了 0.6R。
2. **核心仓位按日线收盘跟踪【源 S1】：** 剩下的 85–90% 只看**日线收盘价**：
   - 快速领涨标的：收盘跌破 EMA9 才离场
   - 稳步趋势：收盘跌破 EMA21 才离场
   - 盘中下影线刺破均线不算
   - S2 补充：强趋势中可以改用 EMA50 或波段低点跟踪
   - **加密判定【推】：** 入场时固定选用哪条线。入场前 10 天日线收盘在 EMA9 之上的天数 ≥ 8 天，算快速领涨，用 EMA9；否则用 EMA21。在 UTC 00:00 日线收盘后检查，触发就市价离场。
3. **过热时卖出【源 S2】：** 在冲高时卖出，减掉过大的仓位。GME 案例就是在跳空走强时卖出一半。
   - **加密判定【推】：** 已有 ≥ 10R 浮盈，且当天最高价 ≥ EMA9 + 3 × ATR(14) 时，再卖出剩余仓位的一半。
4. **不要提前卖出核心仓位【源 S1】：** 他把一次在 SMCI 上过早卖出核心仓位记为 40R 以上的失误（之后又涨了 200% 以上）。MRVL 案例：只卖了 15%，剩余仓位持有 26 个交易日，最终 +57% / +25R。
5. **硬止损始终保留：** 等待日线收盘期间，交易所端的止损（保本或原止损）必须一直有效。24/7 市场里可能在收盘前就发生暴跌。

### 空头
- 第一笔兑现和保本规则与多头相同。
- 弱反弹空单（S-A）：用日线收盘**站上** EMA9 或 EMA21 跟踪。
- 抛物线空单（S-B）：以 2–3 天为限；第一次恐慌急跌，或触及日线 EMA21 时回补大部分仓位。
- **配合指数【源 S1】：** 指数才刚开始下跌时，不在第一个支撑位减仓；指数已经深度超卖时，就在恐慌和整数关口回补。
  - **加密判定【推】：** "指数"用 BTC。BTC 日线收盘 ≤ EMA9 − 2 × ATR(14) 时，视为已经超卖。

### 统一规则
- 最长持有 30 天（框架设定）。
- 现行代码"到 3R 全部平仓"的规则与本规格**直接冲突**（见第二部分）。

## A10. 重入与"战役"

- **原版【实 S3】：** 他接受在同一只股票上被止损 2–3 次，只要抓到一次，就能赚 10R 或 20R。
- **加密规则【推】：**
  - 同一标的、同一方向、同一形态的连续尝试算一个"战役"。
  - 每个战役最多尝试 3 次，每次都要有**新的触发和新的止损位**。
  - 同一战役内累计亏损 ≥ 2R 后，当天不再尝试。
  - 日线背景失效时（例如 L-A 跌破 EMA21 收盘），战役结束。
- **复盘：** 按战役统计 R，与 S1 的 461 个战役 / 604 笔成交口径一致。

## A11. 纪律与防止失控

【源 S1/S2】2025 年 12 月，他在震荡市里硬做了 74 笔，胜率只有 12.2%，其中 46% 事后被他判定为"随机交易"，当月回撤 26.6%，还因此错过了紧接着的 SNDK 突破。他以前的三个弱点是报复性交易、亏损后加大风险和违反止损。

**执行规则【推】：**
- 每笔交易下单前必须写明：形态代码（L-A / L-B / L-C / S-A / S-B）、触发类型、止损价、仓位计算。缺任何一项都不准下单。
- 不符合 A3 当前环境状态的方向不准开仓。
- 单日新开仓上限 4 笔；单日已实现亏损 ≥ 1.5% 后，当天停止新开仓。
- 月内资金曲线从高点回撤 ≥ 10% 时，暂停新开仓 72 小时，并降到最低档恢复。
- 框架已有 StoplossGuard（7 天内 6 次止损暂停 24 小时）和冷却期，保留不动。

## A12. 每日流程（加密，全部时间为 UTC）

1. **00:00 日线收盘后（约 15–30 分钟，对应他开盘前的 30 分钟准备）：**
   - 更新四类名单、Leader 名单、环境状态（A3）、风险档位（A7）
   - 对已持有仓位执行日线收盘跟踪退出（A9）
   - 列出今天符合 L-A、L-B、S-A、S-B 日线背景的候选，并写好每个候选的触发价位、止损位和仓位
2. **全天：**
   - 只在候选清单里的标的上等触发（A5），触发后按计划下单
   - 新闻监控负责 L-C 和事件窗口
3. **+3R~+5R 时：** 执行第一笔兑现，把止损移到保本（A9-1）。
4. **每周：** 按形态、触发类型和战役统计，对照 A13 的风格指标。

## A13. 风格一致性检查（模拟得像不像）

跑 ≥ 100 个战役后，下列统计应该大致落在 Luk 的范围内。偏离很大，说明执行方式和他的风格不一样（不代表盈利或亏损）：

| 指标 | Luk 参考值 | 明显偏离意味着 |
|---|---|---|
| 胜率 | 19–25% | 远高于此：可能过早止盈或止损太宽 |
| 平均盈利 / 平均亏损 | 5–8 | 低于 3：大赢家被截断（检查 A9） |
| 入场当天止损的比例 | 约 45% | 远低于此：止损太宽，或入场不够靠近失效点 |
| 亏损单平均持有 | 约 0.5 天 | 远长于此：没有严格止损 |
| 赢家平均持有 | 7–9 天 | 远短于此：核心仓位卖得太早 |
| 前 10 笔占净 R | 约 70% | 远低于此：右侧肥尾不存在 |
| 空单占比 | 2026 年 42%（随环境变化） | — |

## A14. 参数表

除标【实】的项目外，所有数值都是**未经验证的示例值**，只能在开发期之前固定，不能根据验证期的结果调整。

| 参数 | 值 | 等级 |
|---|---|---|
| 单笔风险档位 | 0.5% / 0.25% / 0.15% | Luk 0.3–0.5%【源】；档位划分【推】 |
| 总在险风险上限 | 1.5% | 框架 |
| 最多持仓 / 未保本持仓 | 3 / 2 | 配置 / 【推】 |
| 止损距离 | 0.8–3%，且 ≥ 1 × ATR(14)，且 ≥ 往返成本 × 8 | 框架 / 【推】 |
| 第一笔兑现 | +3R~+5R 卖出 10–15%；实现取 +3R 卖 15% | 【源】/【推】 |
| 核心仓位跟踪 | 日线收盘 < EMA9（快速）或 < EMA21（稳步） | 【源】 |
| 快速领涨判定 | 前 10 日中 ≥ 8 日收盘 > EMA9 | 【推】 |
| 过热卖出 | 浮盈 ≥ 10R 且最高价 ≥ EMA9 + 3 × ATR(14)，卖出剩余仓位的一半 | 【推】 |
| L-A 回撤 | 3–7 天，触及 max(EMA9, AVWAP) × 1.005，收盘 ≥ EMA21 × 0.99 | 【源】/【推】 |
| L-B 整理 | ≥ 5 天，振幅 ≤ 6%，EMA 间距收敛，止损 ≤ 4% | 【源 S2】 |
| S-A 弱反弹 | 跌破日成交额 ≥ 20 日均值 × 1.5，之后反弹 2–4 天 | 【源】/【推】 |
| S-B 抛物线 | 连续 ≥ 5 根阳线，收盘 ≥ EMA9 + 3 × ATR | 【源】/【推】 |
| 环境阈值 | Leading 占比 ≥ 40% 为多头，≤ 15% 为空头 | 【推】 |
| 战役 | 最多 3 次尝试，累计亏损 ≥ 2R 当天停止 | 【实】2–3 次 /【推】 |
| 日线边界 | UTC 00:00 | 【推】 |
| 执行周期 | 15m（入场触发），1h（结构），1d（背景） | 【推】 |

## A15. 什么情况说明这套迁移失败（可证伪条件）

以下任何一项在验证期成立，就判定"Luk 风格在本加密标的池上不成立"，不能通过调整参数来挽救：
- 扣除手续费、滑点和资金费后，每个战役的平均净 R ≤ 0。
- 平均盈利 / 平均亏损 < 3，而且在 A13 检查中确认不是执行偏差造成的。
- 前 10 笔占净 R 的比例 < 30%，说明不存在右侧肥尾，这种风格的前提不成立。
- 用 1 分钟或 5 分钟数据重放入场和止损后，结果比 1 小时 K 线回测差一半以上（说明之前的结果来自数据粒度，而不是策略本身）。

---

# 第二部分：现行代码与规格的差距

现行代码 `MartinLukPullback.py`（1 小时周期）与第一部分的对照：

| 规格项 | 现行代码 | 状态 | 实现方式 |
|---|---|---|---|
| A2 标的池、Leader 排序、四类名单 | 静态白名单（Binance 455 对 / Hyperliquid 159 对），没有强度排序 | ✗ | 需要跨币种计算。Freqtrade 单币种 `populate_*` 做不到，需要单独的每日预计算文件，由策略只读加载（同框架读取事件文件的方式） |
| A3 环境与多空切换 | 只看单币日线 SMA50 及其 5 日斜率 | ◐ | 同上，由预计算文件提供每日环境状态 |
| A4 L-A 日线回撤 | 1 小时 K 线回踩 SMA20 | ◐ 尺度不对 | `@informative("1d")` 计算 EMA9/21/50、回撤天数、AVWAP |
| A4 L-B 均线收敛突破 | 无 | ✗ | `@informative("1d")`，规则可以直接写成代码 |
| A4 L-C 催化跳空 | 无 | ✗ | 需要新闻文件和成交量分位数；建议放在最后实现 |
| A4 S-A 弱反弹 | 镜像规则，缺少"放量跌破 + 缩量反弹"前置条件 | ◐ | `@informative("1d")` |
| A4 S-B 抛物线 | 无 | ✗ | `@informative("1d")` 加 15m 触发 |
| A5 盘中触发 | 只有"1h 阳线收在 SMA20 上方并突破前高"一种 | ◐ | 主周期改成 15m，加 1h 和 1d 两个 informative；`startup_candle_count` 要相应增加 |
| A6 止损 | 1h 最近 4 根低点 × 0.999；框架限制 0.8–3% | ◐ | 在 `populate_entry_trend` 写入 `fw_stop`；ATR 和成本检查用 `fw_stop` = NaN 放弃信号 |
| A7 定仓、总风险、相关性 | 框架已实现 | ✅ | — |
| A7 降档 / 升档 | 无（只有 StoplossGuard） | ✗ | 允许覆盖的钩子不能改 `risk_per_trade`；需要根集成修改框架，或由预计算文件给出档位 |
| A8 保本后才加新仓 | 无 | ✗ | 需要框架支持 |
| A9-1 +3R 卖 15% | 无（到 3R 全部平仓） | ✗ **直接冲突** | `take_profit_legs()` 返回 `[(3.0, 0.15, "luk_trim_3R")]` |
| A9-1 剩余仓位止损移到保本 | 无 | ✗ | `custom_stoploss` 是受保护的回调，策略不能覆盖。替代：在 `strategy_exit()` 里判断"已完成第一笔兑现，且价格回到开仓价"时市价离场。这不是交易所端止损，必须注明。真正的保本止损需要根集成修改框架 |
| A9-2 日线收盘跟踪 | 无 | ✗ | `@informative("1d")` 计算 EMA9/21；在 `strategy_exit()` 里只在新日线收盘后的第一根 K 线上判断 |
| A9-3 过热卖出 | 无 | ✗ | `take_profit_legs` 只支持固定 R 倍数；改用 `strategy_exit` 全部离场，或由框架增加按条件减仓的支持 |
| A10 战役与重入 | 无专门规则 | ✗ | 需要读取同一币种的历史交易，在 `populate_entry_trend` 里做不到。由框架或预计算文件实现 |
| A11 日内上限、月度暂停 | 只有 StoplossGuard 和冷却期 | ◐ | 框架 Protections 可以配置一部分 |
| 最长持有 30 天 | 已实现 | ✅ | — |

**实现顺序建议：**
1. 先把 A9-1 的"+3R 卖 15%"和 A9-2 的"日线收盘跟踪"做出来，替代"到 3R 全部平仓"。只用允许覆盖的钩子就能完成，而且是与 Luk 风格冲突最大的一项。
2. 再做 A4 的 L-A（日线回撤）和 L-B（均线收敛突破），分别打 tag。
3. 最后做需要跨币种计算或修改框架的部分（A2、A3、A7 降档、A8、A10）。

**回测要求：** 每一步都要用 1 分钟或 5 分钟数据重放入场和止损；扣除真实的手续费、滑点和资金费；遵守框架的三项压力方案。单元测试通过不等于策略有效。

---

# 第三部分：现行测试盘移交包（2026-12-04 原文保留）

以下内容原样保留，描述的是两套测试盘**正在运行**的代码，不是第一部分的规格。

**本次核对：**2026-12-04 13:14 JST（Asia/Tokyo）。本文已更新为两盘正在运行的策略框架、启动审计模块与配置文件快照；附录中的凭据仍已脱敏。它不是 Martin Luk 本人的原版策略，也不是已通过完整研究门槛的策略。原 2026-12-03 快照保留在 `docs/martin-luk-evidence-2026-12-03/reference/`，不用于代表本次现行版本。

## 1. 范围与重要边界

- **目标：**让另一个 agent 在获授权的环境中重建当前两套 Freqtrade 官方测试盘的策略行为、输入、风控、服务与成交通知。
- `MartinLukPullback.py` 源文件自述为 **unvalidated trend-pullback proxy**；不能宣称它完整复现 Martin Luk 本人的交易方法。信号阈值是研究代理/示例值，非已验证的盈利参数。
- 两盘均为 `dry_run=false`，但交易所端点分别限定为 **Binance Futures Demo** 与 **Hyperliquid 官方 testnet**；它们会向测试环境签名提交订单，**不是** Freqtrade 本地 dry-run。切勿把任何测试配置的 `sandboxMode`、URL 或账户凭据改指主网。
- Binance 使用测试 USDT，Hyperliquid 使用测试 USDC；账户资金、交易对、盘口与成交不可直接视为同条件。`dry_run_wallet` 即使留在 Binance 配置中，在 `dry_run=false` 时也不是实际账户资金。
- **不含任何凭据、现有持仓数据库或交易所账户状态。**要复制现有仓位而非启动全新试验，必须另行核对交易所仓位、挂单、止损与 Freqtrade 数据库；不可把本机 SQLite 直接复制到第二个同时运行的 bot。
- 此文内附两份实际框架源码、两盘共用的 `runtime_audit.py`、共同策略源码、两份脱敏配置、接收器与服务定义。新闻采集的 `fwresearch` 包和 Freqtrade/CCXT 等第三方依赖不在本文内；部署时需复制下方列出的当前仓库文件或其审核过的等价版本。不能仅凭一份 Markdown 在空机器上取得凭据或历史行情。

## 2. 当前运行快照（不是未来状态保证）

| 项目 | Binance Futures Demo | Hyperliquid 官方 testnet |
| --- | --- | --- |
| user-systemd | `s03-binance-demo.service` active/running | `s03-hyperliquid-testnet.service` active/running |
| 启动目录 | `/home/ubuntu/quant-stack/repos/freq-trader` | `/home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet` |
| 配置 | `user_data/config-binance-demo.json` | `user_data/config-official-testnet.json` |
| 策略 | `MartinLukPullback` + 本目录的 `framework_base.py`、`runtime_audit.py` | 同一策略类 + Hyperliquid 专用 `framework_base.py`、同内容的 `runtime_audit.py` |
| 报价与合约 | USDT 线性永续，静态配置 455 对 | USDC 线性永续，静态候选 175 对；Freqtrade 上次启动筛出 159 对 |
| 最多仓位 | 3 | 3 |
| DB | `user_data/binance-demo.sqlite` | `user_data/db/official-testnet.sqlite` |
| Log | `user_data/logs/binance-demo.log` | `user_data/logs/hyperliquid-official-testnet.log` |
| API 凭据加载 | user-systemd `EnvironmentFile`，仅测试环境 | user-systemd `EnvironmentFile`，仅测试网专用 API 钱包 |

两服务在本次重新核对时均为 `active/running`、`NRestarts=0`，并持续写出 `RUNNING` 心跳；Binance Demo 的 2 个实际仓位与 2 张保护单、Hyperliquid testnet 的 3 个实际仓位与 3 张保护单逐一匹配。这是 2026-12-04 13:14 JST 的状态，不是未来保证。服务存活不等于每个合约行情新鲜或止损实际触发已验证。

## 3. 运行机制

### 信号与退出

- 1h 主周期，启动需要 240 根 1h K 线；日线信息周期以 SMA50 和 5 日斜率判断多/空趋势。
- 多头：日线趋势向上，前一小时回踩 SMA20，当前小时重新站上 SMA20、突破前高且阳线；止损取最近 4 根低点×0.999，入场价上限取收盘×1.001。
- 空头：日线趋势向下，前一小时反弹触及 SMA20 附近，当前小时跌破 SMA20 与前低且阴线；止损取最近 4 根高点×1.001，入场价格下限取收盘×0.999。
- `FrameworkStrategy.advise_entry()` 把止损与价格上限/下限编码到 `enter_tag`，执行入场护栏；`strategy_exit()` 根据实际开仓价与保存的止损价，在约 3R 条件下请求平仓。Freqtrade 的执行价、费用与资金费使实际净 R 不必等于 3。
- 具体信号条件和全部回调以文末完整源码为准；摘要不替代代码。

### 风控、定仓与输入

- 框架参数：`risk_per_trade=0.005`、`max_open_risk=0.015`、相关性阈值 `0.8`、止损距离 `0.8%–3%`、`liq_to_stop_multiple=3`、最长持有 `30` 日。策略覆盖 `max_position_leverage=50`，实际杠杆还受交易所上限与框架强平距离估计约束。**这些是当前配置/示例值，不是对新账户的推荐。**
- 仓位名义价值上限为估算权益的 1 倍；按止损距离、往返成本和资金费预留计算保证金；最大 3 个并行仓位。组合风险、相关性、止损计划缺失或事件文件失效时拒绝新开仓。
- 两交易所的维护保证金估计不同，见各自 `framework_base.py` 中 `maint_margin_est`；估计值不等于交易所真实强平价。Hyperliquid 的低杠杆 GMT 等有额外保守估计。
- 新闻/事件：user-systemd 每约 5 分钟从 Odaily 与 EQN 采集到 `user_data/logs/events.json`；两盘只读共享同一文件，以 `S03_EVENTS_FILE`、`S03_NEWS_FILE` 注入。新闻文件 30 分钟过旧、来源健康失败或事件日历过期时，框架采取拒绝新开仓的失效保护；已持仓的退出/交易所端止损不依赖新开仓放行。
- 交易所端止损：Binance Demo 为 stoploss market；Hyperliquid testnet 为 stoploss limit。二者不能互换。当前订单类型、下单超时、定价模式详见配置原文。
- Hyperliquid 的 `ccxt_config.rateLimit=500` ms，是针对之前广域扫描 HTTP 429 的节流；159 对首轮扫描曾耗时约 12 分钟。测试网有部分合约 K 线过旧，不能假设所有 159 对随时有可用新鲜行情或双边深度。

### 启动审计与信号新鲜度

- 每次启动由 `framework_base.py` 调用 `runtime_audit.py`，向日志写入 `S03_RUNTIME_FINGERPRINT`：策略、所在盘的框架、原始配置文件以及 Freqtrade 核心文件的 SHA-256，另含 Freqtrade 版本与启动 UTC 时间。后续**新交易**首次入场、离场成交时，分别保存 `runtime_entry_version`、`runtime_exit_version` 到 Freqtrade 交易自定义数据；此前交易的入场版本不会倒填。代码和单元测试已验证，尚未观察到部署后新自然成交来核验实际 DB 写入。
- 启动时还会将实际持仓、交易所保护性止损与数据库止损 ID 对账，异常写 `S03_STOP_AUDIT` 错误日志。Binance Futures 的条件止损须查 Algo 挂单，普通 `openOrders` 返回零不能证明没有止损。只有能从本数据库证明来源且不会撤掉唯一有效保护的多余**只减仓**单，才会撤销并读回确认；未知订单只报告，不盲目撤销。本次启动两盘均无异常、无撤单。实际重复/孤儿单的交易所端自动清理路径尚未出现自然案例，不能称为端到端实测。
- 当前两盘**均未启用** `ignore_buying_expired_candle_after`，因此沿用 Freqtrade 默认值 `0`。`300` 秒仅是隔离候选，位于 `/home/ubuntu/quant-stack/experiments/martin-luk-freshness-300/`；其覆盖配置强制本地 dry-run 与初始停止，不属于本文当前运行配置。已见 44 笔旧 dry-run 中，25 笔下单晚于信号收盘 5 分钟，且这组仍有正收益；未完成能支持上线 300 秒门槛的同口径组合验证。
- 当前止损执行质量以 Binance Demo / Hyperliquid testnet 的真实测试订单与成交记录评估；旧本地 dry-run 的触发和滑点不再作为执行表现的基准，测试网成交也不等同主网。

## 4. 环境、部署与安全复制顺序

1. 在**隔离主机或独立目录**准备 Python 3.12.3、Freqtrade 2026.10、CCXT 4.5.90、pandas 3.1.0；原机使用 `/home/ubuntu/quant-stack/venvs/freq-trader/bin/python`。原仓库 Git HEAD：`5828edbc768d35bc2d74cc9a0521c4bd452b9c34`，但当前 checkout 有未提交修改，**仅 checkout 该 commit 不足以复原本文快照**。应复制本文附录对应的源码与配置，并校验下方 SHA-256。
2. 为两盘各建独立 `user_data`、日志、SQLite 数据库和 systemd 单元；把策略、对应的 `framework_base.py` **及同目录的 `runtime_audit.py`** 一起复制。**不要复用原机已有交易数据库，也不要同时让两个进程写同一个数据库/账户而未规划风险**。把两个配置中的绝对 `db_url`、本机服务 `WorkingDirectory`、日志和新闻文件路径调整为目标环境。
3. 在目标平台分别申请仅用于官方测试环境的账户/凭据，凭据仅进目标机权限为 `0600` 的环境文件；Binance 所需变量为 `FREQTRADE__EXCHANGE__KEY`、`FREQTRADE__EXCHANGE__SECRET`，Hyperliquid 为 `FREQTRADE__EXCHANGE__WALLET_ADDRESS`（持测试 USDC 的主钱包地址）、`FREQTRADE__EXCHANGE__PRIVATE_KEY`（获授权的测试网 API 钱包私钥）。**不要把凭据写入本文、仓库、聊天或进程命令行。**
4. 先单独启动 Odaily+EQN 采集器并验证 `events.json` 的两来源健康、时效与日历；再对各交易所进行仅只读的市场、余额、持仓、挂单、止损、同步/异步客户端 URL 检查。未确认端点为 Demo/testnet 时不得启动会签名的交易进程。
5. 新实例先以 `initial_state=stopped` 进行连接/加载预检，确认独立 DB 与账户读回；迁移至 `running` 前按用户授权、账户余额和风险上限核对。原机已经是 `running`，本文附录保留实际配置，复制时须主动决定是否先改为 `stopped`。**不要直接在原机再启动第二份相同服务。**
6. 启动后验证：每服务只有一个 PID、`RUNNING` 心跳、正确的 DB/测试端点、新闻源健康，以及日志里的 `S03_RUNTIME_FINGERPRINT`、`S03_STOP_AUDIT`。Hyperliquid 全量首轮扫描可约需 13 分钟，不能只看 systemd `active`；对新成交逐笔核对交易所端止损和版本自定义数据。只有真实成交后才检查通知，不能用虚构成交测试交易链路。

### 只读核验命令（在原机）

`systemctl --user show s03-binance-demo.service s03-hyperliquid-testnet.service -p Id -p ActiveState -p SubState -p MainPID -p NRestarts`

`systemctl --user status s03-events.timer`

`journalctl --user -u s03-binance-demo.service -u s03-hyperliquid-testnet.service --since "10 minutes ago" --no-pager`（日志可能含账户/订单信息，仅在受信环境查阅，转发前脱敏）

`/home/ubuntu/quant-stack/venvs/freq-trader/bin/freqtrade show-config -c <config-path> --userdir <userdir>`（若加载了环境凭据，输出可能包含敏感字段；仅重定向到受保护位置或只看退出码）

## 5. 成交事件与 Discord 通知

- 两份配置均将 `entry_fill`、`exit_fill` 以 JSON webhook 投递至本机 `127.0.0.1:8766/ft-webhook`；接收器源码见附录，仅接受这两类事件并追加 JSONL。**挂单/撤单不属于成交通知。**
- 当前 OpenClaw stream 自动任务 ID：`756134f8-f403-4939-8956-8dff6f5103c6`；它运行 `monitor/ft_event_receiver.py`，按 `"type":"(entry_fill|exit_fill)"` 匹配 stdout，agentTurn 使用可用且已绑定账户的模型，调用 `conversations_send` 发送到 Discord 频道 `1564128231010082897`（当前 `conversationRef=conv_887fcbb6a24b63c67477a334fa12ef91`）。在新环境须重新发现 channel 的 conversationRef，并创建/绑定自己的自动任务；不能假定该 ref 在别的 Gateway 仍有效。
- 通知区分交易所、开仓/加仓/减仓/平仓，报价单位分别来自实际事件字段；不可把 USDC 写成 USDT，不可虚构标记价、强平价、账户权益或浮盈亏。不同交易所可能有相同 `trade_id`，去重键至少包含交易所、交易 ID 与事件类型。
- 当前的投递自动任务不是 Freqtrade 风控的一部分；它故障时不能改变仓位/止损。复制后须查任务最近 run 与目标频道实际消息，不能仅凭接收器 JSONL 写入就声称送达。

## 6. 依赖清单与 SHA-256

**来源文件原样校验：**下列哈希针对取证时的本地文件；配置附录中始终会剔除敏感键，所以脱敏配置文本的哈希与原文件不同。

| 文件 | SHA-256 |
| --- | --- |
| `/home/ubuntu/quant-stack/repos/freq-trader/user_data/strategies/MartinLukPullback.py` | `815d750d85b3e842f4fa911664fb6257f1064865d8c45a43ca924d2a8eb01677` |
| `/home/ubuntu/quant-stack/repos/freq-trader/user_data/strategies/framework_base.py` | `8e5ebd4247f41fc30a64a76f52209332918fe9112205eb59ed2530227a9b8514` |
| `/home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet/user_data/strategies/framework_base.py` | `dbb55ee46342a1d23bfe0edf2101ab9934375d5680fd8136de50b6e215c1c398` |
| 两盘各自 `user_data/strategies/runtime_audit.py`（同内容） | `3d94e22c64c7bfd48159b761148588543cb21e10faf27bc2ceba365763b4e4f3` |
| `/home/ubuntu/quant-stack/repos/freq-trader/user_data/config-binance-demo.json` | `f3f4531f09faebcf3494b076c34fc28bd449705e052d68ecc1c338191d8884bc` |
| `/home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet/user_data/config-official-testnet.json` | `8cf4a6b8fd1ec9c386864561a890f10aff1d5420827891146772e5290bebfd67` |
| `/home/ubuntu/quant-stack/repos/freq-trader/monitor/ft_event_receiver.py` | `ba8fdc5984b57bf2601f9e249857ae6e621ac98e809806098009740dbf468c80` |
| `/home/ubuntu/.config/systemd/user/s03-binance-demo.service` | `ef59ad186289bca3f1b6309586add88e9e7ee18dfbe83a7b3d5f1fcc904465ea` |
| `/home/ubuntu/.config/systemd/user/s03-hyperliquid-testnet.service` | `cb4cee75c082b8aa482d4f51b5d72873daee8cc20acee01e389e50e7ef0627e7` |
| `/home/ubuntu/.config/systemd/user/s03-events.service` | `c872aae42dd05bc225fce4cfd409a1e02c133dcbb6dedc6741026cae3fb4684f` |
| `/home/ubuntu/.config/systemd/user/s03-events.timer` | `a1fad6302d18c2a140d60e245617fde3e6e9c006160f618e1c6cd7d0aec4c2ec` |
| `/home/ubuntu/quant-stack/repos/freq-trader/fwresearch/__main__.py`（新闻采集依赖，未内嵌） | `1291d8d38154a8b2af07cdd508e30b7d3ff9a50ca9c5b473fbd026a5fea417c1` |
| `/home/ubuntu/quant-stack/repos/freq-trader/fwresearch/blockbeats.py`（新闻采集依赖，未内嵌） | `238efae339ef1a19278ebfb1821307e1e434548b6951516f0364a2d6e0526bee` |
| `/home/ubuntu/quant-stack/repos/freq-trader/fwresearch/eqn.py`（新闻采集依赖，未内嵌） | `6504897d65947de118b9a4232cc909b71d703bd7f4108d336879ea8687fcd2f9` |

## 7. 精确文件附录

以下源码为本次核对时正在运行路径的内容。配置仅对凭据字段做脱敏；systemd 单元保留 `EnvironmentFile` **路径**而不包含文件内容。每段标题给出应放置的相对/绝对路径。两盘启动审计模块相同，但必须各放一份在自己的策略目录。

### 共同策略源码

来源：`/home/ubuntu/quant-stack/repos/freq-trader/user_data/strategies/MartinLukPullback.py`

```python
"""Unvalidated trend-pullback proxy; see the pack's STRATEGY.md, not an original Luk system."""
from __future__ import annotations

import math
import os
import sys

from pandas import DataFrame
from freqtrade.strategy import informative

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy  # noqa: E402


class MartinLukPullback(FrameworkStrategy):
    timeframe = "1h"
    startup_candle_count = 240
    can_short = True
    framework_params = {"max_position_leverage": 50}
    support_period = 20
    stop_period = 4
    target_r = 3.0

    def _pair_enabled(self, pair: str | None) -> bool:
        """Only allow exact contracts present in the configured Freqtrade whitelist."""
        if not pair:
            return False
        config = getattr(self, "config", None) or {}
        exchange = config.get("exchange") or {}
        whitelist = exchange.get("pair_whitelist") or []
        return pair in whitelist

    @informative("1d")
    def populate_indicators_1d(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["sma50"] = df["close"].rolling(50).mean()
        df["trend_ok"] = ((df["close"] > df["sma50"])
                          & (df["sma50"] > df["sma50"].shift(5))).astype(int)
        df["trend_short"] = ((df["close"] < df["sma50"]) & (df["sma50"] < df["sma50"].shift(5))).astype(int)
        return df

    def populate_indicators(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["support"] = df["close"].rolling(self.support_period).mean()
        df["stop_low"] = df["low"].rolling(self.stop_period).min()
        df["stop_high"] = df["high"].rolling(self.stop_period).max()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = float("nan"), float("nan")
        if not self._pair_enabled(metadata.get("pair")) or "trend_ok_1d" not in df:
            return df
        pullback = ((df["low"].shift(1) <= df["support"].shift(1))
                    & (df["close"].shift(1) <= df["support"].shift(1) * 1.005))
        cond = (df["trend_ok_1d"].eq(1) & pullback & (df["close"] > df["support"])
                & (df["close"] > df["high"].shift(1)) & (df["close"] > df["open"])
                & (df["volume"] > 0) & df["stop_low"].notna())
        df.loc[cond, ["enter_long", "enter_tag"]] = (1, "luk_pullback_proxy_v1")
        df.loc[cond, "fw_stop"] = df.loc[cond, "stop_low"] * 0.999
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * 1.001
        if "trend_short_1d" in df:
            bounce = ((df["high"].shift(1) >= df["support"].shift(1))
                      & (df["close"].shift(1) >= df["support"].shift(1) * 0.995))
            short = (df["trend_short_1d"].eq(1) & bounce & (df["close"] < df["support"])
                     & (df["close"] < df["low"].shift(1)) & (df["close"] < df["open"])
                     & (df["volume"] > 0) & df["stop_high"].notna())
            df.loc[short, ["enter_short", "enter_tag"]] = (1, "luk_short_proxy_v2")
            df.loc[short, "fw_stop"] = df.loc[short, "stop_high"] * 1.001
            df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * 0.999
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        # populate_entry_trend must return raw Freqtrade signal columns.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        stop = trade.get_custom_data("stop_px")
        if stop is None or not math.isfinite(float(stop)):
            return None
        if trade.is_short:
            if trade.open_rate >= float(stop):
                return None
            target = trade.open_rate - self.target_r * (float(stop) - trade.open_rate)
            return "luk_3R_short" if current_rate <= target else None
        if trade.open_rate <= float(stop):
            return None
        target = trade.open_rate + self.target_r * (trade.open_rate - float(stop))
        return "luk_3R_long" if current_rate >= target else None
```

### Binance 框架源码

来源：`/home/ubuntu/quant-stack/repos/freq-trader/user_data/strategies/framework_base.py`

```python
"""freq-trader 框架基类：把“风控与执行”固定下来，策略只写信号。

继承 FrameworkStrategy 的策略只需要：
  1. 设置 timeframe、startup_candle_count；
  2. populate_indicators()：计算你要的指标（可用 @informative 引入其他周期）；
  3. populate_entry_trend()：在入场信号行设置 enter_long = 1（做多）或 enter_short = 1（做空），并写入列 fw_stop（绝对止损价：
     多单在入场价下方，空单在入场价上方）；可选写入 fw_entry_cap（最差可接受的入场价：多单是限价上限，例如“突破价 × 1.001”；
     空单是限价下限，例如“跌破价 × 0.999”），不写则按信号价成交；
  4. 可选：take_profit_legs()（分批止盈）、strategy_exit()（自定义离场）、populate_exit_trend()（离场信号）。

框架负责（策略只要不覆盖下面这些回调，就不能绕过）：
  - 入场计划随订单保存：信号行的 fw_stop / fw_entry_cap / 信号时间写进 enter_tag，存进数据库；
    定仓、杠杆、入场检查、成交后的止损都只读这一份计划，重启后也一样（v2.6）；
  - 止损护栏：按下单价检查，距离必须在 stop_min_pct–stop_max_pct；太近时按 stop_min_mode 放弃或改为下限；
    成交价比下单价更优、距离跌破下限时，止损放宽到下限（风险仍不超过下单时的预算）；
    止损不在成交价的正确一侧（多单不低于、空单不高于成交价）、超出上限、缺少计划或实际风险超预算：立即市价离场（fw_invalid_stop）；
  - 方向（v2.13）：多单与空单都支持；配置里的 fw_trade_direction（both / long / short）与 fw_pair_directions（按交易对覆盖）
    决定允许哪个方向，不允许的信号在生成时就被清掉、下单前再查一次；
  - 仓位：单笔风险 = 权益 × risk_per_trade（含往返成本与资金费预留）；名义价值 ≤ 1 倍权益；
  - 杠杆：强平距离 ≥ liq_to_stop_multiple × 止损距离，且 ≤ max_position_leverage 与交易所上限；
  - 入场前检查：事件窗口、事件日历有效性（来源状态、时间格式、新鲜度、覆盖区间）、新闻守卫、
    总在险风险 ≤ max_open_risk、与已持仓相关性 ≤ corr_threshold。检查本身出错一律拒绝入场；
  - 交易所端止损（按绝对价格）、最长持有天数、Protections（连亏暂停、日/周故障保护、冷却）。
已知限制见 docs/REFERENCE.md 的“已知问题”。
所有数值是示例值，不代表适合任何策略；在子类里用 framework_params 覆盖。需要 freqtrade 2026.10。
"""
from __future__ import annotations

import json
import logging
import math
import os
import time
from datetime import datetime, timedelta, timezone

import pandas as pd
from pandas import DataFrame

from freqtrade.persistence import Trade
from freqtrade.strategy import IStrategy, stoploss_from_absolute

logger = logging.getLogger(__name__)


class _FreqtradeEntryDeniedFilter(logging.Filter):
    """Suppress Freqtrade's repeated generic deny line; this framework logs a throttled reason per pair."""

    def filter(self, record: logging.LogRecord) -> bool:
        return not (record.name == "freqtrade.freqtradebot" and
                    record.getMessage().startswith("User denied entry for "))

# ============================================================== 框架参数（示例值）
FW_DEFAULTS = {
    "risk_per_trade": 0.005,
    "max_open_risk": 0.015,
    "corr_threshold": 0.8,
    "max_position_leverage": 30,
    "liq_to_stop_multiple": 3.0,
    "round_trip_cost": 2 * (0.0005 + 0.0003),       # 每边约 0.05% 手续费 + 0.03% 滑点（以你账户实际费率为准）
    "funding_est": 0.0001 * 3 * 10,                 # 每 8 小时 0.01% × 10 天
    "funding_cap_frac_of_stop": 0.2,                # 资金费预留不超过止损距离的 20%
    # Binance 维持保证金率随档位变化；这里取偏保守的估计值，上线前用交易所档位表核对
    "maint_margin_est": {"BTC": 0.004, "ETH": 0.005, "SOL": 0.01, "BNB": 0.01, "HYPE": 0.025, "_default": 0.025},
    "stop_min_pct": 0.8,
    "stop_max_pct": 3.0,
    "stop_min_mode": "skip",                        # skip / floor；研究方案 stop_floor 通过 S03_RESEARCH_OVERRIDES 切换（只在回测里）
    "max_hold_days": 30,
    "event_times_utc": [],
    "event_before_min": 120,
    "event_after_min": 60,
    "event_file": os.environ.get("S03_EVENTS_FILE", ""),
    "event_file_max_age_days": 3.0,
    "event_file_max_age_min": 30.0,
    "event_file_required": os.environ.get("S03_EVENTS_REQUIRED", "1") == "1",   # 回测时设为 0
    # 新闻事件守卫：验证所选来源健康，并按币种 / Binance 暂停新开仓；回测不应用。
    "news_file": os.environ.get("S03_NEWS_FILE", ""),
    "news_venue": "binance",                        # 交易所级事件（该交易所被盗、暂停提现等）会封禁全部交易对
    "news_max_age_min": 30.0,
    # 研究用压力方案 delay1：入场信号推迟 N 根 K 线（只在回测 / hyperopt 里生效，实盘与 dry-run 忽略）
    "research_entry_delay_bars": 0,
    # 成交价比下单价更优、按成交价算的止损距离低于下限时怎么办（v2.7，由你决定；研究方案 fill_exit / fill_keep 可对比）：
    #   widen：止损放宽到下限 + 0.02 个百分点（风险仍在预算内，但止损不在原结构位）——v2.6 的行为，默认
    #   exit ：立即离场（最贴近“结构太近就不做”，代价是一笔往返成本）
    #   keep ：保留原结构止损（违反距离下限）
    "better_fill_policy": "widen",
    # 入场单部分成交、撤剩余部分没有完成（freqtrade 拒绝撤单或撤单后仍是挂单）超过这么多秒：记错误日志（示例值）。
    # 只要还有部分成交的入场单挂着，框架就拒绝一切新开仓（不论是否超时）。监控进程另有 critical 告警（entry_partial_stuck）。
    "partial_fill_alert_sec": 60,
    # 引擎采用的止损与框架止损相差多少（相对比例）以内算“已采用”：覆盖交易所按价格精度取整（示例值）
    "stop_adopted_tol": 0.0005,
    # 框架止损保护（v2.10）：freqtrade 的 StoplossGuard 只统计 stop_loss / stoploss_on_exchange / trailing_stop_loss / liquidation，
    # 不统计框架的 fw_stop_crossed、fw_invalid_stop:*（都以 custom_exit 离场）。这里用同样的参数把两类合并计数（与 protections 一致）。
    "stop_guard_trades": 6,
    "stop_guard_lookback_min": 7 * 1440,
    "stop_guard_duration_min": 1440,
}

# 研究方案可以覆盖的参数（v2.8）：由研究脚本通过环境变量 S03_RESEARCH_OVERRIDES（JSON）传入，
# 优先级高于策略的 framework_params，且只在回测 / hyperopt 里生效（实盘与 dry-run 一律忽略）。
# v2.7 用 S03_STOP_MIN_MODE 等环境变量改 FW_DEFAULTS，策略的 framework_params 会把它覆盖掉，方案实际没跑（外部审查 v2.7 P2）。
RESEARCH_KEYS = ("stop_min_mode", "research_entry_delay_bars", "better_fill_policy")
# 压力方案（v2.9，外部审查 v2.8 P2-2）：框架要求的最低集合，策略不能去掉；默认集合里其余的方案，去掉要在
# research_stress_waivers 里写明理由（例如纯市价入场的策略去掉 delay1），理由写进清单和判定报告。
MIN_RESEARCH_STRESS = ("cost2x", "stopslip")
DEFAULT_RESEARCH_STRESS = ("cost2x", "delay1", "stopslip")
RESEARCH_RUNMODES = ("backtest", "hyperopt")
# 止损类离场原因：freqtrade 自带的 + 框架的（v2.10）。研究的 stopslip 压力与框架止损保护都按这一份分类。
ENGINE_STOP_EXITS = ("stop_loss", "stoploss_on_exchange", "trailing_stop_loss", "liquidation")
FW_STOP_EXIT_PREFIXES = ("fw_stop_crossed", "fw_invalid_stop")


def is_stop_exit(reason) -> bool:
    r = str(reason or "")
    return r in ENGINE_STOP_EXITS or r.startswith(FW_STOP_EXIT_PREFIXES)


DIRECTIONS = ("both", "long", "short")


def direction_allows(direction: str, is_short: bool) -> bool:
    """方向设置是否允许这个方向。设置值无效时报错（调用方按“拒绝入场”处理）。"""
    if direction not in DIRECTIONS:
        raise ValueError(f"fw_trade_direction 必须是 {DIRECTIONS} 之一，收到 {direction!r}")
    return direction == "both" or (direction == "short") == bool(is_short)


# ============================================================== 纯函数（便于测试）
def stop_distance(entry: float, stop: float, is_short: bool = False) -> float:
    """止损距离（相对入场价的比例，止损在正确一侧时为正）：多单 (入场 − 止损) / 入场，空单 (止损 − 入场) / 入场。"""
    return ((stop - entry) if is_short else (entry - stop)) / entry


def guarded_stop(entry: float, stop: float | None, fw: dict, is_short: bool = False) -> float | None:
    """框架止损护栏：返回合规的止损价，或 None（放弃入场）。多单止损必须在入场价下方，空单在上方（v2.13）。"""
    if stop is None or stop != stop or entry <= 0:
        return None
    dist = stop_distance(entry, stop, is_short) * 100
    if dist <= 0:
        return None
    if dist < fw["stop_min_pct"]:
        if fw["stop_min_mode"] != "floor":
            return None
        stop = entry * (1 + fw["stop_min_pct"] / 100) if is_short else entry * (1 - fw["stop_min_pct"] / 100)
        dist = fw["stop_min_pct"]
    if dist > fw["stop_max_pct"]:
        return None
    return stop


def stake_for(equity: float, stop_dist: float, leverage: float, fw: dict = FW_DEFAULTS) -> float:
    """保证金 = 名义价值 / 杠杆；名义价值 = 权益 × 单笔风险 / (止损距离 + 往返成本 + 资金费预留)，且 ≤ 1 倍权益。"""
    funding = min(fw["funding_est"], fw["funding_cap_frac_of_stop"] * stop_dist)
    notional = equity * fw["risk_per_trade"] / (stop_dist + fw["round_trip_cost"] + funding)
    notional = min(notional, equity)
    return notional / max(leverage, 1.0)


def isolated_leverage(stop_dist: float, max_lev: float, mm: float, fw: dict = FW_DEFAULTS) -> int:
    """逐仓杠杆 = min(上限, 交易所上限, floor(1 / (k × 止损距离 × (1 − mm) + mm)))，k = liq_to_stop_multiple。
    多空用同一个近似（强平距离约为 1/杠杆 − 维持保证金率；空单的强平价在上方，距离同样近似，模型推断）。"""
    raw = 1.0 / (fw["liq_to_stop_multiple"] * stop_dist * (1 - mm) + mm)
    return int(max(1, min(fw["max_position_leverage"], max_lev, math.floor(raw))))


PLAN_PREFIX = "fw|"


def encode_plan(stop, cap, ts, user: str = "") -> str:
    """入场计划 → enter_tag（freqtrade 把它存进订单与交易，最长 255 字符）。"""
    sv = f"{float(stop):.10g}" if stop is not None and stop == stop else "nan"
    cv = f"{float(cap):.10g}" if cap is not None and cap == cap else ""
    tag = f"{PLAN_PREFIX}s={sv}|c={cv}|t={int(pd.Timestamp(ts).timestamp())}"
    return (tag + f"|u={user}")[:255] if user else tag


def decode_plan(tag) -> dict | None:
    """enter_tag → {"stop", "cap", "t", "user"}；不是框架写的或止损无效时返回 None。"""
    if not isinstance(tag, str) or not tag.startswith(PLAN_PREFIX):
        return None
    parts = {}
    for p in tag[len(PLAN_PREFIX):].split("|", 3):
        k, _, v = p.partition("=")
        parts[k] = v
    try:
        stop = float(parts["s"])
        cap = float(parts["c"]) if parts.get("c") else None
        t = int(parts.get("t") or 0)
    except (KeyError, ValueError):
        return None
    if stop != stop or stop <= 0:
        return None
    return {"stop": stop, "cap": cap, "t": t, "user": parts.get("u", "")}


def _utc(s) -> pd.Timestamp:
    t = pd.Timestamp(s)
    return t.tz_localize("UTC") if t.tzinfo is None else t.tz_convert("UTC")


# ============================================================== 基类
class FrameworkStrategy(IStrategy):
    _entry_deny_logged: dict[tuple[str, str], float] = {}

    INTERFACE_VERSION = 3
    can_short = True                           # v2.13：多空都支持；实际允许哪个方向由配置 fw_trade_direction / fw_pair_directions 决定
    process_only_new_candles = True
    minimal_roi = {"0": 100}                   # 关掉默认 ROI 离场
    stoploss = -0.99                           # 仅作兜底；实际止损按 fw_stop 的绝对价格
    use_custom_stoploss = True
    trailing_stop = False
    position_adjustment_enable = True          # 分批止盈用部分平仓
    max_entry_position_adjustment = 0          # 不加仓
    use_exit_signal = True                     # 允许策略用 populate_exit_trend 离场

    is_template = False                        # 空白模板设为 True（框架自检会提示“未配置策略”）
    # 研究：上线判定必须通过的压力方案（随策略而定，v2.7）。可选：cost2x（手续费与滑点加重）、delay1（入场推迟一根 K 线）、
    # stopslip（止损离场再扣额外滑点，事后近似）。例如只用市价入场的策略可以去掉 delay1；止损很窄的策略应保留 stopslip。
    # 改动要写进策略规格（docs/STRATEGY_TEMPLATE.md），并在 research plan / portfolio 之前定好。
    research_stress: tuple = DEFAULT_RESEARCH_STRESS   # 不能去掉 MIN_RESEARCH_STRESS；去掉 delay1 要在下面写理由
    research_stress_waivers: dict = {}                 # 例如 {"delay1": "只用市价单入场，信号到下单没有排队等待"}
    research_stop_slip: float = 0.002          # stopslip 方案每次止损额外扣的滑点（名义价值的比例，示例值）
    framework_params: dict = {}                # 子类覆盖框架参数，例如 {"risk_per_trade": 0.003}

    @property
    def fw(self) -> dict:
        return {**FW_DEFAULTS, **(self.framework_params or {}), **self._research_overrides()}

    def _runmode(self) -> str:
        return getattr(getattr(getattr(self, "dp", None), "runmode", None), "value", "") or ""

    def _research_overrides(self) -> dict:
        """研究方案的参数覆盖（只在回测 / hyperopt 里生效）。JSON 无效或含未知参数时报错：研究不能悄悄跑错方案。"""
        raw = os.environ.get("S03_RESEARCH_OVERRIDES", "")
        if not raw or self._runmode() not in RESEARCH_RUNMODES:
            return {}
        ov = json.loads(raw)
        if not isinstance(ov, dict):
            raise ValueError("S03_RESEARCH_OVERRIDES 必须是 JSON 对象")
        unknown = set(ov) - set(RESEARCH_KEYS)
        if unknown:
            raise ValueError(f"S03_RESEARCH_OVERRIDES 含不允许的参数：{sorted(unknown)}")
        return ov

    def trade_direction(self, pair: str | None = None) -> str:
        """这个交易对允许的方向（v2.13）：配置 fw_pair_directions[pair] 优先，否则 fw_trade_direction，默认 both。
        在配置文件里设置（用户设定），不写在策略里：同一个策略可以按账户只做多、只做空或多空都做。"""
        cfg = getattr(self, "config", None) or {}
        per = cfg.get("fw_pair_directions") or {}
        d = per.get(pair) if pair and pair in per else cfg.get("fw_trade_direction", "both")
        direction_allows(d, False)                     # 校验取值（无效时报错）
        return d

    def side_allowed(self, pair: str, is_short: bool) -> bool:
        return direction_allows(self.trade_direction(pair), is_short)

    def bot_start(self, **kwargs) -> None:
        """启动时校验方向设置：取值无效直接报错（不让机器人带着无效设置运行）。子类覆盖时调用 super().bot_start()。"""
        cfg = getattr(self, "config", None) or {}
        self.trade_direction()
        for p in (cfg.get("fw_pair_directions") or {}):
            self.trade_direction(p)
        ft_logger = logging.getLogger("freqtrade.freqtradebot")
        if not any(isinstance(f, _FreqtradeEntryDeniedFilter) for f in ft_logger.filters):
            ft_logger.addFilter(_FreqtradeEntryDeniedFilter())
        logger.info("交易方向：默认 %s；按交易对覆盖：%s", self.trade_direction(), cfg.get("fw_pair_directions") or "无")
        if self._runmode() not in RESEARCH_RUNMODES:
            try:
                from runtime_audit import fingerprint, reconcile_stops
                self._runtime_fingerprint = fingerprint(self, __file__)
                reconcile_stops(self)
            except Exception:
                logger.exception("启动版本或交易所止损只读核对失败")

    @property
    def protections(self):
        fw = self.fw
        return [
            {"method": "StoplossGuard", "lookback_period": fw["stop_guard_lookback_min"], "trade_limit": fw["stop_guard_trades"],
             "stop_duration": fw["stop_guard_duration_min"], "only_per_pair": False},
            {"method": "MaxDrawdown", "calculation_mode": "equity", "lookback_period": 1440,
             "trade_limit": 1, "stop_duration": 1440, "max_allowed_drawdown": 0.02},
            {"method": "MaxDrawdown", "calculation_mode": "equity", "lookback_period": 7 * 1440,
             "trade_limit": 1, "stop_duration": 7 * 1440, "max_allowed_drawdown": 0.04},
            {"method": "CooldownPeriod", "stop_duration": 60},
        ]

    # ---------------------------------------------------------- 策略可覆盖的钩子
    def take_profit_legs(self, trade: Trade) -> list[tuple[float, float, str]]:
        """分批止盈：[(R 倍数, 占初始仓位比例, 标签)]，例如 [(2.0, 0.5, "tp_2R")]。默认不分批。"""
        return []

    def strategy_exit(self, pair: str, trade: Trade, current_time: datetime, current_rate: float,
                      last_row: pd.Series | None) -> str | None:
        """自定义离场（返回离场原因字符串）。last_row 为最新一行已分析数据。默认无。"""
        return None

    # ---------------------------------------------------------- 入场计划：随订单保存在 enter_tag
    def advise_entry(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        """freqtrade 生成入场信号后，把每个信号行的计划止损、限价上限和信号时间写进 enter_tag。
        之后的定仓、杠杆、入场检查、成交后的止损都只读这份计划，不再“重新找最近一次信号”
        （v2.5 之前的做法：挂单期间出现新信号、成交价更优或重启后，止损可能换成别的或丢失）。"""
        df = super().advise_entry(dataframe, metadata)
        if df is None or df.empty or not ({"enter_long", "enter_short"} & set(df.columns)):
            return df
        sides = [c for c in ("enter_long", "enter_short") if c in df.columns]
        delay = int(self.fw.get("research_entry_delay_bars") or 0)
        if delay > 0 and self._runmode() in RESEARCH_RUNMODES:
            cols = [c for c in (*sides, "fw_stop", "fw_entry_cap", "enter_tag") if c in df.columns]
            df[cols] = df[cols].shift(delay)
            for c in sides:
                df[c] = df[c].fillna(0)
        pair = (metadata or {}).get("pair")
        for c in sides:                                    # v2.13：配置不允许的方向，信号在这里清掉（回测与实盘一致）
            if not self.side_allowed(pair, c == "enter_short"):
                df[c] = 0
        m = pd.Series(False, index=df.index)
        for c in sides:
            m |= df[c] == 1
        if not m.any():
            return df
        nan = pd.Series(float("nan"), index=df.index)
        stop = (df["fw_stop"] if "fw_stop" in df else nan)[m]
        cap = (df["fw_entry_cap"] if "fw_entry_cap" in df else nan)[m]
        user = df["enter_tag"][m].fillna("").astype(str) if "enter_tag" in df else pd.Series("", index=df.index[m])
        df.loc[m, "enter_tag"] = [encode_plan(sv, cv, tv, "" if uv.startswith(PLAN_PREFIX) else uv)
                                  for sv, cv, tv, uv in zip(stop, cap, df["date"][m], user)]
        return df

    def _plan_stop(self, entry_tag, rate: float, is_short: bool = False) -> float | None:
        """按下单价检查计划止损：返回合规的止损价，或 None（不入场）。"""
        plan = decode_plan(entry_tag)
        if plan is None or not rate or rate <= 0:
            return None
        return guarded_stop(float(rate), plan["stop"], self.fw, is_short)

    def _mm(self, pair: str) -> float:
        m = self.fw["maint_margin_est"]
        return m.get(pair.split("/")[0], m["_default"])

    # ---------------------------------------------------------- 事件日历（有效性校验，出问题就拒绝入场）
    _events_cache: tuple = (None, None)

    def _load_calendar_file(self, f: str) -> dict:
        """解析并缓存事件文件（按修改时间）。返回 {"error", "times", "ok", "sources", "generated_at", "horizon_days"}。"""
        mt = os.path.getmtime(f)
        if FrameworkStrategy._events_cache[0] == (f, mt):
            return FrameworkStrategy._events_cache[1]
        info: dict = {"error": None, "times": []}
        try:
            data = json.load(open(f, encoding="utf-8"))
            if isinstance(data, dict) and "calendar" in data:
                data = data["calendar"]
            if not isinstance(data, dict):
                raise ValueError("事件文件不是对象")
            # 新闻守卫文件不提供预定时间事件。
            if "blocks" in data and "sources" in data:
                info["times"] = []
            elif isinstance(data.get("events"), list):
                info["times"] = [_utc(e["time_utc"]) for e in data["events"]]
            else:
                raise ValueError("缺少 events 或 blocks 列表")
            info["ok"] = data.get("ok")
            info["sources"] = data.get("sources") or {}
            info["generated_at"] = _utc(data["generated_at"]) if data.get("generated_at") else None
            info["horizon_days"] = data.get("horizon_days")
        except (OSError, ValueError, KeyError, TypeError) as e:          # pandas 的日期解析错误是 ValueError 子类
            info = {"error": f"事件文件无效：{type(e).__name__}", "times": []}
        FrameworkStrategy._events_cache = ((f, mt), info)
        return info

    def _calendar(self, now: datetime | None = None) -> tuple[bool, str, list]:
        """返回 (可以入场, 原因, 事件时间列表)。event_file_required=True 时，以下任一情况都拒绝入场：
        未配置或找不到事件文件、文件损坏、超过 30 分钟未更新、指定来源失败或缺失。
        回测（required=False）只用文件里的时间，不因文件问题拒绝。"""
        now_ts = _utc(now) if now is not None else pd.Timestamp.now(tz="UTC")
        times = [_utc(t) for t in self.fw["event_times_utc"]]
        f, req = self.fw["event_file"], self.fw["event_file_required"]
        if not f or not os.path.exists(f):
            return (not req), ("未配置事件文件" if not f else "事件文件不存在"), times
        info = self._load_calendar_file(f)
        times = times + info["times"]
        reason = info["error"] or ""
        if not reason and info.get("generated_at") is None:
            reason = "事件文件缺少生成时间"
        if not reason and now_ts - info["generated_at"] > timedelta(minutes=self.fw["event_file_max_age_min"]):
            reason = "新闻事件文件超过 30 分钟未更新"
        if not reason:
            srcs = info.get("sources") or {}
            required_sources = tuple(s.strip() for s in os.environ.get("S03_NEWS_SOURCES", "eqn").split(",") if s.strip())
            failed = [k for k in required_sources if not isinstance(srcs.get(k), dict) or srcs[k].get("ok") is not True]
            if info.get("ok") is not True or failed:
                reason = "事件来源未全部健康：" + (",".join(failed) or "ok≠true")
        hz, gen = info.get("horizon_days"), info.get("generated_at")
        if not reason and hz and gen is not None and now_ts > gen + timedelta(days=float(hz) - 1):
            reason = "事件覆盖区间不含现在"
        if reason and req:
            return False, reason, times
        return True, reason, times

    _events_warned: tuple = (None, None)

    def _in_event_window(self, now: datetime, times: list | None = None) -> bool:
        now_ts = _utc(now)
        for t in (self._calendar(now)[2] if times is None else times):
            if t - timedelta(minutes=self.fw["event_before_min"]) <= now_ts <= t + timedelta(minutes=self.fw["event_after_min"]):
                return True
        return False

    def _event_calendar_stale(self, now: datetime | None = None) -> bool:
        """兼容旧名：True = 日历不能用（会拒绝入场）。"""
        return not self._calendar(now)[0]

    # ---------------------------------------------------------- 入场价、杠杆、仓位（只读 enter_tag 里的计划）
    def custom_entry_price(self, pair, trade, current_time, proposed_rate, entry_tag, side, **kwargs) -> float:
        plan = decode_plan(entry_tag)
        cap = plan["cap"] if plan else None
        if not cap:
            return proposed_rate
        return max(proposed_rate, cap) if side == "short" else min(proposed_rate, cap)   # 空单：不低于下限

    def leverage(self, pair, current_time, current_rate, proposed_leverage, max_leverage, entry_tag, side,
                 **kwargs) -> float:
        try:
            short = side == "short"
            stop = self._plan_stop(entry_tag, current_rate, short)
            if stop is None:
                return 1.0
            return float(isolated_leverage(stop_distance(current_rate, stop, short), max_leverage, self._mm(pair), self.fw))
        except Exception:
            logger.exception("杠杆计算出错，按 1 倍处理：%s", pair)
            return 1.0

    def custom_stake_amount(self, pair, current_time, current_rate, proposed_stake, min_stake, max_stake,
                            leverage, entry_tag, side, **kwargs) -> float:
        """按下单价（限价：多单 ≤ fw_entry_cap，空单 ≥ fw_entry_cap）定仓。限价单的成交价不会比下单价差，所以实际止损风险不超过这里的预算。
        出错返回 0（不入场）：freqtrade 对这个回调出错时的默认值是 proposed_stake，不能依赖它。"""
        try:
            short = side == "short"
            stop = self._plan_stop(entry_tag, current_rate, short)
            if stop is None:
                return 0                                                   # 没有计划或止损不合规：不入场
            stake = stake_for(self.wallets.get_total_stake_amount(), stop_distance(current_rate, stop, short), leverage, self.fw)
            if min_stake and stake < min_stake:
                return 0
            return min(stake, max_stake)
        except Exception:
            logger.exception("定仓出错，不入场：%s", pair)
            return 0

    _news_cache: tuple = (None, None)
    _news_warned: str = ""

    def _news_block(self, pair: str, now: datetime) -> str | None:
        """返回封禁原因（如 "security:SOL"），没有封禁返回 None。与 fwresearch.blockbeats.load_blocks 同一口径。"""
        f = self.fw.get("news_file")
        if not f or not os.path.exists(f) or self._runmode() in RESEARCH_RUNMODES:
            return None
        mt = os.path.getmtime(f)
        if FrameworkStrategy._news_cache[0] != mt:
            try:
                data = json.load(open(f, encoding="utf-8"))
                if isinstance(data, dict) and "news_guard" in data:
                    data = data["news_guard"]
                FrameworkStrategy._news_cache = (mt, data)
            except (OSError, ValueError):
                FrameworkStrategy._news_cache = (mt, None)
        data = FrameworkStrategy._news_cache[1]
        now_utc = now if now.tzinfo else now.replace(tzinfo=timezone.utc)
        try:
            gen = datetime.fromisoformat(data["generated_at"])
        except (TypeError, KeyError, ValueError):
            gen = None
        if gen is None or now_utc - gen > timedelta(minutes=self.fw["news_max_age_min"]):
            state = "error" if gen is None else "stale"
            if FrameworkStrategy._news_warned != f"{state}:{mt}":
                logger.warning("新闻事件守卫文件%s，已忽略：%s", "无法读取" if gen is None else "过期", f)
                FrameworkStrategy._news_warned = f"{state}:{mt}"
            return None
        failed = sorted(k for k, v in (data.get("sources") or {}).items() if not v.get("ok"))
        if failed and FrameworkStrategy._news_warned != f"degraded:{mt}":
            logger.warning("新闻来源 %s 本轮采集失败，守卫只用剩下的来源：%s", ",".join(failed), f)
            FrameworkStrategy._news_warned = f"degraded:{mt}"
        coin = pair.split("/")[0].upper()
        for b in data.get("blocks", []):
            if b.get("target") in (coin, f"@{self.fw['news_venue']}") and datetime.fromisoformat(b["until_utc"]) > now_utc:
                return f"{b.get('category')}:{b.get('target')}"
        return None

    def confirm_trade_entry(self, pair, order_type, amount, rate, time_in_force, current_time, entry_tag, side,
                            **kwargs) -> bool:
        """下单前最后一道检查。任何异常都按“拒绝入场”处理：freqtrade 对这个回调出错时的默认返回值是 True（放行）。"""
        try:
            return self._confirm_entry(pair, amount, rate, current_time, entry_tag, side)
        except Exception:
            logger.exception("入场检查出错，按拒绝处理：%s", pair)
            return False

    @classmethod
    def _deny_entry(cls, pair: str, reason: str) -> bool:
        """拒绝入场并按交易对/原因最多每 5 分钟记录一次，避免循环信号刷屏。"""
        key = (pair, reason)
        now = time.monotonic()
        last = cls._entry_deny_logged.get(key, 0.0)
        if now - last >= 300:
            logger.info("拒绝新开仓：%s（原因：%s）", pair, reason)
            cls._entry_deny_logged[key] = now
        return False

    def _confirm_entry(self, pair, amount, rate, current_time, entry_tag, side="long") -> bool:
        if self.is_template:
            return self._deny_entry(pair, "模板策略禁止下单")
        short = side == "short"
        if not self.side_allowed(pair, short):
            return self._deny_entry(pair, f"配置不允许{'做空' if short else '做多'}")
        cal_ok, cal_reason, times = self._calendar(current_time)
        if not cal_ok:
            return self._deny_entry(pair, f"事件日历不可用：{cal_reason}")
        if self._in_event_window(current_time, times):
            return self._deny_entry(pair, "处于宏观事件窗口")
        nb = self._news_block(pair, current_time)
        if nb:
            return self._deny_entry(pair, f"新闻事件守卫：{nb}")
        stop = self._plan_stop(entry_tag, rate, short)
        if stop is None or not rate or stop_distance(rate, stop, short) <= 0:
            return self._deny_entry(pair, "缺少有效止损计划或止损方向错误")
        equity = self.wallets.get_total_stake_amount()
        new_risk = amount * abs(rate - stop)
        open_trades = Trade.get_trades_proxy(is_open=True)
        stuck = [t.pair for t in open_trades if self._partial_entry_open(t)]
        if stuck:
            return self._deny_entry(pair, f"存在未完成的部分入场单：{','.join(stuck)}")
        guard = self._stop_guard_reason(current_time)
        if guard:
            return self._deny_entry(pair, f"框架止损保护：{guard}")
        open_risk = self._open_risk(open_trades)
        if open_risk is None:
            return self._deny_entry(pair, "现有仓位或挂单缺少止损计划")
        if open_risk + new_risk > equity * self.fw["max_open_risk"] * 1.0001:
            return self._deny_entry(pair, "组合在险金额超过 max_open_risk")
        others = [t for t in open_trades if t.pair != pair]
        if others and not self._corr_ok(pair, others, short):
            return self._deny_entry(pair, "与现有持仓相关性超限或无法验证")
        return True

    @staticmethod
    def _entry_in_flight(t) -> bool:
        """入场单还没走完：没有任何已完成的入场成交，或者还有挂着的入场单（含已部分成交）。"""
        if not getattr(t, "nr_of_successful_entries", 0):
            return True
        side = getattr(t, "entry_side", "buy")
        return any(getattr(o, "ft_order_side", None) == side and getattr(o, "ft_is_open", False)
                   for o in (getattr(t, "orders", None) or []))

    def _stop_guard_reason(self, now: datetime) -> str | None:
        """与 StoplossGuard 同参数，但把框架的止损类离场（fw_stop_crossed、fw_invalid_stop:*）一起计数（v2.10，外部审查 v2.9 P1-2）。
        最近一笔止损类亏损离场之前的回看期内达到 trade_limit 笔、且距今不到 stop_duration：拒绝新开仓。
        只有计数里含框架离场原因时才由这里拒绝（纯 freqtrade 原因由 StoplossGuard 自己处理，结果相同）。"""
        fw = self.fw
        now = now if now.tzinfo else now.replace(tzinfo=timezone.utc)
        since = now - timedelta(minutes=fw["stop_guard_lookback_min"] + fw["stop_guard_duration_min"])
        closed = Trade.get_trades_proxy(is_open=False, close_date=since)
        hits = sorted(((t.close_date_utc, str(t.exit_reason)) for t in closed
                       if is_stop_exit(t.exit_reason) and (t.close_profit or 0) < 0), key=lambda x: x[0])
        if not hits:
            return None
        last = hits[-1][0]
        if now >= last + timedelta(minutes=fw["stop_guard_duration_min"]):
            return None
        window = [r for c, r in hits if c >= last - timedelta(minutes=fw["stop_guard_lookback_min"])]
        if len(window) >= fw["stop_guard_trades"] and any(r.startswith(FW_STOP_EXIT_PREFIXES) for r in window):
            return f"{len(window)} 次止损类亏损离场（含框架离场 {sum(r.startswith(FW_STOP_EXIT_PREFIXES) for r in window)} 次）"
        return None

    @staticmethod
    def _partial_entry_open(t) -> bool:
        """有已部分成交、仍挂着的入场单：已成交部分在交易所上没有止损（freqtrade 在入场单挂着时不更新仓位）。"""
        side = getattr(t, "entry_side", "buy")
        return any(getattr(o, "ft_order_side", None) == side and getattr(o, "ft_is_open", False)
                   and float(getattr(o, "filled", 0) or 0) > 0 for o in (getattr(t, "orders", None) or []))

    def _order_stop(self, t) -> float | None:
        """下单时实际生效的止损（v2.8）：计划止损按下单价过护栏（floor 模式会被抬到下限）——与定仓用的是同一个值。
        v2.7 挂单风险用的是计划里的原始止损，floor 模式下比定仓用的止损近，在险风险少算（外部审查 v2.7 P1-1）。"""
        px = getattr(t, "open_rate_requested", None) or getattr(t, "open_rate", None)
        return self._plan_stop(getattr(t, "enter_tag", None), float(px), bool(getattr(t, "is_short", False))) if px else None

    def _open_risk(self, open_trades) -> float | None:
        """已占用的止损风险（v2.7 修正）：
        - 入场已走完：绑定的止损 × 当前持仓数量 trade.amount；
        - 入场还在进行（未成交或部分成交、单子仍挂着）：止损（已绑定的，否则用下单时生效的止损 _order_stop）× 下单数量 amount_requested，
          价格用下单价 open_rate_requested。freqtrade 新建交易时 amount = 0，挂单期间不会更新它；
          v2.6 乘的是 trade.amount，挂单风险实际按 0 计算（外部审查 v2.6 P1-1）。
        任何一笔既没有绑定止损、也读不出计划（或已判为无效、正在离场）时返回 None：信息缺失时不再新增风险。"""
        total = 0.0
        for t in open_trades:
            in_flight = self._entry_in_flight(t)
            sp = t.get_custom_data("stop_px")
            if sp is None and not in_flight:
                sp = self._bind_stop(t)                     # 已成交但还没绑定（例如刚重启）：现在绑定
                if sp is None:
                    return None
            if sp is None:                                  # 入场还在进行：按下单时生效的止损（与定仓一致）
                if t.get_custom_data("fw_invalid"):
                    return None
                sp = self._order_stop(t)
                if sp is None:
                    return None
            if in_flight:
                qty = max(float(getattr(t, "amount_requested", 0) or 0), float(t.amount or 0))
                px = float(getattr(t, "open_rate_requested", None) or t.open_rate)
            else:
                qty, px = float(t.amount), float(t.open_rate)
            if qty <= 0:
                return None                                 # 读不出数量：不能证明风险为 0
            total += max(0.0, stop_distance(px, float(sp), bool(getattr(t, "is_short", False))) * px * qty)
        return total

    def check_entry_timeout(self, pair, trade, order, current_time, **kwargs) -> bool:
        """入场单一旦部分成交，就请求撤掉剩余部分（v2.7，外部审查 v2.6 P0）。
        freqtrade 在入场单仍挂着时不更新 trade.amount，has_open_position = False，交易所上不会挂任何止损，
        直到整单成交或超时撤单。撤掉剩余后，已成交部分成为正式仓位，下一轮循环（约 5 秒）绑定止损并挂到交易所。
        返回 True = 按超时撤单（已成交部分保留）。

        注意（v2.9，外部审查 v2.8 P1-1）：订单超过 unfilledtimeout（入场 3 分钟）后，freqtrade 直接按超时处理、
        不再调用本回调，所以撤单失败的监测与告警不能放在这里——在 bot_loop_start 里做（每轮都调用）。"""
        try:
            filled = float(getattr(order, "filled", 0) or 0)
            if filled > 0 and getattr(order, "status", "open") == "open":
                logger.warning("%s 入场单部分成交 %s：撤掉剩余部分，已成交部分立即挂止损", pair, filled)
                return True
        except Exception:
            logger.exception("检查入场单状态出错：%s", pair)
        return False

    def bot_loop_start(self, current_time: datetime, **kwargs) -> None:
        """每轮循环开始时调用（不受订单超时分支影响）。子类覆盖时必须调用 super().bot_loop_start(current_time, **kwargs)。"""
        if self._runmode() in RESEARCH_RUNMODES:
            return
        heartbeat = os.environ.get("S03_HEALTH_HEARTBEAT")
        if heartbeat:
            try:
                tmp = heartbeat + ".tmp"
                with open(tmp, "w", encoding="utf-8") as f:
                    f.write(current_time.isoformat())
                os.replace(tmp, heartbeat)
            except OSError:
                logger.exception("故障监控心跳写入失败")
        try:
            self._watch_partial_entries(current_time, Trade.get_trades_proxy(is_open=True))
        except Exception:
            logger.exception("部分成交监测出错")

    def _watch_partial_entries(self, current_time: datetime, open_trades) -> list:
        """部分成交、撤单没完成的入场单（v2.9）：首次发现时间存进交易的 custom data（数据库，重启后不丢）；
        超过 partial_fill_alert_sec 仍未解决，记一次 ERROR 并标记 entry_stuck_since。
        这期间已成交部分在交易所上没有止损，freqtrade 也不能对它下离场单；新开仓由 _confirm_entry 拒绝。
        监控进程从 /status 读同样的状态，发 critical 告警（monitor 的 entry_partial_stuck 规则）。返回本轮判为卡住的交易。"""
        now = current_time if current_time.tzinfo else current_time.replace(tzinfo=timezone.utc)
        stuck = []
        for t in open_trades:
            since_raw = t.get_custom_data("partial_since")
            if not self._partial_entry_open(t):
                if since_raw and not t.get_custom_data("partial_resolved_at"):
                    t.set_custom_data("partial_resolved_at", now.isoformat())
                    logger.info("%s 部分成交的入场单已结束（成交或撤单完成）", t.pair)
                continue
            if not since_raw or t.get_custom_data("partial_resolved_at"):
                since = now
                t.set_custom_data("partial_since", now.isoformat())
                t.set_custom_data("partial_resolved_at", "")
            else:
                since = datetime.fromisoformat(str(since_raw))
            age = (now - since).total_seconds()
            if age >= self.fw["partial_fill_alert_sec"]:
                stuck.append(t)
                if not t.get_custom_data("entry_stuck_since"):
                    t.set_custom_data("entry_stuck_since", since.isoformat())
                    logger.error("%s 入场单部分成交 %d 秒后剩余部分仍未撤掉：已成交部分在交易所上没有止损。"
                                 "新开仓已暂停；请在交易所核对并手动处理（撤单或补挂止损）", t.pair, int(age))
        return stuck

    def informative_pairs(self):
        """相关性检查需要白名单全部交易对的日线：在这里固定订阅（实盘 dp 只返回订阅过的数据）。
        子类覆盖 informative_pairs 时要把 super().informative_pairs() 加进去。"""
        try:
            pairs = self.dp.current_whitelist()
        except Exception:
            return []
        return [(p, "1d") for p in pairs]

    def _corr_ok(self, pair: str, others, is_short: bool = False) -> bool:
        """与已持仓或挂单是不是同一笔风险（30 日日收益相关系数）：同方向时相关系数 > corr_threshold 拒绝；
        反方向时相关系数 < −corr_threshold 拒绝（例如做空 A、做多与 A 强负相关的 B，等于同向下注；v2.13）。
        反方向且强正相关（对冲）不拒绝，但总在险风险仍按两笔相加计算（偏保守）。
        日线缺失、不足 31 根或算不出相关系数时也拒绝（v2.5 及以前会直接跳过检查）。"""
        closes = {}
        for p in [pair] + [t.pair for t in others]:
            df = self.dp.get_pair_dataframe(p, "1d")
            if df is None or len(df) <= 31:
                logger.info("相关性检查缺少 %s 的日线，拒绝入场：%s", p, pair)
                return False
            closes[p] = df.set_index("date")["close"].iloc[-31:]
        rets = pd.DataFrame(closes).pct_change()
        for t in others:
            c = rets[pair].corr(rets[t.pair])
            same = bool(getattr(t, "is_short", False)) == bool(is_short)
            if c != c or (c if same else -c) > self.fw["corr_threshold"]:
                return False
        return True

    # ---------------------------------------------------------- 成交后：按计划绑定止损（成交、部分成交、重启后都走这里）
    def _bind_stop(self, trade) -> float | None:
        """第一次看到有成交的仓位时，把 enter_tag 里的计划止损绑定到交易上并校验：
        - 止损必须在成交价的正确一侧（多单低于、空单高于），距离不超过 stop_max_pct；成交价更优导致距离不足下限时放宽到下限；
        - 实际止损风险不超过 权益 × risk_per_trade（5% 容差，覆盖手续费与取整）；
        不满足（或缺少计划）时记 fw_invalid，custom_exit 立即市价离场。返回止损价或 None。"""
        sp = trade.get_custom_data("stop_px")
        if sp is not None:
            return float(sp)
        if trade.get_custom_data("fw_invalid") or not getattr(trade, "nr_of_successful_entries", 1) or not trade.amount:
            return None                                     # 还没有已完成的入场成交：交易所上也还没有仓位
        fw, fill = self.fw, float(trade.open_rate)
        short = bool(getattr(trade, "is_short", False))
        sgn = 1 if short else -1                             # 止损相对成交价的方向：多单在下方（−），空单在上方（+）
        plan, reason, stop = decode_plan(trade.enter_tag), "", None
        if plan is None:
            reason = "no_plan"
        else:
            stop = self._order_stop(trade) or plan["stop"]    # 下单时生效的止损（floor 模式已抬到下限），与定仓一致
            dist = stop_distance(fill, stop, short) * 100 if fill > 0 else -1
            if dist <= 0:
                reason = "stop_not_above_fill" if short else "stop_not_below_fill"
            elif dist > fw["stop_max_pct"] + 1e-9:
                reason = "stop_too_far"
            else:
                if dist < fw["stop_min_pct"] - 1e-6:          # 成交价更优，按成交价算的距离跌破下限
                    policy = fw.get("better_fill_policy", "widen")
                    if policy == "exit":
                        reason = "stop_too_close_after_fill"
                    elif policy == "keep":
                        trade.set_custom_data("stop_kept_below_min", True)
                    else:
                        stop = fill * (1 + sgn * (fw["stop_min_pct"] + 0.02) / 100)   # 多留 0.02 个百分点：按价格最小变动单位取整后仍不低于下限
                        trade.set_custom_data("stop_widened", True)
                elif dist < fw["stop_min_pct"] + 0.02:        # 正好在下限附近（例如 floor 模式）：只为取整留余量，与成交价策略无关
                    stop = fill * (1 + sgn * (fw["stop_min_pct"] + 0.02) / 100)
                equity = self.wallets.get_total_stake_amount() if getattr(self, "wallets", None) else None
                if not reason and equity and trade.amount * abs(fill - stop) > equity * fw["risk_per_trade"] * 1.05:
                    reason = "risk_over_budget"
        if reason:
            trade.set_custom_data("fw_invalid", reason)
            logger.error("交易 %s 的止损无法绑定（%s）：将立即离场", trade.pair, reason)
            self._log_risk(trade, None, reason)
            return None
        trade.set_custom_data("stop_px", float(stop))
        trade.set_custom_data("plan_stop", float(plan["stop"]))
        trade.set_custom_data("order_stop", float(self._order_stop(trade) or plan["stop"]))
        trade.set_custom_data("init_stake", float(trade.stake_amount))
        trade.set_custom_data("init_amount", float(trade.amount))
        trade.set_custom_data("fw_init_risk", float(trade.amount) * abs(fill - float(stop)))   # 复盘 R 的分母（v2.10）
        self._log_risk(trade, float(stop), "")
        return float(stop)

    def _log_risk(self, trade, stop: float | None, invalid: str) -> None:
        """回测 / hyperopt 时把每笔的初始风险写进旁路文件（v2.11，外部审查 v2.10 P1-2）。freqtrade 的回测导出和 REST 接口
        都不带 custom data，研究端以前只能事后推算（用默认的止损上下限）。路径由研究脚本按每次运行设置（S03_RISK_LOG）。
        止损无效、立即离场的交易：初始风险按下单时生效的止损 × 成交量（这是下单时承担的风险预算）。"""
        path = os.environ.get("S03_RISK_LOG", "")
        if not path or self._runmode() not in RESEARCH_RUNMODES:
            return
        try:
            fw, amt, fill = self.fw, float(trade.amount or 0), float(trade.open_rate)
            px = float(getattr(trade, "open_rate_requested", None) or fill)
            order_stop = self._order_stop(trade)
            short = bool(getattr(trade, "is_short", False))
            if stop is not None:
                risk = amt * abs(fill - stop)
            elif order_stop is not None and stop_distance(px, order_stop, short) > 0:
                risk = amt * abs(px - order_stop)
            else:
                risk = None
            rec = {"pair": trade.pair, "open_ts": int(trade.open_date_utc.timestamp()), "is_short": short, "amount": amt, "open_rate": fill,
                   "order_price": px, "order_stop": order_stop, "stop": stop, "init_risk": risk, "invalid": invalid or None,
                   "widened": bool(trade.get_custom_data("stop_widened")), "kept_below_min": bool(trade.get_custom_data("stop_kept_below_min")),
                   **{k: fw[k] for k in ("stop_min_pct", "stop_max_pct", "stop_min_mode", "better_fill_policy")}}
            with open(path, "a", encoding="utf-8") as fh:
                fh.write(json.dumps(rec, ensure_ascii=False, default=str) + "\n")
        except Exception:                                 # noqa: BLE001  记录失败只影响研究（缺记录 → R 未知 → 证据不足）
            logger.exception("写初始风险记录失败：%s", trade.pair)

    def _log_execution_fill(self, pair, trade, order, current_time) -> None:
        """Record per-order dry-run/live fill observations only when S03_EXECUTION_LOG is explicitly set.

        Trade fee fields are cumulative snapshots, not per-fill increments; order funding_fee and
        ft_fee_base belong to this order. This is observational and cannot affect trade handling.
        """
        path = os.environ.get("S03_EXECUTION_LOG", "")
        if not path:
            return
        try:
            is_short = bool(getattr(trade, "is_short", False))
            is_entry = getattr(order, "ft_order_side", None) == getattr(trade, "entry_side", None)
            reference = getattr(order, "safe_placement_price", None)
            if reference is None:
                reference = getattr(order, "price", None) or getattr(order, "stop_price", None) or getattr(order, "ft_price", None)
            fill = getattr(order, "safe_price", None)
            if fill is None:
                fill = getattr(order, "average", None) or getattr(order, "price", None)
            reference = float(reference) if reference else None
            fill = float(fill) if fill else None
            adverse_pct = None
            if reference and fill and reference > 0:
                sign = (-1 if is_short else 1) if is_entry else (1 if is_short else -1)
                adverse_pct = sign * (fill - reference) / reference * 100
            plan = decode_plan(getattr(trade, "enter_tag", None)) or {}
            rec = {
                "time": current_time.isoformat() if hasattr(current_time, "isoformat") else str(current_time),
                "trade_id": getattr(trade, "id", None), "pair": pair,
                "is_short": is_short, "is_entry": is_entry,
                "order_id": getattr(order, "order_id", None),
                "order_side": getattr(order, "ft_order_side", None),
                "order_type": getattr(order, "order_type", None),
                "order_tag": getattr(order, "ft_order_tag", None),
                "status": getattr(order, "status", None),
                "requested_price": reference, "fill_price": fill,
                "filled_amount": getattr(order, "safe_filled", getattr(order, "filled", None)),
                "filled_cost": getattr(order, "safe_cost", getattr(order, "cost", None)),
                "adverse_slippage_pct": adverse_pct,
                "stop_trigger_price": getattr(order, "stop_price", None),
                "plan_stop": plan.get("stop"), "bound_stop": trade.get_custom_data("stop_px"),
                "order_fee_base": getattr(order, "ft_fee_base", None),
                "order_funding_fee": getattr(order, "funding_fee", None),
                "trade_fee_open_cost_snapshot": getattr(trade, "fee_open_cost", None),
                "trade_fee_close_cost_snapshot": getattr(trade, "fee_close_cost", None),
                "trade_fee_open_currency": getattr(trade, "fee_open_currency", None),
                "trade_fee_close_currency": getattr(trade, "fee_close_currency", None),
            }
            with open(path, "a", encoding="utf-8") as fh:
                fh.write(json.dumps(rec, ensure_ascii=False, default=str) + "\n")
        except Exception:  # noqa: BLE001 - observational logging must never affect order handling
            logger.exception("写成交观测日志失败：%s", pair)

    def order_filled(self, pair, trade, order, current_time, **kwargs) -> None:
        version = getattr(self, "_runtime_fingerprint", None)
        if version and order.ft_order_side == trade.entry_side and not trade.get_custom_data("runtime_entry_version"):
            trade.set_custom_data("runtime_entry_version", version)
        if version and order.ft_order_side != trade.entry_side and not trade.get_custom_data("runtime_exit_version"):
            trade.set_custom_data("runtime_exit_version", version)
        self._log_execution_fill(pair, trade, order, current_time)
        if order.ft_order_side == trade.entry_side:
            self._bind_stop(trade)

    def custom_stoploss(self, pair, trade, current_time, current_rate, current_profit, after_fill,
                        **kwargs) -> float | None:
        sp = self._bind_stop(trade)
        if sp is None:
            return None                                   # 无效仓位由 custom_exit 立即离场
        short = bool(getattr(trade, "is_short", False))
        if (current_rate >= sp) if short else (current_rate <= sp):
            # 价格已经穿过止损：stoploss_from_absolute 会返回 0，freqtrade 把 0 当成无效值丢掉，引擎止损停在兜底价
            # （10 倍杠杆约 9.9%）。这里不返回 0，由 custom_exit 立即市价离场（v2.9，外部审查 v2.8 P0）。
            return None
        return stoploss_from_absolute(sp, current_rate, is_short=short, leverage=trade.leverage)

    def _stop_adopted(self, trade, sp: float) -> bool:
        """引擎（和交易所端止损）是否已经采用框架止损：多单 trade.stop_loss 不低于 sp、空单不高于 sp（允许按价格精度取整的误差）。
        兜底止损多单在下方很远（−99% ÷ 杠杆）、空单在上方很远，都不算采用。"""
        cur = getattr(trade, "stop_loss", None)
        if cur is None:
            return False
        tol = self.fw["stop_adopted_tol"]
        if getattr(trade, "is_short", False):
            return float(cur) <= sp * (1 + tol)
        return float(cur) >= sp * (1 - tol)

    def _stop_crossed(self, trade, sp: float | None, rate: float) -> bool:
        """价格已经到达或穿过框架止损，而引擎还没采用这个止损（首次绑定前价格已跌破、重启恢复、成交确认延迟）。
        引擎已采用时交给引擎 / 交易所端止损处理，避免重复离场。"""
        if sp is None or rate is None:
            return False
        crossed = float(rate) >= sp if getattr(trade, "is_short", False) else float(rate) <= sp
        return crossed and not self._stop_adopted(trade, sp)

    # ---------------------------------------------------------- 分批与离场
    TP_MAX_ATTEMPTS = 3

    def adjust_trade_position(self, trade, current_time, current_rate, current_profit, min_stake, max_stake,
                              current_entry_rate, current_exit_rate, current_entry_profit, current_exit_profit,
                              **kwargs):
        """分批止盈：是否完成按实际成交量判断（初始数量 − 当前数量），不在下单前标记。
        有未完成的订单时不再下新单；同一档下单 TP_MAX_ATTEMPTS 次仍没成交（拒单、低于最小名义等）就跳过并告警。"""
        sp = self._bind_stop(trade)
        legs = self.take_profit_legs(trade)
        short = bool(getattr(trade, "is_short", False))
        if sp is None or stop_distance(trade.open_rate, sp, short) <= 0 or not legs or getattr(trade, "has_open_orders", False):
            return None
        init_amount = float(trade.get_custom_data("init_amount") or trade.amount)
        exited = 1.0 - float(trade.amount) / init_amount if init_amount > 0 else 0.0
        r_px = abs(trade.open_rate - sp)
        attempts = dict(trade.get_custom_data("tp_attempts") or {})
        skipped = list(trade.get_custom_data("tp_skipped") or [])
        done, cum = [], 0.0
        for r_mult, frac, tag in sorted(legs, key=lambda x: x[0]):
            cum += frac
            if exited >= cum - max(1e-6, 0.02 * frac):     # 允许 2% 的取整误差（交易所按合约最小单位向下取整）
                done.append(tag)
                continue
            if tag in skipped:
                continue
            target = trade.open_rate - r_mult * r_px if short else trade.open_rate + r_mult * r_px
            if (current_rate > target) if short else (current_rate < target):
                break
            if attempts.get(tag, 0) >= self.TP_MAX_ATTEMPTS:
                logger.warning("分批止盈 %s 已下单 %d 次仍未成交，跳过：%s", tag, attempts[tag], trade.pair)
                trade.set_custom_data("tp_skipped", skipped + [tag])
                continue
            target_left = init_amount * (1.0 - min(cum, 1.0))
            amount_out = float(trade.amount) - target_left
            if amount_out <= 0:
                continue
            attempts[tag] = attempts.get(tag, 0) + 1
            trade.set_custom_data("tp_attempts", attempts)
            trade.set_custom_data("tp_done", done)
            return -float(trade.stake_amount) * amount_out / float(trade.amount), tag
        trade.set_custom_data("tp_done", done)
        return None

    def custom_exit(self, pair, trade, current_time, current_rate, current_profit, **kwargs):
        sp = self._bind_stop(trade)
        if sp is None and trade.get_custom_data("fw_invalid"):
            return f"fw_invalid_stop:{trade.get_custom_data('fw_invalid')}"
        if self._stop_crossed(trade, sp, current_rate):
            if not trade.get_custom_data("stop_crossed_at"):
                trade.set_custom_data("stop_crossed_at", current_time.isoformat())
                logger.error("%s 价格 %s 已穿过框架止损 %s，引擎止损仍为 %s：立即市价离场（离场失败时每轮重试）",
                             pair, current_rate, sp, getattr(trade, "stop_loss", None))
            return "fw_stop_crossed"
        if current_time - trade.open_date_utc >= timedelta(days=self.fw["max_hold_days"]):
            return "max_hold"
        df, _ = self.dp.get_analyzed_dataframe(pair, self.timeframe)
        last = None if df is None or df.empty else df.iloc[-1]
        return self.strategy_exit(pair, trade, current_time, current_rate, last)
```

### Hyperliquid 框架源码

来源：`/home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet/user_data/strategies/framework_base.py`

```python
"""freq-trader 框架基类：把“风控与执行”固定下来，策略只写信号。

继承 FrameworkStrategy 的策略只需要：
  1. 设置 timeframe、startup_candle_count；
  2. populate_indicators()：计算你要的指标（可用 @informative 引入其他周期）；
  3. populate_entry_trend()：在入场信号行设置 enter_long = 1（做多）或 enter_short = 1（做空），并写入列 fw_stop（绝对止损价：
     多单在入场价下方，空单在入场价上方）；可选写入 fw_entry_cap（最差可接受的入场价：多单是限价上限，例如“突破价 × 1.001”；
     空单是限价下限，例如“跌破价 × 0.999”），不写则按信号价成交；
  4. 可选：take_profit_legs()（分批止盈）、strategy_exit()（自定义离场）、populate_exit_trend()（离场信号）。

框架负责（策略只要不覆盖下面这些回调，就不能绕过）：
  - 入场计划随订单保存：信号行的 fw_stop / fw_entry_cap / 信号时间写进 enter_tag，存进数据库；
    定仓、杠杆、入场检查、成交后的止损都只读这一份计划，重启后也一样（v2.6）；
  - 止损护栏：按下单价检查，距离必须在 stop_min_pct–stop_max_pct；太近时按 stop_min_mode 放弃或改为下限；
    成交价比下单价更优、距离跌破下限时，止损放宽到下限（风险仍不超过下单时的预算）；
    止损不在成交价的正确一侧（多单不低于、空单不高于成交价）、超出上限、缺少计划或实际风险超预算：立即市价离场（fw_invalid_stop）；
  - 方向（v2.13）：多单与空单都支持；配置里的 fw_trade_direction（both / long / short）与 fw_pair_directions（按交易对覆盖）
    决定允许哪个方向，不允许的信号在生成时就被清掉、下单前再查一次；
  - 仓位：单笔风险 = 权益 × risk_per_trade（含往返成本与资金费预留）；名义价值 ≤ 1 倍权益；
  - 杠杆：强平距离 ≥ liq_to_stop_multiple × 止损距离，且 ≤ max_position_leverage 与交易所上限；
  - 入场前检查：事件窗口、事件日历有效性（来源状态、时间格式、新鲜度、覆盖区间）、新闻守卫、
    总在险风险 ≤ max_open_risk、与已持仓相关性 ≤ corr_threshold。检查本身出错一律拒绝入场；
  - 交易所端止损（按绝对价格）、最长持有天数、Protections（连亏暂停、日/周故障保护、冷却）。
已知限制见 docs/REFERENCE.md 的“已知问题”。
所有数值是示例值，不代表适合任何策略；在子类里用 framework_params 覆盖。需要 freqtrade 2026.10。
"""
from __future__ import annotations

import json
import logging
import math
import os
import time
from datetime import datetime, timedelta, timezone

import pandas as pd
from pandas import DataFrame

from freqtrade.persistence import Trade
from freqtrade.strategy import IStrategy, stoploss_from_absolute

logger = logging.getLogger(__name__)


class _FreqtradeEntryDeniedFilter(logging.Filter):
    """Suppress Freqtrade's repeated generic deny line; this framework logs a throttled reason per pair."""

    def filter(self, record: logging.LogRecord) -> bool:
        return not (record.name == "freqtrade.freqtradebot" and
                    record.getMessage().startswith("User denied entry for "))

# ============================================================== 框架参数（示例值）
FW_DEFAULTS = {
    "risk_per_trade": 0.005,
    "max_open_risk": 0.015,
    "corr_threshold": 0.8,
    "max_position_leverage": 30,
    "liq_to_stop_multiple": 3.0,
    "round_trip_cost": 2 * (0.0005 + 0.0003),       # 每边约 0.05% 手续费 + 0.03% 滑点（以你账户实际费率为准）
    "funding_est": 0.0001 * 3 * 10,                 # 每 8 小时 0.01% × 10 天
    "funding_cap_frac_of_stop": 0.2,                # 资金费预留不超过止损距离的 20%
    # Hyperliquid testnet 基础档：维护保证金率约为 1/(2×最高杠杆)；仅供隔离模拟，精确强平需交易所公式。
    "maint_margin_est": {"BTC": 0.0125, "ETH": 0.02, "SOL": 0.05, "GMT": 0.25, "SCAM-CHF": 0.5, "_default": 1/6},
    "stop_min_pct": 0.8,
    "stop_max_pct": 3.0,
    "stop_min_mode": "skip",                        # skip / floor；研究方案 stop_floor 通过 S03_RESEARCH_OVERRIDES 切换（只在回测里）
    "max_hold_days": 30,
    "event_times_utc": [],
    "event_before_min": 120,
    "event_after_min": 60,
    "event_file": os.environ.get("S03_EVENTS_FILE", ""),
    "event_file_max_age_days": 3.0,
    "event_file_max_age_min": 30.0,
    "event_file_required": os.environ.get("S03_EVENTS_REQUIRED", "1") == "1",   # 回测时设为 0
    # 新闻事件守卫：验证所选来源健康，并按币种 / Binance 暂停新开仓；回测不应用。
    "news_file": os.environ.get("S03_NEWS_FILE", ""),
    "news_venue": "hyperliquid",                        # 交易所级事件（该交易所被盗、暂停提现等）会封禁全部交易对
    "news_max_age_min": 30.0,
    # 研究用压力方案 delay1：入场信号推迟 N 根 K 线（只在回测 / hyperopt 里生效，实盘与 dry-run 忽略）
    "research_entry_delay_bars": 0,
    # 成交价比下单价更优、按成交价算的止损距离低于下限时怎么办（v2.7，由你决定；研究方案 fill_exit / fill_keep 可对比）：
    #   widen：止损放宽到下限 + 0.02 个百分点（风险仍在预算内，但止损不在原结构位）——v2.6 的行为，默认
    #   exit ：立即离场（最贴近“结构太近就不做”，代价是一笔往返成本）
    #   keep ：保留原结构止损（违反距离下限）
    "better_fill_policy": "widen",
    # 入场单部分成交、撤剩余部分没有完成（freqtrade 拒绝撤单或撤单后仍是挂单）超过这么多秒：记错误日志（示例值）。
    # 只要还有部分成交的入场单挂着，框架就拒绝一切新开仓（不论是否超时）。监控进程另有 critical 告警（entry_partial_stuck）。
    "partial_fill_alert_sec": 60,
    # 引擎采用的止损与框架止损相差多少（相对比例）以内算“已采用”：覆盖交易所按价格精度取整（示例值）
    "stop_adopted_tol": 0.0005,
    # 框架止损保护（v2.10）：freqtrade 的 StoplossGuard 只统计 stop_loss / stoploss_on_exchange / trailing_stop_loss / liquidation，
    # 不统计框架的 fw_stop_crossed、fw_invalid_stop:*（都以 custom_exit 离场）。这里用同样的参数把两类合并计数（与 protections 一致）。
    "stop_guard_trades": 6,
    "stop_guard_lookback_min": 7 * 1440,
    "stop_guard_duration_min": 1440,
}

# 研究方案可以覆盖的参数（v2.8）：由研究脚本通过环境变量 S03_RESEARCH_OVERRIDES（JSON）传入，
# 优先级高于策略的 framework_params，且只在回测 / hyperopt 里生效（实盘与 dry-run 一律忽略）。
# v2.7 用 S03_STOP_MIN_MODE 等环境变量改 FW_DEFAULTS，策略的 framework_params 会把它覆盖掉，方案实际没跑（外部审查 v2.7 P2）。
RESEARCH_KEYS = ("stop_min_mode", "research_entry_delay_bars", "better_fill_policy")
# 压力方案（v2.9，外部审查 v2.8 P2-2）：框架要求的最低集合，策略不能去掉；默认集合里其余的方案，去掉要在
# research_stress_waivers 里写明理由（例如纯市价入场的策略去掉 delay1），理由写进清单和判定报告。
MIN_RESEARCH_STRESS = ("cost2x", "stopslip")
DEFAULT_RESEARCH_STRESS = ("cost2x", "delay1", "stopslip")
RESEARCH_RUNMODES = ("backtest", "hyperopt")
# 止损类离场原因：freqtrade 自带的 + 框架的（v2.10）。研究的 stopslip 压力与框架止损保护都按这一份分类。
ENGINE_STOP_EXITS = ("stop_loss", "stoploss_on_exchange", "trailing_stop_loss", "liquidation")
FW_STOP_EXIT_PREFIXES = ("fw_stop_crossed", "fw_invalid_stop")


def is_stop_exit(reason) -> bool:
    r = str(reason or "")
    return r in ENGINE_STOP_EXITS or r.startswith(FW_STOP_EXIT_PREFIXES)


DIRECTIONS = ("both", "long", "short")


def direction_allows(direction: str, is_short: bool) -> bool:
    """方向设置是否允许这个方向。设置值无效时报错（调用方按“拒绝入场”处理）。"""
    if direction not in DIRECTIONS:
        raise ValueError(f"fw_trade_direction 必须是 {DIRECTIONS} 之一，收到 {direction!r}")
    return direction == "both" or (direction == "short") == bool(is_short)


# ============================================================== 纯函数（便于测试）
def stop_distance(entry: float, stop: float, is_short: bool = False) -> float:
    """止损距离（相对入场价的比例，止损在正确一侧时为正）：多单 (入场 − 止损) / 入场，空单 (止损 − 入场) / 入场。"""
    return ((stop - entry) if is_short else (entry - stop)) / entry


def guarded_stop(entry: float, stop: float | None, fw: dict, is_short: bool = False) -> float | None:
    """框架止损护栏：返回合规的止损价，或 None（放弃入场）。多单止损必须在入场价下方，空单在上方（v2.13）。"""
    if stop is None or stop != stop or entry <= 0:
        return None
    dist = stop_distance(entry, stop, is_short) * 100
    if dist <= 0:
        return None
    if dist < fw["stop_min_pct"]:
        if fw["stop_min_mode"] != "floor":
            return None
        stop = entry * (1 + fw["stop_min_pct"] / 100) if is_short else entry * (1 - fw["stop_min_pct"] / 100)
        dist = fw["stop_min_pct"]
    if dist > fw["stop_max_pct"]:
        return None
    return stop


def stake_for(equity: float, stop_dist: float, leverage: float, fw: dict = FW_DEFAULTS) -> float:
    """保证金 = 名义价值 / 杠杆；名义价值 = 权益 × 单笔风险 / (止损距离 + 往返成本 + 资金费预留)，且 ≤ 1 倍权益。"""
    funding = min(fw["funding_est"], fw["funding_cap_frac_of_stop"] * stop_dist)
    notional = equity * fw["risk_per_trade"] / (stop_dist + fw["round_trip_cost"] + funding)
    notional = min(notional, equity)
    return notional / max(leverage, 1.0)


def isolated_leverage(stop_dist: float, max_lev: float, mm: float, fw: dict = FW_DEFAULTS) -> int:
    """逐仓杠杆 = min(上限, 交易所上限, floor(1 / (k × 止损距离 × (1 − mm) + mm)))，k = liq_to_stop_multiple。
    多空用同一个近似（强平距离约为 1/杠杆 − 维持保证金率；空单的强平价在上方，距离同样近似，模型推断）。"""
    raw = 1.0 / (fw["liq_to_stop_multiple"] * stop_dist * (1 - mm) + mm)
    return int(max(1, min(fw["max_position_leverage"], max_lev, math.floor(raw))))


PLAN_PREFIX = "fw|"


def encode_plan(stop, cap, ts, user: str = "") -> str:
    """入场计划 → enter_tag（freqtrade 把它存进订单与交易，最长 255 字符）。"""
    sv = f"{float(stop):.10g}" if stop is not None and stop == stop else "nan"
    cv = f"{float(cap):.10g}" if cap is not None and cap == cap else ""
    tag = f"{PLAN_PREFIX}s={sv}|c={cv}|t={int(pd.Timestamp(ts).timestamp())}"
    return (tag + f"|u={user}")[:255] if user else tag


def decode_plan(tag) -> dict | None:
    """enter_tag → {"stop", "cap", "t", "user"}；不是框架写的或止损无效时返回 None。"""
    if not isinstance(tag, str) or not tag.startswith(PLAN_PREFIX):
        return None
    parts = {}
    for p in tag[len(PLAN_PREFIX):].split("|", 3):
        k, _, v = p.partition("=")
        parts[k] = v
    try:
        stop = float(parts["s"])
        cap = float(parts["c"]) if parts.get("c") else None
        t = int(parts.get("t") or 0)
    except (KeyError, ValueError):
        return None
    if stop != stop or stop <= 0:
        return None
    return {"stop": stop, "cap": cap, "t": t, "user": parts.get("u", "")}


def _utc(s) -> pd.Timestamp:
    t = pd.Timestamp(s)
    return t.tz_localize("UTC") if t.tzinfo is None else t.tz_convert("UTC")


# ============================================================== 基类
class FrameworkStrategy(IStrategy):
    _entry_deny_logged: dict[tuple[str, str], float] = {}

    INTERFACE_VERSION = 3
    can_short = True                           # v2.13：多空都支持；实际允许哪个方向由配置 fw_trade_direction / fw_pair_directions 决定
    process_only_new_candles = True
    minimal_roi = {"0": 100}                   # 关掉默认 ROI 离场
    stoploss = -0.99                           # 仅作兜底；实际止损按 fw_stop 的绝对价格
    use_custom_stoploss = True
    trailing_stop = False
    position_adjustment_enable = True          # 分批止盈用部分平仓
    max_entry_position_adjustment = 0          # 不加仓
    use_exit_signal = True                     # 允许策略用 populate_exit_trend 离场

    is_template = False                        # 空白模板设为 True（框架自检会提示“未配置策略”）
    # 研究：上线判定必须通过的压力方案（随策略而定，v2.7）。可选：cost2x（手续费与滑点加重）、delay1（入场推迟一根 K 线）、
    # stopslip（止损离场再扣额外滑点，事后近似）。例如只用市价入场的策略可以去掉 delay1；止损很窄的策略应保留 stopslip。
    # 改动要写进策略规格（docs/STRATEGY_TEMPLATE.md），并在 research plan / portfolio 之前定好。
    research_stress: tuple = DEFAULT_RESEARCH_STRESS   # 不能去掉 MIN_RESEARCH_STRESS；去掉 delay1 要在下面写理由
    research_stress_waivers: dict = {}                 # 例如 {"delay1": "只用市价单入场，信号到下单没有排队等待"}
    research_stop_slip: float = 0.002          # stopslip 方案每次止损额外扣的滑点（名义价值的比例，示例值）
    framework_params: dict = {}                # 子类覆盖框架参数，例如 {"risk_per_trade": 0.003}

    @property
    def fw(self) -> dict:
        return {**FW_DEFAULTS, **(self.framework_params or {}), **self._research_overrides()}

    def _runmode(self) -> str:
        return getattr(getattr(getattr(self, "dp", None), "runmode", None), "value", "") or ""

    def _research_overrides(self) -> dict:
        """研究方案的参数覆盖（只在回测 / hyperopt 里生效）。JSON 无效或含未知参数时报错：研究不能悄悄跑错方案。"""
        raw = os.environ.get("S03_RESEARCH_OVERRIDES", "")
        if not raw or self._runmode() not in RESEARCH_RUNMODES:
            return {}
        ov = json.loads(raw)
        if not isinstance(ov, dict):
            raise ValueError("S03_RESEARCH_OVERRIDES 必须是 JSON 对象")
        unknown = set(ov) - set(RESEARCH_KEYS)
        if unknown:
            raise ValueError(f"S03_RESEARCH_OVERRIDES 含不允许的参数：{sorted(unknown)}")
        return ov

    def trade_direction(self, pair: str | None = None) -> str:
        """这个交易对允许的方向（v2.13）：配置 fw_pair_directions[pair] 优先，否则 fw_trade_direction，默认 both。
        在配置文件里设置（用户设定），不写在策略里：同一个策略可以按账户只做多、只做空或多空都做。"""
        cfg = getattr(self, "config", None) or {}
        per = cfg.get("fw_pair_directions") or {}
        d = per.get(pair) if pair and pair in per else cfg.get("fw_trade_direction", "both")
        direction_allows(d, False)                     # 校验取值（无效时报错）
        return d

    def side_allowed(self, pair: str, is_short: bool) -> bool:
        return direction_allows(self.trade_direction(pair), is_short)

    def bot_start(self, **kwargs) -> None:
        """启动时校验方向设置：取值无效直接报错（不让机器人带着无效设置运行）。子类覆盖时调用 super().bot_start()。"""
        cfg = getattr(self, "config", None) or {}
        self.trade_direction()
        for p in (cfg.get("fw_pair_directions") or {}):
            self.trade_direction(p)
        ft_logger = logging.getLogger("freqtrade.freqtradebot")
        if not any(isinstance(f, _FreqtradeEntryDeniedFilter) for f in ft_logger.filters):
            ft_logger.addFilter(_FreqtradeEntryDeniedFilter())
        logger.info("交易方向：默认 %s；按交易对覆盖：%s", self.trade_direction(), cfg.get("fw_pair_directions") or "无")
        if self._runmode() not in RESEARCH_RUNMODES:
            try:
                from runtime_audit import fingerprint, reconcile_stops
                self._runtime_fingerprint = fingerprint(self, __file__)
                reconcile_stops(self)
            except Exception:
                logger.exception("启动版本或交易所止损只读核对失败")

    @property
    def protections(self):
        fw = self.fw
        return [
            {"method": "StoplossGuard", "lookback_period": fw["stop_guard_lookback_min"], "trade_limit": fw["stop_guard_trades"],
             "stop_duration": fw["stop_guard_duration_min"], "only_per_pair": False},
            {"method": "MaxDrawdown", "calculation_mode": "equity", "lookback_period": 1440,
             "trade_limit": 1, "stop_duration": 1440, "max_allowed_drawdown": 0.02},
            {"method": "MaxDrawdown", "calculation_mode": "equity", "lookback_period": 7 * 1440,
             "trade_limit": 1, "stop_duration": 7 * 1440, "max_allowed_drawdown": 0.04},
            {"method": "CooldownPeriod", "stop_duration": 60},
        ]

    # ---------------------------------------------------------- 策略可覆盖的钩子
    def take_profit_legs(self, trade: Trade) -> list[tuple[float, float, str]]:
        """分批止盈：[(R 倍数, 占初始仓位比例, 标签)]，例如 [(2.0, 0.5, "tp_2R")]。默认不分批。"""
        return []

    def strategy_exit(self, pair: str, trade: Trade, current_time: datetime, current_rate: float,
                      last_row: pd.Series | None) -> str | None:
        """自定义离场（返回离场原因字符串）。last_row 为最新一行已分析数据。默认无。"""
        return None

    # ---------------------------------------------------------- 入场计划：随订单保存在 enter_tag
    def advise_entry(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        """freqtrade 生成入场信号后，把每个信号行的计划止损、限价上限和信号时间写进 enter_tag。
        之后的定仓、杠杆、入场检查、成交后的止损都只读这份计划，不再“重新找最近一次信号”
        （v2.5 之前的做法：挂单期间出现新信号、成交价更优或重启后，止损可能换成别的或丢失）。"""
        df = super().advise_entry(dataframe, metadata)
        if df is None or df.empty or not ({"enter_long", "enter_short"} & set(df.columns)):
            return df
        sides = [c for c in ("enter_long", "enter_short") if c in df.columns]
        delay = int(self.fw.get("research_entry_delay_bars") or 0)
        if delay > 0 and self._runmode() in RESEARCH_RUNMODES:
            cols = [c for c in (*sides, "fw_stop", "fw_entry_cap", "enter_tag") if c in df.columns]
            df[cols] = df[cols].shift(delay)
            for c in sides:
                df[c] = df[c].fillna(0)
        pair = (metadata or {}).get("pair")
        for c in sides:                                    # v2.13：配置不允许的方向，信号在这里清掉（回测与实盘一致）
            if not self.side_allowed(pair, c == "enter_short"):
                df[c] = 0
        m = pd.Series(False, index=df.index)
        for c in sides:
            m |= df[c] == 1
        if not m.any():
            return df
        nan = pd.Series(float("nan"), index=df.index)
        stop = (df["fw_stop"] if "fw_stop" in df else nan)[m]
        cap = (df["fw_entry_cap"] if "fw_entry_cap" in df else nan)[m]
        user = df["enter_tag"][m].fillna("").astype(str) if "enter_tag" in df else pd.Series("", index=df.index[m])
        df.loc[m, "enter_tag"] = [encode_plan(sv, cv, tv, "" if uv.startswith(PLAN_PREFIX) else uv)
                                  for sv, cv, tv, uv in zip(stop, cap, df["date"][m], user)]
        return df

    def _plan_stop(self, entry_tag, rate: float, is_short: bool = False) -> float | None:
        """按下单价检查计划止损：返回合规的止损价，或 None（不入场）。"""
        plan = decode_plan(entry_tag)
        if plan is None or not rate or rate <= 0:
            return None
        return guarded_stop(float(rate), plan["stop"], self.fw, is_short)

    def _mm(self, pair: str) -> float:
        m = self.fw["maint_margin_est"]
        return m.get(pair.split("/")[0], m["_default"])

    # ---------------------------------------------------------- 事件日历（有效性校验，出问题就拒绝入场）
    _events_cache: tuple = (None, None)

    def _load_calendar_file(self, f: str) -> dict:
        """解析并缓存事件文件（按修改时间）。返回 {"error", "times", "ok", "sources", "generated_at", "horizon_days"}。"""
        mt = os.path.getmtime(f)
        if FrameworkStrategy._events_cache[0] == (f, mt):
            return FrameworkStrategy._events_cache[1]
        info: dict = {"error": None, "times": []}
        try:
            data = json.load(open(f, encoding="utf-8"))
            if isinstance(data, dict) and "calendar" in data:
                data = data["calendar"]
            if not isinstance(data, dict):
                raise ValueError("事件文件不是对象")
            # 新闻守卫文件不提供预定时间事件。
            if "blocks" in data and "sources" in data:
                info["times"] = []
            elif isinstance(data.get("events"), list):
                info["times"] = [_utc(e["time_utc"]) for e in data["events"]]
            else:
                raise ValueError("缺少 events 或 blocks 列表")
            info["ok"] = data.get("ok")
            info["sources"] = data.get("sources") or {}
            info["generated_at"] = _utc(data["generated_at"]) if data.get("generated_at") else None
            info["horizon_days"] = data.get("horizon_days")
        except (OSError, ValueError, KeyError, TypeError) as e:          # pandas 的日期解析错误是 ValueError 子类
            info = {"error": f"事件文件无效：{type(e).__name__}", "times": []}
        FrameworkStrategy._events_cache = ((f, mt), info)
        return info

    def _calendar(self, now: datetime | None = None) -> tuple[bool, str, list]:
        """返回 (可以入场, 原因, 事件时间列表)。event_file_required=True 时，以下任一情况都拒绝入场：
        未配置或找不到事件文件、文件损坏、超过 30 分钟未更新、指定来源失败或缺失。
        回测（required=False）只用文件里的时间，不因文件问题拒绝。"""
        now_ts = _utc(now) if now is not None else pd.Timestamp.now(tz="UTC")
        times = [_utc(t) for t in self.fw["event_times_utc"]]
        f, req = self.fw["event_file"], self.fw["event_file_required"]
        if not f or not os.path.exists(f):
            return (not req), ("未配置事件文件" if not f else "事件文件不存在"), times
        info = self._load_calendar_file(f)
        times = times + info["times"]
        reason = info["error"] or ""
        if not reason and info.get("generated_at") is None:
            reason = "事件文件缺少生成时间"
        if not reason and now_ts - info["generated_at"] > timedelta(minutes=self.fw["event_file_max_age_min"]):
            reason = "新闻事件文件超过 30 分钟未更新"
        if not reason:
            srcs = info.get("sources") or {}
            required_sources = tuple(s.strip() for s in os.environ.get("S03_NEWS_SOURCES", "eqn").split(",") if s.strip())
            failed = [k for k in required_sources if not isinstance(srcs.get(k), dict) or srcs[k].get("ok") is not True]
            if info.get("ok") is not True or failed:
                reason = "事件来源未全部健康：" + (",".join(failed) or "ok≠true")
        hz, gen = info.get("horizon_days"), info.get("generated_at")
        if not reason and hz and gen is not None and now_ts > gen + timedelta(days=float(hz) - 1):
            reason = "事件覆盖区间不含现在"
        if reason and req:
            return False, reason, times
        return True, reason, times

    _events_warned: tuple = (None, None)

    def _in_event_window(self, now: datetime, times: list | None = None) -> bool:
        now_ts = _utc(now)
        for t in (self._calendar(now)[2] if times is None else times):
            if t - timedelta(minutes=self.fw["event_before_min"]) <= now_ts <= t + timedelta(minutes=self.fw["event_after_min"]):
                return True
        return False

    def _event_calendar_stale(self, now: datetime | None = None) -> bool:
        """兼容旧名：True = 日历不能用（会拒绝入场）。"""
        return not self._calendar(now)[0]

    # ---------------------------------------------------------- 入场价、杠杆、仓位（只读 enter_tag 里的计划）
    def custom_entry_price(self, pair, trade, current_time, proposed_rate, entry_tag, side, **kwargs) -> float:
        plan = decode_plan(entry_tag)
        cap = plan["cap"] if plan else None
        if not cap:
            return proposed_rate
        return max(proposed_rate, cap) if side == "short" else min(proposed_rate, cap)   # 空单：不低于下限

    def leverage(self, pair, current_time, current_rate, proposed_leverage, max_leverage, entry_tag, side,
                 **kwargs) -> float:
        try:
            short = side == "short"
            stop = self._plan_stop(entry_tag, current_rate, short)
            if stop is None:
                return 1.0
            return float(isolated_leverage(stop_distance(current_rate, stop, short), max_leverage, self._mm(pair), self.fw))
        except Exception:
            logger.exception("杠杆计算出错，按 1 倍处理：%s", pair)
            return 1.0

    def custom_stake_amount(self, pair, current_time, current_rate, proposed_stake, min_stake, max_stake,
                            leverage, entry_tag, side, **kwargs) -> float:
        """按下单价（限价：多单 ≤ fw_entry_cap，空单 ≥ fw_entry_cap）定仓。限价单的成交价不会比下单价差，所以实际止损风险不超过这里的预算。
        出错返回 0（不入场）：freqtrade 对这个回调出错时的默认值是 proposed_stake，不能依赖它。"""
        try:
            short = side == "short"
            stop = self._plan_stop(entry_tag, current_rate, short)
            if stop is None:
                return 0                                                   # 没有计划或止损不合规：不入场
            stake = stake_for(self.wallets.get_total_stake_amount(), stop_distance(current_rate, stop, short), leverage, self.fw)
            if min_stake and stake < min_stake:
                return 0
            return min(stake, max_stake)
        except Exception:
            logger.exception("定仓出错，不入场：%s", pair)
            return 0

    _news_cache: tuple = (None, None)
    _news_warned: str = ""

    def _news_block(self, pair: str, now: datetime) -> str | None:
        """返回封禁原因（如 "security:SOL"），没有封禁返回 None。与 fwresearch.blockbeats.load_blocks 同一口径。"""
        f = self.fw.get("news_file")
        if not f or not os.path.exists(f) or self._runmode() in RESEARCH_RUNMODES:
            return None
        mt = os.path.getmtime(f)
        if FrameworkStrategy._news_cache[0] != mt:
            try:
                data = json.load(open(f, encoding="utf-8"))
                if isinstance(data, dict) and "news_guard" in data:
                    data = data["news_guard"]
                FrameworkStrategy._news_cache = (mt, data)
            except (OSError, ValueError):
                FrameworkStrategy._news_cache = (mt, None)
        data = FrameworkStrategy._news_cache[1]
        now_utc = now if now.tzinfo else now.replace(tzinfo=timezone.utc)
        try:
            gen = datetime.fromisoformat(data["generated_at"])
        except (TypeError, KeyError, ValueError):
            gen = None
        if gen is None or now_utc - gen > timedelta(minutes=self.fw["news_max_age_min"]):
            state = "error" if gen is None else "stale"
            if FrameworkStrategy._news_warned != f"{state}:{mt}":
                logger.warning("新闻事件守卫文件%s，已忽略：%s", "无法读取" if gen is None else "过期", f)
                FrameworkStrategy._news_warned = f"{state}:{mt}"
            return None
        failed = sorted(k for k, v in (data.get("sources") or {}).items() if not v.get("ok"))
        if failed and FrameworkStrategy._news_warned != f"degraded:{mt}":
            logger.warning("新闻来源 %s 本轮采集失败，守卫只用剩下的来源：%s", ",".join(failed), f)
            FrameworkStrategy._news_warned = f"degraded:{mt}"
        coin = pair.split("/")[0].upper()
        for b in data.get("blocks", []):
            if b.get("target") in (coin, f"@{self.fw['news_venue']}") and datetime.fromisoformat(b["until_utc"]) > now_utc:
                return f"{b.get('category')}:{b.get('target')}"
        return None

    def confirm_trade_entry(self, pair, order_type, amount, rate, time_in_force, current_time, entry_tag, side,
                            **kwargs) -> bool:
        """下单前最后一道检查。任何异常都按“拒绝入场”处理：freqtrade 对这个回调出错时的默认返回值是 True（放行）。"""
        try:
            return self._confirm_entry(pair, amount, rate, current_time, entry_tag, side)
        except Exception:
            logger.exception("入场检查出错，按拒绝处理：%s", pair)
            return False

    @classmethod
    def _deny_entry(cls, pair: str, reason: str) -> bool:
        """拒绝入场并按交易对/原因最多每 5 分钟记录一次，避免循环信号刷屏。"""
        key = (pair, reason)
        now = time.monotonic()
        last = cls._entry_deny_logged.get(key, 0.0)
        if now - last >= 300:
            logger.info("拒绝新开仓：%s（原因：%s）", pair, reason)
            cls._entry_deny_logged[key] = now
        return False

    def _confirm_entry(self, pair, amount, rate, current_time, entry_tag, side="long") -> bool:
        if self.is_template:
            return self._deny_entry(pair, "模板策略禁止下单")
        short = side == "short"
        if not self.side_allowed(pair, short):
            return self._deny_entry(pair, f"配置不允许{'做空' if short else '做多'}")
        cal_ok, cal_reason, times = self._calendar(current_time)
        if not cal_ok:
            return self._deny_entry(pair, f"事件日历不可用：{cal_reason}")
        if self._in_event_window(current_time, times):
            return self._deny_entry(pair, "处于宏观事件窗口")
        nb = self._news_block(pair, current_time)
        if nb:
            return self._deny_entry(pair, f"新闻事件守卫：{nb}")
        stop = self._plan_stop(entry_tag, rate, short)
        if stop is None or not rate or stop_distance(rate, stop, short) <= 0:
            return self._deny_entry(pair, "缺少有效止损计划或止损方向错误")
        equity = self.wallets.get_total_stake_amount()
        new_risk = amount * abs(rate - stop)
        open_trades = Trade.get_trades_proxy(is_open=True)
        stuck = [t.pair for t in open_trades if self._partial_entry_open(t)]
        if stuck:
            return self._deny_entry(pair, f"存在未完成的部分入场单：{','.join(stuck)}")
        guard = self._stop_guard_reason(current_time)
        if guard:
            return self._deny_entry(pair, f"框架止损保护：{guard}")
        open_risk = self._open_risk(open_trades)
        if open_risk is None:
            return self._deny_entry(pair, "现有仓位或挂单缺少止损计划")
        if open_risk + new_risk > equity * self.fw["max_open_risk"] * 1.0001:
            return self._deny_entry(pair, "组合在险金额超过 max_open_risk")
        others = [t for t in open_trades if t.pair != pair]
        if others and not self._corr_ok(pair, others, short):
            return self._deny_entry(pair, "与现有持仓相关性超限或无法验证")
        return True

    @staticmethod
    def _entry_in_flight(t) -> bool:
        """入场单还没走完：没有任何已完成的入场成交，或者还有挂着的入场单（含已部分成交）。"""
        if not getattr(t, "nr_of_successful_entries", 0):
            return True
        side = getattr(t, "entry_side", "buy")
        return any(getattr(o, "ft_order_side", None) == side and getattr(o, "ft_is_open", False)
                   for o in (getattr(t, "orders", None) or []))

    def _stop_guard_reason(self, now: datetime) -> str | None:
        """与 StoplossGuard 同参数，但把框架的止损类离场（fw_stop_crossed、fw_invalid_stop:*）一起计数（v2.10，外部审查 v2.9 P1-2）。
        最近一笔止损类亏损离场之前的回看期内达到 trade_limit 笔、且距今不到 stop_duration：拒绝新开仓。
        只有计数里含框架离场原因时才由这里拒绝（纯 freqtrade 原因由 StoplossGuard 自己处理，结果相同）。"""
        fw = self.fw
        now = now if now.tzinfo else now.replace(tzinfo=timezone.utc)
        since = now - timedelta(minutes=fw["stop_guard_lookback_min"] + fw["stop_guard_duration_min"])
        closed = Trade.get_trades_proxy(is_open=False, close_date=since)
        hits = sorted(((t.close_date_utc, str(t.exit_reason)) for t in closed
                       if is_stop_exit(t.exit_reason) and (t.close_profit or 0) < 0), key=lambda x: x[0])
        if not hits:
            return None
        last = hits[-1][0]
        if now >= last + timedelta(minutes=fw["stop_guard_duration_min"]):
            return None
        window = [r for c, r in hits if c >= last - timedelta(minutes=fw["stop_guard_lookback_min"])]
        if len(window) >= fw["stop_guard_trades"] and any(r.startswith(FW_STOP_EXIT_PREFIXES) for r in window):
            return f"{len(window)} 次止损类亏损离场（含框架离场 {sum(r.startswith(FW_STOP_EXIT_PREFIXES) for r in window)} 次）"
        return None

    @staticmethod
    def _partial_entry_open(t) -> bool:
        """有已部分成交、仍挂着的入场单：已成交部分在交易所上没有止损（freqtrade 在入场单挂着时不更新仓位）。"""
        side = getattr(t, "entry_side", "buy")
        return any(getattr(o, "ft_order_side", None) == side and getattr(o, "ft_is_open", False)
                   and float(getattr(o, "filled", 0) or 0) > 0 for o in (getattr(t, "orders", None) or []))

    def _order_stop(self, t) -> float | None:
        """下单时实际生效的止损（v2.8）：计划止损按下单价过护栏（floor 模式会被抬到下限）——与定仓用的是同一个值。
        v2.7 挂单风险用的是计划里的原始止损，floor 模式下比定仓用的止损近，在险风险少算（外部审查 v2.7 P1-1）。"""
        px = getattr(t, "open_rate_requested", None) or getattr(t, "open_rate", None)
        return self._plan_stop(getattr(t, "enter_tag", None), float(px), bool(getattr(t, "is_short", False))) if px else None

    def _open_risk(self, open_trades) -> float | None:
        """已占用的止损风险（v2.7 修正）：
        - 入场已走完：绑定的止损 × 当前持仓数量 trade.amount；
        - 入场还在进行（未成交或部分成交、单子仍挂着）：止损（已绑定的，否则用下单时生效的止损 _order_stop）× 下单数量 amount_requested，
          价格用下单价 open_rate_requested。freqtrade 新建交易时 amount = 0，挂单期间不会更新它；
          v2.6 乘的是 trade.amount，挂单风险实际按 0 计算（外部审查 v2.6 P1-1）。
        任何一笔既没有绑定止损、也读不出计划（或已判为无效、正在离场）时返回 None：信息缺失时不再新增风险。"""
        total = 0.0
        for t in open_trades:
            in_flight = self._entry_in_flight(t)
            sp = t.get_custom_data("stop_px")
            if sp is None and not in_flight:
                sp = self._bind_stop(t)                     # 已成交但还没绑定（例如刚重启）：现在绑定
                if sp is None:
                    return None
            if sp is None:                                  # 入场还在进行：按下单时生效的止损（与定仓一致）
                if t.get_custom_data("fw_invalid"):
                    return None
                sp = self._order_stop(t)
                if sp is None:
                    return None
            if in_flight:
                qty = max(float(getattr(t, "amount_requested", 0) or 0), float(t.amount or 0))
                px = float(getattr(t, "open_rate_requested", None) or t.open_rate)
            else:
                qty, px = float(t.amount), float(t.open_rate)
            if qty <= 0:
                return None                                 # 读不出数量：不能证明风险为 0
            total += max(0.0, stop_distance(px, float(sp), bool(getattr(t, "is_short", False))) * px * qty)
        return total

    def check_entry_timeout(self, pair, trade, order, current_time, **kwargs) -> bool:
        """入场单一旦部分成交，就请求撤掉剩余部分（v2.7，外部审查 v2.6 P0）。
        freqtrade 在入场单仍挂着时不更新 trade.amount，has_open_position = False，交易所上不会挂任何止损，
        直到整单成交或超时撤单。撤掉剩余后，已成交部分成为正式仓位，下一轮循环（约 5 秒）绑定止损并挂到交易所。
        返回 True = 按超时撤单（已成交部分保留）。

        注意（v2.9，外部审查 v2.8 P1-1）：订单超过 unfilledtimeout（入场 3 分钟）后，freqtrade 直接按超时处理、
        不再调用本回调，所以撤单失败的监测与告警不能放在这里——在 bot_loop_start 里做（每轮都调用）。"""
        try:
            filled = float(getattr(order, "filled", 0) or 0)
            if filled > 0 and getattr(order, "status", "open") == "open":
                logger.warning("%s 入场单部分成交 %s：撤掉剩余部分，已成交部分立即挂止损", pair, filled)
                return True
        except Exception:
            logger.exception("检查入场单状态出错：%s", pair)
        return False

    def bot_loop_start(self, current_time: datetime, **kwargs) -> None:
        """每轮循环开始时调用（不受订单超时分支影响）。子类覆盖时必须调用 super().bot_loop_start(current_time, **kwargs)。"""
        if self._runmode() in RESEARCH_RUNMODES:
            return
        heartbeat = os.environ.get("S03_HEALTH_HEARTBEAT")
        if heartbeat:
            try:
                tmp = heartbeat + ".tmp"
                with open(tmp, "w", encoding="utf-8") as f:
                    f.write(current_time.isoformat())
                os.replace(tmp, heartbeat)
            except OSError:
                logger.exception("故障监控心跳写入失败")
        try:
            self._watch_partial_entries(current_time, Trade.get_trades_proxy(is_open=True))
        except Exception:
            logger.exception("部分成交监测出错")

    def _watch_partial_entries(self, current_time: datetime, open_trades) -> list:
        """部分成交、撤单没完成的入场单（v2.9）：首次发现时间存进交易的 custom data（数据库，重启后不丢）；
        超过 partial_fill_alert_sec 仍未解决，记一次 ERROR 并标记 entry_stuck_since。
        这期间已成交部分在交易所上没有止损，freqtrade 也不能对它下离场单；新开仓由 _confirm_entry 拒绝。
        监控进程从 /status 读同样的状态，发 critical 告警（monitor 的 entry_partial_stuck 规则）。返回本轮判为卡住的交易。"""
        now = current_time if current_time.tzinfo else current_time.replace(tzinfo=timezone.utc)
        stuck = []
        for t in open_trades:
            since_raw = t.get_custom_data("partial_since")
            if not self._partial_entry_open(t):
                if since_raw and not t.get_custom_data("partial_resolved_at"):
                    t.set_custom_data("partial_resolved_at", now.isoformat())
                    logger.info("%s 部分成交的入场单已结束（成交或撤单完成）", t.pair)
                continue
            if not since_raw or t.get_custom_data("partial_resolved_at"):
                since = now
                t.set_custom_data("partial_since", now.isoformat())
                t.set_custom_data("partial_resolved_at", "")
            else:
                since = datetime.fromisoformat(str(since_raw))
            age = (now - since).total_seconds()
            if age >= self.fw["partial_fill_alert_sec"]:
                stuck.append(t)
                if not t.get_custom_data("entry_stuck_since"):
                    t.set_custom_data("entry_stuck_since", since.isoformat())
                    logger.error("%s 入场单部分成交 %d 秒后剩余部分仍未撤掉：已成交部分在交易所上没有止损。"
                                 "新开仓已暂停；请在交易所核对并手动处理（撤单或补挂止损）", t.pair, int(age))
        return stuck

    def informative_pairs(self):
        """相关性检查需要白名单全部交易对的日线：在这里固定订阅（实盘 dp 只返回订阅过的数据）。
        子类覆盖 informative_pairs 时要把 super().informative_pairs() 加进去。"""
        try:
            pairs = self.dp.current_whitelist()
        except Exception:
            return []
        return [(p, "1d") for p in pairs]

    def _corr_ok(self, pair: str, others, is_short: bool = False) -> bool:
        """与已持仓或挂单是不是同一笔风险（30 日日收益相关系数）：同方向时相关系数 > corr_threshold 拒绝；
        反方向时相关系数 < −corr_threshold 拒绝（例如做空 A、做多与 A 强负相关的 B，等于同向下注；v2.13）。
        反方向且强正相关（对冲）不拒绝，但总在险风险仍按两笔相加计算（偏保守）。
        日线缺失、不足 31 根或算不出相关系数时也拒绝（v2.5 及以前会直接跳过检查）。"""
        closes = {}
        for p in [pair] + [t.pair for t in others]:
            df = self.dp.get_pair_dataframe(p, "1d")
            if df is None or len(df) <= 31:
                logger.info("相关性检查缺少 %s 的日线，拒绝入场：%s", p, pair)
                return False
            closes[p] = df.set_index("date")["close"].iloc[-31:]
        rets = pd.DataFrame(closes).pct_change()
        for t in others:
            c = rets[pair].corr(rets[t.pair])
            same = bool(getattr(t, "is_short", False)) == bool(is_short)
            if c != c or (c if same else -c) > self.fw["corr_threshold"]:
                return False
        return True

    # ---------------------------------------------------------- 成交后：按计划绑定止损（成交、部分成交、重启后都走这里）
    def _bind_stop(self, trade) -> float | None:
        """第一次看到有成交的仓位时，把 enter_tag 里的计划止损绑定到交易上并校验：
        - 止损必须在成交价的正确一侧（多单低于、空单高于），距离不超过 stop_max_pct；成交价更优导致距离不足下限时放宽到下限；
        - 实际止损风险不超过 权益 × risk_per_trade（5% 容差，覆盖手续费与取整）；
        不满足（或缺少计划）时记 fw_invalid，custom_exit 立即市价离场。返回止损价或 None。"""
        sp = trade.get_custom_data("stop_px")
        if sp is not None:
            return float(sp)
        if trade.get_custom_data("fw_invalid") or not getattr(trade, "nr_of_successful_entries", 1) or not trade.amount:
            return None                                     # 还没有已完成的入场成交：交易所上也还没有仓位
        fw, fill = self.fw, float(trade.open_rate)
        short = bool(getattr(trade, "is_short", False))
        sgn = 1 if short else -1                             # 止损相对成交价的方向：多单在下方（−），空单在上方（+）
        plan, reason, stop = decode_plan(trade.enter_tag), "", None
        if plan is None:
            reason = "no_plan"
        else:
            stop = self._order_stop(trade) or plan["stop"]    # 下单时生效的止损（floor 模式已抬到下限），与定仓一致
            dist = stop_distance(fill, stop, short) * 100 if fill > 0 else -1
            if dist <= 0:
                reason = "stop_not_above_fill" if short else "stop_not_below_fill"
            elif dist > fw["stop_max_pct"] + 1e-9:
                reason = "stop_too_far"
            else:
                if dist < fw["stop_min_pct"] - 1e-6:          # 成交价更优，按成交价算的距离跌破下限
                    policy = fw.get("better_fill_policy", "widen")
                    if policy == "exit":
                        reason = "stop_too_close_after_fill"
                    elif policy == "keep":
                        trade.set_custom_data("stop_kept_below_min", True)
                    else:
                        stop = fill * (1 + sgn * (fw["stop_min_pct"] + 0.02) / 100)   # 多留 0.02 个百分点：按价格最小变动单位取整后仍不低于下限
                        trade.set_custom_data("stop_widened", True)
                elif dist < fw["stop_min_pct"] + 0.02:        # 正好在下限附近（例如 floor 模式）：只为取整留余量，与成交价策略无关
                    stop = fill * (1 + sgn * (fw["stop_min_pct"] + 0.02) / 100)
                equity = self.wallets.get_total_stake_amount() if getattr(self, "wallets", None) else None
                if not reason and equity and trade.amount * abs(fill - stop) > equity * fw["risk_per_trade"] * 1.05:
                    reason = "risk_over_budget"
        if reason:
            trade.set_custom_data("fw_invalid", reason)
            logger.error("交易 %s 的止损无法绑定（%s）：将立即离场", trade.pair, reason)
            self._log_risk(trade, None, reason)
            return None
        trade.set_custom_data("stop_px", float(stop))
        trade.set_custom_data("plan_stop", float(plan["stop"]))
        trade.set_custom_data("order_stop", float(self._order_stop(trade) or plan["stop"]))
        trade.set_custom_data("init_stake", float(trade.stake_amount))
        trade.set_custom_data("init_amount", float(trade.amount))
        trade.set_custom_data("fw_init_risk", float(trade.amount) * abs(fill - float(stop)))   # 复盘 R 的分母（v2.10）
        self._log_risk(trade, float(stop), "")
        return float(stop)

    def _log_risk(self, trade, stop: float | None, invalid: str) -> None:
        """回测 / hyperopt 时把每笔的初始风险写进旁路文件（v2.11，外部审查 v2.10 P1-2）。freqtrade 的回测导出和 REST 接口
        都不带 custom data，研究端以前只能事后推算（用默认的止损上下限）。路径由研究脚本按每次运行设置（S03_RISK_LOG）。
        止损无效、立即离场的交易：初始风险按下单时生效的止损 × 成交量（这是下单时承担的风险预算）。"""
        path = os.environ.get("S03_RISK_LOG", "")
        if not path or self._runmode() not in RESEARCH_RUNMODES:
            return
        try:
            fw, amt, fill = self.fw, float(trade.amount or 0), float(trade.open_rate)
            px = float(getattr(trade, "open_rate_requested", None) or fill)
            order_stop = self._order_stop(trade)
            short = bool(getattr(trade, "is_short", False))
            if stop is not None:
                risk = amt * abs(fill - stop)
            elif order_stop is not None and stop_distance(px, order_stop, short) > 0:
                risk = amt * abs(px - order_stop)
            else:
                risk = None
            rec = {"pair": trade.pair, "open_ts": int(trade.open_date_utc.timestamp()), "is_short": short, "amount": amt, "open_rate": fill,
                   "order_price": px, "order_stop": order_stop, "stop": stop, "init_risk": risk, "invalid": invalid or None,
                   "widened": bool(trade.get_custom_data("stop_widened")), "kept_below_min": bool(trade.get_custom_data("stop_kept_below_min")),
                   **{k: fw[k] for k in ("stop_min_pct", "stop_max_pct", "stop_min_mode", "better_fill_policy")}}
            with open(path, "a", encoding="utf-8") as fh:
                fh.write(json.dumps(rec, ensure_ascii=False, default=str) + "\n")
        except Exception:                                 # noqa: BLE001  记录失败只影响研究（缺记录 → R 未知 → 证据不足）
            logger.exception("写初始风险记录失败：%s", trade.pair)

    def _log_execution_fill(self, pair, trade, order, current_time) -> None:
        """Record per-order dry-run/live fill observations only when S03_EXECUTION_LOG is explicitly set.

        Trade fee fields are cumulative snapshots, not per-fill increments; order funding_fee and
        ft_fee_base belong to this order. This is observational and cannot affect trade handling.
        """
        path = os.environ.get("S03_EXECUTION_LOG", "")
        if not path:
            return
        try:
            is_short = bool(getattr(trade, "is_short", False))
            is_entry = getattr(order, "ft_order_side", None) == getattr(trade, "entry_side", None)
            reference = getattr(order, "safe_placement_price", None)
            if reference is None:
                reference = getattr(order, "price", None) or getattr(order, "stop_price", None) or getattr(order, "ft_price", None)
            fill = getattr(order, "safe_price", None)
            if fill is None:
                fill = getattr(order, "average", None) or getattr(order, "price", None)
            reference = float(reference) if reference else None
            fill = float(fill) if fill else None
            adverse_pct = None
            if reference and fill and reference > 0:
                sign = (-1 if is_short else 1) if is_entry else (1 if is_short else -1)
                adverse_pct = sign * (fill - reference) / reference * 100
            plan = decode_plan(getattr(trade, "enter_tag", None)) or {}
            rec = {
                "time": current_time.isoformat() if hasattr(current_time, "isoformat") else str(current_time),
                "trade_id": getattr(trade, "id", None), "pair": pair,
                "is_short": is_short, "is_entry": is_entry,
                "order_id": getattr(order, "order_id", None),
                "order_side": getattr(order, "ft_order_side", None),
                "order_type": getattr(order, "order_type", None),
                "order_tag": getattr(order, "ft_order_tag", None),
                "status": getattr(order, "status", None),
                "requested_price": reference, "fill_price": fill,
                "filled_amount": getattr(order, "safe_filled", getattr(order, "filled", None)),
                "filled_cost": getattr(order, "safe_cost", getattr(order, "cost", None)),
                "adverse_slippage_pct": adverse_pct,
                "stop_trigger_price": getattr(order, "stop_price", None),
                "plan_stop": plan.get("stop"), "bound_stop": trade.get_custom_data("stop_px"),
                "order_fee_base": getattr(order, "ft_fee_base", None),
                "order_funding_fee": getattr(order, "funding_fee", None),
                "trade_fee_open_cost_snapshot": getattr(trade, "fee_open_cost", None),
                "trade_fee_close_cost_snapshot": getattr(trade, "fee_close_cost", None),
                "trade_fee_open_currency": getattr(trade, "fee_open_currency", None),
                "trade_fee_close_currency": getattr(trade, "fee_close_currency", None),
            }
            with open(path, "a", encoding="utf-8") as fh:
                fh.write(json.dumps(rec, ensure_ascii=False, default=str) + "\n")
        except Exception:  # noqa: BLE001 - observational logging must never affect order handling
            logger.exception("写成交观测日志失败：%s", pair)

    def order_filled(self, pair, trade, order, current_time, **kwargs) -> None:
        version = getattr(self, "_runtime_fingerprint", None)
        if version and order.ft_order_side == trade.entry_side and not trade.get_custom_data("runtime_entry_version"):
            trade.set_custom_data("runtime_entry_version", version)
        if version and order.ft_order_side != trade.entry_side and not trade.get_custom_data("runtime_exit_version"):
            trade.set_custom_data("runtime_exit_version", version)
        self._log_execution_fill(pair, trade, order, current_time)
        if order.ft_order_side == trade.entry_side:
            self._bind_stop(trade)

    def custom_stoploss(self, pair, trade, current_time, current_rate, current_profit, after_fill,
                        **kwargs) -> float | None:
        sp = self._bind_stop(trade)
        if sp is None:
            return None                                   # 无效仓位由 custom_exit 立即离场
        short = bool(getattr(trade, "is_short", False))
        if (current_rate >= sp) if short else (current_rate <= sp):
            # 价格已经穿过止损：stoploss_from_absolute 会返回 0，freqtrade 把 0 当成无效值丢掉，引擎止损停在兜底价
            # （10 倍杠杆约 9.9%）。这里不返回 0，由 custom_exit 立即市价离场（v2.9，外部审查 v2.8 P0）。
            return None
        return stoploss_from_absolute(sp, current_rate, is_short=short, leverage=trade.leverage)

    def _stop_adopted(self, trade, sp: float) -> bool:
        """引擎（和交易所端止损）是否已经采用框架止损：多单 trade.stop_loss 不低于 sp、空单不高于 sp（允许按价格精度取整的误差）。
        兜底止损多单在下方很远（−99% ÷ 杠杆）、空单在上方很远，都不算采用。"""
        cur = getattr(trade, "stop_loss", None)
        if cur is None:
            return False
        tol = self.fw["stop_adopted_tol"]
        if getattr(trade, "is_short", False):
            return float(cur) <= sp * (1 + tol)
        return float(cur) >= sp * (1 - tol)

    def _stop_crossed(self, trade, sp: float | None, rate: float) -> bool:
        """价格已经到达或穿过框架止损，而引擎还没采用这个止损（首次绑定前价格已跌破、重启恢复、成交确认延迟）。
        引擎已采用时交给引擎 / 交易所端止损处理，避免重复离场。"""
        if sp is None or rate is None:
            return False
        crossed = float(rate) >= sp if getattr(trade, "is_short", False) else float(rate) <= sp
        return crossed and not self._stop_adopted(trade, sp)

    # ---------------------------------------------------------- 分批与离场
    TP_MAX_ATTEMPTS = 3

    def adjust_trade_position(self, trade, current_time, current_rate, current_profit, min_stake, max_stake,
                              current_entry_rate, current_exit_rate, current_entry_profit, current_exit_profit,
                              **kwargs):
        """分批止盈：是否完成按实际成交量判断（初始数量 − 当前数量），不在下单前标记。
        有未完成的订单时不再下新单；同一档下单 TP_MAX_ATTEMPTS 次仍没成交（拒单、低于最小名义等）就跳过并告警。"""
        sp = self._bind_stop(trade)
        legs = self.take_profit_legs(trade)
        short = bool(getattr(trade, "is_short", False))
        if sp is None or stop_distance(trade.open_rate, sp, short) <= 0 or not legs or getattr(trade, "has_open_orders", False):
            return None
        init_amount = float(trade.get_custom_data("init_amount") or trade.amount)
        exited = 1.0 - float(trade.amount) / init_amount if init_amount > 0 else 0.0
        r_px = abs(trade.open_rate - sp)
        attempts = dict(trade.get_custom_data("tp_attempts") or {})
        skipped = list(trade.get_custom_data("tp_skipped") or [])
        done, cum = [], 0.0
        for r_mult, frac, tag in sorted(legs, key=lambda x: x[0]):
            cum += frac
            if exited >= cum - max(1e-6, 0.02 * frac):     # 允许 2% 的取整误差（交易所按合约最小单位向下取整）
                done.append(tag)
                continue
            if tag in skipped:
                continue
            target = trade.open_rate - r_mult * r_px if short else trade.open_rate + r_mult * r_px
            if (current_rate > target) if short else (current_rate < target):
                break
            if attempts.get(tag, 0) >= self.TP_MAX_ATTEMPTS:
                logger.warning("分批止盈 %s 已下单 %d 次仍未成交，跳过：%s", tag, attempts[tag], trade.pair)
                trade.set_custom_data("tp_skipped", skipped + [tag])
                continue
            target_left = init_amount * (1.0 - min(cum, 1.0))
            amount_out = float(trade.amount) - target_left
            if amount_out <= 0:
                continue
            attempts[tag] = attempts.get(tag, 0) + 1
            trade.set_custom_data("tp_attempts", attempts)
            trade.set_custom_data("tp_done", done)
            return -float(trade.stake_amount) * amount_out / float(trade.amount), tag
        trade.set_custom_data("tp_done", done)
        return None

    def custom_exit(self, pair, trade, current_time, current_rate, current_profit, **kwargs):
        sp = self._bind_stop(trade)
        if sp is None and trade.get_custom_data("fw_invalid"):
            return f"fw_invalid_stop:{trade.get_custom_data('fw_invalid')}"
        if self._stop_crossed(trade, sp, current_rate):
            if not trade.get_custom_data("stop_crossed_at"):
                trade.set_custom_data("stop_crossed_at", current_time.isoformat())
                logger.error("%s 价格 %s 已穿过框架止损 %s，引擎止损仍为 %s：立即市价离场（离场失败时每轮重试）",
                             pair, current_rate, sp, getattr(trade, "stop_loss", None))
            return "fw_stop_crossed"
        if current_time - trade.open_date_utc >= timedelta(days=self.fw["max_hold_days"]):
            return "max_hold"
        df, _ = self.dp.get_analyzed_dataframe(pair, self.timeframe)
        last = None if df is None or df.empty else df.iloc[-1]
        return self.strategy_exit(pair, trade, current_time, current_rate, last)
```

### 两盘共用启动审计模块

来源：两盘各自 `user_data/strategies/runtime_audit.py`，内容相同；必须与 `framework_base.py` 放在同一目录。

```python
"""Startup fingerprint and conservative stop-order reconciliation for test accounts."""
from __future__ import annotations

import hashlib
import json
import logging
from datetime import datetime, timezone
from pathlib import Path

import freqtrade
from freqtrade.persistence import Trade

log = logging.getLogger(__name__)


def _sha(path: str | Path) -> str:
    return hashlib.sha256(Path(path).read_bytes()).hexdigest()


def fingerprint(strategy, framework_file: str) -> dict:
    config_paths = [str(p) for p in strategy.config.get("config_files", []) if Path(p).is_file()]
    result = {
        "started_utc": datetime.now(timezone.utc).isoformat(),
        "strategy_sha256": _sha(Path(framework_file).with_name(type(strategy).__name__ + ".py")),
        "framework_sha256": _sha(framework_file),
        "config_sha256": {p: _sha(p) for p in config_paths},
        "freqtrade_version": freqtrade.__version__,
        "freqtradebot_sha256": _sha(Path(freqtrade.__file__).with_name("freqtradebot.py")),
    }
    if not config_paths:
        log.error("启动版本指纹缺少 config_files；无法证明配置文件版本")
    log.info("S03_RUNTIME_FINGERPRINT %s", json.dumps(result, sort_keys=True))
    return result


def reconcile_stops(strategy) -> None:
    """Compare actual protection; cancel only provably extra bot-owned reduce-only stops."""
    if strategy.config.get("dry_run"):
        return
    exchange = strategy.dp._exchange
    client = exchange._api
    venue = strategy.config["exchange"]["name"]
    positions = {
        p["symbol"]: abs(float(p.get("contracts") or 0))
        for p in exchange.fetch_positions()
        if abs(float(p.get("contracts") or 0)) > 0
    }
    if venue == "binance":
        raw = client.fapiPrivateGetOpenAlgoOrders()
        stops = [
            {"symbol": client.safe_symbol(o.get("symbol")), "id": str(o.get("algoId")),
             "reduce_only": o.get("reduceOnly") is True or o.get("closePosition") is True}
            for o in raw if o.get("algoStatus") == "NEW"
            and o.get("orderType") in ("STOP", "STOP_MARKET", "TAKE_PROFIT", "TAKE_PROFIT_MARKET")
        ]
    elif venue == "hyperliquid":
        raw = client.fetch_open_orders(params={"method": "frontendOpenOrders"})
        stops = [
            {"symbol": o["symbol"], "id": str(o["id"]),
             "reduce_only": o.get("reduceOnly") is True or o.get("info", {}).get("reduceOnly") is True}
            for o in raw if o.get("stopPrice") is not None
            or o.get("info", {}).get("triggerCondition") is not None
        ]
    else:
        log.warning("S03_STOP_AUDIT unsupported venue=%s", venue)
        return
    db_trades = Trade.get_open_trades()
    db_pairs = {t.pair for t in db_trades if t.amount}
    db_stop_ids = {
        t.pair: {str(o.order_id) for o in t.orders
                 if o.ft_order_side == "stoploss" and o.ft_is_open}
        for t in db_trades
    }
    known_open_trade_stop_ids = {
        str(o.order_id) for t in db_trades for o in t.orders
        if o.ft_order_side == "stoploss"
    }
    issues = []
    for symbol, amount in positions.items():
        orders = [o for o in stops if o["symbol"] == symbol and o["reduce_only"]]
        if len(orders) != 1:
            issues.append({"pair": symbol, "position_amount": amount, "stop_count": len(orders),
                           "reason": "missing_or_duplicate_protection"})
        actual_ids = {o["id"] for o in orders}
        expected_ids = db_stop_ids.get(symbol, set())
        if expected_ids and actual_ids != expected_ids:
            issues.append({"pair": symbol, "reason": "db_exchange_stop_id_mismatch",
                           "db_ids": sorted(expected_ids), "exchange_ids": sorted(actual_ids)})
    for order in stops:
        if order["reduce_only"] and order["symbol"] not in positions:
            issues.append({"pair": order["symbol"], "order_id": order["id"],
                           "reason": "possible_orphan_stop"})
    for pair in db_pairs - set(positions):
        issues.append({"pair": pair, "reason": "db_open_trade_without_exchange_position"})
    cleanup = []
    closed_stop_ids = None
    for order in stops:
        if not order["reduce_only"]:
            continue
        pair, order_id = order["symbol"], order["id"]
        expected = db_stop_ids.get(pair, set())
        actual = {o["id"] for o in stops if o["symbol"] == pair and o["reduce_only"]}
        if pair in positions:
            safe_extra = (len(expected) == 1 and expected.issubset(actual)
                          and order_id not in expected and order_id in known_open_trade_stop_ids)
        else:
            if closed_stop_ids is None:
                closed_stop_ids = {
                    str(o.order_id)
                    for t in Trade.get_trades_proxy(is_open=False) for o in t.orders
                    if o.ft_order_side == "stoploss"
                }
            safe_extra = pair not in db_pairs and order_id in closed_stop_ids
        if not safe_extra:
            continue
        if venue == "binance":
            client.fapiPrivateDeleteAlgoOrder({"algoId": order_id})
            remaining = {str(o.get("algoId")) for o in client.fapiPrivateGetOpenAlgoOrders()}
        else:
            client.cancel_order(order_id, pair)
            remaining = {str(o["id"]) for o in client.fetch_open_orders(params={"method": "frontendOpenOrders"})}
        if order_id in remaining:
            raise RuntimeError(f"止损撤单未获交易所确认: {pair} order_id={order_id}")
        cleanup.append({"pair": pair, "order_id": order_id})
        log.warning("S03_STOP_AUDIT_CANCELLED pair=%s order_id=%s", pair, order_id)
    summary = {"venue": venue, "position_count": len(positions), "stop_count": len(stops),
               "db_open_trade_count": len(db_trades), "issues": issues, "cancelled_verified": cleanup}
    (log.error if issues else log.info)("S03_STOP_AUDIT %s", json.dumps(summary, sort_keys=True))
```

### Binance Demo 配置

来源：`/home/ubuntu/quant-stack/repos/freq-trader/user_data/config-binance-demo.json`

```json
{
  "strategy": "MartinLukPullback",
  "$schema": "https://schema.freqtrade.io/schema.json",
  "max_open_trades": 3,
  "stake_currency": "USDT",
  "stake_amount": "unlimited",
  "tradable_balance_ratio": 0.99,
  "dry_run": false,
  "dry_run_wallet": 100000,
  "trading_mode": "futures",
  "margin_mode": "isolated",
  "fw_trade_direction": "both",
  "fw_pair_directions": {},
  "liquidation_buffer": 0.05,
  "cancel_open_orders_on_exit": false,
  "unfilledtimeout": {
    "entry": 3,
    "exit": 10,
    "exit_timeout_count": 0,
    "unit": "minutes"
  },
  "entry_pricing": {
    "price_side": "other",
    "use_order_book": true,
    "order_book_top": 1,
    "price_last_balance": 0.0
  },
  "exit_pricing": {
    "price_side": "other",
    "use_order_book": true,
    "order_book_top": 1
  },
  "order_types": {
    "entry": "limit",
    "exit": "market",
    "emergency_exit": "market",
    "force_exit": "market",
    "force_entry": "market",
    "stoploss": "market",
    "stoploss_on_exchange": true,
    "stoploss_on_exchange_interval": 60,
    "stoploss_price_type": "mark"
  },
  "exchange": {
    "name": "binance",
    "key": "",
    "secret": "",
    "pair_whitelist": [
      "0G/USDT:USDT",
      "1000000MOG/USDT:USDT",
      "1000BONK/USDT:USDT",
      "1000CAT/USDT:USDT",
      "1000CHEEMS/USDT:USDT",
      "1000FLOKI/USDT:USDT",
      "1000LUNC/USDT:USDT",
      "1000PEPE/USDT:USDT",
      "1000RATS/USDT:USDT",
      "1000SATS/USDT:USDT",
      "1000SHIB/USDT:USDT",
      "1000XEC/USDT:USDT",
      "1INCH/USDT:USDT",
      "1MBABYDOGE/USDT:USDT",
      "4/USDT:USDT",
      "A/USDT:USDT",
      "AAVE/USDT:USDT",
      "ACE/USDT:USDT",
      "ACH/USDT:USDT",
      "ACT/USDT:USDT",
      "ACU/USDT:USDT",
      "ADA/USDT:USDT",
      "AERO/USDT:USDT",
      "AEVO/USDT:USDT",
      "AGLD/USDT:USDT",
      "AGT/USDT:USDT",
      "AIA/USDT:USDT",
      "AIN/USDT:USDT",
      "AIO/USDT:USDT",
      "AIOT/USDT:USDT",
      "AIXBT/USDT:USDT",
      "AKE/USDT:USDT",
      "AKT/USDT:USDT",
      "ALCH/USDT:USDT",
      "ALGO/USDT:USDT",
      "ALICE/USDT:USDT",
      "ALL/USDT:USDT",
      "ALPINE/USDT:USDT",
      "ALT/USDT:USDT",
      "ANIME/USDT:USDT",
      "ANKR/USDT:USDT",
      "APE/USDT:USDT",
      "API3/USDT:USDT",
      "APR/USDT:USDT",
      "APT/USDT:USDT",
      "AR/USDT:USDT",
      "ARB/USDT:USDT",
      "ARC/USDT:USDT",
      "ARIA/USDT:USDT",
      "ARK/USDT:USDT",
      "ARKM/USDT:USDT",
      "ARPA/USDT:USDT",
      "ASR/USDT:USDT",
      "ASTER/USDT:USDT",
      "ASTR/USDT:USDT",
      "AT/USDT:USDT",
      "ATH/USDT:USDT",
      "ATOM/USDT:USDT",
      "AUCTION/USDT:USDT",
      "AVA/USDT:USDT",
      "AVAAI/USDT:USDT",
      "AVAX/USDT:USDT",
      "AVNT/USDT:USDT",
      "AWE/USDT:USDT",
      "AXL/USDT:USDT",
      "AXS/USDT:USDT",
      "AZTEC/USDT:USDT",
      "B/USDT:USDT",
      "B2/USDT:USDT",
      "BABY/USDT:USDT",
      "BAN/USDT:USDT",
      "BANANA/USDT:USDT",
      "BANANAS31/USDT:USDT",
      "BAND/USDT:USDT",
      "BANK/USDT:USDT",
      "BARD/USDT:USDT",
      "BAS/USDT:USDT",
      "BAT/USDT:USDT",
      "BB/USDT:USDT",
      "BCH/USDT:USDT",
      "BEAMX/USDT:USDT",
      "BEAT/USDT:USDT",
      "BEL/USDT:USDT",
      "BERA/USDT:USDT",
      "BICO/USDT:USDT",
      "BIGTIME/USDT:USDT",
      "BIO/USDT:USDT",
      "BIRB/USDT:USDT",
      "BLESS/USDT:USDT",
      "BLUR/USDT:USDT",
      "BMT/USDT:USDT",
      "BNB/USDT:USDT",
      "BNT/USDT:USDT",
      "BOME/USDT:USDT",
      "BR/USDT:USDT",
      "BRETT/USDT:USDT",
      "BREV/USDT:USDT",
      "BROCCOLI714/USDT:USDT",
      "BROCCOLIF3B/USDT:USDT",
      "BSB/USDT:USDT",
      "BSV/USDT:USDT",
      "BTC/USDT:USDT",
      "BTCDOM/USDT:USDT",
      "BTR/USDT:USDT",
      "BULLA/USDT:USDT",
      "C/USDT:USDT",
      "C98/USDT:USDT",
      "CAKE/USDT:USDT",
      "CARV/USDT:USDT",
      "CATI/USDT:USDT",
      "CC/USDT:USDT",
      "CELO/USDT:USDT",
      "CELR/USDT:USDT",
      "CETUS/USDT:USDT",
      "CFX/USDT:USDT",
      "CGPT/USDT:USDT",
      "CHILLGUY/USDT:USDT",
      "CHR/USDT:USDT",
      "CHZ/USDT:USDT",
      "CKB/USDT:USDT",
      "CLANKER/USDT:USDT",
      "COAI/USDT:USDT",
      "COLLECT/USDT:USDT",
      "COMP/USDT:USDT",
      "COOKIE/USDT:USDT",
      "COTI/USDT:USDT",
      "COW/USDT:USDT",
      "CROSS/USDT:USDT",
      "CRV/USDT:USDT",
      "CTSI/USDT:USDT",
      "CYBER/USDT:USDT",
      "CYS/USDT:USDT",
      "DASH/USDT:USDT",
      "DEEP/USDT:USDT",
      "DEXE/USDT:USDT",
      "DIA/USDT:USDT",
      "DODOX/USDT:USDT",
      "DOGE/USDT:USDT",
      "DOGS/USDT:USDT",
      "DOLO/USDT:USDT",
      "DOOD/USDT:USDT",
      "DOT/USDT:USDT",
      "DRIFT/USDT:USDT",
      "DUSK/USDT:USDT",
      "DYDX/USDT:USDT",
      "DYM/USDT:USDT",
      "EDU/USDT:USDT",
      "EGLD/USDT:USDT",
      "EIGEN/USDT:USDT",
      "ENA/USDT:USDT",
      "ENJ/USDT:USDT",
      "ENS/USDT:USDT",
      "ERA/USDT:USDT",
      "ESP/USDT:USDT",
      "ESPORTS/USDT:USDT",
      "ETC/USDT:USDT",
      "ETH/USDT:USDT",
      "ETHFI/USDT:USDT",
      "ETHW/USDT:USDT",
      "EUL/USDT:USDT",
      "F/USDT:USDT",
      "FARTCOIN/USDT:USDT",
      "FET/USDT:USDT",
      "FHE/USDT:USDT",
      "FIDA/USDT:USDT",
      "FIGHT/USDT:USDT",
      "FIL/USDT:USDT",
      "FLOCK/USDT:USDT",
      "FLOW/USDT:USDT",
      "FLUID/USDT:USDT",
      "FLUX/USDT:USDT",
      "FOGO/USDT:USDT",
      "FORM/USDT:USDT",
      "FRAX/USDT:USDT",
      "G/USDT:USDT",
      "GALA/USDT:USDT",
      "GAS/USDT:USDT",
      "GIGGLE/USDT:USDT",
      "GLM/USDT:USDT",
      "GMT/USDT:USDT",
      "GMX/USDT:USDT",
      "GOAT/USDT:USDT",
      "GPS/USDT:USDT",
      "GRASS/USDT:USDT",
      "GRIFFAIN/USDT:USDT",
      "GRT/USDT:USDT",
      "GTC/USDT:USDT",
      "GUA/USDT:USDT",
      "GUN/USDT:USDT",
      "GWEI/USDT:USDT",
      "H/USDT:USDT",
      "HAEDAL/USDT:USDT",
      "HANA/USDT:USDT",
      "HBAR/USDT:USDT",
      "HEI/USDT:USDT",
      "HEMI/USDT:USDT",
      "HIVE/USDT:USDT",
      "HMSTR/USDT:USDT",
      "HOLO/USDT:USDT",
      "HOME/USDT:USDT",
      "HOT/USDT:USDT",
      "HUMA/USDT:USDT",
      "HYPE/USDT:USDT",
      "HYPER/USDT:USDT",
      "ICNT/USDT:USDT",
      "ID/USDT:USDT",
      "IDOL/USDT:USDT",
      "ILV/USDT:USDT",
      "IMX/USDT:USDT",
      "IN/USDT:USDT",
      "INIT/USDT:USDT",
      "INJ/USDT:USDT",
      "INX/USDT:USDT",
      "IO/USDT:USDT",
      "IOST/USDT:USDT",
      "IOTA/USDT:USDT",
      "IOTX/USDT:USDT",
      "JASMY/USDT:USDT",
      "JCT/USDT:USDT",
      "JELLYJELLY/USDT:USDT",
      "JOE/USDT:USDT",
      "JST/USDT:USDT",
      "JTO/USDT:USDT",
      "JUP/USDT:USDT",
      "KAIA/USDT:USDT",
      "KAITO/USDT:USDT",
      "KAS/USDT:USDT",
      "KAVA/USDT:USDT",
      "KERNEL/USDT:USDT",
      "KITE/USDT:USDT",
      "KMNO/USDT:USDT",
      "KNC/USDT:USDT",
      "KOMA/USDT:USDT",
      "KSM/USDT:USDT",
      "LA/USDT:USDT",
      "LAB/USDT:USDT",
      "LAYER/USDT:USDT",
      "LDO/USDT:USDT",
      "LIGHT/USDT:USDT",
      "LINEA/USDT:USDT",
      "LINK/USDT:USDT",
      "LISTA/USDT:USDT",
      "LPT/USDT:USDT",
      "LQTY/USDT:USDT",
      "LSK/USDT:USDT",
      "LTC/USDT:USDT",
      "LUMIA/USDT:USDT",
      "LUNA2/USDT:USDT",
      "M/USDT:USDT",
      "MAGIC/USDT:USDT",
      "MAGMA/USDT:USDT",
      "MANA/USDT:USDT",
      "MANTA/USDT:USDT",
      "MASK/USDT:USDT",
      "MAV/USDT:USDT",
      "ME/USDT:USDT",
      "MEGA/USDT:USDT",
      "MELANIA/USDT:USDT",
      "MEME/USDT:USDT",
      "MERL/USDT:USDT",
      "MET/USDT:USDT",
      "METIS/USDT:USDT",
      "MEW/USDT:USDT",
      "MINA/USDT:USDT",
      "MIRA/USDT:USDT",
      "MOCA/USDT:USDT",
      "MON/USDT:USDT",
      "MOODENG/USDT:USDT",
      "MORPHO/USDT:USDT",
      "MOVE/USDT:USDT",
      "MOVR/USDT:USDT",
      "MTL/USDT:USDT",
      "MUBARAK/USDT:USDT",
      "MYX/USDT:USDT",
      "NAORIS/USDT:USDT",
      "NEAR/USDT:USDT",
      "NEIRO/USDT:USDT",
      "NEO/USDT:USDT",
      "NEWT/USDT:USDT",
      "NIGHT/USDT:USDT",
      "NIL/USDT:USDT",
      "NMR/USDT:USDT",
      "NOT/USDT:USDT",
      "NXPC/USDT:USDT",
      "OG/USDT:USDT",
      "OGN/USDT:USDT",
      "ON/USDT:USDT",
      "ONDO/USDT:USDT",
      "ONE/USDT:USDT",
      "ONG/USDT:USDT",
      "ONT/USDT:USDT",
      "OP/USDT:USDT",
      "ORCA/USDT:USDT",
      "ORDER/USDT:USDT",
      "ORDI/USDT:USDT",
      "PARTI/USDT:USDT",
      "PAXG/USDT:USDT",
      "PENDLE/USDT:USDT",
      "PENGU/USDT:USDT",
      "PEOPLE/USDT:USDT",
      "PHA/USDT:USDT",
      "PIPPIN/USDT:USDT",
      "PIXEL/USDT:USDT",
      "PLAY/USDT:USDT",
      "PLUME/USDT:USDT",
      "PNUT/USDT:USDT",
      "POL/USDT:USDT",
      "POLYX/USDT:USDT",
      "POPCAT/USDT:USDT",
      "PORTAL/USDT:USDT",
      "POWER/USDT:USDT",
      "POWR/USDT:USDT",
      "PROM/USDT:USDT",
      "PROVE/USDT:USDT",
      "PUNDIX/USDT:USDT",
      "PYTH/USDT:USDT",
      "Q/USDT:USDT",
      "QNT/USDT:USDT",
      "QTUM/USDT:USDT",
      "RARE/USDT:USDT",
      "RAVE/USDT:USDT",
      "RAYSOL/USDT:USDT",
      "RED/USDT:USDT",
      "RENDER/USDT:USDT",
      "RESOLV/USDT:USDT",
      "REZ/USDT:USDT",
      "RIF/USDT:USDT",
      "RIVER/USDT:USDT",
      "RLC/USDT:USDT",
      "RONIN/USDT:USDT",
      "ROSE/USDT:USDT",
      "RPL/USDT:USDT",
      "RSR/USDT:USDT",
      "RUNE/USDT:USDT",
      "RVN/USDT:USDT",
      "S/USDT:USDT",
      "SAFE/USDT:USDT",
      "SAGA/USDT:USDT",
      "SAHARA/USDT:USDT",
      "SAND/USDT:USDT",
      "SANTOS/USDT:USDT",
      "SAPIEN/USDT:USDT",
      "SCR/USDT:USDT",
      "SEI/USDT:USDT",
      "SENT/USDT:USDT",
      "SFP/USDT:USDT",
      "SHELL/USDT:USDT",
      "SIGN/USDT:USDT",
      "SIREN/USDT:USDT",
      "SKL/USDT:USDT",
      "SKR/USDT:USDT",
      "SKY/USDT:USDT",
      "SKYAI/USDT:USDT",
      "SLP/USDT:USDT",
      "SNX/USDT:USDT",
      "SOL/USDT:USDT",
      "SOLV/USDT:USDT",
      "SONIC/USDT:USDT",
      "SOON/USDT:USDT",
      "SOPH/USDT:USDT",
      "SPACE/USDT:USDT",
      "SPELL/USDT:USDT",
      "SPK/USDT:USDT",
      "SPORTFUN/USDT:USDT",
      "SPX/USDT:USDT",
      "SQD/USDT:USDT",
      "SSV/USDT:USDT",
      "STABLE/USDT:USDT",
      "STBL/USDT:USDT",
      "STEEM/USDT:USDT",
      "STO/USDT:USDT",
      "STRK/USDT:USDT",
      "STX/USDT:USDT",
      "SUI/USDT:USDT",
      "SUN/USDT:USDT",
      "SUPER/USDT:USDT",
      "SUSHI/USDT:USDT",
      "SWARMS/USDT:USDT",
      "SXT/USDT:USDT",
      "SYN/USDT:USDT",
      "SYRUP/USDT:USDT",
      "T/USDT:USDT",
      "TA/USDT:USDT",
      "TAC/USDT:USDT",
      "TAG/USDT:USDT",
      "TAIKO/USDT:USDT",
      "TAKE/USDT:USDT",
      "TAO/USDT:USDT",
      "THE/USDT:USDT",
      "THETA/USDT:USDT",
      "TIA/USDT:USDT",
      "TNSR/USDT:USDT",
      "TOSHI/USDT:USDT",
      "TOWNS/USDT:USDT",
      "TRADOOR/USDT:USDT",
      "TRB/USDT:USDT",
      "TREE/USDT:USDT",
      "TRIA/USDT:USDT",
      "TRUMP/USDT:USDT",
      "TRX/USDT:USDT",
      "TST/USDT:USDT",
      "TURBO/USDT:USDT",
      "TUT/USDT:USDT",
      "TWT/USDT:USDT",
      "UB/USDT:USDT",
      "UMA/USDT:USDT",
      "UNI/USDT:USDT",
      "US/USDT:USDT",
      "USDC/USDT:USDT",
      "USELESS/USDT:USDT",
      "USTC/USDT:USDT",
      "USUAL/USDT:USDT",
      "VANA/USDT:USDT",
      "VELVET/USDT:USDT",
      "VET/USDT:USDT",
      "VIRTUAL/USDT:USDT",
      "VTHO/USDT:USDT",
      "VVV/USDT:USDT",
      "W/USDT:USDT",
      "WAL/USDT:USDT",
      "WAXP/USDT:USDT",
      "WCT/USDT:USDT",
      "WET/USDT:USDT",
      "WIF/USDT:USDT",
      "WLD/USDT:USDT",
      "WLFI/USDT:USDT",
      "WOO/USDT:USDT",
      "XAI/USDT:USDT",
      "XAN/USDT:USDT",
      "XLM/USDT:USDT",
      "XMR/USDT:USDT",
      "XNY/USDT:USDT",
      "XPIN/USDT:USDT",
      "XPL/USDT:USDT",
      "XRP/USDT:USDT",
      "XTZ/USDT:USDT",
      "XVG/USDT:USDT",
      "XVS/USDT:USDT",
      "YB/USDT:USDT",
      "YFI/USDT:USDT",
      "YGG/USDT:USDT",
      "ZAMA/USDT:USDT",
      "ZEC/USDT:USDT",
      "ZEN/USDT:USDT",
      "ZEREBRO/USDT:USDT",
      "ZETA/USDT:USDT",
      "ZIL/USDT:USDT",
      "ZK/USDT:USDT",
      "ZKP/USDT:USDT",
      "ZORA/USDT:USDT",
      "ZRO/USDT:USDT",
      "ZRX/USDT:USDT",
      "币安人生/USDT:USDT",
      "我踏马来了/USDT:USDT",
      "牛来/USDT:USDT"
    ],
    "pair_blacklist": [],
    "ccxt_config": {
      "options": {
        "defaultType": "future",
        "fetchCurrencies": false,
        "fetchMarkets": [
          "linear"
        ]
      },
      "urls": {
        "api": {
          "dapiPublic": "https://demo-dapi.binance.com/dapi/v1",
          "dapiPrivate": "https://demo-dapi.binance.com/dapi/v1",
          "dapiPrivateV2": "https://demo-dapi.binance.com/dapi/v2",
          "fapiPublic": "https://demo-fapi.binance.com/fapi/v1",
          "fapiPublicV2": "https://demo-fapi.binance.com/fapi/v2",
          "fapiPublicV3": "https://demo-fapi.binance.com/fapi/v3",
          "fapiPrivate": "https://demo-fapi.binance.com/fapi/v1",
          "fapiPrivateV2": "https://demo-fapi.binance.com/fapi/v2",
          "fapiPrivateV3": "https://demo-fapi.binance.com/fapi/v3",
          "public": "https://demo-api.binance.com/api/v3",
          "private": "https://demo-api.binance.com/api/v3",
          "v1": "https://demo-api.binance.com/api/v1",
          "ws": {
            "spot": "wss://demo-stream.binance.com/ws",
            "margin": "wss://demo-stream.binance.com/ws",
            "linear": "wss://fstream.binancefuture.com/ws",
            "inverse": "wss://dstream.binancefuture.com/ws",
            "ws-api": {
              "spot": "wss://demo-ws-api.binance.com/ws-api/v3",
              "linear": "wss://testnet.binancefuture.com/ws-fapi/v1",
              "inverse": "wss://testnet.binancefuture.com/ws-dapi/v1"
            }
          },
          "fapiData": "https://demo-fapi.binance.com/futures/data"
        }
      }
    }
  },
  "pairlists": [
    {
      "method": "StaticPairList"
    }
  ],
  "bot_name": "s03-binance-demo",
  "internals": {
    "process_throttle_secs": 5
  },
  "timeframe": "1h",
  "webhook": {
    "enabled": true,
    "url": "http://127.0.0.1:8766/ft-webhook",
    "format": "json",
    "retries": 1,
    "retry_delay": 1,
    "entry_fill": {
      "type": "{type}",
      "trade_id": "{trade_id}",
      "exchange": "{exchange}",
      "pair": "{pair}",
      "leverage": "{leverage}",
      "direction": "{direction}",
      "amount": "{amount}",
      "open_rate": "{open_rate}",
      "current_rate": "{current_rate}",
      "stake_amount": "{stake_amount}",
      "stake_currency": "{stake_currency}",
      "base_currency": "{base_currency}",
      "quote_currency": "{quote_currency}",
      "enter_tag": "{enter_tag}",
      "sub_trade": "{sub_trade}"
    },
    "exit_fill": {
      "type": "{type}",
      "trade_id": "{trade_id}",
      "exchange": "{exchange}",
      "pair": "{pair}",
      "leverage": "{leverage}",
      "direction": "{direction}",
      "amount": "{amount}",
      "open_rate": "{open_rate}",
      "close_rate": "{close_rate}",
      "current_rate": "{current_rate}",
      "stake_amount": "{stake_amount}",
      "stake_currency": "{stake_currency}",
      "base_currency": "{base_currency}",
      "quote_currency": "{quote_currency}",
      "enter_tag": "{enter_tag}",
      "exit_reason": "{exit_reason}",
      "profit_amount": "{profit_amount}",
      "profit_ratio": "{profit_ratio}",
      "cumulative_profit": "{cumulative_profit}",
      "is_final_exit": "{is_final_exit}",
      "sub_trade": "{sub_trade}"
    }
  },
  "initial_state": "running",
  "db_url": "sqlite:////home/ubuntu/quant-stack/repos/freq-trader/user_data/binance-demo.sqlite"
}
```

### Hyperliquid Testnet 配置

来源：`/home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet/user_data/config-official-testnet.json`

```json
{
  "strategy": "MartinLukPullback",
  "max_open_trades": 3,
  "stake_currency": "USDC",
  "stake_amount": "unlimited",
  "tradable_balance_ratio": 0.99,
  "dry_run": false,
  "trading_mode": "futures",
  "margin_mode": "isolated",
  "fw_trade_direction": "both",
  "fw_pair_directions": {},
  "liquidation_buffer": 0.05,
  "cancel_open_orders_on_exit": false,
  "unfilledtimeout": {
    "entry": 3,
    "exit": 10,
    "exit_timeout_count": 0,
    "unit": "minutes"
  },
  "entry_pricing": {
    "price_side": "other",
    "use_order_book": true,
    "order_book_top": 1,
    "price_last_balance": 0.0
  },
  "exit_pricing": {
    "price_side": "other",
    "use_order_book": true,
    "order_book_top": 1
  },
  "order_types": {
    "entry": "limit",
    "exit": "market",
    "emergency_exit": "market",
    "force_exit": "market",
    "force_entry": "market",
    "stoploss": "limit",
    "stoploss_on_exchange": true,
    "stoploss_on_exchange_interval": 60
  },
  "exchange": {
    "name": "hyperliquid",
    "pair_whitelist": [
      "0G/USDC:USDC",
      "2Z/USDC:USDC",
      "AAVE/USDC:USDC",
      "ACE/USDC:USDC",
      "ADA/USDC:USDC",
      "AERO/USDC:USDC",
      "AIXBT/USDC:USDC",
      "ALGO/USDC:USDC",
      "ALT/USDC:USDC",
      "ANGRY-TEST/USDC:USDC",
      "ANIME/USDC:USDC",
      "APE/USDC:USDC",
      "APEX/USDC:USDC",
      "APT/USDC:USDC",
      "AR/USDC:USDC",
      "ARB/USDC:USDC",
      "ASTER/USDC:USDC",
      "ATOM/USDC:USDC",
      "AVAX/USDC:USDC",
      "AVNT/USDC:USDC",
      "AXS/USDC:USDC",
      "AZTEC/USDC:USDC",
      "BABY/USDC:USDC",
      "BANANA/USDC:USDC",
      "BERA/USDC:USDC",
      "BIGTIME/USDC:USDC",
      "BIO/USDC:USDC",
      "BLUR/USDC:USDC",
      "BNB/USDC:USDC",
      "BRETT/USDC:USDC",
      "BSV/USDC:USDC",
      "BTC/USDC:USDC",
      "CAKE/USDC:USDC",
      "CASHCAT/USDC:USDC",
      "CC/USDC:USDC",
      "CELO/USDC:USDC",
      "CHIP/USDC:USDC",
      "COMP/USDC:USDC",
      "DASH/USDC:USDC",
      "DOGE/USDC:USDC",
      "DYDX/USDC:USDC",
      "DYM/USDC:USDC",
      "EIGEN/USDC:USDC",
      "ENS/USDC:USDC",
      "ETC/USDC:USDC",
      "ETH/USDC:USDC",
      "FARTCOIN/USDC:USDC",
      "FELIX-CRCL/USDC:USDC",
      "FELIX-TEST/USDC:USDC",
      "FELIX-TEST1/USDC:USDC",
      "FELIX-TSLA/USDC:USDC",
      "FET/USDC:USDC",
      "FIL/USDC:USDC",
      "FOGO/USDC:USDC",
      "GALA/USDC:USDC",
      "GAS/USDC:USDC",
      "GMT/USDC:USDC",
      "GOAT/USDC:USDC",
      "GRAM/USDC:USDC",
      "GRASS/USDC:USDC",
      "GRIFFAIN/USDC:USDC",
      "HBAR/USDC:USDC",
      "HEMI/USDC:USDC",
      "HMSTR/USDC:USDC",
      "HYPE/USDC:USDC",
      "HYPER/USDC:USDC",
      "ICP/USDC:USDC",
      "IMX/USDC:USDC",
      "INIT/USDC:USDC",
      "INJ/USDC:USDC",
      "IO/USDC:USDC",
      "IOTA/USDC:USDC",
      "JTO/USDC:USDC",
      "JUP/USDC:USDC",
      "KAITO/USDC:USDC",
      "KAS/USDC:USDC",
      "KBONK/USDC:USDC",
      "KLUNC/USDC:USDC",
      "KNEIRO/USDC:USDC",
      "KPEPE/USDC:USDC",
      "KSHIB/USDC:USDC",
      "LAYER/USDC:USDC",
      "LDO/USDC:USDC",
      "LINEA/USDC:USDC",
      "LIT/USDC:USDC",
      "MANTA/USDC:USDC",
      "ME/USDC:USDC",
      "MEGA/USDC:USDC",
      "MELANIA/USDC:USDC",
      "MEME/USDC:USDC",
      "MERL/USDC:USDC",
      "MET/USDC:USDC",
      "MINA/USDC:USDC",
      "MON/USDC:USDC",
      "MOODENG/USDC:USDC",
      "MORPHO/USDC:USDC",
      "MOVE/USDC:USDC",
      "NEAR/USDC:USDC",
      "NEO/USDC:USDC",
      "NIL/USDC:USDC",
      "NOT/USDC:USDC",
      "NXPC/USDC:USDC",
      "ONDO/USDC:USDC",
      "OP/USDC:USDC",
      "ORDI/USDC:USDC",
      "PAXG/USDC:USDC",
      "PENDLE/USDC:USDC",
      "PENGU/USDC:USDC",
      "PEOPLE/USDC:USDC",
      "PLUTO-ABC/USDC:USDC",
      "PNUT/USDC:USDC",
      "POL/USDC:USDC",
      "POLYX/USDC:USDC",
      "PONS/USDC:USDC",
      "POPCAT/USDC:USDC",
      "PROVE/USDC:USDC",
      "PUMP/USDC:USDC",
      "PURR/USDC:USDC",
      "PYTH/USDC:USDC",
      "RENDER/USDC:USDC",
      "RESOLV/USDC:USDC",
      "REZ/USDC:USDC",
      "RSR/USDC:USDC",
      "RUNE/USDC:USDC",
      "S/USDC:USDC",
      "SAGA/USDC:USDC",
      "SAND/USDC:USDC",
      "SCAM-CHF/USDC:USDC",
      "SCAM-EUR/USDC:USDC",
      "SKR/USDC:USDC",
      "SKY/USDC:USDC",
      "SNX/USDC:USDC",
      "SOL/USDC:USDC",
      "SOPH/USDC:USDC",
      "SPX/USDC:USDC",
      "STABLE/USDC:USDC",
      "STBL/USDC:USDC",
      "STX/USDC:USDC",
      "SUI/USDC:USDC",
      "SUPER/USDC:USDC",
      "SUSHI/USDC:USDC",
      "SYRUP/USDC:USDC",
      "TAO/USDC:USDC",
      "TEST-ABC/USDC:USDC",
      "TIA/USDC:USDC",
      "TOON-DOWNSIDE/USDC:USDC",
      "TOON-PHISH/USDC:USDC",
      "TOON-UPSIDE/USDC:USDC",
      "TRB/USDC:USDC",
      "TRUMP/USDC:USDC",
      "TURBO/USDC:USDC",
      "UMA/USDC:USDC",
      "UNIT-ES/USDC:USDC",
      "USELESS/USDC:USDC",
      "USUAL/USDC:USDC",
      "VIRTUAL/USDC:USDC",
      "VOLMEX-$EVIV/USDC:USDC",
      "VOLMEX-BVIV/USDC:USDC",
      "VOLMEX-TEST/USDC:USDC",
      "VVV/USDC:USDC",
      "W/USDC:USDC",
      "WCT/USDC:USDC",
      "WIF/USDC:USDC",
      "WLD/USDC:USDC",
      "WLFI/USDC:USDC",
      "XAI/USDC:USDC",
      "XLM/USDC:USDC",
      "XMR/USDC:USDC",
      "XPL/USDC:USDC",
      "XTEN/USDC:USDC",
      "ZEN/USDC:USDC",
      "ZETA/USDC:USDC",
      "ZK/USDC:USDC",
      "ZORA/USDC:USDC",
      "ZRO/USDC:USDC"
    ],
    "pair_blacklist": [],
    "ccxt_config": {
      "rateLimit": 500,
      "options": {
        "defaultType": "swap",
        "sandboxMode": true
      },
      "urls": {
        "api": {
          "public": "https://api.hyperliquid-testnet.xyz",
          "private": "https://api.hyperliquid-testnet.xyz"
        }
      }
    }
  },
  "pairlists": [
    {
      "method": "StaticPairList"
    }
  ],
  "bot_name": "martin-luk-hl-official-testnet",
  "internals": {
    "process_throttle_secs": 5
  },
  "timeframe": "1h",
  "webhook": {
    "enabled": true,
    "url": "http://127.0.0.1:8766/ft-webhook",
    "format": "json",
    "retries": 1,
    "retry_delay": 1,
    "entry_fill": {
      "type": "{type}",
      "trade_id": "{trade_id}",
      "exchange": "{exchange}",
      "pair": "{pair}",
      "leverage": "{leverage}",
      "direction": "{direction}",
      "amount": "{amount}",
      "open_rate": "{open_rate}",
      "current_rate": "{current_rate}",
      "stake_amount": "{stake_amount}",
      "stake_currency": "{stake_currency}",
      "base_currency": "{base_currency}",
      "quote_currency": "{quote_currency}",
      "enter_tag": "{enter_tag}",
      "sub_trade": "{sub_trade}"
    },
    "exit_fill": {
      "type": "{type}",
      "trade_id": "{trade_id}",
      "exchange": "{exchange}",
      "pair": "{pair}",
      "leverage": "{leverage}",
      "direction": "{direction}",
      "amount": "{amount}",
      "open_rate": "{open_rate}",
      "close_rate": "{close_rate}",
      "current_rate": "{current_rate}",
      "stake_amount": "{stake_amount}",
      "stake_currency": "{stake_currency}",
      "base_currency": "{base_currency}",
      "quote_currency": "{quote_currency}",
      "enter_tag": "{enter_tag}",
      "exit_reason": "{exit_reason}",
      "profit_amount": "{profit_amount}",
      "profit_ratio": "{profit_ratio}",
      "cumulative_profit": "{cumulative_profit}",
      "is_final_exit": "{is_final_exit}",
      "sub_trade": "{sub_trade}"
    }
  },
  "initial_state": "running",
  "db_url": "sqlite:////home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet/user_data/db/official-testnet.sqlite"
}
```

### 成交事件接收器

来源：`/home/ubuntu/quant-stack/repos/freq-trader/monitor/ft_event_receiver.py`

```python
"""Local-only Freqtrade fill receiver; emits JSONL for the OpenClaw stream watcher."""
from __future__ import annotations
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

OUT = Path(__file__).resolve().parent / "var" / "ft_events.jsonl"
OUT.parent.mkdir(parents=True, exist_ok=True)

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        if self.path != "/ft-webhook":
            self.send_error(404)
            return
        try:
            size = int(self.headers.get("Content-Length", "0"))
            if size <= 0 or size > 65536:
                self.send_error(413)
                return
            event = json.loads(self.rfile.read(size))
            if event.get("type") not in {"entry_fill", "exit_fill"}:
                self.send_error(400)
                return
            line = json.dumps(event, ensure_ascii=False, separators=(",", ":"))
            with OUT.open("a", encoding="utf-8") as f:
                f.write(line + "\n")
                f.flush()
            print(line, flush=True)
            self.send_response(200)
            self.end_headers()
        except (ValueError, json.JSONDecodeError):
            self.send_error(400)
    def log_message(self, *_args):
        return

ThreadingHTTPServer(("127.0.0.1", 8766), Handler).serve_forever()
```

### Binance Demo systemd 单元

来源：`/home/ubuntu/.config/systemd/user/s03-binance-demo.service`

```ini
[Unit]
Description=S03 MartinLuk Binance USD-M official demo trader
After=default.target s03-events.service
Wants=s03-events.service
StartLimitIntervalSec=600
StartLimitBurst=5

[Service]
Type=simple
WorkingDirectory=%h/quant-stack/repos/freq-trader
Environment=PYTHONUNBUFFERED=1
Environment=S03_NEWS_SOURCES=odaily,eqn
Environment=S03_HEALTH_HEARTBEAT=%h/quant-stack/repos/freq-trader/user_data/logs/binance-demo.heartbeat
Environment=S03_EVENTS_FILE=%h/quant-stack/repos/freq-trader/user_data/logs/events.json
Environment=S03_NEWS_FILE=%h/quant-stack/repos/freq-trader/user_data/logs/events.json
EnvironmentFile=%h/.config/s03/binance-futures-demo.env
ExecStart=%h/quant-stack/venvs/freq-trader/bin/python %h/quant-stack/venvs/freq-trader/bin/freqtrade trade -c user_data/config-binance-demo.json -s MartinLukPullback --userdir user_data --db-url sqlite:////home/ubuntu/quant-stack/repos/freq-trader/user_data/binance-demo.sqlite --logfile user_data/logs/binance-demo.log
Restart=on-failure
RestartSec=20
TimeoutStopSec=90
UMask=0077

[Install]
WantedBy=default.target
```

### Hyperliquid Testnet systemd 单元

来源：`/home/ubuntu/.config/systemd/user/s03-hyperliquid-testnet.service`

```ini
[Unit]
Description=S03 MartinLuk Hyperliquid official testnet trader (isolated)
After=default.target
StartLimitIntervalSec=600
StartLimitBurst=5

[Service]
Type=simple
WorkingDirectory=%h/quant-stack/experiments/martin-luk-hyperliquid-testnet
Environment=PYTHONUNBUFFERED=1
Environment=S03_NEWS_SOURCES=odaily,eqn
Environment=S03_EVENTS_FILE=%h/quant-stack/repos/freq-trader/user_data/logs/events.json
Environment=S03_NEWS_FILE=%h/quant-stack/repos/freq-trader/user_data/logs/events.json
EnvironmentFile=%h/.config/s03/hyperliquid-testnet.env
ExecStart=%h/quant-stack/venvs/freq-trader/bin/python %h/quant-stack/venvs/freq-trader/bin/freqtrade trade -c user_data/config-official-testnet.json -s MartinLukPullback --userdir user_data --db-url sqlite:////home/ubuntu/quant-stack/experiments/martin-luk-hyperliquid-testnet/user_data/db/official-testnet.sqlite --logfile user_data/logs/hyperliquid-official-testnet.log
Restart=on-failure
RestartSec=10
TimeoutStopSec=90
UMask=0077

[Install]
WantedBy=default.target
```

### 新闻采集 systemd 单元

来源：`/home/ubuntu/.config/systemd/user/s03-events.service`

```ini
[Unit]
Description=S03 local Odaily + EquationNews event collector
After=default.target

[Service]
Type=oneshot
WorkingDirectory=%h/quant-stack/repos/freq-trader
Environment=S03_NEWS_SOURCES=odaily,eqn
Environment=PYTHONUNBUFFERED=1
ExecStart=%h/quant-stack/venvs/freq-trader/bin/python -m fwresearch news collect --sources odaily,eqn --archive user_data/logs/eqn_archive --guard-out user_data/logs/events.json
TimeoutStartSec=180
UMask=0027

[Install]
WantedBy=default.target
```

### 新闻采集 timer

来源：`/home/ubuntu/.config/systemd/user/s03-events.timer`

```ini
[Unit]
Description=Collect Odaily + EquationNews every five minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
AccuracySec=30s
Unit=s03-events.service

[Install]
WantedBy=timers.target
```

## 8. 未内嵌的外部前提

- 新闻采集使用当前仓库 `fwresearch` 包（主要入口与 Odaily/EQN 逻辑哈希已列出），还依赖其余本地模块与公开 API。复制时应复制并审查**整个当前仓库工作树**，不能仅拉取 Git HEAD；文末源码只保证策略和两盘配置可逐字还原，不保证独立再实现新闻采集器。
- Freqtrade/CCXT 的程序行为、交易所测试网状态、动态市场列表、历史 K 线与账户余额随时间变化；同一配置不保证产生同一笔交易。
- 交易所端止损、部分成交、重启恢复与事件告警应按新环境重新验证；本文件本身不批准任何生产/主网部署。

