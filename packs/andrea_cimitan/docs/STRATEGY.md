# AndreaCimitanORB sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `AndreaCimitanORB` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Andrea Cimitan 本人的 MBO/大单气泡/期权卖方组合系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `AndreaCimitanORB` 的纽约时钟开盘区间（ORB）代理、时区/日历边界、适配改动与部署约束。
- **策略定位与边界：** 源文件自述为 **NY-clock crypto ORB proxy; no L2, trade bubbles, options or exchange holiday calendar**（`andrea_cimitan/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“纽约时间（`America/New_York` 周一至周五）09:30–09:45 完整 3 根 5m 区间 + 09:45–11:30 放量（≥ 1.2× 前 20 根均量）首次突破/跌破 + 2R 或 16:00 纽约时间/跨日退出”的价格量代理；**未实现** MBO 逐单、大单成交气泡、期权卖方波动率组合以及 NYSE 交易所节假日/提前收盘日历（策略内仅用周一至周五纽约时钟；但 `sync-v223` 若启用 `us_equity` / `auto_tradfi` 则框架层会对股票永续强制应用 `NyseCalendar` 节假日表）。所有数值均为**未验证示例值**。
- **不含凭据与状态：** 不含 API 密钥、私钥、SQLite 数据库或实时持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `AndreaCimitanORB`（`5m` 主周期） | 保持不变（`startup_candle_count=300`，`can_short=True`）；父类仍订阅全白名单 `1d` 数据用于相关性检查 | 已核验事实 |
| `target_reached` 引用 | 从 `framework_base` 导入 `target_reached` | **`sync-v223` 已移除该导出**：改为策略内 `_target_reached(trade, current_rate, target_r)`，读取 `stop_px` 判定 2R 离场 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理计划编码与方向过滤 | 已核验事实 |
| 时区安全保护 | 原 `pd.Timestamp(current_time).tz_convert("America/New_York")` | **`sync-v223` 适配加固**：新增 `_ny_ts()`，统一兼容 naive-UTC 与 aware Timestamp 再转纽约时间 | 已核验事实 |
| 与 `sync-v223` 美股模块交互 | 原框架无 `fw_assets` | 若在全市场配置（`auto_tradfi = true`）运行，`us_equity` 默认 `entry_after_open_min = 15` 恰好对应 09:45 纽约时间，但节假日会由框架 `NyseCalendar` 拦截美股永续而加密币仍按周一至周五跑 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **纽约开盘区间因果构造：** 将 UTC 时间按 `America/New_York` 转换（自动处理冬令时 14:30 UTC / 夏令时 13:30 UTC），仅周一至周五。区间必须严格包含 09:30、09:35、09:40 开盘的三根 `5m` K 线，且无缺失值、无零成交量、无重复时间戳（`orb_complete == True`）。仅累计已出现区间棒的 `high` / `low`。
- **交易窗口与多空入场：** 仅在 `09:45 <= minute < 11:30`（且收盘 `<= 11:30` 纽约时间）寻找突破；每个纽约交易日每个方向只取首个合格候选（被风控拒绝不补发）。
  - 多头（`andrea_orb_proxy_v1`）：`close` 首次突破 `orb_high`、`close > open`、`volume >= 1.2 × prior_volume`。`fw_stop = orb_low × 0.999`，`fw_entry_cap = close × 1.001`。
  - 空头（`andrea_short_proxy_v2`，研究扩展）：`close` 首次跌破 `orb_low`、`close < open`、`volume >= 1.2 × prior_volume`。`fw_stop = orb_high × 1.001`，`fw_entry_cap = close × 0.999`。
- **退出：** `strategy_exit()` 在达到 `2.0R` 时返回 `andrea_orb_2R_long` / `andrea_orb_2R_short`；或在当前纽约日期大于开仓纽约日期或纽约小时 `>= 16` 时返回 `andrea_orb_session_end` 请求当日收盘退出。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **窄 ORB 止损被拒与 `tzdata` 依赖：** 15 分钟开盘区间高度在加密平静时段常低于框架 `stop_min_pct = 0.8%` 而被拒绝；运行容器/系统必须具备完整 IANA 时区数据（Python `zoneinfo` / `tzdata`）。
- **下单方式：** 默认 `fw_entry.mode = "auto"` 下走 `taker` 执行（受 `fw_entry_cap` 保护）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 审计与执行记录；保留 `cost2x`、`delay1`、`stopslip` 压力方案及 `--timeframe-detail 1m` 回测粒度，评估需按夏令时/冬令时分别分组汇报。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`、确保 `tzdata` 可用）。
2. 复制第 7 节 `AndreaCimitanORB.py` 到 `user_data/strategies/`。
3. 下载 `5m`、`1d`、`1m` 数据，登记研究想法与样本外起点后，运行 `s03ft research g0` 与 `portfolio`。
4. 测试网/模拟盘前核对 `fw_limits`、`fw_testnet_only: true` 与夏冬令时时间窗口切换。

```bash
s03ft doctor --research
s03ft lab idea add --title "AndreaCimitanORB-sync-v223" \
  --hypothesis "纽约09:30-09:45 15m开盘区间放量突破在2R/16:00退出下具有正期望" \
  --mechanism "美股现金开盘流动性注入时段的日内区间突破" \
  --falsification "该窗口并不稳健优于其他时钟窗口、量过滤无增益或三项压力期望R<=0" \
  --source andrea_cimitan --ref "packs/andrea_cimitan/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；按交易所区分 `USDT` / `USDC`，分别统计 `andrea_orb_2R_*` 与 `andrea_orb_session_end` 离场占比。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/AndreaCimitanORB.py`（本文第 7 节适配版） | `658f76ccf56fbf0a847f8b9bfd3d7a5dad57f02540874f0bbcc3272f1962a4c8` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_sessions.py`（`sync-v223`） | `91d139da0c867599fdd2b8fb1bc810e9a33cfb20d7797422483d85fbbe797c1d` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/AndreaCimitanORB.py`

```python
"""NY-clock crypto ORB proxy adapted for freq-trader-framework sync-v223.

No L2, trade bubbles, options or exchange holiday calendar; unvalidated research proxy.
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


def _ny_ts(val) -> pd.Timestamp:
    ts = pd.Timestamp(val)
    utc = ts.tz_localize("UTC") if ts.tzinfo is None else ts.tz_convert("UTC")
    return utc.tz_convert("America/New_York")


class AndreaCimitanORB(FrameworkStrategy):
    timeframe = "5m"
    startup_candle_count = 300
    can_short = True
    framework_params = {}
    volume_multiple = 1.2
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
        ny = pd.to_datetime(df.date, utc=True).dt.tz_convert("America/New_York")
        session = ny.dt.strftime("%Y-%m-%d")
        minute = ny.dt.hour * 60 + ny.dt.minute
        opening = minute.isin([570, 575, 580]) & (ny.dt.dayofweek < 5)
        df["ny_session"] = session
        df["orb_high"] = df.high.where(opening).groupby(session).cummax().groupby(session).ffill()
        df["orb_low"] = df.low.where(opening).groupby(session).cummin().groupby(session).ffill()
        count = opening.astype(int).groupby(session).cumsum()
        has_start = minute.eq(570).where(opening, False).groupby(session).cummax()
        missing_bar = df[["open", "high", "low", "close"]].isna().any(axis=1)
        bad_volume = (opening & (~df.volume.gt(0) | missing_bar)).astype(int).groupby(session).cumsum()
        duplicates = pd.MultiIndex.from_arrays([session, minute]).duplicated()
        bad_duplicates = (opening & duplicates).astype(int).groupby(session).cumsum()
        df["orb_complete"] = (count == 3) & has_start & bad_volume.eq(0) & bad_duplicates.eq(0)
        close_ny = ny + pd.Timedelta(minutes=5)
        close_minute = close_ny.dt.hour * 60 + close_ny.dt.minute
        df["orb_window"] = ((minute >= 585) & (minute < 690)
                            & (close_minute <= 690) & (ny.dt.dayofweek < 5))
        df["prior_volume"] = df.volume.shift(1).rolling(20).mean()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = np.nan, np.nan
        if not self._pair_enabled(metadata.get("pair")):
            return df
        cross = (df.close > df.orb_high) & (df.close.shift(1) <= df.orb_high)
        candidate = (df.orb_complete & df.orb_window & cross & (df.close > df.open)
                     & (df.prior_volume > 0) & (df.volume >= self.volume_multiple * df.prior_volume))
        first = candidate & candidate.groupby(df.ny_session).cumsum().eq(1)
        df.loc[first, ["enter_long", "enter_tag"]] = [1, "andrea_orb_proxy_v1"]
        df.loc[first, "fw_stop"] = df.loc[first, "orb_low"] * (1 - self.stop_buffer)
        df.loc[first, "fw_entry_cap"] = df.loc[first, "close"] * (1 + self.cap_buffer)
        breakdown = (df.close < df.orb_low) & (df.close.shift(1) >= df.orb_low)
        short_candidate = (df.orb_complete & df.orb_window & breakdown & (df.close < df.open)
                           & (df.prior_volume > 0) & (df.volume >= self.volume_multiple * df.prior_volume))
        first_short = short_candidate & short_candidate.groupby(df.ny_session).cumsum().eq(1)
        df.loc[first_short, ["enter_short", "enter_tag"]] = [1, "andrea_short_proxy_v2"]
        df.loc[first_short, "fw_stop"] = df.loc[first_short, "orb_high"] * (1 + self.stop_buffer)
        df.loc[first_short, "fw_entry_cap"] = df.loc[first_short, "close"] * (1 - self.cap_buffer)
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if _target_reached(trade, current_rate, self.target_r):
            return "andrea_orb_2R_short" if getattr(trade, "is_short", False) else "andrea_orb_2R_long"
        now = _ny_ts(current_time)
        opened = _ny_ts(trade.open_date_utc)
        if now.date() > opened.date() or now.hour >= 16:
            return "andrea_orb_session_end"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "AndreaCimitanORB",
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

- **证伪条件：** 纽约开盘时钟窗口在加密货币上不稳健优于其他时钟窗口；放量过滤无增益；5 分钟窄区间大多被 `0.8%` 下限拒绝；或扣费及压力测试期望 R ≤ 0。
- **未实现项：** MBO 逐单、大单气泡、期权卖方波动率风险溢价组合及加密专有假日表未实现。
- **外部前提：** 同 `sync-v223` 要求，且系统需具备最新 `tzdata`；本文件不批准任何主网实盘。
