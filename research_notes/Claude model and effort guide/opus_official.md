# Claude Opus 5.5, Opus 5 and Opus 4.8 at each effort level: Anthropic first-party data (as of 2026-12-02)

Notes on how to read this file:
- **Provenance tags.** [A-doc] = Anthropic-measured figure published in Anthropic docs (mostly the "Optimizing for cost and intelligence" page and its "Benchmarks referenced" section). [A-launch] = figure in an Anthropic launch post (some benchmarks there were run by third parties, as noted). [Customer] = early-tester quote in an Anthropic launch post (anecdotal, not Anthropic-measured). [3P] = third-party relay of figures, not verified against the primary.
- **Dates.** Opus 4.8 launched 2026-05-28, Opus 5 on 2026-07-24 and Opus 5.5 on 2026-09-22 ([Opus 4.8 post](https://www.anthropic.com/news/claude-opus-4-8); [Opus 5 post](https://www.anthropic.com/news/claude-opus-5); [Opus 5.5 post](https://www.anthropic.com/news/claude-opus-5-5)). Anthropic's internal cost-page runs date from Aug to Nov 2026.
- **Effort levels.** All three models support all five levels: low, medium, high, xhigh, max ([Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort)).
- **API defaults.** Opus 5.5 = `medium`. Opus 5 and Opus 4.8 = `high` ([Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort)).
- **Comparing levels across models.** Level names don't mean the same amount of thinking on different models ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- **Local source.** "Local migration guide" = Anthropic's bundled claude-api skill reference, file `/tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md`. It is cited as [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md).

---

## Q1. What scores and costs did Anthropic publish for Opus 5.5 at each effort level (cost-optimization doc)? Is there any max-effort data?

### Takeaway
On Anthropic's own coding benchmarks, Opus 5.5's effort curve is steep from low to high and flattens above high:
- **SWE-bench Pro subset:** low 87.4% at $0.11/task → medium 92.8% at $0.21 → high 95.3% at $0.29 → xhigh 96.7% at $0.74.
- **Internal agentic-coding benchmark:** 74.8% at $0.35/attempt → 86.6% at $0.84 → 88.4% at $1.38 → 91.1% at $4.11.
- **Research and science tasks:** low loses a lot (−13 to −14 points on DRACO and physics) but is 47–84% faster.

The cost doc has **no max-effort data for Opus 5.5**. The only `max` figures are launch-post and system-card numbers, which run on different setups.

### Cited Findings

**SWE-bench Pro subset, effort sweep [A-doc]** (cost per task; scores pool 2 runs except xhigh, which is 1 run)
- low 87.4%, $0.11/task; medium (default) 92.8%, $0.21; high 95.3%, $0.29; xhigh 96.7% (single run), $0.74 — [Cost & intelligence: Tune effort](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#tune-effort)
- Same runs per **solved** task: low 87.4% at $0.12; medium 92.8% at $0.22 — [Compare models](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#compare-models-on-cost-per-task)
- Counted over the 463 problems that pass without network access: medium 93.1% at $0.22/solved, high 95.5% at $0.30, xhigh 96.5% at $0.75. The doc calls xhigh "level with Fable 5.2 at high [96.3%, $1.39] for a little over half the cost." These Opus figures were graded with network access, so only the problem set is matched, not the grading setup — [Compare models](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#compare-models-on-cost-per-task); [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Ratios against high: medium is about 2.5 points lower for about 70% of high's cost per task. Low is about 8 points lower for about a third of the cost. Xhigh is about 1.4 points higher for 2.5× high's cost — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**SWE-bench Pro subset, setup [A-doc]**
- The subset is 482 problems chosen to fit Anthropic's harness. The Opus 5.5 comparisons use 478 of them: one problem needs a live website, and on three the reference solution fails behind internal-only package mirrors. Scores are not comparable to the public leaderboard, nor to the system card's SWE-bench Pro results, which were run at `max` on a different problem set — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Runs were 2026-09-19/20 with a 16,384-token cap per turn. The cap cut off 2 xhigh attempts and none at other levels. Costs are priced as a customer is metered (prior prompt as a cache read, new tokens as a 5-minute cache write) and checked against a customer ledger — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Without prompt caching, Opus 5.5 would cost 2.4× more at low, 3.3× at medium, 3.8× at high and 5.4× at xhigh (one run). Higher effort leans more heavily on cache reads — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Work per task: Opus 5.5 at low used a little over half of Sonnet 5.5's output tokens (Sonnet at its default) and a little over a third of its cache reads. At their defaults, Opus 5.5 medium solved about 5 points more than Sonnet 5.5 for about 2× the cost — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Internal agentic-coding benchmark [A-doc]** (370 repository tasks graded by each repo's own tests; plain API agent; 128K output cap; Sept 19–20, 2026)
- low 74.8% at $0.35/attempt; medium 86.6% at $0.84; high 88.4% at $1.38; xhigh 91.1% at $4.11 — [Benchmarks ref 11](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Medium and high ran 5 attempts per task; low and xhigh ran 1 (369 of 370 scored) — [Benchmarks ref 11](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Comparators on the same benchmark — [Benchmarks ref 11](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs):
  - Fable 5.2: low 88.9% at $1.05; medium 88.9% at $1.34 (single run); high 93.5% at $5.39.
  - Fable 5.1: high 85.7%.
  - Sonnet 5.5: high 77.8% at $0.33; medium 62.7% at $0.16.
  - Opus 5.5 medium cost under two-thirds as much per attempt as Fable 5.2 medium.

**Internal defect-search benchmark [A-doc]** (work larger than one context window: a ~22M-token corpus of 14 Python packages in 201 parts, 130 planted defects; 10 runs per configuration on Managed Agents)
- Opus 5.5 alone: low F1 0.489 (range 0.437–0.551) at $38/run; medium 0.827 at $200; high 0.850 at $236 — [Benchmarks ref 8](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Low scored 34 points below medium for about a fifth of the cost. High scored 2.3 points above medium (95% CI 0.7–3.9) — [Tune effort](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#tune-effort); [Benchmarks ref 8](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Comparators, F1 and cost per run — [Benchmarks ref 8](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs):
  - Sonnet 5.5 alone: 0.760, $103. Haiku 5.5 alone: 0.577, $25.
  - Fable 5.2: low 0.866 at $357; medium 0.877 at $378; high 0.909 at $563.
  - Fable 5.1: low 0.829 at $527; medium 0.839 at $603; high 0.847 at $716.

**Research and reasoning: low vs medium (single Opus 5.5 agent) [A-doc]**
- At low, the typical task took 84% less time than at medium on DRACO, 30% less on HLE and 47% less on an internal physics set, and scored 13.3, 3.4 and 14.0 points lower (3, 3 and 4 attempts per task) — [Tune effort](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#tune-effort)
- Setup: Claude API, production safety classifiers on, max_tokens 128K, run 2026-09-24. DRACO is 100 tasks graded by an Opus 5 judge. HLE is the first 500 questions. The physics set is 70 problems adapted from CritPt — [Benchmarks refs 21–23](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- A single Opus 5.5 agent at medium on DRACO averaged $1.13 per task, or $0.44 with the "time matters" sentence and elapsed-time clock — [Benchmarks ref 21](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**DeepResearch Bench II, default effort only [A-doc]** (50-task subset, 3 runs per setting, run 2026-11-03)
- Opus 5.5 at medium: 59.6% on the 44 tasks every model answered and 54.6% on all 50, at $1.61/task over all 50 tasks ($1.68 on the 44) — [Benchmarks ref 7](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Against Sonnet 5.5 (high): 57.2% and 56.8%, at $1.11. Opus 5.5 led by 2.4 points (CI 1.0–3.8) on the 44 tasks for 1.5× the cost. On all 50 tasks, Opus was not measurably ahead (−2.2, CI −7.6 to 3.2) — [Compare models](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#compare-models-on-cost-per-task); [Benchmarks ref 7](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Why the 50-task result is weaker: safeguards stopped 11 of Opus 5.5's 12 attempts on four biology tasks that Sonnet answered, and a stopped attempt scores 0 — [Benchmarks ref 7](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Against Fable 5.2 at high: 57.7% at $4.82 (46 tasks). It cost 2.9× Opus 5.5 and scored 1.9 points lower — [Compare models](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#compare-models-on-cost-per-task)
- No Opus 5.5 effort sweep was published for this benchmark.

**GPQA Diamond, default effort [A-doc]**
- Opus 5.5 at medium scored 91% with refusals counted wrong (six biology refusals per run) and 93.5% on the questions it answered — [Benchmarks ref 9](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Haiku 5.5 scored 85% at about 1/20 of Opus 5.5's cost per correct answer. Sonnet 5.5 also scored 91% — [Compare models](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#compare-models-on-cost-per-task)

**Chartography, low effort [A-doc]**
- Opus 5.5 at low scored 68.7 at about $0.03/chart. Fable 5.1 at low scored 62.5 at $0.15 and Opus 5 at low scored 49 at $0.16 — [Benchmarks ref 13](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Fable 5.1 at high (its default) scored 80.0 — [Benchmarks ref 13](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Graded by Sonnet 4.6 with tools on Managed Agents, so the scores don't compare to the leaderboard or the system card, which used `max` — [Benchmarks ref 13](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Turn length and token caps, Opus 5.5 at default effort [A-doc]** (~135 internal repository tasks)
- Tasks solved and cost per solved task by max_tokens cap — [Set budgets and output caps](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#set-budgets-and-output-caps):
  - 16,384: cap ended 25% of attempts; 57.6% solved; $5.38/solved.
  - 64,000: 0% capped; 75.6%; $5.38.
  - 128,000: 0% capped; 68.9%; $5.94 (single-run difference; the cap doesn't explain it).
- Cost per attempt was $3 at 16K and $4 at 64K — [Benchmarks ref 12](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Median turn output was a few hundred tokens. The longest Opus 5.5 turn was about 61,000 tokens, and only 0.56% of turns exceeded 16,384 — [Benchmarks ref 12](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Recommended cap: 64,000 for agentic work, or 128,000 when a cut-off attempt is costly — [Set budgets](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#set-budgets-and-output-caps)

**Thinking frequency at medium [A-doc]**
- In a 20-issue triage job at medium, Opus 5.5 used thinking in 79% of requests. Sessions cost $1.02 with caching against $6.93 without, an 85% saving — [Benchmarks ref 16](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Max effort**
- The launch post states that, unless noted otherwise, all its Opus 5.5 results use adaptive thinking at max effort — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- The cost doc says the system card's SWE-bench Pro, Terminal-Bench 4.0 and Chartography figures came from `max` runs — [Benchmarks refs 3, 13, 20](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Secondary sites report the system card's SWE-bench Pro at max as **89.9%** for Opus 5.5, 81.2% for Fable 5.1 and 79.2% for Opus 5 [3P, unverified] — [codersera guide](https://codersera.com/blog/claude-opus-5-5-complete-guide-2026/); [digitalstrategy-ai review](https://digitalstrategy-ai.com/claude-opus-5-5-review)

### Inferences
- Rough marginal prices on SWE-bench Pro: low→medium buys about 5.4 points for about +$0.10/task. Medium→high buys about 2.5 points for +$0.08. High→xhigh buys about 1.4 points for +$0.45. Medium is the knee of the curve, and xhigh is where it turns expensive.
- The internal agentic-coding benchmark is harder and less saturated, and there the steps are similar: low→medium +11.8 points for +$0.49; medium→high +1.8 for +$0.54; high→xhigh +2.7 for +$2.73. Xhigh still adds points on hard repository work, at about 3× high's cost.
- Low on research and science (DRACO −13.3, physics −14.0, defect-search −34 F1 points) is much worse than low on coding (−5.4 on SWE-bench Pro). For the decision chart: **low is acceptable for well-specified coding edits and chart reading, and risky for research and analysis.**
- High buys little over medium on the defect-search corpus (+2.3 F1 for +18% cost) and on SWE-bench Pro (+2.5 for +38%).

### Gaps
- No Anthropic-measured Opus 5.5 `max` figure on any cost-doc benchmark, and no cost per task at max on those benchmarks. Max data exists only in the launch-post charts (Q2).
- Absolute DRACO, HLE and physics scores for Opus 5.5 at each level are not published, only the differences between levels.
- The system card PDF was not reachable from this environment, so the 89.9% SWE-bench Pro figure is unverified.
- No wall-clock seconds per turn are published, only relative time ratios.

---

## Q2. What did the Opus 5.5 launch post report, and at which effort levels? Per-effort chart data for Opus 5.5 and Opus 5

### Takeaway
- **Headline table [A-launch]:** Opus 5.5 at **max** unless noted; Terminal-Bench 4.0 at **xhigh**.
  - Terminal-Bench 4.0: 66.4% (xhigh).
  - FrontierCode v1.1: 54.4%. CursorBench 4.0: 57.8%. GDPval-AA v2.1: 1846 Elo.
  - AutomationBench: 40.0%. HLE (with tools): 67.7%. Terminal-Bench-Science 0.1: 58.7%.
  - OSWorld 2.1: 81.8%. Chartography: 89.0%.
- **Chart data:** the launch post embeds per-effort points (score, cost) for Opus 5.5 and Opus 5 at all five levels on six benchmarks. On coding benchmarks, Opus 5.5 at medium already beats Opus 5 at max for about a fifth to a third of the cost.
- **Correction to the brief:** the "52.5% at medium" figure is **CursorBench 4.0**, not Terminal-Bench 4.0. Terminal-Bench 4.0 at medium is 57.6%.

### Cited Findings

**Headline table** (columns: Opus 5.5 / Fable 5.1 / Opus 5 / GPT-6 Astra / GPT-5.6 Sol) — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- Terminal-Bench 4.0: 66.4 / 55.8 / 52.3 / 57.9 / 37.3
- FrontierCode v1.1 (Main): 54.4 / 50.3 / 48.0 / 53.3 / 47.5
- CursorBench 4.0: 57.8 / 51.8 / 46.6 / — / 41.7
- GDPval-AA v2.1 (Elo): 1846 / 1735 / 1708 / 1542 / 1588
- AutomationBench (run by Zapier, without fallbacks): 40.0 / 31.4 / 26.9 / 41.4 / 28.8
- HLE with tools: 67.7 / 65.6 / 63.6 / 57.2 / —
- Terminal-Bench-Science 0.1: 58.7 / 52.6 / 29.0 / 64.6 / 22.4
- OSWorld 2.1 (partial): 81.8 / 80.7 / 74.0 / — / —
- Chartography with tools: 89.0 / 88.4 / 83.4 / — / —
- Footnotes: Opus 5.5 results use max effort, except Terminal-Bench 4.0 at xhigh, its highest score. Production safeguards were on. When they intervened, cyber tasks were completed by Opus 4.8 and biology tasks by Opus 5, which likely lowers Opus 5.5's scores. Terminal-Bench 4.0 standard error is ±2.6 points for Opus 5.5.

**Per-effort chart data embedded in the launch post** [A-launch]. Format is score @ cost. Source for every line below: [Opus 5.5 launch post, chart data](https://www.anthropic.com/news/claude-opus-5-5)
- **Terminal-Bench 4.0** (cost per attempt)
  - Opus 5.5: low 38.5% @ $1.29; medium 57.6% @ $2.94; high 64.2% @ $3.88; xhigh 66.4% @ $7.35; max 64.8% @ $11.24
  - Opus 5: low 28.5% @ $4.25; medium 41.2% @ $7.00; high 47.0% @ $10.64; xhigh 50.6% @ $13.48; max 52.3% @ $15.83
  - Fable 5.1, low→max: 40.2 / 43.4 / 49.4 / 51.3 / 55.8% at $5.7 / 7.8 / 10.5 / 15.8 / 19.5
- **FrontierCode v1.1, main** (cost per task)
  - Opus 5.5: low 47.3% @ $0.40; medium 54.64% @ $0.80; high 53.99% @ $1.09; xhigh 51.42% @ $2.25; max 54.43% @ $6.19
  - Opus 5: low 41.95% @ $2.64; medium 53.38% @ $4.61; high 47.99% @ $7.62; xhigh 43.65% @ $8.99; max 48.04% @ $12.28
- **CursorBench 4.0** (cost per task)
  - Opus 5.5: low 43.7% @ $1.18; medium 52.5% @ $2.90; high 56.0% @ $3.97; xhigh 56.0% @ $6.99; max 57.8% @ $13.43
  - Opus 5: low 40.7% @ $4.87; medium 43.3% @ $6.94; high 44.7% @ $9.00; xhigh 46.1% @ $11.43; max 46.6% @ $11.95
- **GDPval-AA v2.1** (Elo, estimated cost per task)
  - Opus 5.5: low 1224 @ $0.21; medium 1576 @ $0.86; high 1692 @ $1.54; xhigh 1820 @ $4.21; max 1846 @ $8.92
  - Opus 5: low 1294 @ $0.58; medium 1476 @ $1.36; high 1581 @ $3.03; xhigh 1676 @ $4.96; max 1708 @ $6.76
- **AutomationBench** (pass rate, cost per task; run by Zapier)
  - Opus 5.5: low 23.3% @ $0.50; medium 28.6% @ $0.64; high 32.0% @ $0.70; xhigh 34.4% @ $0.86; max 40.0% @ $1.37
  - Opus 5: low 20.4% @ $0.75; medium 23.9% @ $0.89; high 20.6% @ $1.03; xhigh 25.3% @ $1.15; max 26.9% @ $1.27
- **WANDR**, Perplexity's large data-collection benchmark (cost per attempt)
  - Opus 5.5: low 31.2% @ $1.20; medium 62.8% @ $11.20; high 67.3% @ $16.88; xhigh 71.3% @ $29.06; max 72.3% @ $37.92
  - Opus 5: low 50.5% @ $10.65; medium 58.1% @ $23.97; high 64.6% @ $43.49; xhigh 67.0% @ $53.84; max 67.2% @ $61.62
  - Fable 5.1: low 63.3% @ $23.25; max 68.7% @ $49.02
  - Setup: offline search and fetch, programmatic tool calling, code execution and a 980K-token task budget. Not comparable to Perplexity's published setup.

**Launch-post claims about levels** [A-launch] — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- Terminal-Bench 4.0: "Opus 5.5 at default effort beats Opus 5 at max effort for about a fifth of the cost," and matches GPT-6 Astra at about 40% of the cost.
- FrontierCode: at default (medium), 54.6% beats GPT-6 Astra's top score of 53.3% for about a fifth of the cost per task.
- CursorBench: at medium, 52.5% vs Fable 5.1 at max 51.8% and Opus 5 at max 46.6%, and 11 points over GPT-5.6 Sol's top score for about a third of the cost.
- GDPval-AA: at medium, Opus 5.5 beats GPT-6 Astra at max for about a fifth of the cost.
- AutomationBench: Opus 5.5 beats Opus 5 and GPT-5.6 Sol "at every effort level."

**Other launch-post claims [A-launch]** — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- Cost: 40% cheaper than Opus 5 to run on typical workloads at default settings. Output is generated more than 30% faster than Opus 5.
- Internal C→Rust port of HAProxy: 9.5 hours vs 12 for Fable 5.1, at 51% less cost.
- Internal merger model plus Excel and deck: 63 minutes vs 93 for Opus 5, at 50% less cost.
- Earnings-report research test: across effort settings, 16 of 18 Opus 5.5 reports cleared a no-invented-figure bar. Fable 5.1 and Opus 5 cleared it in no attempt.
- Cutting load times across a web app: succeeded 39 of 40 times.

**Customer reports with an effort level [Customer]** — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- Deloitte: "Even at its lowest effort setting, Opus 5.5 caught 72% of known bugs in our code reviews to Opus 5's 56% at high effort." Low also matched higher settings on US consulting analysis with half the output.
- Rogo: at lowest effort, beat Opus 5 at high on BigFinance Bench with about 60% fewer output tokens.
- Factory: "the first model we'd default to at medium effort"; matched Opus 5 at high with 20–25% fewer output tokens.
- Walleye Capital: largely solved their evaluation at the lowest setting. At higher settings it caught an error in the evaluation's own instructions.
- Viktor: at the same effort, nearly half the cost of Opus 5 and twice as many of their hardest tasks right.
- Optiver: matched Opus 5's quality in about half the turns, time and output tokens; 40–50% cheaper.
- Box: used a third of Opus 5's tokens; answers 40% less verbose.
- Kiro: about 40% fewer calls and half the tokens.
- Lovable: a third to half fewer steps.
- Stripe: one session directed a dozen more sessions to rebase 40 stacked PRs.
- Clio: an 18-hour unattended run.

### Inferences
- On Opus 5.5, **xhigh and max are not reliably better than high or medium.**
  - FrontierCode: medium (54.6%) beat high (54.0%) and xhigh (51.4%).
  - Terminal-Bench 4.0: xhigh (66.4%) beat max (64.8%).
  - CursorBench: high equals xhigh (56.0%).
  - Max clearly pays only on GDPval (+26 Elo over xhigh for +$4.70), AutomationBench (+5.6 points for +$0.51) and WANDR (+1.0 for +$8.86).
- **Low collapses on knowledge-work and data-collection tasks:**
  - GDPval-AA: 1224 at low vs 1576 at medium.
  - WANDR: 31.2% at low vs 62.8% at medium.
  - Low on coding is still decent (Terminal-Bench 38.5%, CursorBench 43.7%, FrontierCode 47.3%).
- **Opus 5.5 at low tends to match or beat Opus 5 at medium or higher on coding, at a fraction of the cost:**
  - Terminal-Bench: 38.5% at $1.29 vs Opus 5 medium 41.2% at $7.00.
  - CursorBench: 43.7% at $1.18 vs Opus 5 medium 43.3% at $6.94.
  - It does **not** match on GDPval: low 1224 vs Opus 5 low 1294.
- Single-run noise is large (Terminal-Bench SE ±2.6 points), so differences of 1–2 points between adjacent levels are not meaningful.

### Gaps
- The launch-post chart data are Anthropic-reported but have no stated run counts per point, except where footnoted.
- Opus 4.8 does not appear in any Opus 5.5 launch chart.
- OSWorld 2.1, HLE, Terminal-Bench-Science and Chartography appear only at max (headline table). Per-effort points for computer use are missing.

---

## Q3. How does Opus 5.5 at each level compare with Opus 5 and Opus 4.8?

### Takeaway
Anthropic's consistent message is that Opus 5.5 at medium matches or exceeds Opus 5 at high on coding and knowledge work, and that Opus 5.5 at low comes close on several coding evals at much lower cost. The upgrade figures:
- **Opus 5 → Opus 5.5 (SWE-bench Pro subset):** 91.9% → 92.8% at the two defaults, for 78% less per solved task.
- **Opus 4.8 → Opus 5 (Terminal-Bench 3, high):** 15% → 41% solved, $63 → $28 per solved task.

Opus 4.8 per-effort data is sparse in first-party sources.

### Cited Findings

**Opus 5.5 vs Opus 5, Anthropic statements**
- In Anthropic's testing, Opus 5.5 at medium "matches or exceeds Claude Opus 5 at high on coding and knowledge-work evaluations, and on several coding evaluations low comes close to it at much lower cost" — [Prompting Opus 5.5: Calibrate effort](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5); [Claude Code model config](https://code.claude.com/docs/en/model-config)
- Agentic coding in a real codebase: at default medium it matched or beat Opus 5's high-effort results "in fewer steps and with about half the tokens" — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md); [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Knowledge work: at medium it produced better long analytical deliverables than Opus 5 at high with about 40% fewer output tokens — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Charts: even at low it read charts more accurately than Opus 5 at its highest effort, at about a tenth of the output tokens per chart — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md); [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Computer use: at default effort it matched the success rate Opus 5 reached "only at a much higher effort setting," in fewer steps and with about 40% fewer tokens — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)

**Opus 5.5 vs Opus 5, measured upgrade [A-doc]**
- SWE-bench Pro subset, default to default (Opus 5 high → Opus 5.5 medium): 91.9% → 92.8%, 78% less per solved task, or about 69% less at Opus 5's prices. The doc also cites 40% saving "on typical workloads" from the launch post — [Upgrade the model](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#upgrade-the-model)
- Opus 5's SWE-bench Pro figures average two runs at its default effort and one run at low, from 2026-08-04 — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Chartography at low: Opus 5.5 68.7 at about $0.03/chart vs Opus 5 49 at $0.16/chart — [Benchmarks ref 13](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Internal agentic-coding benchmark, August 2026 runs: Opus 5 at its default (high) with a Fable 5.1 advisor cost $6.21/attempt and was then "the most accurate configuration measured." The executor spent $1.26 less than Opus 5 alone at default, and the consultations cost $2.47 — [Benchmarks ref 11](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Opus 5 vs Opus 4.8 [A-doc]**
- Terminal-Bench 3 (74 tasks, Managed Agents, high, 2 runs per model) — [Upgrade the model](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#upgrade-the-model):
  - Opus 4.7: 7% solved at $183/solved.
  - Opus 4.8: 15% at $63/solved.
  - Opus 5: 41% at $28/solved, a 56% saving per solved task.
- Opus 4.7, 4.8 and 5 each spend $8–$15 per Terminal-Bench 3 task. Opus 4.7 ended 11 of 148 attempts at its output cap. Single runs swing 5–11 points — [Benchmarks ref 20](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- SWE-bench Pro subset, shipped defaults — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs):
  - Opus 5 solves 12 more points than Opus 4.8 at 21% more per solved task.
  - Opus 4.8 solves the same share as Opus 4.7 for 14% less per solved task.
  - **Opus 5 at low beats Opus 4.8's default for about 30% of its cost per solved task.**
- Prompt carry-over: on a 44-ticket support evaluation, prompts written for Opus 4.8 cost 36% more per ticket on Opus 5 with no change in accuracy. After a prompt audit, Opus 5 cost 14% less and accuracy rose from 92% to 97% (CI on the gain: 3–8 points) — [Benchmarks ref 14](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Opus 5 vs Opus 4.8, launch post [A-launch / Customer]** — [Opus 5 launch post](https://www.anthropic.com/news/claude-opus-5)
- Frontier-Bench v0.1: Opus 5 "more than doubles Opus 4.8's performance at a lower cost per task" (mini-SWE-agent harness, mean of 5 attempts).
- CursorBench 3.2 at max: within 0.5% of Fable 5's peak at half the cost per task.
- AutomationBench: "Even at its lowest effort setting, Opus 5 passes more tasks than any other model."
- OSWorld 2.0: surpasses Fable 5's best result at just over a third of the cost.
- Customer: across effort levels, 9 points higher accuracy than Opus 4.8 on financial modeling, with a third fewer turns and tool calls and 60% less time.
- Customer: similar legal-task performance with 26% fewer tokens than Opus 4.8 at max reasoning.
- Customer: about a seventh of Opus 4.8's reasoning tokens and under half its latency on a trading benchmark.

**Opus 4.8 absolute scores [3P, effort unspecified]**
- Terminal-Bench 2.1 74.6%, SWE-bench Pro 69.2%, SWE-bench Verified 88.6% (Opus 4.7: 66.1%, 64.3%, 87.6%). These relay Anthropic's launch table, which is an image on the launch post — [allthings.how](https://allthings.how/?p=30124); [Labellerr](https://www.labellerr.com/blog/claude-opus-4-8-vs-4-7-comparison/amp/); [llm-stats](https://www.llm-stats.com/blog/research/claude-opus-4-8-launch)
- Opus 4.8 is "around four times less likely than its predecessor to allow flaws in code it has written to pass unremarked" [A-launch] — [Opus 4.8 launch post](https://www.anthropic.com/news/claude-opus-4-8)
- Customer: on CursorBench, Opus 4.8 "exceeds prior Opus models across every effort level" — [Opus 4.8 launch post](https://www.anthropic.com/news/claude-opus-4-8)

**Speed and tokens**
- Opus 5.5 generates output tokens more than 30% faster than Opus 5 and tends to finish the same task with fewer tokens — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5); [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- Opus 5.5 tool-use system prompt overhead: 286 tokens (`auto`/`none`). Opus 5: 286 tokens, or 406 with `any`/`tool`. Opus 4.8: 290, or 410 — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)

### Inferences
- **Per-level mapping:** on coding, Opus 5.5 low ≈ Opus 5 medium; Opus 5.5 medium ≥ Opus 5 high or max; Opus 5.5 high or xhigh exceeds anything Opus 5 reached. Evidence: launch-post charts on Terminal-Bench 4.0 and CursorBench, plus the docs' statements.
- On knowledge work (GDPval): Opus 5.5 medium (1576) beats Opus 5 medium (1476) but trails Opus 5 high (1581) by about 5 Elo, at 28% of the cost. Opus 5.5 high (1692) is needed to clearly beat Opus 5 high and xhigh.
- Opus 4.8 is now strictly dominated on cost per solved task for coding: Opus 5 at low beats Opus 4.8's default for about 30% of the cost, and Opus 5.5 is 78% cheaper per solved task than Opus 5 at default. Implied Opus 4.8 SWE-bench Pro subset score at default ≈ 80% (91.9 − 12), derived from the text.
- Implied Opus 5 alone at default on the internal agentic-coding benchmark ≈ $5.00/attempt ($6.21 − $2.47 + $1.26), vs $0.84 for Opus 5.5 at medium. This is derived; the score is not given.

### Gaps
- No Anthropic per-effort sweep for Opus 4.8 on any benchmark in reachable first-party sources. The Opus 4.8 and Opus 5 launch-post charts are images without embedded data.
- The Opus 4.8 headline benchmark numbers are only available via third-party relays; the effort used isn't stated there.
- No direct Opus 5.5 vs Opus 4.8 head-to-head except Opus 4.8 serving as the cyber fallback.

---

## Q4. What does Anthropic recommend for each effort level on each Opus model, and what are the behavioral caveats?

### Takeaway
- **Opus 5.5:** start at medium (the default). Test low, which comes close on coding. Use high where edge cases and verification matter. Reserve xhigh and max for measured gains. Thinking is always on, turns run longer than on Opus 5 at the same level, and lowering effort beats prompting for brevity.
- **Opus 5:** start at high (the default) and sweep down; low and medium are "unusually effective." Effort doesn't shorten visible output.
- **Opus 4.8:** start at xhigh for coding and agentic work, and use high as the minimum elsewhere. It respects low and medium strictly and can under-think.

### Cited Findings

**Generic per-level guidance (Effort doc table)** — [Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort)
- low: "Simpler tasks that need the best speed and lowest costs, such as subagents."
- medium: "Agentic tasks that require a balance of speed, cost, and performance."
- high: "Complex reasoning, difficult coding problems, agentic tasks."
- xhigh: "Long-running agentic and coding tasks (over 30 minutes) with token budgets in the millions."
- max: "deepest possible reasoning," with no constraint on token spending.
- Per-model recommendations override this table.
- Lower effort makes fewer, terser tool calls with less preamble. Higher effort makes more tool calls, explains its plan and writes more detailed summaries and code comments. Effort is a behavioral signal, not a strict budget.

**Claude Code guidance, citing tests on Opus 5.5 and Fable 5.1** — [Claude Code model config](https://code.claude.com/docs/en/model-config)
- low: quick exchanges where you review each result, such as brainstorming, a first sketch or a rename.
- medium: the Opus 5.5 default; "day-to-day engineering work with a clear scope, such as implementing a new feature."
- high: "Work where verification matters or edge cases are likely, such as fixing a bug in an existing codebase."
- xhigh: deeper reasoning at higher token spend.
- max: "Hard problems you want Claude to work through without you, such as finding security vulnerabilities," but it "may show diminishing returns and is prone to overthinking."
- At higher levels Claude "tested more edge cases and verified more of its work… made more choices on its own"; at lower levels it "returned a starting point sooner."
- Claude Code defaults: Opus 5.5 medium; Opus 5 and Opus 4.8 high; Opus 4.7 xhigh.

**Opus 5.5**
- Default medium. Opus 5 and earlier Opus default to high, so an omitted `effort` runs one level lower. Sweep effort on your own evals. At xhigh or max, set a large `max_tokens` — [Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort)
- Thinking always on: `{type:"disabled"}` and budget_tokens return a 400 at every effort level — [Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort); [What's new in Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5)
- Start at medium and test neighboring levels. Reserve xhigh and max "for work where you have measured a quality gain." All five levels are supported and max is uncapped — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- "At a given level, Claude Opus 5.5 tends to think more per turn than Claude Opus 5, especially at xhigh and max." If you keep the Opus 5 effort setting, expect longer turns and more output tokens — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Lower effort before adding "think less" instructions: it reduces thinking, cost and latency more reliably than prompting — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- `max_tokens` guidance differs: 128,000 has "worked well" for long agentic coding turns in one source; 64K is "a reasonable starting point" in another — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5); [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- At xhigh and max, turns run longer than on Opus 5, so plan timeouts, streaming and progress UX — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Latency-sensitive routes: start at low. At low "the model keeps its thinking short; how often it skips thinking altogether depends on the prompts." The system-prompt line "Answer directly without deliberating." can cut thinking and time to first token further — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Chat:
  - Removing "think carefully before answering" lines made replies start sooner, with no clear quality drop.
  - In multi-turn chat the model sometimes revisits earlier answers, which adds thinking and latency. Two sentences in the system prompt can tell it to treat them as settled.
  - Source: [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Unattended runs:
  - Some progress updates end the turn with `end_turn`, so a naive loop stops early.
  - A system-prompt addition naming the unwanted early stops helps, at the cost of somewhat more tool calls and output tokens.
  - Source: [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Multi-app workflows: a "look around before acting" instruction raised correct completions "at both medium and max effort," for slightly more tool calls and tokens — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Vision: the model uses image tools (crop, zoom) more effectively at higher effort. Without tools, raising effort improves technical drawings but "does little for charts" — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Opus 5.5 "sustains long-running autonomous work better than Claude Opus 5, such as multihour audits and migrations of large code bases run end to end with parallel subagents" — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Mid-conversation effort changes: a top-level effort change invalidates the cache. Per-message effort (beta) keeps it — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
  - Measured on Opus 5.5 with a ~101K-token conversation [A-doc]: a top-level effort change cost $0.41 vs $0.020 for a per-message change. Editing the system prompt cost $0.50 vs $0.020 for a mid-conversation system message — [Benchmarks ref 18](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Safeguards: biology, cyber and reasoning-extraction classifiers. Biology is new versus Opus 5. Vulnerability-finding in source code is allowed. Most cybersecurity tasks are re-routed to Opus 4.8 — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5); [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
  - Measured impact [A-doc]: 6 GPQA biology refusals per run, and 11 of 12 attempts stopped on DeepResearch Bench II biology tasks — [Benchmarks refs 7, 9](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Positioning: "Most workloads start with Claude Opus 5.5." Fable 5.2 is "for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.5 at higher effort still fall short" — [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview); [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)

**Opus 5**
- Default high. Use low and medium "liberally as your primary control for token cost and response time wherever your evals show quality holds." Step up to xhigh for demanding coding and agentic work, or to max "when a task justifies unconstrained token spending." At xhigh and max, start `max_tokens` at 64K — [Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort)
- Max "can show diminishing returns and overthink simpler tasks" — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Effort controls thinking, not visible length: lowering it doesn't reliably shorten responses. A short conciseness instruction cut response length by about 20% — [Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort); [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Thinking is on by default and can be disabled only at high or below (400 at xhigh or max).
  - With thinking disabled, tool calls can leak as plain text and silently never run.
  - "For most tasks, thinking enabled at low effort performs better than thinking disabled at similar cost."
  - Source: [Prompting Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)
- Opus 5 is strongest on difficult multi-file work, and "the gap over prior models is smaller on easy single-turn edits." — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Code review "stays accurate at lower effort, which makes a cheap fast pass at review time plus a thorough pass later a practical pattern" — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- It delegates to subagents readily, "the opposite of Opus 4.8," which multiplies cost and latency, so cap spawns — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- It sometimes thinks before its first visible block, raising time to first token. Add "Latency-sensitive; begin your visible answer immediately" on chat and voice routes — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)

**Opus 4.8**
- "The guidance for Claude Opus 4.7 also applies to Claude Opus 4.8. Start with xhigh for coding and agentic use cases, use high for most other intelligence-sensitive workloads, and step down to medium or low only when you've measured that the lower level holds quality." API default is high — [Effort doc](https://platform.claude.com/docs/en/build-with-claude/effort)
- Per-level guidance — [Prompting Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8):
  - max: "might show diminishing returns… prone to overthinking."
  - xhigh: "best setting for most coding and agentic use cases."
  - high: balanced; use a minimum of high for intelligence-sensitive work.
  - medium: cost-sensitive work.
  - low: "short, scoped tasks and latency-sensitive workloads that are not intelligence-sensitive."
- Opus 4.8 "respects effort levels strictly, especially at the low end… on moderately complex tasks running at low effort there is some risk of under-thinking." It favors reasoning over tool calls; "high or xhigh effort settings show substantially more tool usage in agentic search and coding" — [Prompting Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8)
- Conflicting nuance in the local migration guide: it says "start at high as the default and iterate rather than defaulting to xhigh," sweeping medium, high and xhigh with "xhigh for coding/agentic." It reserves max for "extremely hard, latency-insensitive cases." For long-horizon work: full spec up front and high or xhigh — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Launch post: defaults to high. "Extra" (xhigh in Claude Code) is recommended "for difficult tasks and long-running asynchronous workflows." High spends similar tokens to Opus 4.7's default on coding, with better performance — [Opus 4.8 launch post](https://www.anthropic.com/news/claude-opus-4-8)
- Opus 4.8 under-reaches for search, subagents, file memory and custom tools, and needs explicit triggers. It narrates more and asks more often than Opus 4.7 — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- With no `thinking` field, Opus 4.8 runs without thinking; adaptive thinking must be set explicitly — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)
- Claude Code fallback behavior: a session on Opus 5.5 at medium that falls back to Opus 4.8 stays at medium, although Opus 4.8 defaults to high — [Claude Code model config](https://code.claude.com/docs/en/model-config)

### Inferences
- **Draft chart mapping from first-party guidance** (Anthropic did not publish this as a single table):

| Kind of work | Model and effort | Basis |
| --- | --- | --- |
| Quick code edits | Opus 5.5 low | |
| Day-to-day feature work | Opus 5.5 medium | |
| Bug fixing and code review | Opus 5.5 high | Or low or medium for a cheap first review pass, per Deloitte and Opus 5 guidance |
| Long unattended or multi-hour agent runs | Opus 5.5 high or xhigh | Docs' definition: xhigh is for tasks over 30 minutes |
| Hard unattended problems such as security audits | Opus 5.5 max | Claude Code guidance; watch overthinking |
| Chat and latency-sensitive work | Opus 5.5 low | Remove "think carefully" lines |
| Chart and visual reading | Opus 5.5 low | Plus crop tools at higher effort for dense inputs |
| Knowledge work and writing deliverables | Opus 5.5 medium to high | GDPval jumps +116 Elo medium→high and +128 high→xhigh |

- Opus 4.8 is the one Opus model where Anthropic tells users to start **above** the default (xhigh). Opus 5.5 is the one where the default is **below** high. The same level name therefore means very different things across the three models.

### Gaps
- Anthropic gives no per-level guidance specific to math or science reasoning on Opus 5.5, beyond the DRACO, HLE and physics low-vs-medium deltas (Q1).
- The "Spending your effort" Claude Code blog post (claude.dev) is cited in Claude Code docs as showing the same tasks at each level, but the host was blocked in this environment.

---

## Q5. What did Anthropic measure for strategies involving Opus (re-running failures at higher effort, advisor, orchestrator/subagents, time signals, budgets)?

### Takeaway
Re-running failures at higher effort was the clearest win:
- **Opus 5.5 low first, failures re-run at high:** 96.4–97.5% solved for about $0.17/task.
- **Everything at high:** 94.8–95.8% for $0.29.

The other strategies:
- **Advisor (Opus 5.5 high + Fable 5.1):** +1.7 points (90.1%) for about 2.1× the cost, about what more effort buys.
- **Sonnet 5.5 subagents under an Opus 5.5 orchestrator:** paid off only on work larger than one context window, at about a third less cost and the same score.
- **Haiku 5.5 subagents:** were "an alternative to lowering effort, not better."

### Cited Findings

**Re-run failures at higher effort [A-doc]** (SWE-bench Pro subset, Opus 5.5, computed task by task; re-run costs include the failed cheap attempts)
- low first, high on failures: 96.4–97.5% across run pairings, about $0.17/task — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- medium first, high on failures: 96.0–97.1%, about $0.24 — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- high re-run on its own failures: 96.9%, $0.31 — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- everything at high: 94.8–95.8% (95.3% pooled), $0.29 — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- At low, 13% of tasks failed. With those re-run at high, the pass rate was slightly above all-high "for a little over half the cost." The "Start here" table puts the saving at about 40% vs all-high at the same pass rate — [Re-run failures](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#re-run-failures-at-higher-effort); [Start here](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#start-here)
- Conditions: use this "for the saving, not the lift." It needs a reliable failure signal, and each first-pass failure costs two runs of wall-clock time — [Re-run failures](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#re-run-failures-at-higher-effort)

**Advisor tool, executor stays in the loop [A-doc]**
- Opus 5.5 at high with a Fable 5.1 advisor, on the internal agentic-coding benchmark — [Advisor strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#advisor-strategy-escalate-hard-decisions); [Benchmarks ref 11](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs):
  - 90.1% vs 88.4% for high alone, +1.7 points "at the edge of run-to-run noise."
  - $2.92/attempt, about 2.1× high alone; vs medium, +3.5 points for about 3.5× the money.
  - About 1.4 consults per attempt (1.39 requested, 1.35 received); 4% of attempts got no advice.
  - Executor cost $1.36 vs $1.38 alone, so the advice saved almost no executor cost. The consults cost $1.55.
  - The result "lands about on Claude Opus 5.5's own effort curve," so the advisor bought about what more effort does.
- Opus 5.5 at low with a Fable 5.1 advisor, on Chartography: it consulted on 1 of 300 tasks and scored 61.7, 7 points **below** low alone (68.7). Cost was about the same — [Advisor strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#advisor-strategy-escalate-hard-decisions); [Benchmarks ref 13](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Opus 5.5 as the advisor to Haiku 5.5 or Sonnet 5.5 on GPQA: never consulted; the cost was +12% and +25% per question for no gain — [Advisor strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#advisor-strategy-escalate-hard-decisions)
- Sonnet 5.5 consulting an Opus 5.5 advisor on 20 SWE-bench Pro problems: 0 of 20 at high, and 3–4 of 20 at xhigh — [Benchmarks ref 3](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Older result, Opus 5 at low with a Fable 5.1 advisor on Chartography (August): mean 65.0 at $0.47/chart, consulting on 88% of tasks. This matched Fable 5.1 alone at medium at about 1.8× the cost — [Benchmarks ref 13](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- The advisor tool's definition adds about 1,000 prompt tokens per request — [Advisor strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#advisor-strategy-escalate-hard-decisions)

**Orchestrator and subagents [A-doc]**
- Defect-search corpus (larger than one context window), Opus 5.5 orchestrator at high:
  - With Sonnet 5.5 subagents: F1 0.831 at $139. That is 0.4 points above Opus 5.5 alone at medium ($200) and 1.9 below alone at high ($236), so about a third cheaper than medium alone for the same score.
  - With Haiku 5.5 subagents: 0.677 at $47.
  - Fable 5.2 as the orchestrator instead: 19% more cost, same score.
  - Source: [Orchestrator strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#orchestrator-strategy-delegate-bulk-work); [Benchmarks ref 8](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Haiku 5.5 subagents on coding (134 tasks on Managed Agents):
  - Opus 5.5 at medium alone: 72.1% at $4.78/attempt.
  - With Haiku 5.5 subagents: 68.8% at $3.35, or 67.9% at $3.27 with a delegation prompt (−32% cost, −4.2 points, CI 1.3–7.1).
  - Opus 5.5 at low alone: 63.0% at $1.84 (−62% cost, −9.1 points).
  - Anthropic says the subagents were "about what a mix of low and medium without subagents would give at that cost."
  - Source: [Orchestrator strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#orchestrator-strategy-delegate-bulk-work); [Benchmarks ref 29](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- When the work is one dependent chain or fits in one context, "the orchestrator's model alone at lower effort came out ahead in every case measured on earlier models" — [Orchestrator strategy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#orchestrator-strategy-delegate-bulk-work)
- On DRACO, an Opus 5.5 lead agent able to spawn helpers rarely did so: 5 of 300 attempts on DRACO, 13 of 1,479 on HLE, 0 of 280 on physics — [Benchmarks ref 21](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Time signals [A-doc]** (a "time matters" sentence plus an elapsed-seconds clock on each request)
- Opus 5.5 single agent at medium on DRACO: −47% time and −60% cost on the typical task, −4.1 points — [Show the model elapsed time](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#show-the-model-elapsed-time)
- HLE: −14% time, −9% cost, score change not clear — [Benchmarks ref 22](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Physics: −7% time, −4% cost, −3.0 points — [Benchmarks ref 23](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)
- Lowering effort to low saved more time and cost than the time signals, and lost more score — [Benchmarks ref 21](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#refs)

**Budgets [A-doc]**
- Managed Agents session budgets: a dollar cap per session, which pauses with `stop_reason: budget_reached` — [Set budgets](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#set-budgets-and-output-caps)
- Opus 5.5 supports task budgets (beta) — [What's new in Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5)
- In small agent-team research evaluations, a time budget kept answer quality comparable to a single agent while finishing "considerably sooner." The budget is advisory, so keep your own timeout — [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- WANDR launch runs used a 980K-token task budget [A-launch] — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)

**Tail cost [A-doc]**
- On a 20-problem WideSearch run, the two costliest problems carried 43% of the spend, and the cheapest half only 10%. Anthropic advises pricing the hardest tenth of tasks — [Compare models](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#compare-models-on-cost-per-task)

### Inferences
- **For checkable coding work** (tests, CI), "Opus 5.5 low with failures re-run at high" dominates any fixed level up to high on cost per solved task. Use it for high-volume or batch fix-it work where latency on failures is acceptable.
- **For orchestration:** an Opus 5.5 orchestrator with Sonnet 5.5 workers is justified only when work spans more than one context window (large corpora, codebase-wide audits). Otherwise a single Opus 5.5 at lower effort is cheaper. Opus 5.5 rarely self-delegates unless prompted, unlike Opus 5, which over-delegates.
- **The advisor pattern isn't worth it** for an Opus 5.5 executor: raising Opus 5.5's own effort to xhigh (91.1% at $4.11) gives a similar or better point on the curve than high plus an advisor (90.1% at $2.92).

### Gaps
- No Opus 5.5 task-budget experiment with a quantified score/cost trade-off is published. There is no "task budget at N tokens vs effort level" table.
- No re-run-failures data for Opus 5 or Opus 4.8, and none for Opus 5.5 on non-coding work.

---

## Q6. Prices per MTok, fast mode price and speed, and deprecation/retirement dates

### Takeaway
- **Opus 5.5:** $4/$20 per MTok (cache reads $0.20, batch $2/$10); fast mode $8/$40 at up to 2.5× output speed.
- **Opus 5 and Opus 4.8:** $5/$25 (cache reads $0.50, batch $2.50/$12.50).
- **Opus 5 fast mode:** $10/$50, research preview.
- **Opus 4.8 fast mode:** removed 2026-11-30; the API now rejects it.
- **Earliest retirement dates:** Opus 5.5 not before 2027-09-22, Opus 5 not before 2027-07-24, Opus 4.8 not before 2027-05-28.

### Cited Findings

**List prices** (input / 5-min cache write / 1-hour cache write / cache read / output, per MTok)
- Opus 5.5: $4 / $5 / $8 / $0.20 / $20. Cache reads are 0.05× input — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Opus 5: $5 / $6.25 / $10 / $0.50 / $25 — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Opus 4.8: $5 / $6.25 / $10 / $0.50 / $25 — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Batch: Opus 5.5 $2/$10; Opus 5 and Opus 4.8 $2.50/$12.50 — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- All three: 1M context, 128K max output, 300K output on Batch with a beta header — [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- Opus 5.5 comparative latency is rated "Moderate," the same as Fable 5.2; Sonnet 5.5 is "Fast" — [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- Opus 5.5 list prices are 20% below Opus 5's, and cache reads 60% below. Cache reads "make up the majority of agentic and coding work costs" — [Opus 5.5 launch post](https://www.anthropic.com/news/claude-opus-5-5)
- Output costs 5× input on Opus 5.5 — [Set budgets](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#set-budgets-and-output-caps)
- Rate limits: Opus 5.5 has a separate pool from Opus 5. Opus 5 is separate from the combined Opus 4.5–4.8 bucket. Opus 5.5 has no Priority Tier — [Local migration guide](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)

**Fast mode**
- Up to 2.5× higher output tokens per second. The gain is in output speed, not time to first token — [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode)
- Opus 5.5: $8/$40 per MTok (2× standard), no beta flag — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing); [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode)
  - Platforms: Claude API, Claude Models on Google Cloud (Anthropic managed), and Microsoft Foundry on Azure as a separate `claude-opus-5-5-fast` deployment.
  - Not available on the Batch API. A default fast-mode rate limit applies in the Start, Build and Scale tiers.
- Opus 5: $10/$50, research preview. Access via an account manager or waitlist — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing); [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode)
- Opus 4.8: launched at $10/$50 for fast mode, "three times cheaper than it was for previous models" (historical, May 2026) — [Opus 4.8 launch post](https://www.anthropic.com/news/claude-opus-4-8)
- **Opus 4.8 fast mode was deprecated 2026-10-30 and removed 2026-11-30.** "If Opus 4.8 is still your model with fast mode on, the API rejects your requests" — [Claude Code fast mode](https://code.claude.com/docs/en/fast-mode)
  - The current API pricing page lists fast mode only for Fable 5.2, Mythos 5.2, Opus 5.5 and Opus 5 — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Opus 4.7 fast mode was removed 2026-07-24 — [Claude Code fast mode](https://code.claude.com/docs/en/fast-mode)
- Switching speed mid-conversation misses the prompt cache — [Show the model elapsed time](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#show-the-model-elapsed-time)

**Deprecation and retirement status** — [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- `claude-opus-5-5`: Active; retirement not sooner than 2027-09-22.
- `claude-opus-5`: Active; not sooner than 2027-07-24.
- `claude-opus-4-8`: Active; not sooner than 2027-05-28.
- Older Opus for context:
  - Opus 4.5 was deprecated 2026-11-23 and retires 2027-01-22, with `claude-opus-5-5` as the replacement.
  - Opus 4.1 was retired 2026-08-05.
  - Opus 4 was retired 2026-06-15.

### Inferences
- At list prices, Opus 5.5 fast mode ($8/$40) costs less than standard Opus 5 or 4.8 at 1.6× their $5/$25. Combined with Opus 5.5's lower token use, fast mode on Opus 5.5 is plausibly cheaper per task than standard Opus 5 for latency-critical interactive coding. This is not measured by Anthropic.
- Opus 4.8's remaining reason for use is as the cyber-category fallback for Opus 5 and 5.5 refusals. Its own guidance is to start at xhigh, which makes it the most token-hungry Opus by default, with no fast-mode option since 2026-11-30.

### Gaps
- No published tokens-per-second or seconds-per-turn figures for any Opus model at any effort level. Only relative figures exist: "more than 30% faster than Opus 5," fast mode "up to 2.5×," and the DRACO time ratios.
- No Opus 4.8 cost-per-task figures at each effort level in reachable first-party sources.
