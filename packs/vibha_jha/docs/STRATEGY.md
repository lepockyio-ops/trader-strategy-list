# VibhaJhaTrend sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `VibhaJhaTrend` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Vibha Jha 本人的成长股/TQQQ 系统，也不是已通过 G0–G9 验证的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `VibhaJhaTrend` 的信号定义、适配改动、分批止盈与风控约束。
- **策略定位与边界：** 源文件自述为 **Crypto trend/partial-exit proxy, not CAN SLIM, TQQQ or a fundamental growth system**（`vibha_jha/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“日线 50/200 均线趋势过滤 + 60 日新高/新低突破 + 2R 减仓 50% + 跌破/站上 20 日均线全平”的价格代理；**未实现**企业成长基本面研究、CAN SLIM 选股、TQQQ 每日复位杠杆产品特性及“指数波段切向领先个股”的账户轮动机制。空头规则为研究者镜像构造，所有数值均为**未验证示例值**。
- **环境与资金口径：** `sync-v223` 默认 `config.json` 与 `config-sim-*.json` 为 `dry_run=true`；官方测试网为 `dry_run=false` + `"fw_testnet_only": true`。Binance 与 Hyperliquid 结算货币、深度及止损订单类型不同。
- **不含凭据与状态：** 不含 API 密钥、私钥、持仓数据库或实时账户状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**。从 `trader-strategy-list` v2 迁移至 `sync-v223` 的具体对照如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `VibhaJhaTrend`（`1d` 主周期，无额外 `@informative`） | 保持不变（`startup_candle_count=220`，`can_short=True`）；父类仍自动订阅全白名单 `1d` 数据用于相关性检查 | 已核验事实 |
| `target_reached` 导入 | 顶部导入了未使用的 `target_reached` | **`sync-v223` 已移除该导出**：已从 import 中删除 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，支持静态白名单与全市场动态白名单 | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理计划编码与方向过滤 | 已核验事实 |
| 分批止盈接口 | `take_profit_legs(self, trade)` 返回 `[(2.0, 0.5, "vibha_2R_half")]` | 与 `sync-v223` `adjust_trade_position`（`TP_MAX_ATTEMPTS = 3`，允许 2% 合约取整误差）完全兼容 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` | **`sync-v223` 必填**：必须显式填写 `risk_per_trade` 与 `max_open_risk` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **周期与预热：** `1d` 主周期，`startup_candle_count = 220`（需至少 `200` 根已完成日线以计算 `SMA200`）。
- **多头入场（`vibha_trend_proxy_v1`）：** `(sma50 > sma200) & (sma50 > sma50.shift(5)) & (close > sma50)`；当前日线收盘首次严格突破前 `60` 日最高价（`high.shift(1).rolling(60).max()`），且 `close > open`、`volume > 0`。`fw_stop = 最近 3 日最低价 × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头入场（`vibha_short_proxy_v2`，研究扩展）：** `(sma50 < sma200) & (sma50 < sma50.shift(5)) & (close < sma50)`；当前日线收盘首次严格跌破前 `60` 日最低价，且 `close < open`、`volume > 0`。`fw_stop = 最近 3 日最高价 × 1.001`，`fw_entry_cap = close × 0.999`。
- **分批与离场：**
  - `take_profit_legs()`：当价格达到绑定风险 `2.0R` 时，由框架 `adjust_trade_position()` 按市价减仓初始仓位的 `50%`（标签 `vibha_2R_half`）；**止损不随分批上移保本**（这是框架级简化）。
  - `strategy_exit()`：当最新已完成日线多单 `close < SMA20` 或空单 `close > SMA20` 时返回 `vibha_trend_lost` 请求全平剩余仓位。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填风控（`fw_limits`）：** 须由用户在配置中设定 `risk_per_trade` 与 `max_open_risk`；`max_hold_days` 在 `sync-v223` 默认为 `null`（关闭），若研究长波段或需防长期占仓须自行决定是否设置（原框架示例为 30 天）。
- **日线止损宽度限制：** 3 日日线结构止损在趋势品种上极易超过框架默认 `stop_max_pct = 3.0%` 上限而被拒绝，这是结构特性；应实测统计拒绝率，不可为了制造成交而随意改近结构止损。
- **资金费与分批成本：** 长期持仓的 8 小时/1 小时资金费积累可能显著侵蚀净收益；框架定仓的 `funding_est` 仅预留 10 天（且上限不超过止损距离 20%），长持仓回测必须结合历史资金费数据审计。
- **Hyperliquid 数据限制：** `VibhaJhaTrend` 需要 `220` 根日线预热；Hyperliquid 公开接口每个周期最多返回 5,000 根（1d 足够，但若配合 `--timeframe-detail 1m` 则 1m 仅覆盖约 3.47 天！因此跨多年 `1d` 回测在 Hyperliquid 细周期诊断受限，优先用 OKX/Binance 历史数据做研究验证）。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` 的 `fw_ops.py` 审计链（`version_info()`、`fw_version`、`fw_plan`、`fw_init_risk`、`exec_entry` / `exec_exit`、`stop_missing_exit_sec = 60`）。
- 保留 `cost2x`、`delay1`、`stopslip` 压力方案；分批减仓在 `sync-v223` 中按实际已平数量占比判断是否完成，若连续 3 次下单失败（如低于最小下单额）会跳过该档并记日志告警。

## 4. 环境、部署与安全适配顺序

1. 检出 `freq-trader-framework` `sync-v223`（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `VibhaJhaTrend.py` 到 `user_data/strategies/`。
3. 登记研究想法与样本外起点（需提前 220+ 天下载 `1d` 数据）；运行 `s03ft research g0` 与 `s03ft research portfolio --all --idea <ID> --trials base,stop_floor`。
4. 测试网部署前检查 `s03ft testnet check --online`、确认 `fw_limits` 已配置及 `initial_state` 策略。

```bash
s03ft doctor --research
s03ft lab idea add --title "VibhaJhaTrend-sync-v223" \
  --hypothesis "日线多空均线排列与60日突破结合2R半仓止盈在加密永续具正期望" \
  --mechanism "趋势过滤后的中期突破与分批兑现" \
  --falsification "分批不优于全仓持有、资金费吞噬收益或样本外/压力期望R<=0" \
  --source vibha_jha --ref "packs/vibha_jha/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py` 与 `S03_EXEC_LOG`；需特别留意部分平仓（`vibha_2R_half`）与最终平仓（`vibha_trend_lost`）会产生多条 `exit_fill` 事件，外部通知端按 `(exchange, trade_id, event_type, order_id)` 或事件序号区分减仓与清仓，避免重复或漏报。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/VibhaJhaTrend.py`（本文第 7 节适配版） | `9a77e59014f953959f3e5137f51a41c7aaf8b82f41faa77b6899c592fa26b6ec` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/VibhaJhaTrend.py`

```python
"""Crypto trend/partial-exit proxy adapted for freq-trader-framework sync-v223.

Not CAN SLIM, TQQQ or a fundamental growth system; unvalidated research proxy.
"""
from __future__ import annotations

import os
import sys

from pandas import DataFrame

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from framework_base import FrameworkStrategy  # noqa: E402


class VibhaJhaTrend(FrameworkStrategy):
    timeframe = "1d"
    startup_candle_count = 220
    can_short = True
    framework_params = {}
    breakout_period = 60
    stop_period = 3
    exit_period = 20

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
        for n in (50, 200):
            df[f"sma{n}"] = df["close"].rolling(n).mean()
        df["exit_sma"] = df["close"].rolling(self.exit_period).mean()
        df["breakout"] = df["high"].shift(1).rolling(self.breakout_period).max()
        df["stop_low"] = df["low"].rolling(self.stop_period).min()
        df["breakdown"] = df["low"].shift(1).rolling(self.breakout_period).min()
        df["stop_high"] = df["high"].rolling(self.stop_period).max()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = float("nan"), float("nan")
        if not self._pair_enabled(metadata.get("pair")):
            return df
        trend = ((df["sma50"] > df["sma200"]) & (df["sma50"] > df["sma50"].shift(5))
                 & (df["close"] > df["sma50"]))
        cross = (df["close"] > df["breakout"]) & (df["close"].shift(1) <= df["breakout"].shift(1))
        cond = trend & cross & (df["volume"] > 0) & (df["close"] > df["open"])
        df.loc[cond, ["enter_long", "enter_tag"]] = (1, "vibha_trend_proxy_v1")
        df.loc[cond, "fw_stop"] = df.loc[cond, "stop_low"] * 0.999
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * 1.001
        trend_short = ((df["sma50"] < df["sma200"]) & (df["sma50"] < df["sma50"].shift(5))
                       & (df["close"] < df["sma50"]))
        breakdown = ((df["close"] < df["breakdown"])
                     & (df["close"].shift(1) >= df["breakdown"].shift(1)))
        short = trend_short & breakdown & (df["volume"] > 0) & (df["close"] < df["open"])
        df.loc[short, ["enter_short", "enter_tag"]] = (1, "vibha_short_proxy_v2")
        df.loc[short, "fw_stop"] = df.loc[short, "stop_high"] * 1.001
        df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * 0.999
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def take_profit_legs(self, trade):
        return [(2.0, 0.5, "vibha_2R_half")]

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if last_row is not None and ((-1 if getattr(trade, "is_short", False) else 1) * (last_row.get("close", float("nan")) - last_row.get("exit_sma", float("nan"))) < 0):
            return "vibha_trend_lost"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "VibhaJhaTrend",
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

- **证伪条件：** 样本外或三项压力后净期望 R ≤ 0；日线 3% 护栏拒绝率过高导致样本量 < 30 笔；2R 分批减半反而不如不分批持有；或资金费成本吞噬主要趋势利润。
- **未实现项：** 成长股财务筛选、TQQQ 每日再平衡结构、指数与个股轮动逻辑均未实现。
- **外部前提：** 同 `sync-v223` 要求，实盘/测试网需独立事件/新闻守卫与充分日线数据；本文件不批准任何主网实盘。
