# TraderMayneWeeklyHL sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `TraderMayneWeeklyHL` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Trader Mayne 本人的原版系统，也不是已通过 G0–G9 研究门槛的策略；此前旧分支上的有限 G0 抽查仅属 v1 历史，不能沿用于当前双向版本与 `sync-v223`。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `TraderMayneWeeklyHL` 的信号定义、适配改动、风控约束、模拟/测试网配置与部署审计顺序。
- **策略定位与边界：** 源文件自述为 **Mayne-inspired research proxy, not his disclosed system**（`trader_mayne/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“高周期结构 + 周初（UTC 周一至周三）更高低点/更低高点回调 + 小时线恢复突破”的 OHLCV 机械化结构；**未实现**订单块（Order Blocks）、FVG、流动性扫掠（liquidity sweeps）精确定义、周线独立过滤、周期抄底或现货长期配置。所有数值阈值均为**未验证示例值**。
- **环境与资金口径：** `sync-v223` 默认 `config.json` 与 `config-sim-*.json` 均为 `dry_run=true`（本地回测/模拟）；官方模拟盘（`config-testnet-binance.json`、`config-testnet-hyperliquid.json` 等）为 `dry_run=false` 且强制开启 `"fw_testnet_only": true`（由 `fw_venue.py` 校验只连测试网端点，禁止改为实盘）。Binance 测试环境使用测试 USDT，Hyperliquid 使用测试 USDC，盘口深度、资金费率周期与止损订单类型不可视为同条件。
- **不含凭据与状态：** 本文不含任何 API 密钥、钱包私钥、现有持仓数据库或交易所状态。严禁将多套并行实例指向同一 SQLite 数据库或同一账户而未做风险隔离。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**（不存在在线 systemd 进程、实盘/测试网持仓或 SQLite 账本）。以下列出从 `trader-strategy-list` v2（原框架基线 `e79e10fe`）迁移到 `freq-trader-framework` `sync-v223` 的接口与运行差异：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `TraderMayneWeeklyHL`（`1h` 主周期 + `@informative("1d")`） | 保持不变（`startup_candle_count=240`，`can_short=True`） | 已核验事实 |
| `target_reached` 引用 | 从 `framework_base` 导入 `target_reached` | **`sync-v223` 已移除该导出**：改为策略内局部 `_target_reached(trade, current_rate, target_r)`，读取 `trade.get_custom_data("stop_px")` 计算 2R | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为参照 `sync-v223` `MartinLukPullback.py` 实现 `_pair_enabled()`（静态白名单检查；空列表全市场配置返回 `True`） | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：`populate_entry_trend()` 直接返回原始 `df`，由 `FrameworkStrategy.advise_entry()` 统一编码 `enter_tag` 并按 `fw_trade_direction` / `fw_pair_directions` 过滤方向 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` 内置示例值（0.5% / 1.5% / 0.8 / 30d） | **`sync-v223` 无默认值（全 `None`）**：`risk_per_trade` 与 `max_open_risk` 必须在配置文件 `fw_limits` 填写，否则 `bot_start()` 拒绝启动；`corr_threshold` 与 `max_hold_days` 默认关闭 | 已核验事实 |
| 最大并行持仓 | 原框架默认 `max_open_trades = 3` | `sync-v223` 各配置默认 `max_open_trades = -1`（受 `max_open_risk` 总风险约束）；如需限制笔数须在配置显式设定 | 已核验事实 |
| 运行配置快照 | 无线上实例 | 待用户配置 `fw_limits` 并选定 `config.json` / `config-sim-*.json` / `config-testnet-*.json` 后启动 | 未知（未运行） |

## 3. 运行机制

### 信号与退出

- **周期与预热：** `1h` 主周期，启动需要 `240` 根 `1h` K 线；`@informative("1d")` 日线结构需 `pivot_radius = 2`（严格左右各 2 根确认，确认后才在当日收盘暴露 `last_high` / `last_low` / `previous_high` / `previous_low`，绝不回填历史拐点）。
- **多头信号（`mayne_weekly_hl_v1`）：** 日线 `bull_structure_1d == 1`（`last_high > previous_high`、`last_low > previous_low` 且 `close > last_low`）；UTC 周内必须包含周一 `00:00` 起始 K 线（`full_week_start`）；当前 K 线开盘与收盘均在周一至周三（`early_week`）；本周累计 `week_low < week_open` 且 `week_low > last_low_1d`；小时收盘首次突破此前 `6` 根 `high` 最大值、收阳且 `volume > 0`。同周仅取首个合格候选；`fw_stop = week_low × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头信号（`mayne_weekly_lh_v2`，v2 研究扩展，未经本人规则背书）：** 日线 `bear_structure_1d == 1`（`last_high < previous_high`、`last_low < previous_low` 且 `close < last_high`）；`full_week_start` 且 `early_week`；`week_high > week_open` 且 `week_high < last_high_1d`；小时收盘首次跌破此前 `6` 根 `low` 最小值、收阴且 `volume > 0`。同周仅取首个合格候选；`fw_stop = week_high × 1.001`，`fw_entry_cap = close × 0.999`。
- **退出：** `populate_exit_trend` 不主动发退出信号，无 `take_profit_legs` 分批；`strategy_exit()` 读取已绑定的 `stop_px`，当价格达到 `2.0R`（多头 `mayne_2R_long`、空头 `mayne_2R_short`）时请求全平。因为依赖 Freqtrade 轮询与扣费/资金费，实际净 R 不等于 `2.0`。具体条件以第 7 节完整源码为准。

### 风控、定仓与输入

- **必填风控参数（`fw_limits`，用户设定）：** `sync-v223` 中 `FW_DEFAULTS` 的 `risk_per_trade`、`max_open_risk`、`corr_threshold`、`max_hold_days` 均为 `None`。启动前必须在配置 `"fw_limits"` 显式设定 `risk_per_trade` 与 `max_open_risk`（例如回测前先用 `s03ft lab limits` 测量，但测量值不是建议值）；`corr_threshold`（建议如多币并行时自行设定）与 `max_hold_days`（如 `30`）按需要决定是否开启。
- **继承框架护栏（示例值）：** 止损距离 `stop_min_pct = 0.8%`、`stop_max_pct = 3.0%`、`stop_min_mode = "skip"`、`better_fill_policy = "widen"`、`max_position_leverage = 30`、`liq_to_stop_multiple = 3.0`、`round_trip_cost = 0.0016`、`funding_est = 0.003`、`funding_cap_frac_of_stop = 0.2`。单仓名义价值不超过权益 1 倍。
- **策略特有结构约束：** 周内累计 `week_low` / `week_high` 距离入场价在周中可能超过 `3.0%` 上限而被框架护栏拒绝，这是预期保护行为，不得放宽 `stop_max_pct` 凑单。
- **入场下单模式（`fw_entry`）：** 策略未写入 `fw_entry_price` / `fw_entry_mode`，在 `sync-v223` 默认 `"fw_entry": {"mode": "auto"}` 下以 `taker` 方式（受 `fw_entry_cap` 与 `custom_price_max_distance_ratio = 0.05` 限制）提交；3 分钟未成交由框架撤单。
- **交易所端止损与事件守卫：** Binance 支持 `stoploss: "market"`（触发按 `mark`），Hyperliquid 仅支持 `stoploss: "limit"`（跳空时靠框架 `fw_stop_crossed` 市价兜底）。实盘/测试网默认开启宏观事件日历守卫（`S03_EVENTS_FILE`）与新闻守卫（`S03_NEWS_FILE`）。

### 启动审计、执行记录与信号新鲜度

- **`sync-v223` 内置运维审计（`fw_ops.py`）：** 启动时 `bot_start()` 调用 `version_info()` 打印策略/框架代码哈希与最终生效参数哈希；成交后 `_bind_stop()` 写入 `fw_version`、`fw_plan`、`fw_init_risk` 到交易自定义数据；`order_filled()` 写入 `exec_entry` / `exec_exit`（设置 `S03_EXEC_LOG` 时追加 JSONL）；交易所端止损缺失超过 `stop_missing_exit_sec = 60` 秒触发 `fw_no_exchange_stop` 市价离场。
- **信号新鲜度与压力方案：** 默认 `ignore_buying_expired_candle_after = 0`（沿用 Freqtrade 默认），`unfilledtimeout.entry = 60` 分钟硬上限。研究回测必须保留 `cost2x`、`delay1`、`stopslip` 全部三项压力方案，且推荐 `--timeframe-detail 1m`（回测时若仅用 1h 无法反映同小时内止损与 2R 的先后顺序）。

## 4. 环境、部署与安全适配顺序

1. **环境准备：** 在独立目录或隔离主机准备 Python `>= 3.12`、Freqtrade `2026.10`、CCXT、pandas；克隆 `freq-trader-framework` 并检出 `sync-v223` 分支，执行 `pip install -e ".[trade,test]"`。
2. **文件部署与独立状态：** 将第 7 节 `TraderMayneWeeklyHL.py` 复制到 `user_data/strategies/TraderMayneWeeklyHL.py`，与 `sync-v223` 自带的 `framework_base.py`、`fw_*.py` 同目录放置。为不同交易所/测试账户建独立 SQLite DB 与日志路径，严禁两进程共享同一数据库。
3. **研究登记与回测先行（强制顺序）：**
   - 登记想法与样本外起点：`s03ft lab idea add ...` → `s03ft lab idea holdout --id <ID> --start <YYYYMMDD>`。
   - 下载含 `1d`（相关性与日线结构）、`1h`（信号）、`1m`（撮合明细）的历史数据，运行 `s03ft research g0` 与 `s03ft research portfolio --all --idea <ID> --trials base,stop_floor`。
4. **模拟盘与测试网切换：**
   - 本地无密钥模拟：`s03ft sim pairs --exchange okx` → `s03ft sim data ...` → 传入含 `fw_limits` 的配置后运行 `s03ft sim backtest` / `sim dryrun`。
   - 官方测试网：配置仅放 `0600` env 文件；运行 `s03ft testnet check --exchange <binance|hyperliquid> --online` 验证端点；确认 `fw_testnet_only: true` 与 `fw_limits` 已填后启动。实盘配置默认 `initial_state: "paused"`，需人工 `/start` 恢复开仓。

```bash
# 只读自检与研究验证示例命令
s03ft doctor --research
s03ft lab idea add --title "TraderMayneWeeklyHL-sync-v223" \
  --hypothesis "日线结构过滤下的周初回调恢复在主流永续存在净正期望" \
  --mechanism "高周期趋势延续中的周初流动性回撤与结构确认" \
  --falsification "扣费与三项压力后样本外期望R<=0或主要收益来自单一牛市" \
  --source trader_mayne --ref "packs/trader_mayne/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- `sync-v223` 通过 `monitor/run_monitor.py alerts` 监控告警、通过 `monitor/run_monitor.py gate`（`127.0.0.1:8765`）提供只读 `/status` 与 `/pause` 代理，配合 `deploy/ft-api.json` 的 webhook 与 `S03_EXEC_LOG` 记录 `entry_fill` / `exit_fill`。
- 若接入参考移交包同款外部通知链路，必须按交易所与结算单位（Binance `USDT` vs Hyperliquid `USDC`）严格区分字段，去重键至少包含 `(exchange, trade_id, event_type)`，不得虚构标记价或强平价；通知模块故障不得影响 Freqtrade 止损与退出逻辑。

## 6. 依赖清单与文件校验（sync-v223 基线）

下列 `sync-v223` 框架文件哈希为本次对 `freq-trader-framework/tree/sync-v223` 实测计算值；`TraderMayneWeeklyHL.py` 为第 7 节适配文件对应哈希（复制到目标仓库后可用 `sha256sum` 复核）：

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/TraderMayneWeeklyHL.py`（本文第 7 节适配版） | `41ba524628ab1eefa8c9e1627fb1eb23a5a33b22d6a584e5dff00ba5aabbd894` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_news.py`（`sync-v223`） | `bb6485d1d36cfd197712084dfcabaa73411a0e946561710b1cd7dbb651b2e088` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_sessions.py`（`sync-v223`） | `91d139da0c867599fdd2b8fb1bc810e9a33cfb20d7797422483d85fbbe797c1d` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223` 默认模板） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |
| `user_data/config-testnet-binance.json`（`sync-v223`） | `69e39a27e3a8e1076beae89ec073e2ad7c8318181dc22aa8978a91924f289e9c` |
| `user_data/config-testnet-hyperliquid.json`（`sync-v223`） | `4df6f47992d2992196e1af701f772b79eb8b9304908fc9924236d4e031033057` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/TraderMayneWeeklyHL.py`

```python
"""Trader Mayne-inspired research proxy adapted for freq-trader-framework sync-v223.

Not Mayne's disclosed system or validated for live trading. Spec: docs/TraderMayneWeeklyHL.md.
All thresholds are unvalidated examples; fw_limits must be configured in config*.json.
"""
from __future__ import annotations

import math
import os
import sys

import pandas as pd
from pandas import DataFrame
from freqtrade.strategy import informative

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy  # noqa: E402


def _target_reached(trade, current_rate: float, target_r: float) -> bool:
    stop = trade.get_custom_data("stop_px")
    if stop is None or not math.isfinite(float(stop)):
        return False
    stop_px = float(stop)
    if getattr(trade, "is_short", False):
        if trade.open_rate >= stop_px:
            return False
        target = trade.open_rate - target_r * (stop_px - trade.open_rate)
        return current_rate <= target
    if trade.open_rate <= stop_px:
        return False
    target = trade.open_rate + target_r * (trade.open_rate - stop_px)
    return current_rate >= target


def confirmed_structure(dataframe: DataFrame, radius: int = 2) -> DataFrame:
    """Record each strict pivot at its confirmation time, never at the historical pivot."""
    df = dataframe.copy()
    for field, high in (("high", True), ("low", False)):
        series = df[field]
        candidate = series.shift(radius)
        left = series.shift(radius + 1).rolling(radius)
        right = series.rolling(radius)
        valid = ((candidate > left.max()) & (candidate > right.max()) if high else
                 (candidate < left.min()) & (candidate < right.min()))
        event = candidate.where(valid)
        df[f"pivot_{field}"] = event
        df[f"last_{field}"] = event.ffill()
        df[f"previous_{field}"] = event.ffill().shift(1).where(valid).ffill()
    df["bull_structure"] = (
        (df["last_high"] > df["previous_high"])
        & (df["last_low"] > df["previous_low"])
        & (df["close"] > df["last_low"])
    ).astype(int)
    df["bear_structure"] = ((df["last_high"] < df["previous_high"])
                            & (df["last_low"] < df["previous_low"])
                            & (df["close"] < df["last_high"])).astype(int)
    return df


class TraderMayneWeeklyHL(FrameworkStrategy):
    timeframe = "1h"
    startup_candle_count = 240
    can_short = True
    framework_params = {}  # Deliberately inherit all framework risk/venue settings.
    pivot_radius = 2
    recovery_hours = 6
    stop_buffer = 0.001
    entry_cap_buffer = 0.001
    target_r = 2.0

    def _pair_enabled(self, pair: str | None) -> bool:
        """Static whitelist when non-empty; allow dynamic pairlists (e.g. VolumePairList) when empty."""
        if not pair:
            return False
        config = getattr(self, "config", None) or {}
        exchange = config.get("exchange") or {}
        whitelist = exchange.get("pair_whitelist") or []
        return pair in whitelist if whitelist else True

    @informative("1d")
    def populate_indicators_1d(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        return confirmed_structure(dataframe, self.pivot_radius)

    def populate_indicators(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        dates = pd.to_datetime(df["date"], utc=True)
        day = dates.dt.normalize()
        week = day - pd.to_timedelta(dates.dt.dayofweek, unit="D")
        df["mayne_week"] = week
        df["week_low"] = df["low"].groupby(week).cummin()
        df["week_open"] = df["open"].groupby(week).transform("first")
        df["full_week_start"] = dates.groupby(week).transform("first").eq(week)
        close_dates = dates + pd.Timedelta(hours=1)
        df["early_week"] = (dates.dt.dayofweek <= 2) & (close_dates.dt.dayofweek <= 2)
        df["recovery_high"] = df["high"].shift(1).rolling(self.recovery_hours).max()
        df["week_high"] = df["high"].groupby(week).cummax()
        df["recovery_low"] = df["low"].shift(1).rolling(self.recovery_hours).min()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"] = 0
        df["enter_tag"] = ""
        df["fw_stop"] = float("nan")
        df["fw_entry_cap"] = float("nan")
        if not self._pair_enabled(metadata.get("pair")):
            return df
        if not {"bull_structure_1d", "last_low_1d"}.issubset(df.columns):
            return df  # Missing higher-timeframe data must not turn into permission.
        cross = ((df["close"] > df["recovery_high"])
                 & (df["close"].shift(1) <= df["recovery_high"].shift(1)))
        candidate = (
            df["full_week_start"] & df["early_week"]
            & df["bull_structure_1d"].eq(1)
            & (df["week_low"] > df["last_low_1d"])
            & (df["week_low"] < df["week_open"])
            & cross & (df["close"] > df["open"]) & (df["volume"] > 0)
        ).fillna(False)
        # First eligible candidate, not first fill: deterministic even if a guard rejects it.
        first = candidate & candidate.groupby(df["mayne_week"]).cumsum().eq(1)
        df.loc[first, "enter_long"] = 1
        df.loc[first, "enter_tag"] = "mayne_weekly_hl_v1"
        df.loc[first, "fw_stop"] = df.loc[first, "week_low"] * (1 - self.stop_buffer)
        df.loc[first, "fw_entry_cap"] = df.loc[first, "close"] * (1 + self.entry_cap_buffer)
        if {"bear_structure_1d", "last_high_1d"}.issubset(df.columns):
            breakdown = ((df["close"] < df["recovery_low"])
                         & (df["close"].shift(1) >= df["recovery_low"].shift(1)))
            short_candidate = (df["full_week_start"] & df["early_week"] & df["bear_structure_1d"].eq(1)
                               & (df["week_high"] < df["last_high_1d"])
                               & (df["week_high"] > df["week_open"])
                               & breakdown & (df["close"] < df["open"]) & (df["volume"] > 0)).fillna(False)
            first_short = short_candidate & short_candidate.groupby(df["mayne_week"]).cumsum().eq(1)
            df.loc[first_short, "enter_short"] = 1
            df.loc[first_short, "enter_tag"] = "mayne_weekly_lh_v2"
            df.loc[first_short, "fw_stop"] = df.loc[first_short, "week_high"] * (1 + self.stop_buffer)
            df.loc[first_short, "fw_entry_cap"] = df.loc[first_short, "close"] * (1 - self.entry_cap_buffer)
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if _target_reached(trade, current_rate, self.target_r):
            return "mayne_2R_short" if getattr(trade, "is_short", False) else "mayne_2R_long"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "TraderMayneWeeklyHL",
  "fw_limits": {
    "risk_per_trade": null,
    "max_open_risk": null,
    "corr_threshold": null,
    "max_hold_days": null
  },
  "fw_trade_direction": "both",
  "fw_pair_directions": {}
}
```

> 注：以上 `fw_limits` 保留 `null`，运行前必须由用户按账户承受度与回测结果显式填写 `risk_per_trade` 与 `max_open_risk`；测试网配置（`config-testnet-*.json`）须保留 `"fw_testnet_only": true`，模拟配置（`config-sim-*.json`）须保留 `"fw_sim_only": true`。

## 8. 证伪条件、未实现项与外部前提

- **证伪条件：** 扣费及三项压力（`cost2x` / `delay1` / `stopslip`）后样本外期望 R ≤ 0；周初（周一至周三）过滤并不优于全周无过滤对照组；主要利润集中于单一牛市波段；或周内止损大多超过 `3%` 护栏导致有效样本严重不足（< 30 笔判“证据不足”）。
- **未实现项：** 周线独立过滤、Order Block / FVG 识别、流动性扫掠微观确认、长期现货周期定投与资金费套利均不在本代码范围内。
- **外部前提：** `sync-v223` 仍依赖本地新闻/事件采集（`S03_EVENTS_FILE` / `S03_NEWS_FILE`）、交易所测试网与动态市场可用性；Hyperliquid 仅返回最近 5,000 根历史 K 线且只支持限价止损；本文件不批准任何主网实盘运行。
