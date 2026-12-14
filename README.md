<!-- rq223-banner -->
<p align="center"><img alt="Jev Radar — A confidence-graded tracker of the Jev ecosystem, every entry traced to its source" src="docs/assets/banner-en.jpg" width="100%"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
    <img alt="A radar sweeps across Jev ecosystem categories; graded entries light up as it passes, and the latest verified projects are listed with their tiers. 4,535 entries: A 3611 and B 924." src="docs/assets/hero-light.svg" width="100%">
  </picture>
</p>

<div align="center">

# Jev Radar 📡

### The most rigorously verified independent field report & live monitor of the Jev ecosystem
### 验证最严谨的 Jev 生态独立白皮书与实时监控

**Every entry graded A/B by evidence depth — the only registry in the ecosystem that does. · 验证最严,没有之一**

[![registry](https://img.shields.io/badge/registry-4535_graded_entries-brightgreen)](data/projects.json) [![cases](https://img.shields.io/badge/casebook-220%2B_cases-brightgreen)](CASEBOOK.md) [![verified](https://img.shields.io/badge/evidence_graded-A%2FB%2FC-brightgreen)](#why-you-can-trust-it) [![guide](https://img.shields.io/badge/API_access_guide-included-brightgreen)](docs/jev-api-access-guide.zh.md) [![license](https://img.shields.io/badge/license-CC_BY_4.0_%C2%B7_data_CC0-brightgreen)](LICENSE)

**[English](#english) · [简体中文](#中文) · [Español](i18n/README.es.md)**

</div>

---

## English

### What is Jev?

Jev is TypeSafe AI's first *System One* model, released on **September 15, 2026**. It never writes a single sentence. Instead, you send it some unstructured state plus a set of typed questions, and it returns decisions your code can branch on directly:

| Primitive | Question it answers | What you get back |
|---|---|---|
| **Noul** | Is this true? | A calibrated 0–1 probability |
| **Choice** | Which option fits? | Full distribution + confidence |
| **Score** | How good, on your rubric? | Probability-weighted rating |

The pitch that took over developer Twitter: **70–500 ms** end-to-end latency, **$0.042 per million input tokens, output free** — roughly 20–200× faster and 40–400× cheaper than routing the same judgments through a frontier LLM.

### What this repository is

Four days after launch, the Jev ecosystem crossed **1,000 repositories** within five days (21,600+ stars at day 4). Jev Radar is an independent attempt to answer one question with evidence: **what is the world actually building with this thing?**

Every case here was verified against a primary source — a repository we opened, a live demo we hit, or the author's original post. No hearsay, no listicle padding. Since 2026-09-19 an automated sweep (GitHub · X/Twitter · five community directories) has collected candidates; anything new is verified, graded, and committed — see *Last scan* below. Scanning stopped after the 2026-12-14 run; the registry stays available as is.

### 📅 26 天推送日历 / 26-Day Scan Calendar(2026-09-19 → 10-14)

09-19 至 10-14 每天至少一次真实提交,无一日中断;10-15 起由新的定时任务接续扫描,2026-12-14 最后一次扫描后停止更新。每格为当日提交数(图例:`·` 0 `▁` 1-2 `▄` 3-5 `▆` 6-9 `█` 10+)。
At least one real commit every day from 2026-09-19 to 10-14 — no gaps. Scanning continued from 10-15 on a new scheduler and stopped after the 2026-12-14 run.

```
█ █                                        09-19:14  09-20:12
▆ ▆ ▆ ▄ ▆ █ ▆                             09-21:9   09-22:8   09-23:8   09-24:5   09-25:8   09-26:10  09-27:8
▄ ▆ ▆ ▄ ▆ ▆ ▁                             09-28:3   09-29:8   09-30:9   10-01:5   10-02:6   10-03:7   10-04:2
▄ ▆ █ █ ▁ ▄ ▁                             10-05:4   10-06:8   10-07:10  10-08:12  10-09:2   10-10:4   10-11:1
▁ ▁ ▁                                     10-12:1   10-13:1   10-14:1
```

### Why you can trust it

Every structured registry entry (108 in the first 2026-09-19 batch, 1,170 as of the last scan on 2026-10-17) carries a `verification` block assigned during research:

| Tier | Confidence | How it's earned |
|---|---|---|
| **A** | 0.90 | We inspected the artifact: read the repo README, fetched the live page, read the full original post, or called the API ourselves |
| **B** | 0.75 | Primary source on record (repo or original post), inspected at description level |
| **C** | 0.60 | Directory-indexed only — promoted on the next scan once opened |

Original 2026-09-19 case-verification cohort: **38 × A · 70 × B · 0 × C** (the registry distribution as of the last scan, 2026-12-14, is the badge above — 4,535 entries: A 3611 · B 924). Numbers inside entries are **as reported by their authors** unless marked reproduced. We also document what *doesn't* work: confidence ≠ correctness, ordering sensitivity, and a circulating wave of sped-up fake demos — with guidance on which repos carry real traces.

### What people are building (by density)

1. **Agent safety & supervision** — a Jev "second pair of eyes" on every tool call. Flagship: [`pi-warden`](https://github.com/DevMortimer/pi-warden), self-graded on 17,000 real calls (88% of holds correct)
2. **Context compaction** — score every tool result, keep what matters. [`fast-jev-compaction`](https://github.com/tamaratran/fast-jev-compaction) leads at 2.7k★
3. **Model routing** — 10+ implementations; [`jev-codex-router`](https://github.com/0xNatoshi/jev-codex-router) measured **−60% cost** on a 237-turn backtest
4. **Real-time decision layers** — browser (7.1s flight booking), voice (~300ms per phrase), games (Pokémon, StarCraft, Tetris at superhuman speed)
5. **Content scoring & growth** — 61 questions per draft post at $0.0004; 724 competitor ads torn down for $0.09
6. **Trading** — one decision per 300ms blockchain block ([`jev-trader`](https://github.com/jarrodwatts/jev-trader)); first honest paper-trading numbers published
7. **Jev as a systems primitive** — Postgres/DuckDB predicates, pandas layers, zsh history, Neovim, Emacs
8. **Verticals arriving** — tax forms (100% strict accuracy on 261 IRS forms), legal ruling prediction, PubMed screening, GTM workflows

### Field-tested lessons

- **Feed it narrow, mechanical questions** — "LLMs survive junk input; Jev doesn't"
- **Big option lists collapse** — a 12-way Choice scored 0.40 on real bookkeeping data
- **Confidence is not a halo** — rows with confidence ≥ 0.9 were only 72.2% accurate in one large independent eval
- **Order and phrasing matter** — evidence order flips 5.8% of one verifier's rulings
- **The cost story is real** — $1.43 per 34.1M tokens; $0.00003 per routed turn; $0.0002 per voice decision

### Repository contents

| Path | What it is |
|---|---|
| [`CASEBOOK.md`](./CASEBOOK.md) | The full casebook — 14 sections, per-case sources & tweet links, 10 documented deep-scan logs |
| [`data/projects.json`](./data/projects.json) | Machine-readable registry: uniform schema incl. `verification {tier, method, confidence}` |
| [`docs/jev-api-access-guide.zh.md`](./docs/jev-api-access-guide.zh.md) | **Jev API access guide** — waitlist walkthrough, the expedite-email trick, and no-wait alternatives (OpenRouter / Netlify / OpenJev / free playgrounds) |
| [`skills/jev-radar-briefing/SKILL.md`](./skills/jev-radar-briefing/SKILL.md) | **One-file quickstart + daily-briefing skill** — drop into any SKILL.md-compatible agent for scheduled pulls and auto-generated digests; includes a no-agent shell script |

**Last scan:** 2026-12-14; scanning has stopped. Every scan landed as a commit, with or without new entries; the registry stands at 4,535 entries as of the last scan.
**Sources swept:** awesome-typesafe · awesomejev.com (488 entries) · madewithjev.com (178 builds) · risetive.com/jev (98) · jevable.com · typesafeai.app · GitHub Search · X · Reddit · HN · V2EX/linux.do/Bilibili · YouTube · LinkedIn.

### Contributing

Missed a project? Open an issue or PR with: **project URL + original post URL (if any) + primitives used + any measured numbers.** Submissions without primary sources are not accepted.

### License & disclaimer

Content: **CC BY 4.0** · Data: **CC0**. Independent community research — **not affiliated with TypeSafe AI**. Metrics are as reported by their authors; star counts are point-in-time snapshots (2026-09-19).

### About EveryInfra (maintainer disclosure)

Jev Radar is initiated and maintained by [EveryInfra](https://everyinfra.com) — public-data, web-search and CAPTCHA infrastructure for AI products, one API across 90 platforms. An independent report earns trust by disclosing its maintainer: editorial criteria, confidence grading and scan logs are all public in this repo, and this project is not affiliated with TypeSafe AI. If your Jev project needs live data as decision input, start at [everyinfra.com/docs](https://everyinfra.com/en/docs?utm_source=github&utm_medium=readme&utm_campaign=jev-radar&utm_content=maintainer_note) or the open-source [agent plugin](https://github.com/everyinfra/everyinfra-agent-plugins).

#### Shipping activity

<!-- readme-stats: charts are regenerated daily, do not edit by hand -->

Commits per day across all EveryInfra repositories, including the private gateway (counts only), and releases per week. The chart is regenerated every day and prints its update time.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme-stats/activity-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/readme-stats/activity-en-light.svg">
  <img alt="Commits per day across all EveryInfra repositories and releases per week" src="docs/assets/readme-stats/activity-en-light.svg" width="100%">
</picture>

---

## 中文

### Jev 是什么?

Jev 是 TypeSafe AI 于 **2026-09-15** 发布的首个 *System One* 模型。它一个字都不写:你给它一段非结构化状态、一组带类型的问题,它直接返回代码可以拿去分支的判断——

| 原语 | 回答什么问题 | 返回什么 |
|---|---|---|
| **Noul** | 这句话成立吗? | 校准过的 0–1 概率 |
| **Choice** | 哪个选项合适? | 完整概率分布 + 置信度 |
| **Score** | 按你的量规打几分? | 概率加权分值 |

让它刷屏开发者圈的理由:**端到端 70–500 毫秒,输入 $0.042/百万 token、输出免费**——同样的判断走前沿 LLM 要慢 20–200 倍、贵 40–400 倍。

### 这个仓库是什么

发布 7 天,Jev 生态已突破 **2000 个仓库**。Jev Radar 想用证据回答一个问题:**大家到底在用它做什么?**

这里收录的每个案例都核对过一手出处——我们打开过的仓库、访问过的线上 demo、或作者原帖。不收传闻,不凑数。2026-09-19 起,一套自动化巡检(GitHub · X · 五个社区目录站)负责收集候选,新东西先检验、再定级、然后提交进仓库,详见下方「最近扫描」。2026-12-14 最后一次扫描后停止更新,已收录的数据保留。

### 为什么可信

每条结构化注册记录(2026-09-19 首批 108 条,截至 12-14 最后一轮扫描共 4,535 条)都带研究时打上的 `verification` 块:

| 层级 | 置信度 | 怎么挣来的 |
|---|---|---|
| **A** | 0.90 | 我们亲手检验过工件:读过仓库 README、抓过线上页、读过原帖全文、或实测过 API |
| **B** | 0.75 | 一手源(仓库/原帖)在档,做过描述级核查 |
| **C** | 0.60 | 暂仅目录收录——下次扫描打开后升级 |

2026-09-19 首批案例验证队列:**38 × A · 70 × B · 0 × C**(截至 2026-12-14 最后一轮扫描的注册表分布见顶部徽章——4,535 条:A 3611 · B 924)。条目里的数字均为**作者自报**,复现过的会单独标注。我们同样记录不好用的部分:置信度 ≠ 正确性、对输入顺序敏感、以及市面上流通的加速假 demo——并告诉你哪些仓库带真实 trace。

### 大家在做什么(按密度排序)

1. **Agent 安全与监督**——给每次工具调用配"第二双眼睛"。旗舰:[`pi-warden`](https://github.com/DevMortimer/pi-warden),在 17,000 次真实调用上自评(拦截 88% 拦得对)
2. **上下文压缩**——逐条给工具输出打分、只留有用的。[`fast-jev-compaction`](https://github.com/tamaratran/fast-jev-compaction) 以 2.7k★ 领跑
3. **模型路由**——10+ 个实现;[`jev-codex-router`](https://github.com/0xNatoshi/jev-codex-router) 在 237 轮回测中实测**省 60% 成本**
4. **实时决策层**——浏览器(7.1 秒订好机票)、语音(每句 ~300ms)、游戏(宝可梦/星际/俄罗斯方块,超人类速度)
5. **内容评分与增长**——每条草稿帖 61 个问题只要 $0.0004;724 条竞品广告 $0.09 全拆完
6. **交易**——每 300ms 一个区块链区块决策一次([`jev-trader`](https://github.com/jarrodwatts/jev-trader));第一批诚实的模拟盘战绩已公开
7. **当系统原语用**——Postgres/DuckDB 谓词、pandas 语义层、zsh 历史、Neovim、Emacs
8. **垂直行业进场**——税单分类(261 份 IRS 表单 100% 严格准确)、司法裁定预测、PubMed 文献筛查、销售工作流

### 实战教训

- **问题要窄、要机械**——"LLM 吃垃圾输入也能凑合,Jev 不行"
- **选项一多就崩**——真实记账数据上,12 选 1 的 Choice 只打出 0.40
- **置信度不是免死金牌**——一项大型独立评测里,置信度 ≥ 0.9 的行只有 72.2% 是对的
- **顺序和措辞都敏感**——证据顺序能翻转某验证器 5.8% 的判决
- **成本优势是真的**——34.1M token 花 $1.43;每轮路由 $0.00003;每句语音 $0.0002

### 仓库内容

| 路径 | 是什么 |
|---|---|
| [`CASEBOOK.md`](./CASEBOOK.md) | 完整案例集——14 个章节、逐案例出处与推文链接、10 次深扫日志 |
| [`data/projects.json`](./data/projects.json) | 机器可读注册表:统一 schema,含 `verification {tier, method, confidence}` |
| [`docs/jev-api-access-guide.zh.md`](./docs/jev-api-access-guide.zh.md) | **Jev API 申请攻略**——waitlist 全流程(含官网按钮 bug 与加急邮件技巧)、OpenRouter / Netlify / OpenJev 免排队通道、免费 Playground |
| [`skills/jev-radar-briefing/SKILL.md`](./skills/jev-radar-briefing/SKILL.md) | **单文件接入 + 每日简报 Skill**——装进任意支持 SKILL.md 的 agent 即可定时拉取、自动生成日报;附不开 agent 的纯脚本版 |

**最近扫描:**2026-12-14。每轮扫描无论有无新增都提交一个 commit。注册表以最后一轮扫描为准,目前 4,535 条。
**覆盖来源:** awesome-typesafe · awesomejev.com(488 条)· madewithjev.com(178 个 build)· risetive.com/jev(98)· jevable.com · typesafeai.app · GitHub 搜索 · X · Reddit · HN · V2EX/linux.do/B站 · YouTube · LinkedIn。

### 参与贡献

发现了我们漏掉的项目?开 issue 或 PR,附:**项目地址 + 原帖地址(如有)+ 用的原语 + 实测数字**。没有一手出处的提交不收。

### 许可与免责

内容 **CC BY 4.0** · 数据 **CC0**。独立社区研究,**与 TypeSafe AI 无关联**。指标均为作者自报;星数为 2026-09-19 时点快照。
### 关于 EveryInfra(维护方披露)

Jev Radar 由 [EveryInfra](https://everyinfra.com) 发起并维护——面向 AI 产品的公开数据、网页搜索与验证码基础设施,一个 API 覆盖 90 个平台。独立报告的公信力来自维护方披露:编辑标准、置信度分级与扫描日志全部公开于本仓,本项目与 TypeSafe AI 无关联。若你的 Jev 项目需要实时数据作为决策输入,可从 [everyinfra.com/docs](https://everyinfra.com/docs?utm_source=github&utm_medium=readme&utm_campaign=jev-radar&utm_content=maintainer_note_zh) 或开源的 [Agent 插件](https://github.com/everyinfra/everyinfra-agent-plugins)开始。

#### 提交活跃度

<!-- readme-stats: charts are regenerated daily, do not edit by hand -->

EveryInfra 全部仓库（含未公开的网关仓，只统计数量）每天的提交和每周的发版。图每天重新生成，图上写着更新时间。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme-stats/activity-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/readme-stats/activity-zh-light.svg">
  <img alt="EveryInfra 全部仓库每天的提交和每周的发版" src="docs/assets/readme-stats/activity-zh-light.svg" width="100%">
</picture>

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com)
<!-- /company-info -->
