# BrianShannonAVWAP sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `BrianShannonAVWAP` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Brian Shannon 本人的完整交易系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `BrianShannonAVWAP` 的信号定义、因果锚定计算、适配改动与运维约束。
- **策略定位与边界：** 源文件自述为 **OHLCV AVWAP confirmation proxy. All parameters are unvalidated examples**（`brian_shannon/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理以“日线 SMA50 及 5 日斜率 + 因果确认的 1h 摆动低点/高点典型价 AVWAP + 站回/跌破 AVWAP 与近 3 小时高低点突破 + 1R 兑现 1/3 + 结构跌破退出”作代理；**未实现**逐笔成交 VWAP、多锚点优先级（财报/选举/年线锚点）、股票基本面、加密急跌零碎接单例外以及原版动态上移结构止损。
- **不含凭据与状态：** 不含 API 密钥、私钥、持仓数据库或实时账户状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `BrianShannonAVWAP`（`1h` 主周期 + `@informative("1d")`） | 保持不变（`startup_candle_count=240`，`can_short=True`） | 已核验事实 |
| `target_reached` 导入 | 顶部导入了未使用的 `target_reached` | **`sync-v223` 已移除该导出**：已从 import 中删除 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理计划编码与方向过滤 | 已核验事实 |
| 1/3 分批与退出 | `take_profit_legs` 返回 `[(1.0, 1 / 3, "shannon_first_third")]`，`strategy_exit` 检查结构跌破 | 与 `sync-v223` 完全兼容（保留“分批后不上移止损”的框架级简化） | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **因果 AVWAP 构造（`confirmed_low_avwap`）：** 严格仅在右侧 `pivot_radius = 2` 根小时 K 线收盘后，才确认 `2` 小时前的摆动低点/高点锚点；确认后从锚点起累加 `(H+L+C)/3 × volume` 与 `volume`，且仅在确认行及之后暴露 `avwap` / `high_avwap`，绝不向锚点当日回填。`avwap_anchor` 使用秒级时间戳，确保前置历史截断后锚点标识语义清晰（但注意：若滚动窗口过短导致错过最近一次锚点，重算起点会不同，需在 G7 实测验证）。
- **多头入场（`shannon_avwap_proxy_v1`）：** 日线 `trend_ok_1d == 1`（`close > sma50` 且 `sma50 >= sma50.shift(5)`）；当前与前一行锚点相同；前一收盘 `<= 前一 AVWAP`，当前收盘 `> 当前 AVWAP` 且 `AVWAP >= 前一 AVWAP`；当前收盘突破前 `3` 小时高点、`close > open`、`volume > 0`。`fw_stop = 最近 6 小时低点 × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头入场（`shannon_short_proxy_v2`，研究扩展）：** 日线 `trend_short_1d == 1`；相同高点锚点下，前一收盘 `>= 前一 high_avwap`，当前阴线跌破 `high_avwap` 且 `high_avwap` 不升，并跌破前 `3` 小时低点。`fw_stop = 最近 6 小时高点 × 1.001`，`fw_entry_cap = close × 0.999`。
- **分批与退出：**
  - `take_profit_legs()`：达到 `1.0R` 时兑现初始仓位的 `1/3`（`shannon_first_third`）。
  - `strategy_exit()`：多单在最新已完成小时收盘**同时**低于 `avwap` 与 `prior_low`（前 6 小时低点）时返回 `shannon_structure_failed` 请求全平；空单在收盘**同时**高于 `high_avwap` 与 `prior_high` 时请求全平。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **锚点截断与 G7 重启敏感性：** 因为 `confirmed_low_avwap` 依次遍历传入的 `DataFrame`，若实盘只拉取有限根 K 线且最近一个确认拐点在窗口外，或不同数据源成交量口径差异（如 Hyperliquid testnet 与主网成交量分布不同），AVWAP 值与锚点会出现偏移，G7 模拟对照必须验证滚动窗口长度充足（`startup_candle_count = 240`）。
- **下单方式：** 默认 `fw_entry.mode = "auto"` 下按 `taker` 执行（受 `fw_entry_cap` 保护）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 审计与执行记录；保留 `cost2x`、`delay1`、`stopslip` 压力方案及 `--timeframe-detail 1m` 回测粒度。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `BrianShannonAVWAP.py` 到 `user_data/strategies/`。
3. 登记研究想法与样本外起点，先与“同结构但去掉 AVWAP 条件”的对照组比较，再跑 `s03ft research g0` 与 `portfolio`。
4. 测试网/模拟盘须填好 `fw_limits`，运行 `s03ft doctor` 与 `s03ft testnet check --online`。

```bash
s03ft doctor --research
s03ft lab idea add --title "BrianShannonAVWAP-sync-v223" \
  --hypothesis "日线趋势中由因果摆动点锚定的AVWAP转强确认具有正期望且优于无AVWAP基线" \
  --mechanism "典型价量加权平均成本区域确认后的趋势恢复" \
  --falsification "加入AVWAP不改善扣费后净期望，或样本外/压力方案期望R<=0" \
  --source brian_shannon --ref "packs/brian_shannon/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；1/3 分批平仓（`shannon_first_third`）与最终结构退出（`shannon_structure_failed`）会分次触发 `exit_fill`，通知端须按订单 ID 与事件类型区分部分止盈和全部平仓。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/BrianShannonAVWAP.py`（本文第 7 节适配版） | `a7e656c3d35442d619578709bec92cc68fc12b9c4d51cb1cf8caca1cf3b80ed0` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/BrianShannonAVWAP.py`

```python
"""OHLCV AVWAP confirmation proxy adapted for freq-trader-framework sync-v223.

All parameters are unvalidated examples; OHLCV typical-price AVWAP != tick VWAP.
"""
from __future__ import annotations

import os
import sys
import numpy as np
import pandas as pd
from pandas import DataFrame
from freqtrade.strategy import informative

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy  # noqa: E402


def confirmed_low_avwap(dataframe: DataFrame, radius: int = 2, high_anchor: bool = False) -> DataFrame:
    """Only expose a candidate's AVWAP after its right-hand confirmation bars close."""
    df = dataframe.copy()
    low = df["high"] if high_anchor else df["low"]
    candidate = low.shift(radius)
    pivot = (((candidate > low.shift(radius + 1).rolling(radius).max())
              & (candidate > low.rolling(radius).max())) if high_anchor else
             ((candidate < low.shift(radius + 1).rolling(radius).min())
              & (candidate < low.rolling(radius).min())))
    price = (df["high"] + df["low"] + df["close"]) / 3
    volume = df["volume"].clip(lower=0).fillna(0)
    pv = (price * volume).cumsum().to_numpy()
    vv = volume.cumsum().to_numpy()
    averages, anchors = np.full(len(df), np.nan), np.full(len(df), np.nan)
    anchor = None
    for i in range(len(df)):
        if bool(pivot.iloc[i]):
            anchor = i - radius
        if anchor is not None:
            base_pv = pv[anchor - 1] if anchor else 0
            base_v = vv[anchor - 1] if anchor else 0
            denom = vv[i] - base_v
            averages[i] = (pv[i] - base_pv) / denom if denom > 0 else np.nan
            # Timestamp, not a row count, remains stable when prior data is truncated.
            anchors[i] = pd.Timestamp(df["date"].iloc[anchor]).value / 1e9
    df["avwap"], df["avwap_anchor"] = averages, anchors
    return df


class BrianShannonAVWAP(FrameworkStrategy):
    timeframe = "1h"
    startup_candle_count = 240
    can_short = True
    framework_params = {}
    pivot_radius = 2
    recovery_hours = 3
    stop_hours = 6
    stop_buffer = 0.001
    entry_cap_buffer = 0.001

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
        df = dataframe.copy()
        df["sma50"] = df["close"].rolling(50).mean()
        df["trend_ok"] = ((df["close"] > df["sma50"])
                          & (df["sma50"] >= df["sma50"].shift(5))).astype(int)
        df["trend_short"] = ((df["close"] < df["sma50"]) & (df["sma50"] <= df["sma50"].shift(5))).astype(int)
        return df

    def populate_indicators(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = confirmed_low_avwap(dataframe, self.pivot_radius)
        df["recovery_high"] = df["high"].shift(1).rolling(self.recovery_hours).max()
        df["related_low"] = df["low"].rolling(self.stop_hours).min()
        df["prior_low"] = df["low"].shift(1).rolling(self.stop_hours).min()
        high = confirmed_low_avwap(dataframe, self.pivot_radius, high_anchor=True)
        df["high_avwap"], df["high_avwap_anchor"] = high["avwap"], high["avwap_anchor"]
        df["recovery_low"] = df["low"].shift(1).rolling(self.recovery_hours).min()
        df["related_high"] = df["high"].rolling(self.stop_hours).max()
        df["prior_high"] = df["high"].shift(1).rolling(self.stop_hours).max()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = np.nan, np.nan
        if not self._pair_enabled(metadata.get("pair")) or "trend_ok_1d" not in df:
            return df
        same_anchor = df["avwap_anchor"].eq(df["avwap_anchor"].shift(1))
        cond = (same_anchor & df["trend_ok_1d"].eq(1)
                & (df["close"].shift(1) <= df["avwap"].shift(1))
                & (df["close"] > df["avwap"])
                & (df["avwap"] >= df["avwap"].shift(1))
                & (df["close"] > df["recovery_high"])
                & (df["close"] > df["open"]) & (df["volume"] > 0))
        df.loc[cond, ["enter_long", "enter_tag"]] = (1, "shannon_avwap_proxy_v1")
        df.loc[cond, "fw_stop"] = df.loc[cond, "related_low"] * (1 - self.stop_buffer)
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * (1 + self.entry_cap_buffer)
        if "trend_short_1d" in df:
            same_high = df["high_avwap_anchor"].eq(df["high_avwap_anchor"].shift(1))
            short = (same_high & df["trend_short_1d"].eq(1)
                     & (df["close"].shift(1) >= df["high_avwap"].shift(1))
                     & (df["close"] < df["high_avwap"])
                     & (df["high_avwap"] <= df["high_avwap"].shift(1))
                     & (df["close"] < df["recovery_low"]) & (df["close"] < df["open"])
                     & (df["volume"] > 0))
            df.loc[short, ["enter_short", "enter_tag"]] = (1, "shannon_short_proxy_v2")
            df.loc[short, "fw_stop"] = df.loc[short, "related_high"] * (1 + self.stop_buffer)
            df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * (1 - self.entry_cap_buffer)
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def take_profit_legs(self, trade):
        return [(1.0, 1 / 3, "shannon_first_third")]

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if getattr(trade, "is_short", False):
            if last_row is not None and (last_row.get("close", np.nan) > last_row.get("high_avwap", np.nan)
                                         and last_row.get("close", np.nan) > last_row.get("prior_high", np.nan)):
                return "shannon_structure_failed"
            return None
        if last_row is not None and (last_row.get("close", np.nan) < last_row.get("avwap", np.nan)
                                     and last_row.get("close", np.nan) < last_row.get("prior_low", np.nan)):
            return "shannon_structure_failed"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "BrianShannonAVWAP",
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

- **证伪条件：** AVWAP 过滤相比无 AVWAP 结构突破无增量净期望；优势依赖事后挑选锚点；样本外或压力测试不通过；或有限历史重算导致重启不一致。
- **未实现项：** 逐笔成交 VWAP、跨市场资金盘口、事件/财报日锚点、加密接急跌例外与动态上移止损未实现。
- **外部前提：** 同 `sync-v223` 要求，实盘/测试网需独立事件/新闻文件及充足小时历史；本文件不批准主网运行。
