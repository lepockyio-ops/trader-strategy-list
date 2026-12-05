# ChrisCreamerFailedAuctionProxy sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `ChrisCreamerFailedAuctionProxy` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Chris Creamer 本人的足迹图/订单流日内系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `ChrisCreamerFailedAuctionProxy` 的两阶段失败拍卖价格代理、冻结中点退出计划、适配改动与部署约束。
- **策略定位与边界：** 源文件自述为 **Two-stage failed-auction price proxy, not footprint/Delta order-flow inference**（`chris_creamer/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“5 分钟线以 `t-2` 为止前 24 根平衡区（宽度 ≤ 3%）+ 第 `t-1` 根放量跌破/突破区间边界 + 第 `t` 根反转收回且到冻结中点毛空间 ≥ 1.5R + 到达冻结中点或 60 分钟退出”的纯价格代理；**未实现** DOM、足迹图（Footprint）、负 Delta / 失衡、Volume Profile POC/Value Area 与纳斯达克微型期货（MNQ）美股开盘 90 分钟专注环境。所有数值均为**未验证示例值**。
- **不含凭据与状态：** 不含 API 密钥、私钥、SQLite 数据库或实时持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `ChrisCreamerFailedAuctionProxy`（`5m` 主周期） | 保持不变（`startup_candle_count=40`，`can_short=True`）；父类仍订阅全白名单 `1d` 数据用于相关性检查 | 已核验事实 |
| `target_reached` / `decode_plan` 导入 | 顶部导入 `target_reached, decode_plan` | **`sync-v223` 已移除 `target_reached`**：已从 import 中删除；`decode_plan` 在 `sync-v223` `framework_base.py` 保留并兼容 `u=cc_mid:...` | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 将 `cc_mid:<value>` 保留在 `enter_tag` 的 `u=` 字段中 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **冻结参考平衡区：** 使用截至 `t-2` 的前 `24` 根 `5m` K 线（`shift(2).rolling(24)`）计算 `box_low`、`box_high`、`box_volume` 与 `box_mid = (box_low + box_high) / 2`，使失败 K 线（`t-1`）不会污染区间边界。平衡条件：`box_low > 0` 且 `(box_high - box_low) / box_low <= 0.03`。
- **多头两阶段失败拍卖：**
  - 失败 K（`t-1`）：`low.shift(1) < box_low`、`close.shift(1) < box_low` 且 `volume.shift(1) >= 1.5 × box_volume`。
  - 恢复 K（`t`）：`close > box_low`、`close > high.shift(1)`、`close > open`、`volume >= box_volume`（`box_volume > 0`）。
  - 空间筛选：`fw_stop = min(low[t-1], low[t]) × 0.999`，要求 `box_mid - close >= 1.5 × (close - fw_stop)`。`enter_tag` 写入 `cc_mid:<box_mid>`，`fw_entry_cap = close × 1.001`。
- **空头两阶段失败拍卖（研究扩展）：**
  - 失败 K（`t-1`）：高点与收盘均高于 `box_high` 且放量 `>= 1.5×`；恢复 K（`t`）跌回 `box_high` 下方、低于 `low.shift(1)` 收阴且量 `>= 1×`；到 `box_mid` 空间 `>= 1.5R`；`fw_stop = max(high[t-1], high[t]) × 1.001`，`fw_entry_cap = close × 0.999`。
- **退出：** `strategy_exit()` 解析 `decode_plan(trade.enter_tag)["user"]` 中冻结的 `cc_mid:<target>`，价格达到该目标返回 `creamer_proxy_mid`（绝不用最新滚动区间中点替换），或持仓满 `60` 分钟返回 `creamer_proxy_time`。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **5 分钟止损下限与成本极高敏感性：** 5 分钟两根 K 线极值止损往往远小于框架默认 `stop_min_pct = 0.8%` 而被拒绝，且 60 分钟时间退出中 0.16% 往返成本占初始风险比例极高；不得私自调低 `stop_min_pct` 造样本，应在 `base` 与 `stop_floor` 方案中透明报告拒绝率与成本占比。
- **下单方式与时延风险：** 默认 `fw_entry.mode = "auto"` 下走 `taker` 执行。注意 `5m` 周期在高频循环下（`process_throttle_secs = 5`）配合 `unfilledtimeout` 与 `delay1`（推迟整根 5m K 线）差异明显。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 审计与执行记录；保留 `cost2x`、`delay1`、`stopslip` 压力方案及 `--timeframe-detail 1m` 回测粒度（`5m` 主周期允许配 `1m` detail）。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `ChrisCreamerFailedAuctionProxy.py` 到 `user_data/strategies/`。
3. 下载 `5m`、`1d`、`1m` 数据，先比较“两阶段恢复 vs 单根收回”增量，运行 `s03ft research g0` 与 `portfolio`。
4. 测试网/模拟盘前核对 `fw_limits` 与 `fw_testnet_only: true`。

```bash
s03ft doctor --research
s03ft lab idea add --title "ChrisCreamerFailedAuctionProxy-sync-v223" \
  --hypothesis "5m平衡区两阶段失败拍卖配合冻结中点目标在扣费后存在正期望" \
  --mechanism "窄平衡区边界假突破后反向接管的均值回归" \
  --falsification "5m止损大多被0.8%下限拒绝、中点无回归价值或三项压力期望R<=0" \
  --source chris_creamer --ref "packs/chris_creamer/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；按交易所区分 `USDT` / `USDC`，记录 `creamer_proxy_mid` 与 `creamer_proxy_time` 离场分布。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/ChrisCreamerFailedAuctionProxy.py`（本文第 7 节适配版） | `28cbb1aeac4ebe104f787f7d2755f355f153632115bee48d0640ea6fd1d956eb` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/ChrisCreamerFailedAuctionProxy.py`

```python
"""Two-stage failed-auction price proxy adapted for freq-trader-framework sync-v223.

Not footprint/Delta order-flow inference; unvalidated research proxy.
"""
from __future__ import annotations

import os
import sys
from datetime import timedelta

import numpy as np
from pandas import DataFrame

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy, decode_plan  # noqa: E402


class ChrisCreamerFailedAuctionProxy(FrameworkStrategy):
    timeframe = "5m"
    startup_candle_count = 40
    can_short = True
    framework_params = {}
    box_bars = 24
    max_box_width = 0.03
    failure_volume_multiple = 1.5
    min_reward_r = 1.5
    stop_buffer = 0.001
    cap_buffer = 0.001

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
        df["box_low"] = df.low.shift(2).rolling(self.box_bars).min()
        df["box_high"] = df.high.shift(2).rolling(self.box_bars).max()
        df["box_volume"] = df.volume.shift(2).rolling(self.box_bars).mean()
        df["box_mid"] = (df.box_low + df.box_high) / 2
        df["candidate_stop"] = df.low.rolling(2).min() * (1 - self.stop_buffer)
        df["short_stop"] = df.high.rolling(2).max() * (1 + self.stop_buffer)
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = np.nan, np.nan
        if not self._pair_enabled(metadata.get("pair")):
            return df
        balanced = ((df.box_low > 0) & ((df.box_high - df.box_low) / df.box_low <= self.max_box_width))
        failure = ((df.low.shift(1) < df.box_low) & (df.close.shift(1) < df.box_low)
                   & (df.volume.shift(1) >= self.failure_volume_multiple * df.box_volume))
        recovery = ((df.close > df.box_low) & (df.close > df.high.shift(1)) & (df.close > df.open)
                    & (df.box_volume > 0) & (df.volume >= df.box_volume))
        space = ((df.close > df.candidate_stop)
                 & (df.box_mid - df.close >= self.min_reward_r * (df.close - df.candidate_stop)))
        cond = balanced & failure & recovery & space
        df.loc[cond, "enter_long"] = 1
        df.loc[cond, "enter_tag"] = df.loc[cond, "box_mid"].map(lambda v: f"cc_mid:{v:.10g}")
        df.loc[cond, "fw_stop"] = df.loc[cond, "candidate_stop"]
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * (1 + self.cap_buffer)
        failed_high = ((df.high.shift(1) > df.box_high) & (df.close.shift(1) > df.box_high)
                       & (df.volume.shift(1) >= self.failure_volume_multiple * df.box_volume))
        rejection = ((df.close < df.box_high) & (df.close < df.low.shift(1)) & (df.close < df.open)
                     & (df.box_volume > 0) & (df.volume >= df.box_volume))
        short_space = ((df.short_stop > df.close)
                       & (df.close - df.box_mid >= self.min_reward_r * (df.short_stop - df.close)))
        short = balanced & failed_high & rejection & short_space
        df.loc[short, "enter_short"] = 1
        df.loc[short, "enter_tag"] = df.loc[short, "box_mid"].map(lambda v: f"cc_mid:{v:.10g}")
        df.loc[short, "fw_stop"] = df.loc[short, "short_stop"]
        df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * (1 - self.cap_buffer)
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        plan = decode_plan(trade.enter_tag)
        user = plan.get("user", "") if plan else ""
        if user.startswith("cc_mid:"):
            try:
                target = float(user.split(":", 1)[1])
            except ValueError:
                target = np.nan
            if np.isfinite(target) and ((-1 if getattr(trade, "is_short", False) else 1) * (target - trade.open_rate) > 0) and ((-1 if getattr(trade, "is_short", False) else 1) * (current_rate - target) >= 0):
                return "creamer_proxy_mid"
        if current_time - trade.open_date_utc >= timedelta(minutes=60):
            return "creamer_proxy_time"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "ChrisCreamerFailedAuctionProxy",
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

- **证伪条件：** 扣费与三项压力后净期望 R ≤ 0；5 分钟止损大多被 `0.8%` 下限拦截；或两阶段失败拍卖并不优于单根收回基线。
- **未实现项：** DOM/Footprint/Delta 订单流、Volume Profile、主动被动成交分类及股指期货开盘 90 分钟微观环境未实现。
- **外部前提：** 同 `sync-v223` 要求；本文件不批准任何主网实盘。
