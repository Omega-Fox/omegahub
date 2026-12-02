# Independent (non-Anthropic) benchmarks of current Claude models by effort level, including speed

Research date: 2026-12-02. Scope: Fable 5.2, Fable 5.1, Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5, Haiku 5.5 at low / medium / high / xhigh / max.

**How these notes were made, and the main caveat.** Full-page fetches failed for every host tried: zapier.com, paddo.dev, rits.shanghai.nyu.edu and openclawdatabase.com all returned DNS errors. artificialanalysis.ai and useaxentix.com were blocked from the start. As a result, **every number below comes from search-engine result snippets and summaries, not from a full read of the page**. The search summarizer was sometimes wrong. For example, it once said "no result mentions Fable 5.2" when the results it had just returned plainly did. Treat exact figures as medium confidence, and re-check the most important ones on the live pages before publishing. Every Artificial Analysis (AA) number here is **second-hand**: it comes from AA pages as quoted in search snippets, from AA's X posts as indexed by search, or from pages that cite AA. Labels used throughout: **[rigorous]** means a benchmark org or arXiv paper with a stated method; **[practitioner]** means a real measurement with a small sample; **[aggregator/SEO]** means numbers that may be copied or unverified; **[vendor-adjacent]** means the source is Anthropic or Anthropic staff, or is restating Anthropic's figures.

---

## 1. Artificial Analysis Intelligence Index per model and effort level, with cost to run and tokens used

### Takeaway
AA's figures exist in at least two index versions that cannot be compared directly: **v4.3** (Sept 2026, Opus 5.5 launch) and **v5** (published 2026-10-27). v5 dropped GDPval-AA v2.1, SciCode and AA-LCR v1.1, and it widened the effort spread. The secondary-report figures in the brief mostly check out once each is matched to its version. On v5, Fable 5.2 runs 54 (low) to 65 (max) and Opus 5.5 runs 35 (low) to 58–59 (max). The "Fable 5.1 ≈ 53" figure is from **v4.3**, not v5. On v5, Fable 5.2 at high (62, about $9.08 per task) beats Opus 5.5 at max (58–59, $10.04 per task). This is the strongest independent support for Anthropic's claim that "Fable high ≈ Opus best for less", but AA's cost gap is about 10%, not the "half the cost" Anthropic claims.

### Cited Findings
**Index versions**
- AA's Intelligence Index **v5** was published on 2026-10-27. It **removed GDPval-AA v2.1, SciCode and AA-LCR v1.1**, so v4.3 and v5 scores are not comparable. — [AA v5 article (via search)](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5); [cellcog summary](https://cellcog.ai/blog/artificial-analysis-intelligence-index-v5/)
- AA's X post on v5: "Effort settings matter more in v5 than in v4.3. Claude Opus 5.5 scores 35 at low effort and 58 at max, at 10x the cost per Intelligence Index task ($0.98 vs $10.04). Claude Sonnet 5.5 spans 29 points from low to max, up from 20 in v4.3". — [Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2115265184025674152)
- Second-hand reports of the v5 leaderboard top conflict. One says GPT-6 Astra (max) leads at 63 with Opus 5.5 (max) at 59. Another says Opus 5.5 (max) leads at 58 ahead of GPT-6 Astra (max) at 57. A third gives "46%", which suggests a different scale or page. The v5 cost-per-task figures quoted are **Opus 5.5 max $10.04, GPT-6 Astra max $6.24, GPT-6.1 Sol max $1.27**. These figures predate Fable 5.2 being added. — [cellcog](https://cellcog.ai/blog/artificial-analysis-intelligence-index-v5/); [AA v5 article (via search)](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)

**Fable 5.2 (v5)**
- **Low 54 / medium 56 / high 62 / xhigh 62 / max 65.** Cost per Index task: **$3.10 / $3.80 / $9.08 / $14.83 / $26.54**. Low is "well above the similar-tier median of 41". These figures come from AA's Fable 5.2 model pages as quoted in search snippets. — [AA Fable 5.2 (low)](https://artificialanalysis.ai/models/claude-fable-5-2-low); [AA Fable 5.2 models](https://artificialanalysis.ai/models/claude-fable-5-2)
- LLM Matchmaker headline: "Claude Fable 5.2 Is First on Artificial Analysis at 65 and 20% Cheaper per Token. On AA's Workload, Each Task Costs Twice What Fable 5.1 Did." The page also notes that the index version changed, so earlier-model v4.3.2 figures are not comparable. [aggregator] — [llmmatchmaker.com](https://llmmatchmaker.com/blog/claude-fable-5-2)
- Lindy's own table cites AA at **Fable 5.2 $26.54 per task vs Opus 5.5 $10.04 per task** at max. — [Lindy](https://www.lindy.ai/blog/fable-5-2-vs-opus-5-5)

**Opus 5.5**
- **v4.3 (Sept 2026 launch).** Opus 5.5 (max) is #1 at **58**, 5 points above GPT-6 Astra and Fable 5.1, which are tied at **53**. AA: "highest score we have measured by several points". Opus 5.5 (max) used about **119k output tokens per Index task**, against about **73k for Opus 5 (max)**. AA said **four of five effort levels (max, xhigh, high, medium) sit on the intelligence-vs-cost-per-task frontier**; low does not. — [AA Opus 5.5 article (via search)](https://artificialanalysis.ai/articles/claude-opus-5-5); [OfficeChai](https://officechai.com/ai/claude-opus-5-5-creates-5-point-lead-over-gpt-6-astra-jumps-to-top-spot-on-artificial-analysis-intelligence-index/); [AA on X](https://x.com/ArtificialAnlys/status/2102438210798514391)
- **v4.3 per-effort ladder.** Max 58, xhigh 56, high 54, medium 51 (51.2 on "v4.3.2"), low 42. Low is cheapest per task. Costs quoted against this ladder include about **$0.55 (low), $3.46 (xhigh), $5.98 (max)**. AICharts headline: "leads the Intelligence Index at 57.6 for $5.98". — [AA Opus 5.5 comparison pages (via search)](https://artificialanalysis.ai/models/comparisons/claude-opus-5-5-low-vs-claude-opus-5-5); [eesel review](https://www.eesel.ai/blog/claude-opus-5-5-review); [aicharts.io](https://aicharts.io/blog/opus-5-5-intelligence-index); [agentspulse](https://agentspulse.github.io/tutorials/claude-opus-5-5-pricing/)
- **v5 per-effort ladder** (AA-hosted releases page, quoted in a search snippet): **max 59, xhigh 58, high 52, medium 48, low 35**. The AA X post gives max as 58. goremy.ai separately cites **Opus 5.5 high = 52** on AA. Medium cost is quoted at between **$1.34 and $2.45** per task, depending on the snapshot. The $3.46 figure is attributed by some sources to xhigh (v4.3, score 56) and by others to high (score 52), so its attribution is unresolved. — [AA Opus 5.5 releases page (via search)](https://artificialanalysis.ai/models/releases/claude-opus-5-5); [goremy.ai](https://goremy.ai/blog/articles/fable-5-2-medium-vs-opus-5-5-high); [AA on X](https://x.com/ArtificialAnlys/status/2115265184025674152)
- The New Stack, summarising AA v4.3: Opus 5.5 scored 58 against 53 for both Fable 5.1 and GPT-6 Astra, and "cost 34% less than Fable 5.1 to run it". — [The New Stack](https://thenewstack.io/claude-opus-5-5-vs-fable-5-1/)

**Fable 5.1**
- **At its launch (an earlier index version):** max **66**, xhigh **65** ($2.72/task), against Opus 5 (max) **63** ($2.34), Fable 5 62, GPT-5.6 Sol 61 and Grok 4.6 61. Max cost was $3.76 (article) or $3.69 (model page). The five effort settings **span 11x in output tokens (13.1M at low to 143.7M at max across the whole Index)** and score **58 to 66**. A secondary source reports **$0.77/task at low and $1.43 at high**. OfficeChai called it the "most expensive model on AA Intelligence Index, costs 57% more than Opus 5". [OLDER: pre-v4.3] — [AA Fable 5.1 article (via search)](https://artificialanalysis.ai/articles/claude-fable-5-1); [FourWeekMBA](https://fourweekmba.com/ai-claude-fable-5-1-artificial-analysis-cost-benchmark/); [OfficeChai](https://officechai.com/ai/claude-fable-5-1-by-far-most-expensive-model-on-artificial-analysis-intelligence-index-costs-57-more-than-opus-5/)
- **v4.3:** Fable 5.1 = **53**, tied with GPT-6 Astra. — [OfficeChai](https://officechai.com/ai/claude-opus-5-5-creates-5-point-lead-over-gpt-6-astra-jumps-to-top-spot-on-artificial-analysis-intelligence-index/)
- **AA model page, version unstated (likely v5):** max 49, xhigh 50, high 47, medium 43, low 39. On this page xhigh scores above max. — [AA Fable 5.1 releases page (via search)](https://artificialanalysis.ai/models/releases/claude-fable-5-1)

**Sonnet 5.5**
- **v4.3 launch:** Sonnet 5.5 scored **56**, 2 points behind Opus 5.5 (max), "at the highest Output Tokens per Task we've seen". With max effort it gained 18 points over Sonnet 5 and ranked #2. About **193k output tokens per task, roughly 60% more than Opus**. Launch cost was **$7.60 per task at max**, against $0.41 at low. — [AA on X](https://x.com/ArtificialAnlys/status/2104640155843989864); [DeepLearning.AI The Batch](https://www.deeplearning.ai/the-batch/claude-fills-out-its-model-family); [senn-tech](https://senn-tech.com/en/blog/claude-sonnet-5-5)
- **v5 (AA model page):** **max 55, xhigh 50, high 41, medium 31, low 26**. Current max cost is **$10.02 per task** (the launch article said $7.60), against **$10.04 for Opus 5.5 max** on v5.0.1. On v5, Sonnet 5.5 at max is therefore no cheaper per task than Opus 5.5 at max. — [AA Sonnet 5.5 models](https://artificialanalysis.ai/models/claude-sonnet-5-5); [beri.net](https://www.beri.net/article/claude-sonnet-5-5-vs-opus-5-5-cost-per-task-matched-score-effort-between-tools-migration)
- One source says Sonnet 5.5 at max ties Opus 5.5 at xhigh, at **$7.60 vs $3.46 per task** (v4.3-era costs). — [beri.net](https://www.beri.net/article/claude-sonnet-5-5-vs-opus-5-5-cost-per-task-matched-score-effort-between-tools-migration)

**Haiku 5.5**
- **Launch:** **43**, 13th on AA, and called the fastest model AA had tested by tokens per second. — [DeepLearning.AI The Batch](https://www.deeplearning.ai/the-batch/claude-fills-out-its-model-family)
- **Per-effort ladder, likely v4.3** (comparison table quoted by blogs): **low 29 ($0.02/task), medium 34 ($0.05), high 38 ($0.08), xhigh 41 ($0.12), max 43 ($0.21)**. Response time runs from **13 s (low) to 434 s (max)**. Tokens: about **162k output tokens per Index task at max**, about 3x GPT-6 Luna's 50k, and about **55k at high**. [aggregator-relayed AA] — [beam.ai](https://beam.ai/agentic-insights/claude-haiku-5-5-subagents); [benchlm.ai](https://benchlm.ai/models/claude-haiku-5-5); [kingy.ai](https://kingy.ai/blog/claude-haiku-5-5-benchmarks-specs-sol-luna/)
- **v5:** Haiku 5.5 (max) = **36**, against Sonnet 5.5 (high) = 42. — [AA Haiku vs Sonnet comparison (via search)](https://artificialanalysis.ai/models/releases/comparisons/claude-haiku-5-5-vs-claude-sonnet-5-5)

**Opus 5 / Sonnet 5 (older models)**
- Opus 5 (max) = 63 on the index version in use at Fable 5.1's launch, at $2.34 per task. [OLDER] — [AA Fable 5.1 article (via search)](https://artificialanalysis.ai/articles/claude-fable-5-1)
- On v4.3, Sonnet 5.5 at max was +18 points over Sonnet 5. — [AA on X](https://x.com/ArtificialAnlys/status/2104640155843989864)

### Inferences
- **Status of each secondary-report figure in the brief:**
  - Fable 5.2 low ≈ 54: **confirmed** (v5).
  - Fable 5.2 max ≈ 65: **confirmed** (v5).
  - Opus 5.5 max 58–59: **confirmed**. It is 58 on v4.3 and either 58 or 59 on v5, depending on the page.
  - Opus 5.5 low ≈ 35: **confirmed** (v5). It is 42 on v4.3.
  - Fable 5.1 ≈ 53: **confirmed, but on v4.3**. Do not chart it against v5 numbers. On v5 the model page shows 39–50.
- **v5 shows clear diminishing and even negative returns at the top:**
  - Fable 5.2: high and xhigh both score 62, but xhigh costs 63% more ($14.83 vs $9.08). Max adds 3 points for 1.8x the cost of xhigh.
  - Opus 5.5: xhigh (58) ≈ max (58–59).
  - Fable 5.1 (v5 page): xhigh 50 > max 49.
  - On AA's data, **xhigh is rarely worth it over high for Fable 5.2, and max is rarely worth it over xhigh for Opus 5.5**.
- **Sonnet 5.5 is the most effort-sensitive model on v5.** It scores 26 at low and 55 at max, a 29-point spread. Below high it trails Opus 5.5 by a wide margin: 31 vs 48 at medium. "Sonnet medium" is therefore a much weaker setting on v5 than the v4.3-era coverage suggested.
- Cross-check against Anthropic's claim that Fable 5.2 high ≈ Opus 5.5 best at about half the cost:
  - **Direction agrees.** On AA v5, Fable 5.2 high (62) is ≥ Opus 5.5 max (58–59).
  - **The magnitude does not.** The cost ratio is about 0.9x ($9.08 vs $10.04), not 0.5x.
  - At the same effort, Fable 5.2 costs about 2.6x Opus 5.5 at max ($26.54 vs $10.04).

### Gaps
- No clean, single-snapshot v5 table for Opus 5.5 medium and xhigh costs. $1.34–$2.45 and $3.46 are disputed.
- No v5 per-effort costs for Haiku 5.5. The $0.02–$0.21 ladder is probably v4.3.
- No AA v5 figures for Opus 5 or Sonnet 5 per effort.
- No Fable 5.2 token counts per Index task.
- AA's primary pages could not be fetched, so every AA number is second-hand.

---

## 2. Coding benchmarks by effort (VulcanBench, SWE-bench, Terminal-Bench, SlopCodeBench, arXiv)

### Takeaway
Independent coding benchmarks mostly **contradict "max is best" for Opus 5.5**:
- VulcanBench: Opus 5.5 peaks at **high**.
- SlopCodeBench: **medium** beat xhigh, at 4.7x lower cost per pass.
- Terminal-Bench 4.0 (Vals): the three 5.5-generation models are essentially tied at the top.

Fable 5.2, Sonnet 5.5 and Haiku 5.5 do improve steadily with effort on VulcanBench, but the gains are small there for Fable. SWE-bench Verified and Pro numbers for these models are almost entirely vendor-reported. No independent SWE-bench, Aider or LiveCodeBench per-effort sweep was found.

### Cited Findings
**VulcanBench Frontier v4** (vulcanbench.com; per-effort reports for each model)
- **Opus 5.5:** low **86.36**, medium **90.86**, high **91.11**, xhigh **90.68**, max **90.22**. It peaks at high, and max is worse than medium. — [VulcanBench Opus 5.5 across every effort level](https://vulcanbench.com/benchmarks/swe-v4-opus55-v315.html)
- **Fable 5.2:** low **91.92**, medium **92.25**, high **92.76**, xhigh **93.25**, max **93.85**. Monotonic, with a 1.9-point total spread. — [VulcanBench Fable 5.2](https://vulcanbench.com/models/claude-fable-5-2.html)
- **Sonnet 5.5:** low **81.63**, medium **84.10**, high **86.79**, xhigh **90.20**, max **92.02**. Monotonic, with a 10.4-point spread. — [VulcanBench Sonnet 5.5 report (PDF)](https://vulcanbench.com/assets/reports/vulcanbench-swe-v4-sonnet55-v323-report.pdf)
- **Haiku 5.5:** low **84.42** to max **92.16**. — [VulcanBench Haiku 5.5 across effort levels](https://vulcanbench.com/benchmarks/swe-v4-haiku55-v324.html)
- **Score formula:** 100 × (0.50F + 0.085Q + 0.085S + 0.33C/100). F is functional correctness. **Code quality is judged by LLMs (Muse Spark 1.3 from Meta and Grok 4.6 from xAI)**, so a large share of the score is LLM-judged. — [VulcanBench benchmarks](https://vulcanbench.com/benchmarks.html)
- **BenchLM's headline leaderboard:** Fable 5.2 93.8%, Grok 4.7 93.2%, Haiku 5.5 92.2%, Sonnet 5.5 92.0%. These match the max-effort figures, but BenchLM does not state the effort level. [aggregator] — [benchlm.ai VulcanBench](https://benchlm.ai/benchmarks/vulcanbench)
- **Separate VulcanBench CII v1 board:** Opus 5 leads at 96.4%. — [benchlm.ai VulcanBench CII](https://benchlm.ai/benchmarks/vulcanciiv1)

**Terminal-Bench 4.0 (Vals AI, Mini-SWE-agent harness, as of 2026-11-19)** [rigorous]
- **Scores:** **Fable 5.2 = Opus 5.5 = 65.15%**, Sonnet 5.5 = **64.14%**.
- **Cost per test:** Opus about **$12.04**, Sonnet about **$10.75**. Sonnet uses roughly 2x the tokens.
- Vals' own Opus 5.5 model page shows **61.62%**, which points to a different snapshot.
- — [Vals Terminal-Bench 4.0](https://www.vals.ai/benchmarks/terminal-bench-4); [Vals Opus 5.5 page](https://www.vals.ai/models/anthropic_claude-opus-5-5)

**Effect of Anthropic's safety fallbacks on Terminal-Bench**
- Klu: if provider-side fallbacks are counted as failures, Opus 5.5 falls to **58.08%**, behind Sonnet 5.5 at **62.63%**. — [Klu Terminal-Bench 4.0](https://klu.ai/benchmarks/terminal-bench-4)
- Atomic Agent: fallbacks hit **10% of Opus 5.5 Terminal-Bench trials vs 1.5% of Sonnet 5.5's**. — [atomicagent.io](https://atomicagent.io/blog/claude-sonnet-5-5/)

**Vals Index** [rigorous, but snapshots differ]
- Opus 5.5 **69.69%** at $32.77 per test; Sonnet 5.5 **69.22%** (#2 of 66) at $20.80 per test.
- Another snapshot shows Sonnet 67.04 vs Opus 66.97.
- — [Buttondown/The Aggregate citing Vals](https://buttondown.com/theaggregate/archive/claude-sonnet-55-matches-claude-opus-55-on-vals/); [Vals Sonnet 5.5](https://www.vals.ai/models/anthropic_claude-sonnet-5-5)

**SWE-bench**
- **Multimodal (Vals, second-hand):** Opus 5.5 **70.21%**, Sonnet 5.5 **58.33%**. — [Vals Opus 5.5 page (via search)](https://www.vals.ai/models/anthropic_claude-opus-5-5)
- **Pro (aggregator):** Opus 5.5 89.9% and Sonnet 5.5 81.3% are labelled "vendor-reported (llm-stats aggregate), not independently verified". [aggregator; NOT independent] — [morphllm SWE-bench Pro](https://www.morphllm.com/swe-bench-pro)
- An APIVALE page claims SWE-bench Verified scores of 68.4%/64.2% but lists prices that match neither Anthropic's nor Vals', so it is **unreliable**. — [apivale.com](https://apivale.com/blog/claude-opus-5-5-vs-sonnet-5-5-differences-benchmarks-guide/)

**SlopCodeBench (Snorkel leaderboard, Oct 2026; single run per setting)**
- **Opus 5.5 medium:** **28/196 checkpoints strict (14.29%)**, 73.98% on the secondary metric, **$193.47**.
- **Opus 5.5 xhigh:** **25/196 (12.76%)**, 71.94%, **$817.04**.
- Xhigh costs **4.22x** as much. Cost per strict pass: **$6.89–6.91 (medium) vs $32.68 (xhigh)**.
- Snorkel's per-checkpoint cost basis: about $0.99 (medium) vs $4.17 (xhigh).
- — [Snorkel SlopCode Bench](https://snorkel.ai/leaderboard/slopcode-bench/); [dev.to (yong_yu)](https://dev.to/yong_yu_f98e15562e9b120a0/medium-beat-xhigh-for-opus-55-on-slopcodebench-cost-per-pass-the-noise-floor-and-an-effort-ab-2i2b); [byteiota](https://byteiota.com/slopcodebench-oct-2026-xhigh-reasoning-hurts-and-costs-more/); [developersdigest](https://www.developersdigest.tech/blog/slopcodebench-october-2026-effort-xhigh-medium-opus-5-5)

**SWE-Serve (arXiv 2609.26777)** [rigorous; OLDER generation]
- **Opus 5 high → max:** pass@1 rises from **74% to 75%**, while mean cost rises **76% ($9.89 → $17.40 per task)**.
- **Opus 5 low:** mean pass@1 **60.4%**.
- **Sonnet 5 xhigh:** **64% ± 3%**, **$6.61 per task**, **40.6 min mean wall time** (via NVIDIA blog).
- The paper says "higher effort consistently increases cost, while performance gains vary substantially across models and effort settings".
- — [SWE-Serve arXiv](https://arxiv.org/html/2609.26777); [NVIDIA blog](https://developer.nvidia.com/blog/how-swe-serve-exposes-the-gap-between-local-tests-and-live-serving/)

**E2E-SWE (arXiv 2609.38335; 186 tasks, 11 languages)** [rigorous; OLDER generation]
- The main table has **Opus 5 at xhigh, pass@1 67.7**.
- The effort sweep covers Opus 4.8 and GPT-5.5, not 5.5-generation models. Pass@1 rises steadily from low to xhigh as output tokens grow.
- The authors chose "the strongest reasoning-effort setting that runs reliably within the 128K output-token limit".
- — [E2E-SWE arXiv](https://arxiv.org/html/2609.38335v1); [GitHub](https://github.com/facebookresearch/E2E-SWE)

**AI code review on SWE-bench Verified Django patches (arXiv 2611.33639)** [rigorous, preregistered; about one week old]
- **Setup:** 90 patches (55 wrong, 35 correct). Opus, Sonnet and Haiku 5.5 were tested at low, medium and high.
- **False acceptance of wrong patches fell at high vs low for every model:** **Opus 0.45 vs 0.67, Sonnet 0.49 vs 0.65, Haiku 0.51 vs 0.78**. The difference is statistically supported for Opus and Haiku, not for Sonnet.
- **Medium vs high:** Opus medium was non-inferior to high within 15 pp at **20% lower cost**, short of the preregistered 30% target. Sonnet and Haiku at medium were 39% and 51% cheaper than high but **not** shown non-inferior.
- **No setting is a reliable gate:** every setting accepted at least 45% of wrong patches.
- **Caveat:** 32 of the 55 "wrong" patches may be test artefacts. Without them, neither accuracy hypothesis holds for any model.
- — [arXiv 2611.33639](https://arxiv.org/html/2611.33639v1)

**KingBench 4** [vendor blog, unknown method]
- Fable 5.2 **70%** vs Opus 5.5 **57.8%**. — [MindStudio](https://www.mindstudio.ai/blog/claude-fable-5-2-kingbench-coding-test)

**AutoformBench (Lean formalization, 341 tasks; arXiv 2611.33165)** [rigorous; only OLDER Claude models listed]
- Opus 5 **211/341 (61.9%)**, Fable 5 **181/341 (53.1%)**, Sonnet 5 **44.6%**, Opus 4.8 44.0%. GPT-6 Astra leads with 82.4%.
- No 5.5-generation or Fable 5.2 entry was found.
- — [AutoformBench GitHub](https://github.com/facebookresearch/autoformbench); [arXiv](https://arxiv.org/html/2611.33165)

### Inferences
- **Three independent sources agree that Opus 5.5 does not peak at max on coding:**
  - VulcanBench: it peaks at high, and max (90.22) is below medium (90.86).
  - SlopCodeBench: medium beats xhigh.
  - paddo.dev (Q6): it peaks at medium.
  - This conflicts with any vendor framing of max as the "best quality" setting for Opus 5.5 in coding.
- **Fable 5.2 and Sonnet 5.5 behave differently:** both rise monotonically on VulcanBench. Fable's gain from low to max is tiny (+1.9). Sonnet's is large (+10.4). So **Sonnet 5.5 needs high effort or above** on coding, while **Fable 5.2 low is already near its ceiling**.
- **Haiku 5.5 at max (92.16) beats every Opus 5.5 setting on VulcanBench.** This is a red flag about how VulcanBench's LLM-judged quality components weight things, and VulcanBench should not be the only coding signal in the chart.
- **The Terminal-Bench 4.0 tie suggests the frontier models are saturating there.** Fallback handling also matters: counting fallbacks as failures flips the Opus vs Sonnet order. That is relevant for unattended agent use.

### Gaps
- No independent SWE-bench Verified or Pro numbers per effort for any 5.5-generation model or for Fable 5.2.
- No Aider polyglot or LiveCodeBench results for these models were found.
- No E2E-SWE effort sweep for 5.5-generation models.
- VulcanBench page methodology, task count, harness and Haiku mid-effort values were not retrieved; only the low and max figures are available.
- SWE-Serve Sonnet 5 low, high and max values were not retrieved.

---

## 3. Agentic and business benchmarks (Zapier AutomationBench, GDPval-AA, Remote Labor Index, OSWorld, tau-bench)

### Takeaway
Zapier's AutomationBench is the one independent benchmark with a full Opus 5.5 effort ladder. It **does** reward max: 23–24% at low rising to 40–42.5% at max. The steps an agent takes barely change, but reasoning tokens grow 18.6x. On business-task Elo (GDPval-AA), Opus 5.5 and Sonnet 5.5 are close. Scale's Remote Labor Index shows the largest Fable 5.2 advantage of any independent source: 41.3% vs 21.3% for Opus 5.5. That figure is relayed via an aggregator.

### Cited Findings
**Zapier AutomationBench**
- **Opus 5.5 release report, strict mode without fallbacks:** **40.0% at max**, at **$4.22 per task** on a no-cache cost estimate. **28.6% at medium for $2.33 per task**, which beats Opus 5 at max (26.9% at $3.98). Reasoning tokens grow **18.6x from low to max**, while **steps per task only go from 16.1 to 18.7**. The run used **657 tasks per effort across 5 efforts**. Zapier list pricing used: $4 input / $20 output / $0.20 cache read per 1M tokens. — [Zapier Opus 5.5 report (via search; page not fetchable)](https://zapier.com/benchmarks/claude-opus5_5-report)
- **Leaderboard with default fallbacks (Zapier 1.0.6, via BenchLM):** max **42.47% at $1.44**, xhigh **35.77% at $0.89**, high **33.03% at $0.71**, medium **29.53% at $0.65**, low **24.20% at $0.51**. Fireworks lists the max run at 42.5% and $1.44. [aggregator-relayed] — [benchlm.ai AutomationBench](https://benchlm.ai/benchmarks/automationbenchzapier106); [Fireworks](https://fireworks.ai/specialized-intelligence-index/benchmarks/workflow-automation/automationbench)
- **The ladder in the brief:** **23.3% at $0.50 (low), 28.6% at $0.64, 32.0% at $0.70, 34.4% at $0.86, 40.0% at $1.37 (max)**. This appears to be the version in **Anthropic's launch chart**. Zapier's own board lists the max run at $1.28 against Anthropic's $1.37. — [aiwiz.uk](https://aiwiz.uk/blog/claude-opus-5-5/); [aicatchup](https://aicatchup.com/news/claude-opus-5-5)
- **Competitors at top effort (Vellum):** GPT-6 Astra **41.4%** vs Opus 5.5 **40.0%**. — [Vellum](https://www.vellum.ai/blog/claude-opus-5-5-benchmarks-explained)
- **Sonnet 5.5** has its own Zapier release report ("with default fallbacks"), but its numbers were not retrieved. — [Zapier Sonnet 5.5 report (title only)](https://zapier.com/benchmarks/claude-sonnet5_5-report)

**GDPval-AA (AA's Elo for business tasks)**
- **Snapshots disagree:**
  - One AA snapshot: Opus 5.5 **1866** vs Sonnet 5.5 **1838**.
  - Another: **1846 vs 1844**. These match Anthropic's launch table, which also gives Haiku 5.5 1620.
  - Different AA pages use different Elo scales.
- GDPval-AA was **removed from Intelligence Index v5**.
- — [AA GDPval-AA (via search)](https://artificialanalysis.ai/evaluations/gdpval-aa); [felloai](https://felloai.com/claude-opus-vs-sonnet/); [systems-analysis.info](https://systems-analysis.info/eng/GDPval-AA_v2)

**Remote Labor Index (Scale Labs)**
- **Fable 5.2 41.3%**, Opus 5.5 **21.3%**, GPT-6 Astra **20.8%**. [aggregator-relayed; Scale itself is independent] — [benchlm.ai RLI](https://benchlm.ai/benchmarks/rliautomationrate); [Scale Labs RLI](https://labs.scale.com/leaderboard/rli)

**OSWorld**
- Figures are mostly vendor-reported, with differing versions and subsets:
  - Opus 5.5: 81.8% (OSWorld 2.1, partial credit); 87.2% (offline subset).
  - Fable 5.2: 83.4% or 89.3%.
  - benchgap's "OSWorld-Verified 83.1%" for Opus 5.5 is labelled an **estimate ±8.1 pp, low confidence**.
- — [morphllm](https://www.morphllm.com/claude-benchmarks); [benchgap](https://benchgap.net/model/claude-opus-5-5)

**tau-bench**
- No independent tau-bench result found. benchgap lists an **estimated** "AA Tau3 Banking 45.7%" for Opus 5.5, which is not a measured result. — [benchgap](https://benchgap.net/model/claude-opus-5-5)

**Hex DataBench analytics (via AI Agent Store)**
- Opus 5.5: low **54.0 ($0.61/task)**, medium **62.5 ($0.97)**, high **65.0 ($1.25)**, xhigh **67.0 ($2.16)**, max **70.5 ($3.57)**. The site states its scores are "not a general intelligence or guaranteed success rate". [aggregator; method opaque] — [aiagentstore.ai Opus 5.5 reasoning effort](https://aiagentstore.ai/ai-models/reasoning-effort/claude-opus-5-5)

### Inferences
- **AutomationBench is the clearest independent case for max on Opus 5.5:** about +17 pp from low to max, and about +6 pp from xhigh to max on both the strict and fallback ladders.
  - The cost is +18.6x reasoning tokens. Fallback-ladder cost per task rises only about 2.8x ($0.51 → $1.44) because caching dominates.
  - **Business and tool workflows behave differently from coding:** here more effort keeps paying off.
- **Independent data agrees with Anthropic's claim that Opus 5.5 medium beats Opus 5 max** on AutomationBench (28.6% vs 26.9%, 41% cheaper per Zapier).
- **The size of the RLI gap (about 2x) is unusual.** If it is accurate, the chart should flag Fable 5.2 for long-horizon "real remote work" tasks. It should be verified on Scale's page, because it came via an aggregator.

### Gaps
- No per-effort AutomationBench data for Fable 5.2, Sonnet 5.5 or Haiku 5.5 was retrieved.
- No independent tau-bench or OSWorld-Verified results.
- The effort level used for RLI is not stated.
- GDPval-AA per-effort data was not found.

---

## 4. Knowledge, reasoning and math (HLE, GPQA, AIME/FrontierMath, AutoformBench/TCSAlgBench, LMArena)

### Takeaway
Independent per-effort data is thin here. AA's sub-evals are reported only in fragments. arXiv math and theory benchmarks so far list only older Claude models (Opus 5, Fable 5, Sonnet 5). LMArena rankings come only through aggregators: Opus 5.5 sits at or near #1 on the text board at about 1509–1516. No Fable 5.2 arena data was found.

### Cited Findings
- **HLE and SciCode (AA):** Sonnet 5.5 is about **6 points below Opus 5.5**. AA noted it evaluated a pre-release Sonnet 5.5 build with a structured-output bug. — [AA on X](https://x.com/ArtificialAnlys/status/2104640155843989864)
- **AA-Omniscience (factual knowledge):** Opus 5.5 **66%** vs Sonnet 5.5 **54%**. [second-hand] — [atomicagent.io](https://atomicagent.io/blog/claude-sonnet-5-5/)
- **TCSAlgBench (arXiv 2609.35606; research-level theoretical CS proofs):** coverage is low for all models (best: GPT-5.6 Sol max 23.6%). **Fable 5 is the one model for which multi-round discussion did not beat direct prompting**, with 14.6% ten-run direct coverage. [OLDER model] — [arXiv TCSAlgBench](https://arxiv.org/pdf/2609.35606)
- **AutoformBench:** see Q2. Opus 5 61.9%, Fable 5 53.1%, Sonnet 5 44.6%. [OLDER] — [GitHub](https://github.com/facebookresearch/autoformbench)
- **SciResearch-Eval (arXiv 2611.21541):** Opus 5.5 only reaches GPT-6 Astra's default level at **xhigh or max**, writing a **median 47k–76k output tokens per episode**. On held-out tasks it showed **no detectable change at max vs default**. — [arXiv SciResearch-Eval (via search)](https://arxiv.org/pdf/2611.21541)
- **Mine Odyssey (arXiv 2610.11328):** raising **Opus 5** from low to max effort raises success rate from **35.0% to 50.6%**, "at a much higher token cost". [OLDER] — [arXiv Mine Odyssey](https://arxiv.org/pdf/2610.11328)
- **LMArena text** [aggregators only; low reliability]:
  - Opus 5.5 **#1 at 1509** ("high effort, 25 Sep snapshot"), not statistically separated from ranks 2–4 (Swfte).
  - Opus 5.5 **#2 at 1516** (Metatext, Oct 2026).
  - Fable 5 led at about 1507–1510 in Aug–Sep. [OLDER]
  - No Fable 5.2 or Fable 5.1 entry was found.
  - — [swfte.com](https://www.swfte.com/lmarena); [metatext.io](https://metatext.io/benchmarks/lmarena-elo); [dat.city](https://dat.city/stories/lmarena-text-leaderboard/); [ofox.ai](https://ofox.ai/blog/llm-leaderboard-best-ai-models-ranked-2026/)
- **"Thinking-task finals":** GPT-6 Astra high scored 76 vs Opus high 70. [practitioner; generation of model unclear] — [dev.to ai_measured](https://dev.to/ai_measured/thinking-task-finals-astra-high-scored-76-opus-high-scored-70-3mlj)

### Inferences
- For writing and chat, aggregator snapshots of LMArena put Opus 5.5 at the top. The arena does not sample by effort, apart from the single "high effort" label in the Swfte snapshot. **Arena data cannot inform effort choice.**
- SciResearch-Eval and Retort (Q6) both find that **max effort mostly adds tokens without measurable quality gain on research-style tasks**. That conflicts with AA's v5 view that Opus 5.5 needs xhigh or max to reach its score.

### Gaps
- No independent GPQA, AIME or FrontierMath results per effort for any 5.5-generation model or Fable 5.2.
- No HLE numbers by effort.
- No LMArena data for Fable 5.2.
- No primary LMArena page was retrieved.
- AutoformBench and TCSAlgBench have not yet listed 5.5-generation models or Fable 5.2.

---

## 5. Speed and latency by model and effort (tokens/sec, TTFT, seconds per response, fast mode)

### Takeaway
Output speed is roughly flat across effort levels:
- Opus 5.5 and Fable 5.2: about 80–115 tok/s.
- Sonnet 5.5: about 97–110 tok/s.
- Haiku 5.5: about 137–240 tok/s.

**Time to first answer token is what explodes with effort**, because thinking happens before the answer:
- Fable 5.2: about 9 s at low to about 210 s at max (AA).
- Haiku 5.5: about 13 s to about 432 s.
- Opus 5.5: reportedly about 100x longer TTFT at max than at low, up to about 625 s on a 1k-token prompt.

**No independent measurement of fast mode was found.**

### Cited Findings
**Fable 5.2**
- **Output speed:** AA lists **110 tok/s**. An independent review measured about **110 tok/s**, **35% faster than Fable 5.1's 82**. A tracker reports **95–103 tok/s at max**. One max-effort run: **267.23 s to first answer token, 97.48 tok/s**. — [AA Fable 5.2 (via search)](https://artificialanalysis.ai/models/claude-fable-5-2); [Puter developer review](https://developer.puter.com/blog/claude-fable-5-2-review/); [llmmatchmaker](https://llmmatchmaker.com/blog/claude-fable-5-2)
- **TTFT by effort (AA):** **low 8.67 s, medium 11.18 s, high 22.02 s, xhigh 59.54 s, max 209.68 s**. — [AA Fable 5.2 (via search)](https://artificialanalysis.ai/models/claude-fable-5-2)
- **Head-to-head with Opus 5.5:** one test found Opus 5.5 at about **115 vs 110 tok/s**, finishing sooner at about half the cost. Another found **112 vs 106 tok/s**. — [computingforgeeks](https://computingforgeeks.com/claude-fable-5-2-released-features-benchmarks/); [atomicagent.io Fable 5.2](https://atomicagent.io/blog/claude-fable-5-2/)

**Opus 5.5**
- **Output speed:** AA's low-effort page shows **81 tok/s** (below the 84 average). AA's index run at max was about **114 tok/s**. About **93 tok/s at xhigh**. The model page shows **89.8 tok/s**. — [AA Opus 5.5 (low)](https://artificialanalysis.ai/models/claude-opus-5-5-low); [AA Opus 5.5 xhigh (via search)](https://artificialanalysis.ai/models/claude-opus-5-5-xhigh)
- **TTFT:** at max, "**625 seconds before its first token** on a one-thousand-token prompt". Raising effort from low to max "makes Opus 5.5 wait **100x longer** for its first answer token". [second-hand AA] — [orcarouter](https://www.orcarouter.ai/blog/gpt-6-2-astra-vs-claude-opus-5-5)
- **Production and end-to-end figures (mixed or unknown effort):**
  - Requesty: median TTFT **3.714 s**, **141 tok/s**.
  - FullStack: **79 tok/s vs Opus 5's 73**, TTFT **3.63 s vs 3.05 s**.
  - The New Stack: **103.4 vs Opus 5's 93.1 tok/s**.
  - — [Requesty](https://www.requesty.ai/blog/claude-opus-5-5-explained); [FullStack](https://www.fullstack.com/blog/claude-opus-5-5-vs-opus-5-cost-coding-migration-guide); [The New Stack](https://thenewstack.io/claude-opus-5-5-vs-opus-5/)
- **Fast mode:** only Anthropic's claim of "up to 2.5x higher output tokens per second" exists, at 2x price ($8/$40 for Opus 5.5; about $16/$80 for Fable). It speeds up output, not TTFT. **No independent measurement was found.** [vendor] — [Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/fast-mode); [requesty](https://www.requesty.ai/blog/claude-opus-5-5-explained)

**Sonnet 5.5**
- **Output speed (AA):** **110.2 tok/s at medium** and **96.8 tok/s at low**. — [AA Haiku vs Sonnet comparisons](https://artificialanalysis.ai/models/comparisons/claude-haiku-5-5-high-vs-claude-sonnet-5-5-medium)
- **Single coding test:** Sonnet **48 s per run** vs Opus 5.5 **68 s**, at $0.19 vs $0.33. [practitioner] — [atomicagent.io](https://atomicagent.io/blog/claude-sonnet-5-5/)

**Haiku 5.5**
- **Output speed:** **191.7 tok/s at high**, **187.2 at xhigh**, **137.1 at medium** (TTFT **13.40 s**), **241.9 at max** (TTFT **432.21 s**). AA's speeds are live medians that shift day to day. — [AA comparisons](https://artificialanalysis.ai/models/comparisons/claude-haiku-5-5-xhigh-vs-claude-sonnet-5-5-low); [benchlm.ai Haiku 5.5](https://benchlm.ai/models/claude-haiku-5-5)
- **Response time:** **13 s at low → 434 s at max**. In a hands-on test, max ran **more than 11x longer than high**. — [beam.ai](https://beam.ai/agentic-insights/claude-haiku-5-5-subagents); [computingforgeeks Haiku 5.5](https://computingforgeeks.com/claude-haiku-5-5-released-features-benchmarks/)

**Wall-clock per task (practitioner and arXiv)**
- **Opus 5.5 game-building task:** **low 32 s at $0.48; max about 22 min at $5.25**. — [dev.to Jaehyun Cho](https://dev.to/jaehyun_cho_0dff271e0d2e5/claude-opus-55-effort-levels-tested-low-to-max-4p97)
- **Sonnet 5 xhigh on SWE-Serve:** **40.6 min mean wall time** per task. [OLDER] — [NVIDIA blog](https://developer.nvidia.com/blog/how-swe-serve-exposes-the-gap-between-local-tests-and-live-serving/)

### Inferences
- For a latency chart, effort is the main driver of wait time; model choice matters less. Rough AA second-hand times before any answer text:
  - Low and medium: about 9–13 s on Fable 5.2 and Haiku 5.5.
  - High: about 22 s on Fable 5.2.
  - Xhigh: about 1 min on Fable 5.2.
  - Max: about 3.5–10 min (Fable 5.2 about 210 s; Haiku about 430 s; Opus up to about 625 s).
- Haiku 5.5 at max is **not** a fast option in wall-clock terms, despite its high tok/s.
- Opus 5.5 is no slower than Fable 5.2 per token, and its lower token usage means it usually finishes sooner at the same effort.

### Gaps
- No independent fast-mode measurements.
- No full AA TTFT ladder for Opus 5.5 or Sonnet 5.5; only the max endpoint and the 100x ratio for Opus.
- No speed data for Opus 5 or Sonnet 5 per effort.
- AA's TTFT figures depend on prompt size and change daily.

---

## 6. Independent "effort level tested" write-ups: measured numbers and quality of method

### Takeaway
The best practitioner study is paddo.dev: 300 runs on a real monorepo, with a replication. It is backed by SlopCodeBench and VulcanBench, and together they make the strongest independent evidence that **Opus 5.5 peaks around medium or high on real coding, and that max adds cost and regressions**. Sonnet 5.5 is "careful" (no broken tests at any level) but is only cheap at low or medium. Head-to-head tests of Fable 5.2 vs Opus 5.5 repeatedly find **Fable costs about 1.7–3x more per task for similar results** on everyday coding. Anthropic's "Fable high ≈ Opus max at half cost" is only partly supported by AA, and only at the top end. Many "effort guide" pages (emergent.sh, beam.ai, aiagentstore, benchlm, techgeum and similar) are SEO aggregators that mostly re-quote AA, Zapier or Anthropic.

### Cited Findings
**paddo.dev, "The Default Was Right"** [practitioner, best in class]
- **Design:** **300 runs**. Opus 5.5, Sonnet 5.5 and GPT-6 Sol at 5 effort levels, on **6 changes from a production monorepo**, with **20 runs per model per level**.
- **Opus result:** Opus **peaked at medium**, and the result **replicated on a second day**. **Every level above medium broke more tests**. Broke-a-passing-test counts for Opus: **0 / 0 / 1 / 1 / 2** at low / medium / high / xhigh / max.
- **Sonnet result:** **Sonnet 5.5 broke none at any level**. GPT-6 Sol broke tests at every level.
- **Clean runs for Opus:** **13/20 at medium ($44.10), 12/20 at xhigh ($139.79), 11/20 at max ($307.16)**. The $307.16 matches paddo's Opus-max cost, so these are Opus figures, as quoted by the dev.to SlopCodeBench post.
- **Sonnet at max vs medium:** **13/20 vs 11/20 at about 35x the cost** (Fisher p ≈ 0.75, not significant). **Sonnet max cost $415.18, more than Opus max ($307.16)**. Sonnet at low was the cheapest careful setting: **$8.38, 10 clean runs, 0 regressions**.
- **Author's caveats:** one codebase, the author's own prompts, and 3–4 runs per change. The Opus and Sol runs used an earlier Claude Code CLI than the Sonnet runs.
- — [paddo.dev Default Was Right (via search; page not fetchable)](https://paddo.dev/blog/default-was-right/); [dev.to (yong_yu)](https://dev.to/yong_yu_f98e15562e9b120a0/medium-beat-xhigh-for-opus-55-on-slopcodebench-cost-per-pass-the-noise-floor-and-an-effort-ab-2i2b)

**paddo.dev, "The Careful One Got Cheap"** [practitioner]
- **Cost:** Opus 5.5 cost **2.8–4.7x** Sonnet 5.5 per change, **3.9x overall** ($45.81 vs $11.76).
- **Regressions:** Opus had **zero regressions in 20 runs**. Sonnet never broke a passing test.
- **Where Opus still wins:** one edge-case change that Sonnet missed in all 3 runs.
- **Author's conclusion:** Sonnet is only the cheap model at medium. The author keeps Opus for thin test suites and unattended runs.
- — [paddo.dev Careful One Got Cheap](https://paddo.dev/blog/careful-one-got-cheap/)

**dev.to, "Claude Opus 5.5 Effort Levels Tested: Low to Max" (Jaehyun Cho)** [anecdotal, single task]
- Game-building task: **low 32 s, $0.48; max about 22 min, $5.25**. Low and medium performed about the same. — [dev.to](https://dev.to/jaehyun_cho_0dff271e0d2e5/claude-opus-55-effort-levels-tested-low-to-max-4p97)

**openclawdatabase (video summary)** [anecdotal, single build]
- Opus 5.5 at every effort on one /goal build: **$3.91 at low, $50 at max, and xhigh produced the best result**. — [openclawdatabase](https://openclawdatabase.com/news/videos/2026-09-24-opus-55-every-effort-level-cost-comparison/)

**professional-it-services.com** [anecdotal, 9 tasks]
- Opus 5.5 low costs about **0.57x** of medium; high costs about **1.40x** of medium. — [professional-it-services](https://www.professional-it-services.com/claude-models-and-effort-levels-what-actually-changes-and-what-it-costs/)

**Latitude, "Reasoning effort only matters when the agent can't run tests"** [practitioner; Opus 5, not 5.5; one task]
- **Design:** 155 runs.
- **With tests visible:** **18/18 at every effort**.
- **With tests hidden:** **0/13 at low → 8/13 at max**.
- — [latitude.so](https://latitude.so/blog/reasoning-effort-only-matters-without-tests)

**Adrian Cockcroft, "Retort Thinking Level Results"** [practitioner; Opus 5; one routine task]
- At the top setting, Opus stops writing and starts revising:
  - Edits outnumber writes **2.4:1**.
  - Reads go up **18x (2 → 36)**.
  - Bash calls go up **6x (14 → 86)**.
- Result: **25x the cost, with requirement coverage unchanged at 1.00**.
- — [dev.to adrianco](https://dev.to/adrianco_54/retort-thinking-level-results-what-opus-actually-does-with-the-extra-time-55f7)

**arXiv 2610.34491, "What Effort Level Should I Choose?" (Kaiser Sun et al.)** [rigorous]
- On easy tasks, the top effort costs **up to 42x** the lowest.
- Higher effort "often fails on tasks that lower effort already solved".
- **Starting at the lowest effort and escalating after a verified failure matched or beat fixed top effort**, at lower cost for most proprietary models.
- Turning reasoning off does not reliably save money, because trajectories get longer.
- — [arXiv 2610.34491](https://arxiv.org/pdf/2610.34491)

**Fable 5.2 vs Opus 5.5 head-to-heads**
- **VentureBeat** [credible press pilot]
  - Setup: 8,400-line codebase, 5 planted bug sets, 3 tries each.
  - Fable 5.2 passed **10/15 for about $89**; Opus 5.5 passed **9/15 for about $29**, about 3x cheaper. VentureBeat would not call the one-pass edge meaningful.
  - Opus with a 100-tool-call allowance: **10/15 for about $33**.
  - Kimi K3.1 Pro passed 5/15; DeepSeek V4.1 Flash 4/15. No model solved the hardest task, which had two bugs masking each other.
  - Fable cost more because of 2x token prices, more tool calls and more output.
  - — [VentureBeat](https://venturebeat.com/orchestration/claude-fable-5-2-cost-three-times-as-much-as-opus-5-5-for-nearly-the-same-results-in-a-venturebeat-bug-fixing-test)
- **Lindy, "The Price Gap Flipped on Hard Tasks"** [vendor blog]
  - Argues the per-token gap narrowed: Fable went from $10/$50 to $8/$40, against Opus at $4/$20.
  - Says Fable at high matches Opus at max at about half the cost per task. That claim **rests on Anthropic's figures**.
  - Its own table cites AA max costs of **$26.54 (Fable) vs $10.04 (Opus)**, which works against the headline.
  - — [Lindy](https://www.lindy.ai/blog/fable-5-2-vs-opus-5-5)
- **goremy.ai** [vendor blog citing AA]
  - On AA, Fable 5.2 medium **56** beats Opus 5.5 high **52**.
  - Opus high still wins on **AA-Briefcase, Terminal-Bench 4.0 and GDP.pdf**.
  - In one test, Fable cost **$127.93 vs $78.44** for Opus, both at medium.
  - — [goremy.ai](https://goremy.ai/blog/articles/fable-5-2-medium-vs-opus-5-5-high)
- **Atomic Agent** [single task]
  - Fable 5.2 medium **$1.87** vs Opus 5.5 medium **$0.97**. "Opus 5.5 did the job for less at every level we tried."
  - — [atomicagent.io](https://atomicagent.io/blog/claude-fable-5-2-vs-opus-5-5/)
- **wmedia / contextbolt** [practitioner]
  - At medium, Fable cost **1.8x** Opus ($0.284 vs $0.157). Across jobs, Fable cost **1.7x to 6.5x** more.
  - — [wmedia.es](https://wmedia.es/en/tips/claude-code-fable-5-2-vs-opus-5-5-benchmark); [contextbolt](https://contextbolt.com/blog/fable-vs-opus/)
- **polybdenum blog** [anecdotal]
  - Compiler soundness bug at medium: both Opus 5.5 and Fable 5.2 fixed it correctly in only **1 of 4 trials**.
  - — [blog.polybdenum.com](https://blog.polybdenum.com/2026/11/17/fable-5-2-incorrectly-fixes-bug-in-3-out-of-4-trials.html)
- **The New Stack (Opus 5.5 vs Fable 5.1)**
  - Opus 5.5 cost **22% less ($22.07 vs $28.14)** despite writing **2.2x as many output tokens**.
  - — [The New Stack](https://thenewstack.io/claude-opus-5-5-vs-fable-5-1/)

**Haiku 5.5 hands-on test** [anecdotal]
- Low, medium and high each passed **8/8 tasks**; max passed **7/8**. — [computingforgeeks Haiku 5.5](https://computingforgeeks.com/claude-haiku-5-5-released-features-benchmarks/)

**Sources that are not independent (excluded as evidence)**
- claude.dev "Spending your effort": Opus 5.5 went from 0/5 at low to 4/5 at high on a Terminal-Bench task. claude.dev appears to be Anthropic's. — [claude.dev](https://claude.dev/blog/spending-your-effort/)
- Jarred Sumner recommends medium for Opus. He is an Anthropic employee working on Claude Code. — [Digg](https://digg.com/ai/iv021s89)
- Simon Willison (June 2026, **Opus 4.8**, OLDER): dropping from max to high made the model "behave much, much better". — [simonwillison.net](https://simonwillison.net/2026/Jun/2/opus-4-8-on-max/)

**Quality of aggregator and SEO sources**
- **emergent.sh, beam.ai, aiagentstore.ai, benchlm.ai, techgeum, growthcab, morphllm, aiwiz, kingy and eesel** mostly re-quote AA, Zapier or Anthropic.
- They often omit the index version or effort level. For example, BenchLM's VulcanBench headline omits the effort level, and emergent's Terminal-Bench 66.4% is vendor-reported.
- aiagentstore's Opus 5.5 ladder (54 → 70.5) is attributed to Hex DataBench, with an opaque method.
- Use these only as pointers. — [emergent.sh](https://emergent.sh/learn/claude-opus-5-5-benchmarks); [aiagentstore](https://aiagentstore.ai/ai-models/reasoning-effort/claude-opus-5-5); [benchlm](https://benchlm.ai/models/claude-opus-5-5)

### Inferences
**Where independent evidence agrees or disagrees with likely Anthropic positioning**
- **Agrees:**
  - Opus 5.5 medium is a strong default: paddo, SlopCodeBench, VulcanBench, Zapier's medium-vs-Opus-5-max result, and the code-review paper.
  - Opus 5.5 beats Opus 5 per dollar: Zapier and AA token counts.
  - Fable 5.2 is the top raw scorer: AA v5 at 65, VulcanBench and RLI.
- **Disagrees or qualifies:**
  - Max effort is not the best on coding for Opus 5.5: VulcanBench, paddo and SlopCodeBench.
  - The "half the cost" claim for Fable high vs Opus max: AA shows about 0.9x.
  - On everyday coding tasks at equal effort, Fable 5.2 costs 1.7–3x more than Opus 5.5 for about the same pass rate: VentureBeat, Atomic Agent and wmedia.
  - Sonnet 5.5 at max costs as much as or more than Opus 5.5 at max: AA v5 $10.02 vs $10.04; paddo $415 vs $307.
- **Where max does pay:** agentic business workflows (Zapier, +6 pp over xhigh), situations where the agent cannot run tests (Latitude, Opus 5), and the top end of AA's index for Fable 5.2 (+3 over xhigh).

**Draft model × effort cross-check table** (independent signals only; ✓ = good value, ✗ = poor value, ~ = mixed or no data)

| Model | low | medium | high | xhigh | max |
|---|---|---|---|---|---|
| Opus 5.5 | ✗ on AA (35 v5, off the frontier) and on Zapier (23–24%) | ✓ coding (paddo peak, SlopCode, VulcanBench 90.86) | ✓ coding peak (VulcanBench 91.11) | ~ (AA 58 v5; SlopCode worse than medium) | ✓ business automation (Zapier 40–42.5%) / ✗ coding (regressions, VulcanBench 90.22) |
| Fable 5.2 | ✓ (AA 54 at $3.10; VulcanBench 91.92) | ✓ (AA 56; beats Opus high) | ✓ (AA 62 at $9.08 ≥ Opus max) | ✗ (same AA score as high, +63% cost) | ~ (AA 65, but $26.54, 210 s TTFT) |
| Sonnet 5.5 | ✓ careful and cheap (paddo $8.38, 0 regressions) / ✗ on AA v5 (26) | ~ (AA v5 31; paddo 11/20) | ~ (AA 41; VulcanBench 86.79) | ✓ (AA 50; VulcanBench 90.20) | ✗ value (AA $10.02 ≈ Opus max; paddo $415) |
| Haiku 5.5 | ✓ ($0.02/task, 13 s, 8/8 hands-on) | ✓ default (34, $0.05) | ✓ | ~ | ✗ (434 s, 7/8 hands-on, though VulcanBench 92.16) |

Table sources: AA (Q1), VulcanBench (Q2), Zapier (Q3), paddo (Q6), Haiku hands-on (Q6).

### Gaps
- The paddo.dev, Zapier, openclawdatabase and NYU-RITS pages could not be fetched (DNS blocked). paddo's full per-level table for Sonnet and GPT-6 Sol, and Zapier's latency and steps tables, are therefore incomplete.
- No independent per-effort study of Fable 5.2 on real repos comparable to paddo's.
- No per-effort study of Fable 5.1 or Opus 5 on real repos beyond Latitude and Retort.
- The emergent.sh and beam.ai effort pages have no original measurements as far as could be determined.
- benchlm.ai's methodology is undocumented.
- The UX Planet "I tested Opus 5.5 at every effort level for UI/animation design" posts are paywalled; no numbers were retrieved.
