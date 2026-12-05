# PeterBrandtRectangle sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `PeterBrandtRectangle` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Peter Brandt 本人的经典图表与风控全系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `PeterBrandtRectangle` 的信号定义、日线时间退出规则、适配改动与部署约束。
- **策略定位与边界：** 源文件自述为 **Daily rectangle proxy; not Brandt's full chart-reading process. Example thresholds**（`peter_brandt/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“前 42 个完整日线水平矩形 + 宽度 ≤ 15% + 边界各至少 2 次接近（0.5% 容差）+ 收盘突破/跌破 + 3R / 连续 2 个完整亏损日 / UTC 周五亏损退出”的机械化代理；**未实现**周线/日线双周期主观图形筛选、三角形/头肩顶等其余经典形态、COT 持仓报告、移动止损及全账户财富管理。所有数值均为**未验证示例值**。
- **不含凭据与状态：** 不含 API 密钥、私钥、SQLite 数据库或实时持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `PeterBrandtRectangle`（`1d` 主周期） | 保持不变（`startup_candle_count=100`，`can_short=True`）；父类仍自动订阅全白名单 `1d` 数据用于相关性检查 | 已核验事实 |
| `target_reached` 引用 | 从 `framework_base` 导入 `target_reached` | **`sync-v223` 已移除该导出**：改为策略内 `_target_reached(trade, current_rate, target_r)`，读取 `stop_px` 判定 3R 离场 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理计划编码与方向过滤 | 已核验事实 |
| 时区安全保护 | 原 `pd.Timestamp(last_row["date"])` 与 `trade.open_date_utc` 直接相减 | **`sync-v223` 适配加固**：新增 `_utc_ts()` 统一转为 UTC-aware Timestamp，防止测试或模拟传入 naive/aware 混用时报 `TypeError` | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **矩形边界构造：** 使用当前日线之前 `42` 根已完成日线（`shift(1)`）定义 `box_top = max(high)`、`box_bottom = min(low)`、`box_width = (box_top - box_bottom) / box_bottom`；要求 `0 < box_width <= 0.15`，且此前窗口中至少 `2` 根高点处于 `box_top × 0.995` 上方、至少 `2` 根低点处于 `box_bottom × 1.005` 下方。
- **多头入场（`brandt_rectangle_proxy_v1`）：** 满足上述矩形条件且 `close` 首次严格突破 `box_top × 1.001`、收阳、`volume > 0`。`fw_stop = box_bottom × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头入场（`brandt_short_proxy_v2`，研究扩展）：** 满足上述矩形条件且 `close` 首次严格跌破 `box_bottom × 0.999`、收阴、`volume > 0`。`fw_stop = box_top × 1.001`，`fw_entry_cap = close × 0.999`。
- **三段优先退出（`strategy_exit`，在父类止损/异常/最长持仓之后检查）：**
  1. 达到 `3.0R`（多头 `brandt_example_3R_long`、空头 `brandt_example_3R_short`）；
  2. 存在至少两根从开仓时间之后开始并已收盘的完整日线，且连续两日毛收盘均处于亏损侧（多单 `< open_rate`，空单 `> open_rate`），返回 `brandt_two_losing_days`；
  3. 最新已完成 UTC 周五日线（从开仓之后开始）毛收盘处于亏损侧，返回 `brandt_losing_utc_friday`。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **宽矩形拒单率极高：** 6 周（42 日）日线矩形的反向边界止损（宽度可达 15%）在绝大多数情形下都会超过框架默认的 `stop_max_pct = 3.0%` 上限而被护栏拒绝。这是模型已知的硬约束，**严禁**私自放大 `stop_max_pct` 或把止损缩至矩形内部无关位置。
- **下单方式：** 默认 `fw_entry.mode = "auto"` 下走 `taker` 执行（受 `fw_entry_cap` 保护）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 审计与执行记录；保留 `cost2x`、`delay1`、`stopslip` 压力方案及 `--timeframe-detail 1m` 回测粒度。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `PeterBrandtRectangle.py` 到 `user_data/strategies/`。
3. 登记研究想法与样本外起点（需足够多日线历史），运行 `s03ft research g0` 与 `s03ft research portfolio`，首先报告信号触发数量及因 `stop_max_pct = 3.0%` 被拒比例。
4. 测试网/模拟盘前确认 `fw_limits` 已填与 `fw_testnet_only: true`。

```bash
s03ft doctor --research
s03ft lab idea add --title "PeterBrandtRectangle-sync-v223" \
  --hypothesis "42日矩形突破配合3R及两亏损日/周五亏损退出在3%止损护栏内可产生独立正期望" \
  --mechanism "经典水平区间突破后的风险不对称性与弱势时间止损" \
  --falsification "样本量不足30笔、时间退出持续截断大赢家或扣费/压力期望R<=0" \
  --source peter_brandt --ref "packs/peter_brandt/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；区分 `USDT` / `USDC` 与各类退出原因（`brandt_example_3R_*`、`brandt_two_losing_days`、`brandt_losing_utc_friday`、`fw_stop_crossed`），通知故障不影响实盘/测试网止损保护。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/PeterBrandtRectangle.py`（本文第 7 节适配版） | `360c5d152c82017a7a0214eafd678613abf40967ed1b22bdaea58f39c9ced92b` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/PeterBrandtRectangle.py`

```python
"""Daily rectangle proxy adapted for freq-trader-framework sync-v223.

Not Brandt's full chart-reading process; all thresholds are unvalidated examples.
"""
from __future__ import annotations

import math
import os
import sys
import numpy as np
import pandas as pd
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


def _utc_ts(val) -> pd.Timestamp:
    ts = pd.Timestamp(val)
    return ts.tz_localize("UTC") if ts.tzinfo is None else ts.tz_convert("UTC")


class PeterBrandtRectangle(FrameworkStrategy):
    timeframe = "1d"
    startup_candle_count = 100
    can_short = True
    framework_params = {}
    rectangle_days = 42
    max_width = 0.15
    touch_tolerance = 0.005
    min_touches = 2
    breakout_buffer = 0.001
    stop_buffer = 0.001
    target_r = 3.0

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
        hi = df["high"].shift(1).rolling(self.rectangle_days)
        lo = df["low"].shift(1).rolling(self.rectangle_days)
        df["box_top"], df["box_bottom"] = hi.max(), lo.min()
        df["box_width"] = (df["box_top"] - df["box_bottom"]) / df["box_bottom"]
        df["top_touches"] = hi.apply(lambda x: np.sum(x >= x.max() * (1 - self.touch_tolerance)), raw=True)
        df["bottom_touches"] = lo.apply(lambda x: np.sum(x <= x.min() * (1 + self.touch_tolerance)), raw=True)
        df["prior_close"] = df["close"].shift(1)
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = np.nan, np.nan
        if not self._pair_enabled(metadata.get("pair")):
            return df
        level = df["box_top"] * (1 + self.breakout_buffer)
        cond = ((df["box_width"] > 0) & (df["box_width"] <= self.max_width)
                & (df["top_touches"] >= self.min_touches) & (df["bottom_touches"] >= self.min_touches)
                & (df["close"] > level) & (df["close"].shift(1) <= level.shift(1))
                & (df["close"] > df["open"]) & (df["volume"] > 0))
        df.loc[cond, ["enter_long", "enter_tag"]] = (1, "brandt_rectangle_proxy_v1")
        df.loc[cond, "fw_stop"] = df.loc[cond, "box_bottom"] * (1 - self.stop_buffer)
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * 1.001
        lower_level = df["box_bottom"] * (1 - self.breakout_buffer)
        short = ((df["box_width"] > 0) & (df["box_width"] <= self.max_width)
                 & (df["top_touches"] >= self.min_touches) & (df["bottom_touches"] >= self.min_touches)
                 & (df["close"] < lower_level) & (df["close"].shift(1) >= lower_level.shift(1))
                 & (df["close"] < df["open"]) & (df["volume"] > 0))
        df.loc[short, ["enter_short", "enter_tag"]] = (1, "brandt_short_proxy_v2")
        df.loc[short, "fw_stop"] = df.loc[short, "box_top"] * (1 + self.stop_buffer)
        df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * 0.999
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if _target_reached(trade, current_rate, self.target_r):
            return "brandt_example_3R_short" if getattr(trade, "is_short", False) else "brandt_example_3R_long"
        if last_row is None or pd.isna(last_row.get("date")):
            return None
        day = _utc_ts(last_row["date"])
        opened = _utc_ts(trade.open_date_utc)
        # Count only complete daily candles that began after the actual fill.
        if day - pd.Timedelta(days=1) >= opened and ((-1 if getattr(trade, "is_short", False) else 1) * (last_row.get("close", np.nan) - trade.open_rate) < 0):
            if ((-1 if getattr(trade, "is_short", False) else 1) * (last_row.get("prior_close", np.nan) - trade.open_rate) < 0):
                return "brandt_two_losing_days"
        if day >= opened and day.dayofweek == 4 and ((-1 if getattr(trade, "is_short", False) else 1) * (last_row.get("close", np.nan) - trade.open_rate) < 0):
            return "brandt_losing_utc_friday"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "PeterBrandtRectangle",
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

- **证伪条件：** 3% 止损护栏过滤掉绝大多数候选导致样本不足；时间退出反复截断本可走远的大赢家；失败突破与费用吞噬全部净期望；或三项压力方案不通过。
- **未实现项：** 周线主观识别、三角形/楔形等非矩形形态、COT 与跨账户财富配置未实现。
- **外部前提：** 同 `sync-v223` 要求；本文件不构成任何上线批准。
