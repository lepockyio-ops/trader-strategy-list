# CarmineRosatoReclaimProxy sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `CarmineRosatoReclaimProxy` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Carmine Rosato 本人的订单流系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `CarmineRosatoReclaimProxy` 的信号定义、适配改动、日内时间退出与风控约束。
- **策略定位与边界：** 源文件自述为 **Causal OHLCV rejection proxy; does not observe absorption or trader identity**（`carmine_rosato/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“15 分钟线刺破前 20 根极值后强力收回 + 影线 ≥ 50% + 成交量 ≥ 1.5× 前 20 根均量 + SMA50 5 根非逆势过滤 + 2R 或 8 小时退出”的 OHLCV 代理；**未实现**盘口买卖成交分类、被动吸收、补单/撤单追踪或被困交易者账户识别，也不包含实时盘中未收盘入场。所有数值均为**未验证示例值**。
- **不含凭据与状态：** 不含 API 密钥、私钥、SQLite 数据库或实时持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `CarmineRosatoReclaimProxy`（`15m` 主周期） | 保持不变（`startup_candle_count=60`，`can_short=True`）；父类仍订阅全白名单 `1d` 数据用于相关性检查 | 已核验事实 |
| `target_reached` 引用 | 从 `framework_base` 导入 `target_reached` | **`sync-v223` 已移除该导出**：改为策略内 `_target_reached(trade, current_rate, target_r)`，读取 `stop_px` 判定 2R 离场 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理计划编码与方向过滤 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **周期与指标：** `15m` 主周期，`startup_candle_count = 60`；`prior_support` 与 `prior_resistance` 均采用 `shift(1).rolling(20)` 排除当前 K 线；`nonfalling = sma50 >= sma50.shift(5)`，`nonrising = sma50 <= sma50.shift(5)`。
- **多头收回（`carmine_reclaim_proxy_v1`）：** `low < prior_support`、`close > prior_support`、`close > open`、`nonfalling`、下影占全振幅 `(min(open, close) - low) / (high - low) >= 0.5`、`volume >= 1.5 × prior_volume`（`prior_volume > 0`）。`fw_stop = low × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头拒绝（`carmine_short_proxy_v2`，研究扩展）：** `high > prior_resistance`、`close < prior_resistance`、`close < open`、`nonrising`、上影占全振幅 `>= 0.5`、`volume >= 1.5 × prior_volume`。`fw_stop = high × 1.001`，`fw_entry_cap = close × 0.999`。
- **退出：** 无分批止盈；`strategy_exit()` 在达到 `2.0R` 时返回 `carmine_proxy_2R_long` / `carmine_proxy_2R_short`，或在持仓满 `8` 小时后返回 `carmine_proxy_time` 请求全平。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **15 分钟窄止损过滤与费用敏感：** 长下/上影线 K 线的 `15m` 止损距离经常窄于框架 `stop_min_pct = 0.8%` 而被拒绝（需在 `base` 与 `stop_floor` 方案之间对比）；同时高换手短线对往返成本（`round_trip_cost` 0.16% 示例值）及滑点极度敏感。
- **下单方式：** 默认 `fw_entry.mode = "auto"` 下走 `taker` 执行（受 `fw_entry_cap` 限制）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 审计与执行记录；保留 `cost2x`、`delay1`、`stopslip` 压力方案及 `--timeframe-detail 1m` 回测粒度。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `CarmineRosatoReclaimProxy.py` 到 `user_data/strategies/`。
3. 下载 `15m`、`1d`、`1m` 数据，登记想法与样本外起点后运行 `s03ft research g0` 与 `s03ft research portfolio --all --idea <ID> --trials base,stop_floor`。
4. 测试网/模拟盘前确认 `fw_limits` 已填与 `fw_testnet_only: true`。

```bash
s03ft doctor --research
s03ft lab idea add --title "CarmineRosatoReclaimProxy-sync-v223" \
  --hypothesis "15m支撑阻力刺破后放量长影线收回在扣费与8小时时间退出下存在正期望" \
  --mechanism "短线流动性扫掠后的价格拒绝与均值恢复" \
  --falsification "影线/放量过滤不优于普通收回，或扣费及三项压力后期望R<=0" \
  --source carmine_rosato --ref "packs/carmine_rosato/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；按交易所与结算币种区分，去重键含 `(exchange, trade_id, event_type)`。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/CarmineRosatoReclaimProxy.py`（本文第 7 节适配版） | `26616cc5ded908d7dfaedb040da06976b7b544d80391cb77864905c5503bf74d` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/CarmineRosatoReclaimProxy.py`

```python
"""Causal OHLCV rejection proxy adapted for freq-trader-framework sync-v223.

Does not observe absorption, order flow or trader identity; unvalidated research proxy.
"""
from __future__ import annotations

import math
import os
import sys
from datetime import timedelta

import numpy as np
from pandas import DataFrame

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


class CarmineRosatoReclaimProxy(FrameworkStrategy):
    timeframe = "15m"
    startup_candle_count = 60
    can_short = True
    framework_params = {}
    support_bars = 20
    volume_multiple = 1.5
    wick_fraction = 0.5
    stop_buffer = 0.001
    cap_buffer = 0.001
    target_r = 2.0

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
        df["prior_support"] = df.low.shift(1).rolling(self.support_bars).min()
        df["prior_volume"] = df.volume.shift(1).rolling(20).mean()
        span = (df.high - df.low).replace(0, np.nan)
        df["lower_wick_fraction"] = (df[["open", "close"]].min(axis=1) - df.low) / span
        df["sma50"] = df.close.rolling(50).mean()
        df["nonfalling"] = df.sma50 >= df.sma50.shift(5)
        df["prior_resistance"] = df.high.shift(1).rolling(self.support_bars).max()
        df["upper_wick_fraction"] = (df.high - df[["open", "close"]].max(axis=1)) / span
        df["nonrising"] = df.sma50 <= df.sma50.shift(5)
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = np.nan, np.nan
        if not self._pair_enabled(metadata.get("pair")):
            return df
        cond = ((df.low < df.prior_support) & (df.close > df.prior_support)
                & (df.close > df.open) & df.nonfalling
                & (df.lower_wick_fraction >= self.wick_fraction)
                & (df.prior_volume > 0) & (df.volume >= self.volume_multiple * df.prior_volume))
        df.loc[cond, ["enter_long", "enter_tag"]] = [1, "carmine_reclaim_proxy_v1"]
        df.loc[cond, "fw_stop"] = df.loc[cond, "low"] * (1 - self.stop_buffer)
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * (1 + self.cap_buffer)
        short = ((df.high > df.prior_resistance) & (df.close < df.prior_resistance)
                 & (df.close < df.open) & df.nonrising
                 & (df.upper_wick_fraction >= self.wick_fraction)
                 & (df.prior_volume > 0) & (df.volume >= self.volume_multiple * df.prior_volume))
        df.loc[short, ["enter_short", "enter_tag"]] = [1, "carmine_short_proxy_v2"]
        df.loc[short, "fw_stop"] = df.loc[short, "high"] * (1 + self.stop_buffer)
        df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * (1 - self.cap_buffer)
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if _target_reached(trade, current_rate, self.target_r):
            return "carmine_proxy_2R_short" if getattr(trade, "is_short", False) else "carmine_proxy_2R_long"
        if current_time - trade.open_date_utc >= timedelta(hours=8):
            return "carmine_proxy_time"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "CarmineRosatoReclaimProxy",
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

- **证伪条件：** 扣费与三项压力后净期望 R ≤ 0；15 分钟止损大多低于 `0.8%` 下限导致有效交易过少；或优势仅存在于特定高波动单边期。不能以本 OHLCV 代理证伪交易员本人的订单流能力。
- **未实现项：** L2 盘口、主动买卖成交量（Delta/Footprint）、补撤单与日内美股期货交易时段未实现。
- **外部前提：** 同 `sync-v223` 要求；本文件不批准任何主网实盘。
