# PradeepBondeBurst sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `PradeepBondeBurst` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Pradeep Bonde（StockBee）本人的催化剂/EP 系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `PradeepBondeBurst` 的信号定义、适配改动、快速兑现逻辑与部署规范。
- **策略定位与边界：** 源文件自述为 **Unvalidated OHLCV momentum burst; no catalyst, theme or premarket information input**（`pradeep_bonde/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“日线 50 日均线方向 + 滚动 24 小时 ±4% 动量爆发 + 放量突破前 20 小时极值 + 2R 快速兑现 80% + 10 小时均线趋势退出”的纯价格量代理；**未实现**新闻/财报催化剂识别、市场主题板块热度、美股盘前低点或 Episodic Pivot 长持体系。空头规则为研究者镜像构造，所有数值均为**未验证示例值**。
- **说明 `sync-v223` 新闻模块与本代理边界：** `sync-v223` 已新增 `fw_news.py`（`uses_news = True` 可接入 Odaily/EQN/BlockBeats 快讯列），但本代理保持 `uses_news = False`，仅作为纯 OHLCV 动量代理迁移，不把自动快讯混充 Bonde 的股票催化剂逻辑；若后续研究测试催化新闻联动，须另开研究想法并登记。
- **不含凭据与状态：** 不含 API 密钥、私钥、SQLite 数据库或实时持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的接口对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `PradeepBondeBurst`（`1h` 主周期 + `@informative("1d")`） | 保持不变（`startup_candle_count=100`，`can_short=True`） | 已核验事实 |
| `target_reached` 导入 | 顶部导入了未使用的 `target_reached` | **`sync-v223` 已移除该导出**：已从 import 中删除 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理计划编码与方向过滤 | 已核验事实 |
| 80% 分批止盈 | `take_profit_legs` 返回 `[(2.0, 0.8, "bonde_2R_eighty")]` | 与 `sync-v223` `adjust_trade_position` 完全兼容（剩余 20% 若低于最小下单名义额，后续平仓需关注交易所最小张数约束） | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **周期与日线过滤：** `1h` 主周期，`startup_candle_count = 100`；`@informative("1d")` 使用已完成日线 `SMA50`（`trend_ok = close > sma50`，`trend_short = close < sma50`）。
- **多头爆发（`bonde_burst_proxy_v1`）：** `trend_ok_1d == 1`；`return24 = close / close.shift(24) - 1 >= 0.04`（24 小时涨幅 ≥ 4%）；`close` 首次突破前 `20` 小时最高价；`volume >= 前 20 小时均量 × 1.5` 且 `close > open`、`volume > 0`。`fw_stop = 最近 3 小时最低价 × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头爆发（`bonde_short_proxy_v2`）：** `trend_short_1d == 1`；`return24 <= -0.04`；`close` 首次跌破前 `20` 小时最低价；放量 `>= 1.5×` 且收阴。`fw_stop = 最近 3 小时最高价 × 1.001`，`fw_entry_cap = close × 0.999`。
- **分批与退出：**
  - `take_profit_legs()`：达到 `2.0R` 时按市价减仓初始仓位的 `80%`（`bonde_2R_eighty`）。
  - `strategy_exit()`：剩余 `20%` 在最新已完成小时线多单 `close < SMA10` 或空单 `close > SMA10` 时返回 `bonde_momentum_lost` 请求全平。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`。
- **局部止损超限问题：** 24 小时单边爆发 ≥ 4% 后，最近 3 小时高低点距离当前收盘往往仍宽于 `stop_max_pct = 3.0%`，大量爆发信号会被护栏拒绝；不得放宽 `3.0%` 上限来凑单。
- **碎仓与最小名义额注意：** 80% 减仓后剩余 `20%` 的名义价值如果接近交易所最小下单额（尤其小账户或 Hyperliquid 10 USDC 最小名义额限制下），`bonde_momentum_lost` 平残仓或止损单维护可能受最小下单额影响，测试网验证须重点检查 80% 减仓后的交易所挂单与残仓状态。
- **下单方式：** 默认 `fw_entry.mode = "auto"` 下按 `taker` 执行（受 `fw_entry_cap` 保护）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` `fw_ops.py` 提供的版本指纹、`fw_plan`、`exec_entry` / `exec_exit` 与 `stop_missing_exit_sec = 60` 保护。
- 保留 `cost2x`、`delay1`、`stopslip` 压力方案；由于爆发后紧接的回撤/延续极敏感，回测必须使用 `--timeframe-detail 1m`。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `PradeepBondeBurst.py` 到 `user_data/strategies/`。
3. 登记研究想法与样本外起点，运行 `s03ft research g0` 与组合回测 `s03ft research portfolio --all --idea <ID> --trials base,stop_floor`。
4. 模拟盘/官方测试网前核查 `fw_limits`、`fw_testnet_only: true` 与 80% 减仓后的交易所最小名义额兼容性。

```bash
s03ft doctor --research
s03ft lab idea add --title "PradeepBondeBurst-sync-v223" \
  --hypothesis "4% 24h量价爆发配合2R快速减仓80%与SMA10尾仓追踪具有正期望" \
  --mechanism "短期动量爆发后的惯性延续与快速落袋" \
  --falsification "去催化后期望R<=0、3%止损护栏过滤掉绝大多数机会或80%分批劣于不分批" \
  --source pradeep_bonde --ref "packs/pradeep_bonde/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；需重点关注 `bonde_2R_eighty` 分批减仓与后续 `bonde_momentum_lost` 清仓事件，按 `(exchange, trade_id, event_type, order_id)` 去重。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/PradeepBondeBurst.py`（本文第 7 节适配版） | `d21a38aa48481129c9236500f13e1c4be948c65bf142fe6677c21ffbdeb4e876` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/PradeepBondeBurst.py`

```python
"""Unvalidated OHLCV momentum burst adapted for freq-trader-framework sync-v223.

No catalyst, theme or premarket information input; unvalidated research proxy.
"""
from __future__ import annotations

import os
import sys

from pandas import DataFrame
from freqtrade.strategy import informative

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy  # noqa: E402


class PradeepBondeBurst(FrameworkStrategy):
    timeframe = "1h"
    startup_candle_count = 100
    can_short = True
    framework_params = {}
    burst_return = 0.04
    breakout_period = 20
    volume_multiple = 1.5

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
        df["trend_ok"] = (df["close"] > df["sma50"]).astype(int)
        df["trend_short"] = (df["close"] < df["sma50"]).astype(int)
        return df

    def populate_indicators(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["exit_sma"] = df["close"].rolling(10).mean()
        df["return24"] = df["close"] / df["close"].shift(24) - 1
        df["breakout"] = df["high"].shift(1).rolling(self.breakout_period).max()
        df["volume_mean"] = df["volume"].shift(1).rolling(20).mean()
        df["stop_low"] = df["low"].rolling(3).min()
        df["breakdown"] = df["low"].shift(1).rolling(self.breakout_period).min()
        df["stop_high"] = df["high"].rolling(3).max()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = float("nan"), float("nan")
        if not self._pair_enabled(metadata.get("pair")) or "trend_ok_1d" not in df:
            return df
        cross = (df["close"] > df["breakout"]) & (df["close"].shift(1) <= df["breakout"].shift(1))
        cond = (cross & (df["return24"] >= self.burst_return)
                & (df["volume"] >= df["volume_mean"] * self.volume_multiple)
                & df["trend_ok_1d"].eq(1) & (df["close"] > df["open"])
                & (df["volume"] > 0))
        df.loc[cond, ["enter_long", "enter_tag"]] = (1, "bonde_burst_proxy_v1")
        df.loc[cond, "fw_stop"] = df.loc[cond, "stop_low"] * 0.999
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * 1.001
        if "trend_short_1d" in df:
            breakdown = ((df["close"] < df["breakdown"])
                         & (df["close"].shift(1) >= df["breakdown"].shift(1)))
            short = (breakdown & (df["return24"] <= -self.burst_return)
                     & (df["volume"] >= df["volume_mean"] * self.volume_multiple)
                     & df["trend_short_1d"].eq(1) & (df["close"] < df["open"]) & (df["volume"] > 0))
            df.loc[short, ["enter_short", "enter_tag"]] = (1, "bonde_short_proxy_v2")
            df.loc[short, "fw_stop"] = df.loc[short, "stop_high"] * 1.001
            df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * 0.999
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def take_profit_legs(self, trade):
        return [(2.0, 0.8, "bonde_2R_eighty")]

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if last_row is not None and ((-1 if getattr(trade, "is_short", False) else 1) * (last_row.get("close", float("nan")) - last_row.get("exit_sma", float("nan"))) < 0):
            return "bonde_momentum_lost"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "PradeepBondeBurst",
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

- **证伪条件：** 扣费与压力方案后样本外期望 R ≤ 0；收益仅靠单次极端行情爆发；80% 分批减仓显著降低期望；或 3% 护栏导致样本不足。
- **未实现项：** 催化剂新闻定性、行业主题轮动、盘前扫描与 EP 长线计划未实现。
- **外部前提：** 同 `sync-v223` 要求，80% 减仓后的残余仓位在实盘/测试网需满足交易所最小名义额限制；本文件不构成任何上线批准。
