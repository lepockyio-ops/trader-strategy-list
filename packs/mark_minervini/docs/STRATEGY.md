# MarkMinerviniVCP sync-v223 适配与部署移交包｜更新至 2026-12-05

**本次核对：** 2026-12-05 00:16 JST（Asia/Tokyo）。本文对照参考移交包结构，将 `trader-strategy-list` v2 中的 `MarkMinerviniVCP` 适配至 `freq-trader-framework` 的 `sync-v223` 分支。它不是 Mark Minervini 本人授权的 SEPA 系统，也不是已通过 G0–G9 研究门槛的策略。

## 1. 范围与重要边界

- **目标：** 让另一个 agent 或运维人员在获授权的 `freq-trader-framework`（`sync-v223`）环境中，完整重建 `MarkMinerviniVCP` 的信号定义、适配改动、风控约束与安全部署流程。
- **策略定位与边界：** 源文件自述为 **Causal three-block contraction proxy; omits SEPA fundamentals and cross-stock RS**（`mark_minervini/docs/RESEARCH.md` 与 `STRATEGY.md`）。本代理仅保留“日线多头/空头均线模板（50/150/200 SMA）+ 4 小时线连续 3 组 5 根 K 线幅度收窄与缩量 + 放量突破”的机械化价格代理；**未实现**企业盈利/营收成长基本面、机构持仓、横截面相对强度排名（RS Rating）、52 周高低点距离条件及 Power Play 特殊形态。空头规则为研究者镜像构造，并非 SEPA 公开空头系统。所有数值均为**未验证示例值**。
- **环境与资金口径：** `sync-v223` 默认 `config.json` 与 `config-sim-*.json` 均为 `dry_run=true`；官方测试网配置为 `dry_run=false` + `"fw_testnet_only": true`。Binance 与 Hyperliquid 的保证金货币、盘口深度、资金费与止损单类型不可混同。若在全市场动态配置（`config-sim-okx.json` / `config-testnet-okx.json` 等）中开启 `auto_tradfi`，美股永续会受 NYSE 日历、开收盘缓冲及个股事件约束，历史较短（Binance 2026 年 1 月起）可能不足 `220` 日日线均线预热。
- **不含凭据与状态：** 不包含 API 密钥、钱包私钥、SQLite 数据库或交易所持仓状态。

## 2. 当前状态与 sync-v223 适配对照（非运行中快照）

**当前运行状态：** 本策略当前**尚未部署运行**（无在线服务或实盘/模拟盘持仓）。与 `trader-strategy-list` v2 原包相比，适配 `sync-v223` 的接口变化如下：

| 对比项 | 原 `trader-strategy-list` v2（`e79e10fe`） | `sync-v223` 适配状态与改动 | 证据类型 |
|---|---|---|---|
| 策略类与周期 | `MarkMinerviniVCP`（`4h` 主周期 + `@informative("1d")`） | 保持不变（`startup_candle_count=260`，`can_short=True`） | 已核验事实 |
| `target_reached` 引用 | 从 `framework_base` 导入 `target_reached` | **`sync-v223` 已移除该导出**：改为策略内 `_target_reached(trade, current_rate, target_r)`，读取 `stop_px` 判定 3R 离场 | 已核验事实 |
| `self.pair_enabled` | 调用父类 `self.pair_enabled(...)` | **`sync-v223` 无此方法**：改为 `_pair_enabled()`，兼容静态白名单与全市场动态白名单（`pair_whitelist == []` 时放行） | 已核验事实 |
| `self.filter_entry_signals` | 末尾调用 `self.filter_entry_signals(df, metadata)` | **`sync-v223` 无此方法**：直接返回 `df`，由 `FrameworkStrategy.advise_entry()` 处理 `enter_tag` 计划编码与方向过滤 | 已核验事实 |
| 风险限制 `fw_limits` | 依赖 `FW_DEFAULTS` 内置示例值 | **`sync-v223` 必填**：`risk_per_trade` 与 `max_open_risk` 默认 `None`，须在配置 `fw_limits` 填写，否则拒绝启动 | 已核验事实 |
| 预热约束与全市场适配 | 固定五币 USDT 永续 | 全市场配置下（尤其 Hyperliquid 仅 5,000 根 K 线或新上市币 / TradFi 美股永续），不足 `220` 根已完成 `1d` K 线将自然无法满足 `sma200` 与 `shift(20)` | 已核验事实 |

## 3. 运行机制

### 信号与退出

- **周期与日线趋势模板：** `4h` 主周期，启动需要 `260` 根 `4h` K 线；`@informative("1d")` 日线需至少 `220` 根日线计算 `SMA50 / SMA150 / SMA200` 及其 `20` 日前斜率。多头 `trend_ok = (close > sma50) & (sma50 > sma150) & (sma150 > sma200) & (sma200 > sma200.shift(20))`；空头 `trend_short` 为其完全镜像。
- **VCP 三块收缩代理（`block = 5`）：** 在信号 K 线之前取连续 3 组各 `5` 根 `4h` K 线（`shift = 1, 6, 11`），要求波幅逐块收窄（`range2 > range1 > range0 > 0`）且最新块均量低于最旧块均量（`volume0 < volume2`）。
- **多头入场（`minervini_vcp_proxy_v1`）：** `trend_ok_1d == 1`、满足三块收缩、`close` 首次严格突破前 `15` 根（`3 * block`）最高价，且当前成交量 `> 前 20 根均量 × 1.2`。`fw_stop = 前 5 根低点最小值 × 0.999`，`fw_entry_cap = close × 1.001`。
- **空头入场（`minervini_short_proxy_v2`）：** `trend_short_1d == 1`、满足同一收缩条件、`close` 首次严格跌破前 `15` 根最低价，且放量 `> 1.2×`。`fw_stop = 前 5 根高点最大值 × 1.001`，`fw_entry_cap = close × 0.999`。
- **退出：** 无 `take_profit_legs` 分批；`strategy_exit()` 在实际绑定 `stop_px` 下达到 `target_r = 3.0` 时分别返回 `minervini_3R_long` / `minervini_3R_short` 请求全平。具体以第 7 节源码为准。

### 风控、定仓与输入

- **必填配置（`fw_limits`）：** 须在配置中设定 `risk_per_trade` 与 `max_open_risk`；`corr_threshold` 与 `max_hold_days` 默认 `null`（按需要开启）。
- **框架护栏（示例值）：** 止损距离 `0.8%–3.0%`、`stop_min_mode = "skip"`、`better_fill_policy = "widen"`、`max_position_leverage = 30`、`liq_to_stop_multiple = 3.0`。因为 4 小时三块收缩后的近端 5 根低点/高点止损有时窄于 `0.8%` 或在剧烈波动期宽于 `3.0%`，超界信号会被框架直接跳过，不得放宽护栏凑笔数。
- **下单模式：** 未设置 `fw_entry_price` / `fw_entry_mode`，默认在 `fw_entry.mode = "auto"` 下走 `taker`（受 `fw_entry_cap` 限制）。
- **美股永续交互（若启用 `us_equity` / `auto_tradfi`）：** `sync-v223` 下美股永续受 NYSE 交易时段、个股事件日历及休市跳空影响，且 Binance 美股永续上市晚，回测与模拟中可能长期不满足 200 日均线。

### 启动审计、执行记录与信号新鲜度

- 沿用 `sync-v223` 的 `fw_ops.py`：`version_info()` 启动指纹、`fw_version` / `fw_plan` / `fw_init_risk`、`exec_entry` / `exec_exit`（`S03_EXEC_LOG`）、`stop_missing_exit_sec = 60` 与可选 `fw_kill_switch`。
- 保留 `cost2x`、`delay1`、`stopslip` 全部三项研究压力方案；回测使用 `--timeframe-detail 1m`。

## 4. 环境、部署与安全适配顺序

1. 在隔离环境检出 `freq-trader-framework` `sync-v223` 分支（Python `>= 3.12`、Freqtrade `2026.10`）。
2. 复制第 7 节 `MarkMinerviniVCP.py` 至 `user_data/strategies/`。
3. 登记研究想法与样本外起点（须至少提前下载 220 天以上 `1d` 前置数据，供 `SMA200` 与 `shift(20)` 预热），再运行 `s03ft research g0` 与 `s03ft research portfolio --all --idea <ID> --trials base,stop_floor`。
4. 模拟盘使用 `s03ft sim`，官方测试网使用 `s03ft testnet check --online` 检查且仅放 `0600` 权限测试网凭据；实盘保持 `initial_state: "paused"`。

```bash
s03ft doctor --research
s03ft lab idea add --title "MarkMinerviniVCP-sync-v223" \
  --hypothesis "日线均线排列与4h三块收缩放量突破在扣费后存在正期望" \
  --mechanism "多周期趋势过滤下的波动与成交量收缩后供需失衡突破" \
  --falsification "无收缩对照组表现相同或更好，或样本外/压力方案期望R<=0" \
  --source mark_minervini --ref "packs/mark_minervini/docs/STRATEGY.md"
s03ft research g0 --timerange 20250101-
```

## 5. 成交事件与通知接口

- 接入 `sync-v223` 的 `monitor/run_monitor.py alerts` / `gate`（`127.0.0.1:8765`）、`deploy/ft-api.json` webhook 与 `S03_EXEC_LOG`。
- 通知须按交易所区分 `USDT` 与 `USDC`，以 `(exchange, trade_id, event_type)` 去重；通知故障不得影响 Freqtrade 交易所端止损与离场执行。

## 6. 依赖清单与文件校验（sync-v223 基线）

| 文件 | SHA-256 |
|---|---|
| `user_data/strategies/MarkMinerviniVCP.py`（本文第 7 节适配版） | `2ae13d71372cb57d9ab94bc98b311c23f1c0c99a3288a76030d4b38775256ccc` |
| `user_data/strategies/framework_base.py`（`sync-v223`） | `97478ff5ff60ec387793752356777d29f14ccbab53ac0bac5dc6354ebb624088` |
| `user_data/strategies/fw_assets.py`（`sync-v223`） | `652b27f26a5e1152ce516c612a1c1606cf1bf61e5822f36e1cb846ae0954470a` |
| `user_data/strategies/fw_entry.py`（`sync-v223`） | `9e303bf69823cc40d433901ba0b9665a75dc57d0f3e8d2941c76a099747f1db7` |
| `user_data/strategies/fw_ops.py`（`sync-v223`） | `9957ba441834076d2f2d1b82b57b76ca93c5e51d1535616648dd37406936969e` |
| `user_data/strategies/fw_venue.py`（`sync-v223`） | `2328ddbb51a11529973a8fc71989f662450acafab01ac90fb757e4ed6be1035f` |
| `user_data/config.json`（`sync-v223`） | `0ba4ce10399d890c004f42a5133a5e6f1d1c59d0ac01b34a367e46c9e62b79b9` |

## 7. 精确代码与配置模板附录（sync-v223 适配版）

### 策略源码：`user_data/strategies/MarkMinerviniVCP.py`

```python
"""Causal three-block contraction proxy adapted for freq-trader-framework sync-v223.

Omits SEPA fundamentals and cross-stock RS; unvalidated research proxy, not original SEPA.
"""
from __future__ import annotations

import math
import os
import sys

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


class MarkMinerviniVCP(FrameworkStrategy):
    timeframe = "4h"
    startup_candle_count = 260
    can_short = True
    framework_params = {}
    block = 5
    volume_multiple = 1.2
    target_r = 3.0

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
        for n in (50, 150, 200):
            df[f"sma{n}"] = df["close"].rolling(n).mean()
        df["trend_ok"] = ((df["close"] > df["sma50"]) & (df["sma50"] > df["sma150"])
                          & (df["sma150"] > df["sma200"])
                          & (df["sma200"] > df["sma200"].shift(20))).astype(int)
        df["trend_short"] = ((df["close"] < df["sma50"]) & (df["sma50"] < df["sma150"])
                              & (df["sma150"] < df["sma200"])
                              & (df["sma200"] < df["sma200"].shift(20))).astype(int)
        return df

    def populate_indicators(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        n = self.block
        for k in range(3):
            shift = 1 + k * n
            df[f"range{k}"] = (df["high"].shift(shift).rolling(n).max()
                                - df["low"].shift(shift).rolling(n).min())
            df[f"volume{k}"] = df["volume"].shift(shift).rolling(n).mean()
        df["breakout"] = df["high"].shift(1).rolling(3 * n).max()
        df["stop_low"] = df["low"].shift(1).rolling(n).min()
        df["volume_mean"] = df["volume"].shift(1).rolling(20).mean()
        df["breakdown"] = df["low"].shift(1).rolling(3 * n).min()
        df["stop_high"] = df["high"].shift(1).rolling(n).max()
        return df

    def populate_entry_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        df = dataframe.copy()
        df["enter_short"] = 0
        df["enter_long"], df["enter_tag"] = 0, ""
        df["fw_stop"], df["fw_entry_cap"] = float("nan"), float("nan")
        if not self._pair_enabled(metadata.get("pair")) or "trend_ok_1d" not in df:
            return df
        contraction = ((df["range2"] > df["range1"]) & (df["range1"] > df["range0"])
                       & (df["range0"] > 0) & (df["volume0"] < df["volume2"]))
        cross = (df["close"] > df["breakout"]) & (df["close"].shift(1) <= df["breakout"].shift(1))
        cond = (df["trend_ok_1d"].eq(1) & contraction & cross & (df["volume"] > 0)
                & (df["volume"] > df["volume_mean"] * self.volume_multiple))
        df.loc[cond, ["enter_long", "enter_tag"]] = (1, "minervini_vcp_proxy_v1")
        df.loc[cond, "fw_stop"] = df.loc[cond, "stop_low"] * 0.999
        df.loc[cond, "fw_entry_cap"] = df.loc[cond, "close"] * 1.001
        if "trend_short_1d" in df:
            breakdown = ((df["close"] < df["breakdown"])
                         & (df["close"].shift(1) >= df["breakdown"].shift(1)))
            short = (df["trend_short_1d"].eq(1) & contraction & breakdown & (df["volume"] > 0)
                     & (df["volume"] > df["volume_mean"] * self.volume_multiple))
            df.loc[short, ["enter_short", "enter_tag"]] = (1, "minervini_short_proxy_v2")
            df.loc[short, "fw_stop"] = df.loc[short, "stop_high"] * 1.001
            df.loc[short, "fw_entry_cap"] = df.loc[short, "close"] * 0.999
        # FrameworkStrategy.advise_entry applies plan encoding and direction checks.
        return df

    def populate_exit_trend(self, dataframe: DataFrame, metadata: dict) -> DataFrame:
        dataframe["exit_long"], dataframe["exit_short"] = 0, 0
        return dataframe

    def strategy_exit(self, pair, trade, current_time, current_rate, last_row):
        if _target_reached(trade, current_rate, self.target_r):
            return "minervini_3R_short" if getattr(trade, "is_short", False) else "minervini_3R_long"
        return None
```

### 配置覆盖模板（叠加于 `sync-v223` 对应 `user_data/config*.json`）

```json
{
  "strategy": "MarkMinerviniVCP",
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

- **证伪条件：** 扣费后样本外期望 R ≤ 0；去掉三块收缩条件后的纯突破对照组表现相当或更优；收益高度集中于单一牛市；或三项压力方案任意一项失败。
- **未实现项：** SEPA 基本面成长筛选、机构资金流、RS 排名、52 周价格位置、Power Play 与动态追踪移动止损均未实现；不因代理失败或成功直接外推至 Minervini 原版美股系统。
- **外部前提：** 同 `sync-v223` 要求，实盘/测试网需独立新闻/事件日历文件与足够长度日线历史；本文件不构成任何上线批准。
