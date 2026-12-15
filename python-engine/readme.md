# ds_agents — 多智能体足球投注决策系统

基于 LLM 的多 Agent 架构，每个 Agent（"狗"）独立分析比赛、产出订单，完场即结算并反馈因子表现。

> 作者 X：[@jir_1](https://x.com/jir_1) · 近期串关思路见
> [`docs/beidan_parlay_dog_plan.md`](docs/beidan_parlay_dog_plan.md)。
> 公开文档不包含个人北单内部取数链路或部署信息。

## 依赖

```bash
python -m pip install -r requirements.txt   # requests + langgraph（Python 3.10+）
```

`playwright` 可选（仅 `docs/render_diagrams.py` 渲染架构图用）。

## Agent（狗）列表

引擎不携带任何狗数据：狗由本地角色目录决定（`data/roles/<狗>/<狗>.json` +
`persona.md`，或 `data/dogs.json` 注册表），`status=live` 的狗才进全量默认列表。
公开仓库克隆后先按根目录 readme 的「初始化一只狗」创建自己的狗，再跑下面的命令。
（作者本地的 7 只狗：alpha2狗 / alpha狗 / 梭哈2狗 / 梭哈3狗 / 平局狗 / 跟风狗 / 均注狗）

## 命令

### `analyze` — 分析比赛并下单

```bash
python dsfootball_cli.py prefetch <day> --jingcai        # 先预取（analyze 前）→ 再逐狗分析
python dsfootball_cli.py agent <狗> analyze <day> --prefetched --jingcai   # 单只狗；批量为斗狗场「⚡ 分析」
python -m src.chuan_guan_dog analyze <day> --tickets 3串1                 # 串关2狗
python -m src.beidan_parlay_dog analyze <day>                             # bc狗
```

**运行时机**：尽量在比赛开赛前 1 小时内跑。例如当天有 18:30 / 22:00 / 01:00 三波比赛：

- **18:00** 跑 → 只看 18:30 的比赛
- **21:30** 跑 → 只看 22:00 的比赛
- 以此类推

> **注意**：早跑可能会提前产出后续波次的订单，但下一波再跑时会对未开赛比赛**退单重算**。比赛一旦开赛，analyze 不再退单。

### `settle` — 结算已完成比赛

```bash
python dsfootball_cli.py agent <狗> settle <day> --jingcai   # 单只狗；批量为斗狗场「🧾 结算」
python -m src.chuan_guan_dog settle <day>                    # 串关2狗
python -m src.beidan_parlay_dog settle <day>                 # bc狗
```

**核心原则**：
- 只有 `state == 6`（完场）的比赛才会被结算
- 结算会遍历**所有未结算订单**，只结算其中已完场（`state == 6`）的比赛；未开赛/进行中的比赛自动跳过，无需等到第二天
- 同一天可以边分析边结算（滚仓）：结算后余额立即返还，下一次 `analyze` 会按当前余额重新折算仓位，不会重复扣减
- 分析时遇**已开赛**比赛：不下单、不扣钱，金额只计入当日预算占用（影响本波折算比例），已开赛且已有未结算订单的场次直接维持原仓
- 结算只结算订单，**不会自动跑因子归纳**；需要归纳时单独跑 `python dsfootball_cli.py factor-induction`

### `dashboard` — 刷新数据并打开看板

```bash
python dsfootball_cli.py dashboard
```

拉取最新数据后自动打开 `data/dashboard.html`。

### `factor-review` — 退役因子

```bash
python dsfootball_cli.py agent <狗> factor-review 2026-07-21   # 逐狗；批量为斗狗场「🪦 Review」
```

**运行频率**：每周一次，或连黑后立即执行。用于检查因子表现并退役失效因子。

## 足球日约定

本项目使用**足球日**而非自然日作为时间边界：

- **窗口**：`[D 12:01, D+1 12:00]`
- 12:00 之前的比赛属于**前一个**足球日
- 这是比赛分组、结算窗口、仓位预算的统一基准

## 操作流程

### 实盘日常

```
20:00  → 斗狗场「⚡ 分析」（第一波，靠近赛前）
22:30  → 斗狗场「⚡ 分析」（第二波，数据更新后）
赛后   → 斗狗场「🧾 结算」（结算已完场比赛，余额返还后可滚仓下一波）
```

### 回测

```bash
python dsfootball_cli.py agent <狗> analyze 2026-07-20 --prefetched --jingcai
python dsfootball_cli.py agent <狗> settle 2026-07-20 --jingcai
```

## 关键注意事项

- **时区**：所有 `match_time` 均为北京时间 (UTC+8)，内部通过 `_now_bj()` 统一获取当前北京时间
- **盘口符号**：Prompt 和结算层统一使用主队视角（受让=正，让球=负）
- **订单去重**：以 `(lota_id, bet_type)` 为 key，同一场可同时下亚盘和大小球
- **Live 数据刷新**：未开始比赛的 compact-fet 数据需 `force=True` 强制刷新，避免使用数小时前的旧赔率
