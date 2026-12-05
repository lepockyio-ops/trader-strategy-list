# ImreGamsAuctionProxy sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `ImreGamsAuctionProxy` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Imre Gams 本人的 AMT/期权组合体系，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `ImreGamsAuctionProxy` 的平衡区效率过滤、冻结中点回归退出、适配改动与部署约束。
- **策略定位与边界：** 源文件自述为 **OHLCV balanced-range reclaim proxy. No L2, options, gamma or participant inference**（`imre_gams/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“1 小时线前 24 小时平衡区（宽度 ≤ 4%、方向效率比 ≤ 0.25）+ 刺破区边界后放量收回至边缘 35% 区域内 + 到冻结中点毛空间 ≥ 1.5R + 到达冻结中点或 24 小时退出”的 OHLCV 均值回归代理；**未实现**真实参与方约束分析、Volume Profile POC/Value Area、L2 吸收、期权卖保险组合、Dealer Gamma 与期货跨品种对冲。所有数值均为**未验证示例值**。
- **不含凭据与状态：** 不含 API 密钥、私钥、SQLite 数据库或实时持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `ImreGamsAuctionProxy`（`1h` 主周期） | 保持不变（`startup_candle_count=100`，`can_short=True`）；父类仍订阅全白名单 `1d` 数据用于相关性检查 | 已核验事实 |
| `target_reached` / `decode_plan` 导入 | 顶部导入 `target_reached, decode_plan` | **`sync-v223` 已移除 `target_reached`**：已从 import 中删除；`decode_plan` 在 `sync-v223` `framework_base.py` 保留并兼容 `u=imre_mid:...` | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 将 `imre_mid:<value>` 写入 `enter_tag` 的 `u=` 字段 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **平衡与低效率过滤（`balance_hours = 24`）：** 基于此前 `24` 根 `1h` K 线（`shift(1)`）计算 `range_top`、`range_bottom`、`range_mid`、`range_width = (top - bottom) / mid`，要求 `0 < range_width <= 0.04`；方向效率比 `efficiency = abs(close[t-1] - close[t-25]) / Σ|Δclose|[t-24:t-1] <= 0.25`。
- **多头收回：** `low < range_bottom`、`close > range_bottom`、`close < range_mid` 且 `close <= range_bottom + 0.35 × (range_top - range_bottom)`、`close > open`、`volume > 1.2 × prior_volume`；`fw_stop = low × 0.999`，要求到 `range_mid` 毛空间 `>= 1.5 × (close - fw_stop)`。`enter_tag` 写入 `imre_mid:<range_mid>`，`fw_entry_cap = close × 1.001`。
- **空头拒绝（研究扩展）：** `high > range_top`、`close < range_top`、`close > range_mid` 且在顶部 35% 区域内收阴放量 `> 1.2×`；`fw_stop = high × 1.001`，`fw_entry_cap = close × 0.999`，到 `range_mid` 空间 `>= 1.5R`。
- **退出：** `strategy_exit()` 读取订单计划 `u=imre_mid:<target>` 冻结中点，价格到达返回 `imre_frozen_midpoint`（绝不随后续区间漂移）；持有满 `24` 小时返回 `imre_example_time_limit`。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **假平衡突破尾部风险：** 宏观新闻驱动单边突破前常呈低效率震荡，且该代理在平衡区边缘逆势接回，须严格依赖 `sync-v223` 宏观事件窗口守卫（`S03_EVENTS_FILE`）与新闻守卫（`S03_NEWS_FILE`），并在回测时重点排查下跌趋势中的尾部亏损是否吞噬均值回归小赢。
- **下单方式：** 默认 `fw_entry.mode = "auto"` 下走 `taker` 执行（受 `fw_entry_cap` 保护）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 审计与执行记录；保留 `cost2x`、`delay1`、`stopslip` 压力方案及 `--timeframe-detail 1m` 回测粒度。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `ImreGamsAuctionProxy.py` 到 `user_data/strategies/`。
3. 登记研究想法与样本外起点，对比“有效率过滤 vs 无效率过滤”基线，运行 `s03ft research g0` 与 `portfolio`。
4. 测试网/模拟盘前核对 `fw_limits` 与事件日历守卫。

```bash
s03ft doctor --research
s03ft lab idea add --title "ImreGamsAuctionProxy-sync-v223" \
  --hypothesis "效率比<=0.25的24h平衡区边界失败突破向冻结中点回归具有正期望" \
  --mechanism "低方向效率震荡区间的假突破均值回归" \
  --falsification "环境过滤不改善无过滤基线、单边行情尾部亏损吞噬小赢或压力方案失败" \
  --source imre_gams --ref "packs/imre_gams/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；按交易所区分 `USDT` / `USDC`，记录 `imre_frozen_midpoint` 与 `imre_example_time_limit` 离场占比。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/ImreGamsAuctionProxy.py`（本文第 7 节适配版） | `7e6cf562262487fe273cd1261f28d2231a52dc7eafc71bad234dd665b2985c5c` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/ImreGamsAuctionProxy.py`

```python
"""OHLCV balanced-range reclaim proxy adapted for freq-trader-framework sync-v223.

No L2, options, gamma or participant inference; unvalidated research proxy.
"""
from __future__ import annotations

import math
import os
import sys
import numpy as np
import pandas as pd
from pandas import DataFrame

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy, decode_plan  # noqa: E402


class ImreGamsAuctionProxy(FrameworkStrategy):
    timeframe = "1h"
    startup_candle_count = 100
    can_short = True
    framework_params = {}
    balance_hours = 24
    max_width = 0.04
    max_efficiency = 0.25
    lower_zone = 0.35
    volume_multiple = 1.2
    minimum_rr = 1.5
    stop_buffer = 0.001
    max_hours = 24

    def _pair_enabled(self, pair: str | None) -> bool:
        """Static whitelist when non-empty; allow dynamic pairlists (e.g. VolumePairList) when empty."""
        if not pair:
            return False
        config = getattr(self, "config", None) or {}
        exchange = config.get("exchange") or {}
        whitelist = exchange.get("pair_whitelist") or []
        return pair in whitelist if whitelist else True

    def populate_indicators(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        n = self.balance_hours
        df["range_top"] = df["high"].shift(1).rolling(n).max()
        df["range_bottom"] = df["low"].shift(1).rolling(n).min()
        df["range_mid"] = (df["range_top"] + df["range_bottom"]) / 2
        df["range_width"] = (df["range_top"] - df["range_bottom"]) / df["range_mid"]
        path = df["close"].diff().abs().shift(1).rolling(n).sum()
        displacement = (df["close"].shift(1) - df["close"].shift(n + 1)).abs()
        df["efficiency"] = (displacement / path.replace(0, np.nan)).where(path != 0, 0)
        df["prior_volume"] = df["volume"].shift(1).rolling(20).mean()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = np.nan, np.nan
        if not self._pair_enabled(metadata.get("pair")):
            return df
        stop = df["low"] * (1 - self.stop_buffer)
        room = df["range_mid"] - df["close"]
        risk = df["close"] - stop
        cond = ((df["range_width"] > 0) & (df["range_width"] <= self.max_width)
                & (df["efficiency"] <= self.max_efficiency)
                & (df["low"] < df["range_bottom"]) & (df["close"] > df["range_bottom"])
                & (df["close"] < df["range_mid"])
                & (df["close"] <= df["range_bottom"] + self.lower_zone * (df["range_top"] - df["range_bottom"]))
                & (df["close"] > df["open"]) & (df["volume"] > 0)
                & (df["volume"] > df["prior_volume"] * self.volume_multiple)
                & (risk > 0) & (room >= self.minimum_rr * risk))
        df.loc[cond, "enter_long"] = 1
        df.loc[cond, "enter_tag"] = df.loc[cond, "range_mid"].map(lambda x: f"imre_mid:{x:.10g}")
        df.loc[cond, "fw_stop"] = stop[cond]
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * 1.001
        short_stop = df["high"] * (1 + self.stop_buffer)
        short_risk = short_stop - df["close"]
        short_room = df["close"] - df["range_mid"]
        short = ((df["range_width"] > 0) & (df["range_width"] <= self.max_width)
                 & (df["efficiency"] <= self.max_efficiency)
                 & (df["high"] > df["range_top"]) & (df["close"] < df["range_top"])
                 & (df["close"] > df["range_mid"])
                 & (df["close"] >= df["range_top"] - self.lower_zone * (df["range_top"] - df["range_bottom"]))
                 & (df["close"] < df["open"]) & (df["volume"] > 0)
                 & (df["volume"] > df["prior_volume"] * self.volume_multiple)
                 & (short_risk > 0) & (short_room >= self.minimum_rr * short_risk))
        df.loc[short, "enter_short"] = 1
        df.loc[short, "enter_tag"] = df.loc[short, "range_mid"].map(lambda x: f"imre_mid:{x:.10g}")
        df.loc[short, "fw_stop"] = short_stop[short]
        df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * 0.999
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        plan = decode_plan(trade.enter_tag)
        if plan is not None and plan.get("user", "").startswith("imre_mid:"):
            try:
                target = float(plan["user"].split(":", 1)[1])
            except (ValueError, IndexError):
                target = float("nan")
            if math.isfinite(target) and ((-1 if getattr(trade, "is_short", False) else 1) * (target - trade.open_rate) > 0) and ((-1 if getattr(trade, "is_short", False) else 1) * (current_rate - target) >= 0):
                return "imre_frozen_midpoint"
        if current_time - trade.open_date_utc >= pd.Timedelta(hours=self.max_hours):
            return "imre_example_time_limit"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "ImreGamsAuctionProxy",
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

## 8. 证伪条件、未实现项与外部前提

- **证伪条件：** 效率比过滤不优于无过滤基线；均值回归小赢被趋势突破尾部亏损吞噬；样本外或压力方案失败。
- **未实现项：** 期权卖保险组合、Dealer Gamma、组合保证金、L2 订单流与趋势跟随子系统未实现。
- **外部前提：** 同 `sync-v223` 要求；本文件不批准任何主网实盘。
