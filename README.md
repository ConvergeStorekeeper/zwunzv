> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# ashare-trader — an A-share T+1 decision desk

> **🌐 Live dashboard**: <https://xuboboo.github.io/ashare-trader/> — open it on your phone or desktop and the live board is right there.
> The data comes from a backend running on your own machine (`bun run start`, port 3005; https pages get a security exemption for localhost),
> to view it remotely you can open a tunnel to the backend and point at it with `?api=https://tunnel-address`.

## The one-minute version (plain talk)

**What this is**: an A-share "trading co-pilot + history exam hall".

- **Co-pilot** (always running): at the open it watches the tape for you, screens candidates by rule, hands out buy/sell suggestions and stop-loss prices, and keeps the books — all clearly visible on the web dashboard. It **does not place orders automatically**; that last tap is always yours, confirmed by hand in your broker's app.
- **Exam hall** (added recently): it stores each day's real market data to a "nothing adulterated" standard, sends strategies back into history to sit the exam again, and answers "does this actually work?" with data.

**Why an exam hall**: people fool themselves with remarkable ease — picking winners with hindsight, filling at prices that weren't available at the time, leaving fees out… every one of those inflates the result, and real money then pays for it. This machine is designed so that **self-deception cannot pass**.

**What got done in the last few days**:
1. Recorder: each day it stores exactly what happened — "which stocks were genuinely buyable today, plus the real bid/ask price for every minute"; **anything that wasn't recorded historically is never invented, guessed, or padded with the closing price**.
2. Steel stamp: it fingerprints the data and archives it; if someone later quietly changes a number to make a backtest look better, one comparison catches it and the backtest is refused (verified with a "poisoning drill").
3. Strict examiner: if the data is fake, incomplete, or tampered with → it honestly says "not ready yet" instead of forcing out a flattering result.
4. Self-growing data: scheduled jobs are in place, so every trading day it refreshes and records by itself; all you have to do is leave the machine on.

**What it can do today**: watch the tape and issue suggestions, keep the books, run daily-bar backtests — ✅; guarantee that backtest data is trustworthy and cannot be forged — ✅.

**What it can't do yet**: it can't thump its chest and promise "this AI strategy makes money steadily". The most detailed exam — the minute-level one — is still missing two things: ① time (minute data has to be recorded day after day); ② a paid key (to bring the AI model online for decisions).

**Said up front**: the earlier "end-of-day strategy" **does not make money** once costs are taken out. That isn't a bad thing — it's exactly the proof that this system **dares to hand you bad news honestly**. What we want are true answers, not pretty fake ones.

---

**An A-share T+1 decision desk**: it plugs [Jev](https://ai-sdk.dev/providers/ai-sdk-providers/typesafe-ai) (TypeSafe's System One model) into A-share stock-picking decisions, and pairs it with cost accounting strict enough to be unpleasant, daily-bar T+1 backtests, and an execution layer where "the AI doesn't get the final say — the hard constraints do".
It never places orders automatically — **it makes decisions across the whole session**: one pre-market shortlist at 09:05; from 09:30 onward, during continuous auction, a fresh buy-decision round every `DECIDE_EVERY_MS` (60s by default); sellable positions hit the hard stop-loss first, and only then does Jev judge whether to sell. When the portfolio-level risk gate trips (daily loss 3% / drawdown 10%, configurable), new entries stop automatically while exits stay open.

> **Current status: the strategy does not clear its own backtest bar and remains at the backtest layer.**
> Across 294 stocks × 801 trading days, all 36 parameter sets have negative net expectancy; the default set is
> `gross -25.6bp - costs 44.6bp = net -70.2bp (t = -3.78)`, and even the best set comes in at -28.8bp.
> Three control findings were added: factor ranking is **no better than picking at random** (`--select=random/reverse`),
> the ATR stop-loss improves things by only 6bp (it simply widens the stop), and the risk gate's "nicer" numbers are nice only because it stops early.
> The code runs end to end; the conclusion is "this edge does not exist". All data and derivations are in
> [docs/STRATEGY.md](docs/STRATEGY.md) (`data/sweep.tsv`, `data/backtest.txt`, `data/model.json` are committed and can be re-checked).
>
> **2026-09-28 revision (already in the code)**: ① Entry timing is pulled back to 14:45 (new `ENTRY_START`, shared by live and backtest as one constant):
> entering for the whole session from 09:30 never had a like-for-like backtest, and validating it would need minute bars.
> ② Jev calls are no longer capped (`JEV_MAX_QUESTIONS=0`, `DECIDE_EVERY_MS=3000`).
> ③ Position sizing: `SIZE_CNY=9900` single-position mode was briefly turned on, pushing round-trip costs from 36.9bp down to 16.7bp;
> but **one stock at full size plus T+1 means you can't get out before the open, and a single blow-up hits the entire account — rejected**,
> so it's back to **3 positions × 3300**, with roughly 45bp of cost explicitly accepted.
> That cost re-run is still worth remembering: repricing the 36 committed gross-return sets, the best set's equal-weight net moves from -16.4bp (t=-0.64)
> to +10.5bp (t=+0.41), and significantly negative sets drop from 27/36 to 8/36 —
> **the cost tier decides "how far from positive you are", not "whether an edge exists"**: under either tier no set reaches t>2, and the default set stays significantly negative (t=-3.78 → -2.12).
> The evidence is in [docs/STRATEGY.md](docs/STRATEGY.md).

## The three decision models

| MODEL | What it is | When to use it |
| --- | --- | --- |
| `factor` (default) | Deterministic rule-based scoring, millisecond speed, fully backtestable (though the ranking itself is unproven — see the `--select=random` control) | You want steady output and a full pipeline that runs through |
| `local` | Local probabilistic model: `bun run train` fits a logistic regression on local daily bars using the same exit rule as the backtest, and outputs the probability of "positive after costs" | You want probabilistic ranking and thresholds; no API, no fees, reproducible |
| `jev` | TypeSafe System One remote evaluation model (needs `TYPESAFE_AI_API_KEY`; with no key it fails closed to HOLD) | You have a key and are willing to accept an external dependency |

The old `local` daily-bar trainer is retired: it used fixed-holding-period labels, which can't represent Jev's discretionary holding. The new research path first generates Jev v2 holding labels with traces, and the trainer gets designed separately.
A training report from the old scheme was once written into `data/model.json`, but it can't serve as a current Jev conclusion:
holdout **AUC 0.517**, positive rate 0.431, overall mean net expectancy -31.5bp; `JEV_MIN_PROB=0.55` accepted only 9/283 trades, at -49.4bp.
**The current factor set has no usable predictive power under the "overnight + costs" framing** (part of the pre-fix 0.574 came from a sample-truncation defect that has since been fixed).
The acceptance rule has also changed to look at "calibrated expectancy > 0" rather than a win-rate threshold — winning on win rate is not the same as winning on expectancy.

```
# Jev v2 research (needs a versioned PIT universe + 1m data + Jev key)
bun run research:check
bun run research:backtest --split=train
```

## What it can and can't do

| Can | Can't |
| --- | --- |
| Run the full "pick stocks → suggest orders → shadow fills → P&L including costs" chain on real market data | **It won't and can't place orders for you**: without a broker quant API, manual execution is the only compliant route |
| Tell you the round-trip cost of every order in bp, the stop-loss price, and by what time you have to exit the next day | Do intraday order entry and cancellation to scalp the spread (T+1 + price limits + programmatic trading filing) |
| Backtest strictly T+1 on daily bars and return a pass / fail verdict | Produce a positive-expectancy intraday strategy (the data is L1 three-second snapshots, see [docs/DATA.md](docs/DATA.md)) |
| Record the real fills you backfill by hand, and measure the gap between suggested price and fill price | Guar
Jev 是 TypeSafe 在 2026-09-16 发布的 "System One 模型"：它不生成文本，而是输入一份 state 与若干问题，
**并行**返回带概率的结构化判断（boolean / choice / score 三类）。官方口径的分类任务上比对照大模型快约 194–200 倍、
便宜约 444 倍，端到端延迟 70–500ms，输入 $0.042/百万 token（这些数字来自 TypeSafe 与 LangChain 的公开介绍，
**我们未独立复测**，本项目也不靠它们成立）。

本项目的用法（`src/jev.ts`）：

- 问的是**可判定的陈述**，不是"你怎么看这只票"（时间与成本从当前状态实时取，不写死）：
  *"在 ${date} ${time} 以对手价买入 X，在 T+1、止损和交易规则约束下由 Jev 自主决定退出时点，扣除实测往返成本后这笔收益为正"*
- 一次请求把最多 20 只候选一起问完（共享同一 state），boolean 返回的概率即该陈述为真的概率
- 模型看到的 state 与规则层**同一份数据**（同一 `StockFeatures`、同一 `costs.ts` 口径），不给它任何额外字段，
  否则回测/实盘一致性就破了
- 大盘闸门、T+1、涨跌停、流动性、一手门槛**不交给模型**；Jev 只在已经通过筛选的候选里给胜率与排序
- 没配 key / 超时 / 返回不可用 → 立即降级回规则打分并在事件里标 `modelFailed`，**绝不编一个概率出来**

**关于"首个"**：据我们所知，这是第一个把 Jev 用作 A 股选股决策模型的开源实现（截至 2026-09-21；
在 GitHub 检索 `Jev` + `A股/ashare/china stock` 未见到同类，公开的 Jev 交易案例集中在加密市场）。
这是一个**可证伪的说法**：如果你知道反例，开个 issue，我们当天改这段措辞。

启用：

```powershell
# .env
MODEL=jev
TYPESAFE_AI_API_KEY=你的 key
bun run start
```

未配置 key 时 Jev 模式仍可启动观察，但每轮只会 fail-closed HOLD，不会冒充 FactorModel 结论；要让 Jev 真正决策必须配置 key。

## Quickstart

```powershell
cd ashare-trader
bun install
Copy-Item .env.example .env      # 默认 PAPER=true、本金 15 万、单笔 5 万（小资金档见 .env.example 里的成本警告）
bun run start                    # 后端 http://127.0.0.1:3005（默认只绑回环）

cd web
bun install
bun run dev                      # 仪表盘 http://localhost:3006
```

跑起来就能看到：真实股票池 300 支、上证指数与 MA5、大盘闸门判定、候选排名表。
**非交易时段也能跑**：用最近一个交易日的收盘快照做复盘，仪表盘顶部有横幅说明数据来源时刻。

三条验证命令：

```powershell
bun test                                     # 221 pass / 0 fail（含契约测试、账本重放自洽、影子撮合闭环、回测数据封存）
bun run scripts/backtest.ts --stop=atr       # 单组：生产口径的净期望与 t 值
bun run scripts/backtest.ts --select=random  # 对照：因子排序到底有没有信息量
bun run scripts/backtest.ts --from=2024-01-01 --sweep   # 36 组参数扫描 → data/sweep.tsv
bun run scripts/atr-sweep.ts                 # 止损口径对比 + 三门槛实量
```

## 日常怎么用

1. **开盘后**看"模型决策"面板：大字结论（买入/观望）与概率条，闸门关着就不动手
2. 出建议单后，**在券商 App 里手工下单**（行里点"复制"，一行字直接可粘）
3. 成交了立刻回填：仪表盘表单、`bun run scripts/fill.ts 002156 buy 800 "@61.40"`、或 `POST /fill`
4. 下一交易日开始，持仓可卖时先执行硬止损保护，其余退出由 Jev 自主判断
5. 收盘后 `POST /scan` 复盘，或 `bun run scripts/backtest.ts` 重跑统计
6. **回填错了不要紧**："成交与账本"区里每行有"撤销"（重放剩下的成交重建账本），
   整本想重来就点"清空账本"（先归档到 `data/archive/` 再清零）；CLI 对应 `--undo=<id>` 与 `--reset`

细节（参数含义、故障排查、常见误操作）见 [docs/USAGE.md](docs/USAGE.md)。

## 接口

只读：`GET /`（元信息 + 最新心跳）、`/history`、`/positions`、`/fills`、`/orders`、`/equity`（权益曲线）、`/stops`（止损口径的双口径反事实对照）、`/broker`（QMT sidecar 状态）、`/events`（SSE）。
写（改本地账本；除 `/broker/order` 外不产生任何委托）：

| 方法 | 作用 | 备注 |
| --- | --- | --- |
| `POST /scan` | 立即跑一次选股 | 收盘后也能跑（复盘），但不会伪造成交（当日单收盘作废） |
| `POST /fill` | 回填一笔真实成交 | `{code, side, qty, price?, signalId?, note?}`；沿用它对应建议单的止损线 |
| `POST /fill/remove` | 撤销一笔误回填 | `{id}`；重放剩下的成交，原流水进 `data/voids.log` |
| `POST /reset` | 清空账本 | 必须带 `{"confirm":"CLEAR"}`；旧 `trades.jsonl`/`positions.json` 先归档 |
| `POST /broker/order` | 把一张在途建议单推给 QMT sidecar | 必须带 `{"signalId":"...","confirm":"SUBMIT"}`；**同一 signalId 幂等**，重推需显式 `force:true`；sidecar 处于 `mock`/`dry` 时只记录不下单，`live` 前置条件见 `docs/COMPLIANCE.md` |

**写接口的权限**：默认只监听 `127.0.0.1`；非回环请求、或来路是陌生站点的浏览器跨源请求，
必须带 `x-auth: <API_TOKEN>`（面板用 `?token=xxx` 传）。原因：同一个面板上有“清空账本”
与“推给券商”两个按钮，绑 0.0.0.0 且无口令 = 局域网里任何设备（甚至你开着的一个网页）都能清你的账本。

## 文档

| 文件 | 内容 |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 模块职责、数据流、`TickEvent` 结构、四个扩展点 |
| [docs/DATA.md](docs/DATA.md) | 数据源与字段映射、GBK/限流/多源回退、**L1 与延迟实测**、新鲜度硬规则 |
| [docs/STRATEGY.md](docs/STRATEGY.md) | 因子与闸门定义、回测方法、**36 组参数全表与为什么必然失败**、下一步三条路 |
| [docs/USAGE.md](docs/USAGE.md) | 启动、三个触发点、回填三种入口、参数表、故障排查 |
| [docs/COMPLIANCE.md](docs/COMPLIANCE.md) | A 股规则如何落到代码里、程序化交易报备边界、接 QMT 前要做什么 |
| [web/README.md](web/README.md) | 仪表盘组件与 SSE hook |

## 代码结构

```
src/
  config.ts     全部参数（含成本与因子阈值、监听地址、写接口口令）
  http.ts       限流行情 HTTP（3 req/s、单 URL 1s 去重、退避带抖动）
  session.ts    时段状态机 + 北京时间 + 累计交易分钟（闸门节奏用）
  calendar.ts   交易日历：读上证日线，不内置节假日表
  quotes.ts     快照(腾讯 GBK 五档) / 榜单(东财) / 日线(东财→腾讯→新浪) / 涨停池
  symbols.ts    A 股规则：板别涨跌幅、涨跌停价四舍五入、100 股一手、整手减半
  costs.ts      佣金 max(5, 0.025%)、印花税卖出单边、过户、经手证管、滑点
  factors.ts    因子打分 + 大盘闸门；日线口径与快照口径共用同一个 scoreStock
  exit.ts       止损价与次日出场阶梯（回测、训练、实盘共用这一份规则）
  model.ts      FactorModel（默认，毫秒级）+ LlmAdvisory（仅日频：情绪闸门 + 个股 veto）
  jev.ts        JevModel：TypeSafe System One 模型接入，逐只候选问 boolean，失败 fail-closed
  local.ts      LocalModel：本地逻辑回归，按“校准后期望>0”采纳，无 model.json 降级 factor
  orders.ts     建议单生成 + 纸面撮合 settlePending（对手价成交、限价钳制、当日有效、买卖双向）
  state.ts      Book：T+1 可卖/冻结、费用按比例结转、止损线随成交落账、权益曲线、rebuild 重放
  lock.ts       账本单实例锁（index.ts / once.ts / fill.ts 共用）
  engine.ts     主循环：单轮在途、新鲜度门控、退出与买入、影子撮合、心跳事件
  server.ts     Bun.serve：/ /history /positions /fills /orders /equity /scan /fill /reset /broker /events(SSE)
scripts/        once · probe · probe-latency · fetch-daily · backtest · atr-sweep · train-model · fill
test/           26 个文件 221 个用例（契约、账本重放自洽、影子撮合闭环、回测与实盘同构、数据封存与防篡改）
web/            Next.js 仪表盘
data/           本地账本与日线（忽略）；结论证据 sweep.tsv / backtest.* / model.json 入库
```

## 为什么是日频，不是高频

A 股个股上做不了高频挂撤单吃价差，四条约束叠加：

| 约束 | 后果 |
| --- | --- |
| T+1 | 当日买入不可卖 → 隔夜跳空风险无法回避，止损不是万能保护 |
| 涨跌停与停牌 | 一字涨停买不进、一字跌停卖不出；停牌期间只能拿着 |
| 程序化交易报备 | 现行高频认定线为单账户每秒申报/撤单合计 ≥300 笔或单日 ≥2 万笔（2026 年流传的"降到每秒 15 笔"不在任何条文中，已辟谣） |
| 成本结构 | 5 元最低佣金 + 印花税：2 万以上是 **11.6bp** 的地板，加大金额也降不下来；但往下走会急剧变坏 —— 3300 元档名义 36.9bp、回测实测 44.6bp（`test/costs.test.ts` 钉住） |

所以本项目的定位是**日频决策 + 人工执行 + 严格记账**，不是低延迟交易机。
行情侧同理：用的是 L1 三秒快照，没有逐笔与委托队列（见 [docs/DATA.md](docs/DATA.md)）。

## 已知缺陷（写在这里，不让它藏在代码注释里）

实现层的缺陷已在 2026-09-21 审计中修完并列在 [docs/STRATEGY.md](docs/STRATEGY.md) 末尾（逐条带测试）。
剩下的都是数据与口径给的：

- **选择偏差**：回测股票池是"今天"的成交额前 N，它们过去两年本来就更可能强势
- **legacy 日线近似**：旧 `次日 10:00 前清仓` 只用于历史对照，不能代表生产 Jev 或研究 v2；
  Jev 研究使用逐分钟 bid、硬止损与 right-censored 标签；
  实盘的 VWAP 弱势离场在回测里根本不存在
- **入场时刻已对齐，但仍有残差**：实盘 2026-09-28 起只允许在 `ENTRY_START`（默认 14:45）之后
  开新仓，与回测同一常量；但实盘是 14:45–14:57 窗口内成交（回测是 14:45 一个点），
  且**没有**遍历其他入场时刻的证据 —— 换入场时刻必须重跑同构回测，不能拿本文结论背书
- **因子排序未证明有效**：`--select=reverse`（取分数最低的）反而比 `score` 好 16bp，
  `random` 介于两者之间。不要把它当 alpha
- **成交额与换手估算**：126/294 支走腾讯/新浪回退源，那两源没有成交额也没有换手率，
  成交额用 `(高+低+收)/3 × 成交量` 估算、换手直接为 0 → 同一个打分函数在不同源下不可比
- **回测与实时撮合口径不完全一致**：实时路径用下一轮对手价（并被限价钳住），回测用收盘价

要消除这些差异需要分钟线或券商委托回报。

## 免责声明

研究用代码，不构成投资建议。数据来自免费非官方接口（东财 / 腾讯 / 新浪），
仅适合研究与盘面辅助，不保证准确、及时与可用；任何实盘决策请自行判断并承担后果。


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
