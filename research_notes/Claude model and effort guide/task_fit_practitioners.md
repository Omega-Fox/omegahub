# Task fit by model and effort: Anthropic guidance vs. practitioner reports (as of 2026-12-02)

Labels used on every finding:
- **[A-guide]**: Anthropic recommendation (docs, prompting guides, Claude Code docs, the bundled claude-api skill).
- **[A-measured]**: a number Anthropic measured and published (internal or public benchmark). These are vendor numbers.
- **[3P-measured]**: a third party ran a repeatable test (small samples are noted).
- **[Anecdote]**: a single-run test, customer quote, forum post or opinion.
- **[Snippet]**: the page could not be opened from this environment. The claim comes from a search-engine summary of that page, so treat it as unverified.

Access note: platform.claude.com, code.claude.com and anthropic.com were readable in full. Most third-party hosts failed DNS resolution from this sandbox (hyperdev.matsuoka.com, eesel.ai, startdebugging.net, chatprd.ai, paddo.dev, claude.com/blog, academy.claude.com, claude.dev). For those pages, practitioner claims rest on search-result summaries and carry the [Snippet] label. The paddo.dev "The Default Was Right" post and the Anthropic blog posts "Choosing a Claude model and effort level in Claude Code" and "Spending your effort" are in this unreadable group.

Release dates for context: Claude Opus 5.5 launched 2026-09-22 ([Anthropic](https://www.anthropic.com/news/claude-opus-5-5)). Claude Fable 5.2 launched 2026-11-09 ([Anthropic](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). Prices per MTok input/output: Fable 5.2 $8/$40, Opus 5.5 $4/$20 ([local claude-api skill, model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)). Sonnet 5.5 token prices are half of Opus 5.5's ([Anthropic cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).

---

## Q1. For each task type, which model and effort do Anthropic and experienced users recommend, and where do they disagree?

### Takeaway
Anthropic's default answer for almost every task is **Opus 5.5 at medium**. The exceptions are **Fable 5.2 at high** for long, ambiguous, open-ended, or science/maths work, **Sonnet 5.5** for everyday or cheaper agentic work, and **Haiku 5.5** for checkable high-volume work and read-only subagents. Practitioners mostly agree. Where they disagree, they argue that higher effort, and Fable, are over-used for everyday coding. They also say Fable 5.2's lead is not established for prose or web design.

### Cited Findings

#### Cross-cutting defaults (apply to every task below)
- [A-guide] "Most workloads start with Claude Opus 5.5." Anthropic's selection matrix:
  - Fable 5.2 for "agent sessions that run for hours, multistep deep research, analysis carried through to a finished document, spreadsheet, or deck".
  - Opus 5.5 for "multihour autonomous coding agents, large-scale refactoring, complex systems engineering, vision-heavy workflows, computer use".
  - Sonnet 5.5 for "code generation, data analysis, content creation, visual understanding, agentic tool use".
  - Haiku 5.5 for "real-time applications, high-volume intelligent processing… subagent tasks".
  - Source: [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model).
- [A-guide] Move to Fable 5.2 only "if your evals at `xhigh` or `max` effort still fall short on demanding reasoning or long-horizon agentic work" ([Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)). The Fable 5.2 launch post says the same: for most coding and knowledge tasks, "start with Claude Opus 5.5, our strongest daily driver", then move up to Fable or down to Sonnet/Haiku ([Fable 5.2 launch, 2026-11-09](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).
- [A-guide] API default effort: Fable 5.2 = `high`; Opus 5.5 = `medium`; Sonnet 5.5 = `high`; Haiku 5.5 = `medium`; Opus 5 = `high` ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)).
- [A-guide] Defaults differ between the API and Claude Code. In Claude Code, Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 all default to `medium` ([Claude Code model config](https://code.claude.com/docs/en/model-config)). The Fable 5.2 launch post also calls Medium "the default in Claude apps and Claude Code" ([launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). So the same model runs one level lower in Claude Code than on the bare API.
- [A-guide] Effort names are calibrated per model and do not map across models. Opus 5.5 at `medium` "matches or exceeds Claude Opus 5 at `high`", and Opus 5.5 at `low` "comes close to it at much lower cost" on several coding evals ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Claude Code's effort table:

  | Level | When to use it |
  |---|---|
  | `low` | Quick exchanges you review, such as brainstorming, a first sketch, or a rename |
  | `medium` | Day-to-day engineering with a clear scope, such as implementing a new feature |
  | `high` | Work where verification matters or edge cases are likely, such as fixing a bug in an existing codebase |
  | `xhigh` | Deeper reasoning at higher token spend |
  | `max` | Hard problems Claude works through without you, such as finding security vulnerabilities; "may show diminishing returns and is prone to overthinking" |

  Source: [Claude Code model config](https://code.claude.com/docs/en/model-config).
- [A-measured] In tests on Opus 5.5 and Fable 5.1, Claude at a higher level "tested more edge cases and verified more of its work… also made more choices on its own". At a lower level it "returned a starting point sooner, which fits work where you review each result" ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [A-measured] Anthropic's effort curves by workload shape:
  - Research and knowledge work: "nearly flat". `medium` matched `high`.
  - Long-horizon coding: "a real tradeoff". Each step down cost single-digit pass-rate points.
  - Source: [local cost-optimization.md §2.6](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/cost-optimization.md).

#### (1) Large multi-file feature builds and long agentic coding sessions
- [A-guide] Opus 5.5 is "strongest on multistep work in a real repository, such as carrying a change through a large code base until its tests pass". At default `medium` it matched or beat Opus 5 at `high` "in fewer steps and with fewer tokens". It also sustains "multihour audits and migrations… with parallel subagents and little oversight" ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Fable 5.2 levels:
  - `high` for "hard coding, research, agentic work, and long unattended runs".
  - `xhigh` "for your hardest long-running coding and agentic work where you've measured a gain". It "raised scores slightly… and used many more tokens".
  - Source: [Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2).
- [A-guide] Sonnet 5.5: "For agentic coding and multistep tool use, start at `medium` for well-specified tasks and move to `high` for harder or longer ones." Set `max_tokens` to 128,000 ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [A-guide] Haiku 5.5: "Start with `medium` for most work, including agentic coding" ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)).
- [A-guide] Opus 5 (still current) is "strongest on *difficult* tasks — multi-file features, larger refactors". "Longer autonomous sessions with more parallel agents show the strongest results, short interactive edits the least" ([local model-migration.md, Opus 5 section](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] SWE-bench Pro subset, Opus 5.5 effort sweep:

  | Effort | Tasks solved | Cost per task |
  |---|---|---|
  | `low` | 87.4% | $0.11 |
  | `medium` | 92.8% | $0.21 |
  | `high` | 95.3% | $0.29 |
  | `xhigh` | 96.7% (single run) | $0.74 |

  Source: [Anthropic cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).
- [A-measured] On 463 problems of the same subset, Fable 5.2 at `high` solved 96.3% for $1.39 per solved task. Opus 5.5 at `xhigh` solved 96.5% for $0.75, which is "level with Fable 5.2 at `high` for a little over half the cost". On an internal agentic-coding benchmark, Fable 5.2 at `medium` scored 88.9% ($1.34 per attempt) against 86.6% ($0.84) for Opus 5.5 at `medium` ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-measured] Sonnet 5.5 at `medium` scored about 7 points below its `high` default on SWE-bench Pro, for about 59% of the cost. It scored 62.7% vs 77.8% on the internal agentic-coding benchmark ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-measured] FrontierCode 2.0: Fable 5.2 at High ≈ Opus 5.5 at Max (45.3% vs 45.5%) for about half the cost per task. Fable 5.2 at Xhigh reached 49.1%, the top of any released model ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).
- [A-measured / Anecdote] Long jobs on Opus 5.5:
  - An early tester audited and fixed a 200,000-line codebase in under 3 hours with Opus 5.5. Opus 5 took over 20 hours.
  - An internal C→Rust port of HAProxy took 9.5 h on Opus 5.5 vs 12 h on Fable 5.1, at 51% less cost.
  - Source: [Opus 5.5 launch, 2026-09-22](https://www.anthropic.com/news/claude-opus-5-5).
- [Anecdote, vendor] An Anthropic engineer had Fable 5.2 coordinate "over 1,000 subagents" for 8 days to build a bootable prototype OS ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).
- [3P-measured, Snippet] paddo.dev ran 20 trials per effort level on real changes. Opus 5.5 broke a passing test in 0 runs at `medium`, 1 at `high`, 1 at `xhigh` and 2 at `max`. Sonnet 5.5 broke none at any level. The author concluded "the best Opus setting was the default" ([paddo.dev, "The Default Was Right"](https://paddo.dev/blog/default-was-right/)). The sample is small, and the page could not be opened here.
- [3P-measured, Snippet] latitude.so found that when the agent could run tests, the effort setting "did nothing". With tests hidden, solve rates rose with effort ([latitude.so](https://latitude.so/blog/reasoning-effort-only-matters-without-tests)).
- [3P-measured, Snippet] A Terminal-Bench 4.0 analysis reported Opus 5.5's solve rate rising from low to xhigh, while max "cost more with no accuracy gain" ([besthub.dev](https://www.besthub.dev/articles/why-max-reasoning-backfires-opus-5-5-medium-outperforms-max-in-terminal-bench-4-0-0a487c675f6f)). In contrast, Zapier's AutomationBench found accuracy rising with effort, with "+5.6 points from xhigh to max" ([Zapier](https://zapier.com/benchmarks/claude-opus5_5-report)).
- [Anecdote, Snippet] A Towards AI author who ran Fable 5.2 and Opus 5.5 on the same 5 coding tasks headlined "I'm Sticking to Opus for Coding" ([Towards AI](https://pub.towardsai.net/i-ran-claude-fable-5-2-and-opus-5-5-on-the-same-5-coding-tasks-ae1f8c3c1087)).
- [Anecdote] A customer quoted in the Opus 5.5 launch post (reported by secondary coverage as Factory): "the first model we'd default to at medium effort… matched Opus 5 on high, while using 20 to 25% fewer output tokens" ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)).
- [Anecdote, Snippet] Jarred Sumner, who works on Claude Code, reportedly recommended medium over high for Opus coding, after complaints that high "causes overcorrection on minor comments" ([Digg summary](https://digg.com/ai/iv021s89); date not confirmed).

#### (2) Small, well-specified code edits and bug fixes
- [A-guide] Fable 5.2 `low` "suits quick back-and-forth, well-specified tasks". At `high` and above "the model thinks before almost every reply, including a reply to a greeting", so use a lower level for easy turns ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
- [A-guide] Claude Code: `low` for "a small change like a rename". `high` for "fixing a bug in an existing codebase" because "verification matters or edge cases are likely" ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [A-guide] For Opus 5, "the gap over prior models is smaller on easy single-turn edits" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] Opus 5.5 at `low` solved about the same share of SWE-bench Pro tasks as Sonnet 5.5 at its default (87.4% vs 87.6%), for about 7% more per solved task ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-guide] On Sonnet 5.5 and Haiku 5.5 at `low` (Haiku also at `medium`), the model "sometimes reports a code change as done without a check that exercises it". Anthropic supplies a verification paragraph to add to the prompt ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5); [Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)).
- [Anecdote, older (Opus 5 era)] Deepak Ness switched to Opus 5 at Low and raises effort only for hard tasks. "Not running out of limits halfway through the day matters a lot more to me than squeezing out the last bit of reasoning" ([deepakness.com](https://deepakness.com/raw/opus-5-low/)).

#### (3) Code review and bug finding
- [A-guide] Opus 5.5 reviews more strongly than Opus 5: "more bugs caught… and fewer false alarms" ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [Anecdote, customer quote on vendor page] "Even at its lowest effort setting, Claude Opus 5.5 caught 72% of known bugs in our code reviews to Opus 5's 56% at high effort, with fewer false alarms" ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)).
- [A-measured] The finding above conflicts with a corpus-scale defect search. On an internal defect-search benchmark (10 runs per setting), Opus 5.5 scored **34 points lower at `low` than at `medium`** for about a fifth of the cost. Fable 5.2 lost only 4.3 points from `high` to `low`, for 37% less ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-guide] Opus 5 "stays accurate at lower effort, which makes a cheap fast pass at review time plus a thorough pass later a practical pattern" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] Severity filters lower recall. If a review harness says "only report high-severity issues", the model follows it literally. Ask for every finding with confidence and severity, then filter in a separate pass ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] Security reviews:
  - Claude Code lists `max` for "finding security vulnerabilities" ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
  - Fable 5.2's safeguards "will block most cybersecurity-related tasks". Mythos 5.2 (verified organizations only) found 10.2% more CVEs than Opus 5.5 ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).
  - On Opus 5.5, "finding vulnerabilities in source code is allowed" ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [Anecdote, customer quote] One customer ran a 10–12 hour Fable 5.2 security audit with about 170 reviewer agents: "At High effort, I'd use this over what I run today for long unattended audits" ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).

#### (4) Debugging hard issues
- [A-guide] Claude Code: "Hand [Fable] ambiguous problems: root-cause investigations, outage debugging, and architecture decisions are where the extra investigation and verification pay off" ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [A-guide] Claude Code suggests `high` for bug fixing in an existing codebase. Typing `ultrathink` raises a single turn to `xhigh` without changing the session level ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [Anecdote, vendor] Anthropic says it used Fable 5.2 "to fix stubborn bugs in minutes" ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). A customer says Opus 5.5 overnight "investigated, designed the fix, and implemented it… By morning the change was done and passed our test suite" ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)).
- [A-guide] For Sonnet 5.5, raise effort for a hard turn with per-message effort. For example, run an interactive session at `low`, switch to `high` before the hard problem, then switch back ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).

#### (5) Architecture, planning and design decisions
- [A-guide] Claude Code's `opusplan` alias "uses `opus` for complex reasoning and architecture decisions" in plan mode, then "switches to `sonnet` for code generation and implementation" ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [A-guide] Fable 5.2: "plan and iterate with the model at `medium`, then raise effort for the long, unattended part" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)). Claude Code names architecture decisions as a Fable use case ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [A-guide] Sonnet 5.5 on open-ended requests "can start building a presentation, report, or video when you only wanted ideas". Anthropic gives a prompt for this: "When the user asks for ideas, options, or a plan, give them that and stop…" ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [Anecdote, vendor] Early Fable 5.2 testers found "better judgment on ambiguous tasks—particularly those that require abstract reasoning and design" ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).

#### (6) Writing tests
- [A-guide] Sonnet 5.5 "tends to add tests, documentation, and small supporting files… even when you don't ask". It does this at every level and more at higher effort ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [A-measured] With the ownership sentence, Fable 5.2 "made changes nobody asked for, many of them tests and documentation". Output tokens rose to about 1.7–1.8x ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
- [A-guide] Higher effort "tested more edge cases" (Opus 5.5/Fable 5.1 tests) ([Claude Code model config](https://code.claude.com/docs/en/model-config)). At low effort, Sonnet 5.5 and Haiku 5.5 skip running the tests (see (2)).
- [3P-measured, Snippet, model/date unclear] In one write-up's ten Python runs, "mutation testing, subagent delegation and a hand-written OpenAPI document occur exclusively in the two max runs" ([dev.to, Adrian Co](https://dev.to/adrianco_54/retort-thinking-level-results-what-opus-actually-does-with-the-extra-time-55f7)).
- See also the paddo.dev test-breaking result under (1): Opus 5.5 broke more existing tests above `medium`.

#### (7) Frontend, UI and visual design
- [A-guide] Without design direction, Opus 5.5 "falls back on a few default styles". Saying "avoid a generic AI look" mostly swaps one default for another. Name the specific patterns to avoid (Anthropic's example bans cream backgrounds, italic accent words, "01/02/03" labels, monospace labels and pill buttons) and iterate ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Opus 5 is stronger on "UI and frontend visual replication". Its best lever is "giving it tools to iteratively analyze, crop, and visually verify its own work… a markedly more cost-effective lever than raising thinking alone" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [Anecdote, single run, Snippet] On the same Claude Code prompt at high effort, Opus 5.5 ranked 1st, Sonnet 5.5 a "close" 2nd and Sonnet 5 trailed. Opus cost $1.94 and took 9 min; Sonnet 5.5 cost $1.35 and took 8 min ([thomas-wiegold.com, Sep 2026](https://thomas-wiegold.com/blog/claude-sonnet-5-5-review/); [web design test](https://thomas-wiegold.com/blog/claude-sonnet-5-5-review/web-design-test/)).
- [Anecdote, Snippet] In a landing-page test, Opus 5.5 produced the more complete output with working logic. Both models took about 80 minutes ([uxplanet](https://uxplanet.org/sonnet-5-5-vs-opus-5-5-which-one-is-better-for-product-design-c2c9849f754f)). Another uxplanet tester said Sonnet 5.5 is "not as good as Anthropic claims" for web design ([uxplanet](https://uxplanet.org/i-tested-claude-sonnet-5-5-for-web-design-8ab1df274cf9)).
- [Anecdote, Snippet, title only] ChatPRD's Fable 5.2 review is titled "creative enough to build a typewriter, still bad at web design" ([chatprd.ai](https://www.chatprd.ai/how-i-ai/fable-5-2-review-creative-enough-to-build-a-typewriter-still-bad-at-web-design)).

#### (8) Deep research and web search
- [A-guide] The selection matrix lists "multistep deep research" under Fable 5.2 ([Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)).
- [A-measured] Anthropic's own research benchmark does not support defaulting to Fable 5.2. On DeepResearch Bench II at default effort:
  - Opus 5.5 scored 2.4 points above Sonnet 5.5 for 1.5x the cost.
  - Fable 5.2 cost 4.3x Sonnet 5.5 "for no measurable gain in score".
  - Fable 5.2 cost 2.9x Opus 5.5 for a score 1.9 points lower.
  - Fable 5.2 also scored 4.7–7.0 points below Fable 5.1, while costing 20–61% less.
  - Source: [cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).
- [A-measured] Effort on research varies by benchmark:
  - Fable 5.2 on DeepResearch Bench II: `low` 54.5% ($1.49), `medium` 55.0% ($2.16), `high` 57.7% ($4.82).
  - Opus 5.5 on DRACO: 13.3 points lower at `low` than at `medium`, with the typical task taking 84% less time.
  - Source: [cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).
- [A-measured] Fable 5.2 at Medium matched Opus 5.5's top score on Perplexity's WANDR data-collection benchmark for about 40% of the cost ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).
- [A-measured] Opus 5.5 wrote 18 quarterly-earnings reports from a web copy. 16 of 18 cleared a strict bar on invented figures or quotes, against 0 for Fable 5.1 and Opus 5 ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)).
- [A-guide] Search behaviour by model:
  - Haiku 5.5 "sometimes needs a further nudge to search, most often at `low` effort and in long system prompts". Give it today's date and a list of fact types to search for ([Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)).
  - Sonnet 5.5 "sometimes answers from its own knowledge… when a connected tool… would serve better" ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [A-measured] Biology safeguards can make Opus 5.5 lose on research benchmarks. Safeguards stopped it on four biology tasks that Sonnet 5.5 answered ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).

#### (9) Writing prose (docs, emails, creative writing)
- See Q4 for detail. In short, Anthropic markets Opus 5.5 as its clearest writer. Fable 5.2 tops one crowd-voted creative-writing board by a narrow margin. Practitioners do not agree on a clear winner.

#### (10) Everyday chat and Q&A
- [A-guide] Per-model starting points for chat:
  - Fable 5.2: `medium` for "interactive coding, chat, and everyday knowledge work"; lower still for greetings and easy turns ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
  - Sonnet 5.5: `medium` or `low`, "because higher effort means a longer wait before the reply starts". At `low` it "skips thinking on most simple requests" ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
  - Haiku 5.5: `low` for chat ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)).
- [A-guide] For Opus 5.5 chat, remove "think carefully" lines from system prompts. In a chat product, removing such a line "made replies start sooner, with no clear decline in… quality". Optionally add the "treat that answer as done" sentences to cut re-thinking on follow-ups ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Opus 5 time-to-first-token fix: "Latency-sensitive; begin your visible answer immediately." ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).

#### (11) Maths, science and hard reasoning
- [A-guide] Fable 5.2 `max` "is most reasonable… for open-ended problems such as scientific discovery and mathematics" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)). The capability-first path suits "scientific or mathematical applications" ([Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)).
- [A-measured] Fable 5.2 launch results:
  - At Low effort it matches Opus 5.5's top HLE score for less than a tenth of the cost.
  - BenchCAD at Max: 83.5 vs Opus 5.5's 65.3.
  - 1,000 Fable 5.2 agents formalized Fermat's Last Theorem in Lean in 30 h. Opus 5.5 with the same setup completed 26% in 18 h.
  - It solved two open black-hole physics problems.
  - Source: [Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2).
- [A-measured] Effort matters on Opus 5.5 for hard reasoning. At `low` vs `medium`, it scored 3.4 points lower on HLE and 14.0 points lower on an internal physics set ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-measured] Haiku 5.5 at `medium` scored 85% on GPQA Diamond vs 91% for Opus 5.5 and Sonnet 5.5, at about 1/20 of Opus 5.5's cost per correct answer ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [3P, Snippet] Terminal-Bench-Science 0.1: Fable 5.2 74.6% vs Opus 5.5 58.7%. This is cited from Anthropic's table via [DataCamp](https://www.datacamp.com/blog/claude-fable-5-2-and-mythos-5-2).

#### (12) Data extraction, classification and summarization at volume
- [A-guide] Haiku 5.5 is "for high-volume, latency-sensitive tasks such as classification, extraction, and routing" ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)). "High-volume work with outputs you can check: Try Claude Haiku 5.5 first" ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)). Sonnet 5.5 `low` suits "chat, content generation, classification, extraction, and search" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] Haiku 5.5 at `medium` passed 93% of a 79-task Managed Agents set at about $0.011 per passed attempt, up from Haiku 4.5's 62% ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)). Smallest-model caveat: "markedly lower accuracy… fits high-volume work with checkable outputs, not long agentic loops" ([local cost-optimization.md §2.7](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/cost-optimization.md)).
- [A-guide] Structured-output reasoning on Sonnet 5.5:
  - On JSON tasks that need a few steps (totals, rules, rankings), it "often answers without thinking first, particularly at `low` and `medium`".
  - Fix: add "Think the problem through before you answer." At `high`, that line brings accuracy "close to what the model reaches at `xhigh`". Or use `xhigh`.
  - Source: [Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5).
- [A-measured] In an Anthropic triage agent, a one-line answer, a two-line answer and a six-section memo all scored within noise of each other. Costs were $0.49, $0.57 and $1.40 per run. "Ask for the answer you will read" ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [Anecdote, Snippet] Practitioner blogs say routing and classification work well at low effort, with a step up for harder calls ([mindstudio](https://mindstudio.ai/blog/claude-effort-levels-better-results-without-overspending); [kdnuggets](https://kdnuggets.com/claude-haiku-5-5-whats-new-and-how-to-use-it-for-fast-cheap-ai-workflows)). No measured volume study was found.

#### (13) Computer use and browser automation
- [A-guide] Opus 5.5 is listed for "vision-heavy workflows, computer use" ([Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)). The launch post says Opus 5.5 "leads in agentic coding, computer use, and knowledge work" ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)).
- [A-measured] At its default effort, Opus 5.5 "matched the success rate that Claude Opus 5 reached only at a much higher effort setting", in fewer steps with about 40% fewer tokens ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] Sonnet 5.5 at `high` "completed substantially more tasks than Claude Sonnet 5 at its highest effort, with under a third of the tokens" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] Multi-app workflow agents: Opus 5.5 "tends to get to work quickly". An "explore broadly" sentence raised completion at both `medium` and `max` ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Chart and screenshot reading:
  - Opus 5.5 at `low` read charts more accurately than Opus 5 at its highest effort, at about a tenth of the output tokens.
  - Fable 5.2 at Medium beat Opus 5.5 at Max on Chartography (66.4% vs 64.4%).
  - With crop or zoom tools, Sonnet 5.5 "at `high`… read charts more accurately than without them at `max`".
  - Sources: [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md); [Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2).
- [A-guide] Computer use on all current models now needs the `computer_toolset_20260801` toolset. `computer_20251124` returns a 400 outside Bedrock on Fable 5.2 ([Fable 5.2 what's new](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)).

#### (14) Subagents and bulk workers vs. orchestrator roles
- [A-guide] Effort docs: `low` suits "simpler tasks that need the best speed and lowest costs, such as subagents" ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)). Fable 5.2 `low` suits "intelligent and fast subagents" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)). Haiku 5.5 is listed for "subagent tasks" ([Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)).
- [A-guide] "Early testers had good results with Claude Fable 5.2 as the planner and orchestrator for other models… check which model your subagents use by default" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)). The launch post also offers Fable 5.2 as an Advisor or Orchestrator ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).
- [A-guide] In Claude Code, subagents with no `model` set inherit the session model. Use `/model` to switch to Opus before delegating, and that research runs on Opus too. Pin a cheap model in the subagent definition ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
- [Anecdote/guide, Snippet] A practitioner role map (startdebugging.net, Oct 2026):
  - Main session on Opus 5.5.
  - Sonnet 5.5 for subagents that write or review code.
  - Haiku 5.5 for read-only search and log triage. Haiku "fits subagents whose output the parent checks, not ones that edit code unsupervised".
  - Source: [startdebugging.net](https://startdebugging.net/2026/10/claude-haiku-5-5-vs-sonnet-5-5-vs-opus-5-5-for-coding-agent-subagents/).
- [Anecdote, Snippet] In an illustrative Opus 5.5 + 20 Haiku 5.5 subagent run, the hand-off overhead cost about 4.8x the subagent's own work. The Haiku subagents were about 7% of the bill ([beam.ai](https://beam.ai/agentic-insights/claude-haiku-5-5-subagents)).
- Measured payoff data is in Q3.

#### (15) Long unattended runs
- [A-guide] Fable 5.2 `high` suits "long unattended runs". `xhigh` is for the hardest long-running work. The effort docs define `xhigh` as for "long-running agentic and coding tasks (over 30 minutes) with token budgets in the millions" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2); [Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)).
- [A-guide] Opus 5.5 unattended loops:
  - Text-only `end_turn` progress updates can look like task completion. Keep a checklist, nudge with the open items, and stop after 2–3 automatic continuations.
  - An optional system-prompt paragraph forbids four named kinds of early stop. Expect "somewhat more tool calls and output tokens".
  - Source: [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5).
- [A-guide] Use task budgets only for unattended loops. On interactive Sonnet 5.5 sessions, the budget countdown after each tool result can be read as a prompt injection ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] `max_tokens` matters for long runs. Fable 5.2 at a 16,384 cap had 85% of attempts cut off (20.3% solved). At 64,000 only 2% were cut (77.4% solved). Anthropic recommends 64,000 for agentic work, or 128,000 when one cut-off attempt is costly ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [Anecdote, customer quote] Fable 5.2 "works until the job is actually complete instead of stopping at a plausible checkpoint" (10–12 h audit at High) ([Fable 5.2 launch](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)).

### Inferences
- **Synthesized task map.** This combines the guidance above. "Start" is the first setting to try; sweep from there.

  | Task | Start with | Step up to | Cheap alternative |
  |---|---|---|---|
  | 1 Large builds / long sessions | Opus 5.5 `medium` | `high`, then Fable 5.2 `high`/`xhigh` if evals fall short | Sonnet 5.5 `medium`→`high` |
  | 2 Small edits | Sonnet 5.5 or Opus 5.5 `low`–`medium` | `high` for bug fixes | Haiku 5.5 `medium` + verification prompt |
  | 3 Code review | Opus 5.5 `medium` (wide-recall instructions) | `high`; Fable 5.2 for corpus-scale defect search | Opus 5.5 `low` as a first pass (the evidence conflicts) |
  | 4 Hard debugging | Opus 5.5 `high` | Fable 5.2 `high` | — |
  | 5 Architecture / planning | Opus 5.5 or Fable 5.2 at `medium`–`high` | — | `opusplan` (Opus plans, Sonnet executes) |
  | 6 Tests | Model of the main task at `high` | — | Prompt to limit unrequested tests on Sonnet 5.5 / Fable 5.2 |
  | 7 Frontend / UI | Opus 5.5 with named anti-patterns and visual verification tools | — | Sonnet 5.5 (close second in one test) |
  | 8 Deep research | Opus 5.5 `medium` (or Sonnet 5.5) | Fable 5.2 only where your own evals show a gain | Do not use Opus 5.5 `low` (large DRACO drop) |
  | 9 Prose | Opus 5.5 | Fable 5.2 for long fiction or character work (unproven) | — |
  | 10 Chat | Sonnet 5.5 `low`/`medium`, Haiku 5.5 `low`, Opus 5.5 `low`–`medium` | — | Avoid Fable 5.2 at `high`+ for easy turns |
  | 11 Maths / science | Fable 5.2 `high` | `max` for open-ended discovery | — |
  | 12 Volume extraction / classification | Haiku 5.5 `low`–`medium` | Sonnet 5.5 `low` | — |
  | 13 Computer use | Opus 5.5 `medium` | — | Sonnet 5.5 `high` |
  | 14 Subagents | Haiku 5.5 for read-only work, Sonnet 5.5 for code-writing workers | Opus 5.5 or Fable 5.2 as orchestrator only when the work truly fans out | — |
  | 15 Long unattended runs | Fable 5.2 `high` or Opus 5.5 `medium`–`high` with finish-the-task prompts, checklists and `max_tokens` ≥64K | — | — |

- **Main disagreement 1: effort above the default on Opus 5.5.** Anthropic presents `high`/`xhigh` as a measured tradeoff (SWE-bench Pro 92.8% → 96.7%). The paddo.dev and besthub practitioner tests report no gain or more collateral damage (broken tests) above `medium`. The latitude.so result, that effort barely matters when tests are visible, partly explains this. Benchmarks without visible tests reward extra thinking. Real repos with test suites reward it less, and extra autonomy shows up as regressions.
- **Main disagreement 2: Fable 5.2 for deep research.** The selection matrix recommends it, but Anthropic's own cost guide shows no gain over Sonnet 5.5 or Opus 5.5 on DeepResearch Bench II, at 3–4x the cost. WANDR, a data-collection task, favours Fable 5.2 at medium. The fair reading is "measure it". It should not be a default.
- **Main disagreement 3: Fable 5.2 vs. Opus 5.5 for everyday coding.** Anthropic and practitioners actually agree here: Opus 5.5 is the daily driver. Fable 5.2's edge appears at `xhigh` on the hardest tasks and on very long, multi-agent work.

### Gaps
- The paddo.dev post, the eesel.ai Sonnet 5.5 review and the hyperdev "five days with Fable 5.2 and Opus" post could not be opened (DNS failure in this sandbox). Their specifics rest on search summaries.
- A hands-on claim found only in a search summary could not be tied to a specific page: Opus 5.5 finished a parser in 1–2 min while Fable 5.2 took 3–3.5 min, used 2–3x the output tokens and cost 4–5.5x more. Treat it as unverified.
- No reliable practitioner comparison of current models for computer use or browser automation was found. Search returned only older-model material.
- No measured third-party study of Haiku 5.5 at volume for extraction or classification was found.
- No source covered goremy.ai's model selection. Lindy's blog only restated that Opus 5.5 defaults to medium ([Lindy](https://www.lindy.ai/blog/claude-opus-5-5)).

---

## Q2. Known failure modes by model and effort

### Takeaway
Low effort fails by **stopping early, skipping searches and skipping verification**. This is documented for Fable 5.2, Sonnet 5.5 and Haiku 5.5. High, xhigh and max fail by **long turns, thinking on trivial turns, self-started review rounds and subagents, and scope creep**. Opus 5.5 at xhigh/max and Sonnet 5.5 at max are the most-cited cases. Prompt instructions to "think less" no longer work at medium and above on any current model. Lowering effort is the only reliable lever.

### Cited Findings
**Fable 5.2**
- [A-guide] "On long, multistep tasks the model sometimes ends a turn before the work is done… more often at `low` and `medium`." Anthropic tested a finish-the-task paragraph on recorded sessions replayed at `medium`:
  - About half as many sessions ended with doable work left.
  - It removed most endings that ask permission, but not "list what remains and stop" endings.
  - Output tokens rose about 30%.
  - Source: [Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2).
- [A-guide] At `high` and above it "thinks before almost every reply, including a reply to a greeting". "An instruction to answer directly without deliberating didn't stop the model from thinking at `medium` and above." Effort "has little effect on the length" of replies, so use prompts for length ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
- [A-guide] At `xhigh`/`max` in an agentic coding product, it "used subagents to review its own work, which Claude Fable 5.1 didn't" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] It follows carried-over cautious notes closely. One stale "never retry" note cut retries after a busy tool from nearly all tries to about 4 in 10. An approval rule for "sending messages to people outside this conversation" made it hold back about half its routine requests ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] Hard style rules ("20 words or fewer") "are followed closely enough to make prose choppy" ([Fable 5.2 what's new](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)).
- [A-guide] Without an ownership statement it adds to existing structure, "even repeating code". With one, it changed existing behaviour in 1 of every 6–10 tries, "more often at higher effort" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
- [3P, Snippet] Verbosity: about 274k output tokens per task for Fable 5.2 vs about 118k for Fable 5.1 and 173k for Opus 5.5, per a community roundup ([oakgen.ai](https://oakgen.ai/blog/claude-fable-5-2-community-reactions)). The source of the original measurement was not confirmed.
- [3P, Snippet, unattributed] One source in search results said Fable 5.2 at Max "sometimes yields worse coding results than Xhigh". The specific page could not be pinned down.

**Opus 5.5**
- [A-guide] "At a given level, Claude Opus 5.5 tends to think more per turn than Claude Opus 5, especially at `xhigh` and `max`… expect longer turns and more output tokens." Anthropic advises planning timeouts and streaming, and lowering effort before prompting for brevity ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] Unattended loops stop early because progress updates end the turn as text (`end_turn`) ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Progress updates arrive as `thinking` blocks that are empty under the default display, so clients look silent during long turns ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] In multi-turn chat it "sometimes goes back over an earlier answer" on short follow-ups ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [3P-measured, Snippet] paddo.dev saw more broken tests above `medium`: 0/20, 1/20, 1/20, 2/20 for medium/high/xhigh/max ([paddo.dev](https://paddo.dev/blog/default-was-right/)).
- [Anecdote, Snippet] An issue titled "Opus 5.5: Severe scope creep and task focus regression compared to Opus 4.6" ([claudeissues.com](https://claudeissues.com/issue/97117-opus-5-5-severe-scope-creep-and-task-focus-regression-compared-to-opus-4-6)).
- [Anecdote, Snippet] Post-launch "nerf" claims (around November 2026) have not been confirmed by Anthropic. Several analyses attribute perceived drops to harness and effort changes ([dsebastien.net, 2026-11-10](https://www.dsebastien.net/2026-11-10-opus-5-5-nerf-claims-pin-your-harness-then-measure/); [claudefolio](https://claudefolio.com/blog/has-opus-5-5-been-nerfed)).
- [A-measured] At `low` it loses heavily on some tasks: −34 points on defect search, −13.3 on DRACO and −14.0 on physics vs `medium` ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-measured] Biology safeguards make it refuse some benign research questions. It refused six GPQA biology questions per run against Sonnet 5.5's one ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).

**Opus 5** (still current; Opus 5.5 is its successor)
- [A-guide] Opus 5 has several documented habits ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)):
  - Longer user-facing responses, and effort is not the lever for length.
  - Over-verification: "double-check your answer" lines now cause extra work.
  - Scope expansion.
  - It "delegates to subagents more readily — the opposite of Opus 4.8".
  - It narrates self-corrections at length.
  - `max` "can show diminishing returns and overthink simpler tasks".

**Sonnet 5.5**
- [A-guide] At `low`/`medium`, on long agentic tasks, it checks in before finishing. At `low`, it "can skip verifying a change" ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [A-measured] At `xhigh`/`max` it "can start its own rounds of review and verification, sometimes with subagents". A stop-and-report prompt at `max` "stopped the model from launching reviewer subagents and cut session cost by about a third, with no change in quality" ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [3P, Snippet] Sonnet 5.5 scored 52.1% at Xhigh vs 46.2% at Max on FrontierCode, attributed to timeouts and out-of-scope edits ([labellerr](https://www.labellerr.com/blog/claude-sonnet-5-5-vs-sonnet-5/); eesel.ai's review is titled "great at Medium, a trap at Max" — [eesel.ai](https://www.eesel.ai/blog/claude-sonnet-5-5-review)).
- [A-guide] Literal behaviour is documented in several places:
  - It follows "minimize tool calls" style lines "literally", and may hold off on tools until asked.
  - It reads mid-task user text placed after a tool result as possible prompt injection.
  - It sometimes calls tools with wrong letter case (`bash` for `Bash`).
  - Sources: [Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md).
- [A-guide] Structured outputs at `low`/`medium` sometimes keep thinking until `max_tokens`. Treat `stop_reason: "max_tokens"` as a failure even if the JSON is valid ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [Snippet] No Sonnet 5.5-specific practitioner complaints about literal instruction following were found. The literalness complaints in search results concern Sonnet 5 ([Zvi on Sonnet 5](https://thezvi.substack.com/i/204364347/alignment-6); [Windows Report](https://windowsreport.com/claude-sonnet-5-users-report-refusals-pushback-and-memory-issues/)).

**Haiku 5.5**
- [A-guide] At `low` in long agent prompts it is "more likely to skip a search, stop early, or skip a check". Moving from `low` to `medium` without extra prompt text "roughly halved early stopping and more than doubled output tokens per attempt" ([Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] At `xhigh` in multi-turn chat it sometimes puts the whole answer in thinking and returns empty visible text ([Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)).
- [A-guide] With thinking off, a JSON output format combined with its own tools can make it skip a needed tool call ([Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)).
- [A-guide] It still thinks when told to "answer directly". Small `max_tokens` values sized for Haiku 4.5 can cut replies before any text appears ([Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)).
- [A-guide] Haiku 5.5 has no server-side refusal fallback ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).

**Overthinking at max on structured output** (older guidance)
- [A-guide, Opus 4.7, older] `max` "on some structured-output or less intelligence-sensitive tasks… can lead to overthinking" ([Effort docs, Opus 4.7 section](https://platform.claude.com/docs/en/build-with-claude/effort)). For current models, Sonnet 5.5 is the opposite case: it *under*-thinks on JSON reasoning at `low`/`medium`, and `xhigh` gives the best accuracy there ([Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)).
- [Anecdote, older] Simon Willison (2026-06-02) found Opus 4.8 at Max misbehaving. Dropping to High made it "behave much, much better" ([simonwillison.net](https://simonwillison.net/2026/Jun/2/opus-4-8-on-max/)).

### Inferences
- The same pattern holds across models. **Below the default**, agentic work gets cut short and is less verified. **Above `high`**, the models add self-review, subagents and side fixes. That costs time and, per paddo.dev and the Sonnet `max` figures, can lower merge-quality metrics.
- "Think less" prompts are obsolete on the 5.x generation. Every current guide says to lower effort instead. Teams porting old system prompts will see no effect from such lines, or truncated replies.
- Most failure modes have an Anthropic-supplied prompt fix with a measured token cost of roughly +20–80%. So the practical choice is often "lower effort + fix prompt" vs. "higher effort, no fix", priced per task.

### Gaps
- No independent replication of paddo.dev's test-breaking result, and no larger sample, was found.
- No measured data was found on Fable 5.2 over-deliberating at `high` on easy turns beyond Anthropic's qualitative statement.
- The Fable 5.2 verbosity figures (274k vs 173k tokens per task) could not be traced to a primary measurement.

---

## Q3. Patterns that beat a single model or setting, and when they pay off

### Takeaway
Anthropic's measurements favour **effort tactics on one model** over multi-model architectures:
- **Low-then-re-run-failures-at-high** is the clearest win (about 40% cheaper at the same or better pass rate), but it needs a checker.
- **Per-message effort changes** and **"plan at medium, run unattended at high"** are recommended with no measured lift.
- **Orchestrator + cheaper workers** pays only for work larger than one context window or with a long cost tail.
- The **advisor tool** bought roughly what more effort buys, and failed when the executor didn't consult it.

### Cited Findings
- [A-measured] **Re-run failures at higher effort** (Opus 5.5, SWE-bench Pro):

  | Policy | Tasks solved | Cost per task |
  |---|---|---|
  | `low`, failures re-run at `high` | ~97% | ~$0.17 |
  | `medium`, failures re-run at `high` | ~97% | ~$0.24 |
  | Everything at `high` | 95.3% | $0.29 |

  It requires a failure signal and doubles wall-clock time on the failures. "Use this policy for the saving, not the lift" ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-guide] **Per-message effort** (beta `mid-conversation-output-config-2026-07-01`) is available on Fable 5.2, Opus 5.5, Opus 5, Sonnet 5.5 and Haiku 5.5. It changes effort for later turns without invalidating the prompt cache. Changing top-level effort does invalidate it. Example: run interactive turns at `low` and raise to `high` for the hard turn ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort); [Prompting Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)). It needs a way to decide which turns are hard, and "a classifier, whose own cost and mistakes count" ([local cost-optimization.md §2.6](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/cost-optimization.md)). It does not work with Sonnet 5.5 `between_tools` or Haiku 5.5 thinking-disabled (400 error) ([Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)).
- [A-guide] **Plan at one level, execute at another**:
  - Fable 5.2: "plan and iterate… at `medium`, then raise effort for the long, unattended part" ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
  - Claude Code `opusplan`: Opus in plan mode, Sonnet for execution ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
  - Claude Code `ultrathink` raises a single turn to `xhigh` ([Claude Code model config](https://code.claude.com/docs/en/model-config)).
  - No measured comparison of these was found.
- [A-measured] **Orchestrator + workers**. Delegation "came out ahead in only two situations": routine work with a long cost tail, and work larger than one context window.
  - Defect-search benchmark (larger than one context):
    - Opus 5.5 + Sonnet 5.5 subagents cost about a third less than one Opus 5.5 session per part, at about the same score.
    - Fable 5.2 as orchestrator instead cost 19% more for about the same score.
    - Fable 5.2 alone scored 1.6–5.9 points higher than Opus 5.5 alone at `high`, for 1.5–2.4x the cost.
  - "When the work is one dependent chain, or fits in a single context… the orchestrator's model alone at lower effort came out ahead in every case measured."
  - Source: [cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).
- [A-measured] **Haiku 5.5 subagents** under Opus 5.5 at `medium` cut cost per attempt by 32% and pass rate by about 4 points (95% CI 1.3–7.1). That is "about what a mix of `low` and `medium` without subagents would give at that cost", so they are an alternative to lowering effort, not better ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-measured] **Advisor tool**:
  - Opus 5.5 at `high` with a Fable 5.1 advisor: +1.7 points, "at the edge of run-to-run noise", for about 2.1x the cost. It "lands about on Claude Opus 5.5's own effort curve, so the advisor bought about what more effort does."
  - Haiku/Sonnet 5.5 with an Opus 5.5 advisor on GPQA: the advisor was consulted on 0 of 198 questions; 12–25% extra cost.
  - Opus 5.5 at `low` with a Fable 5.1 advisor on Chartography: consulted on 1 of 300 tasks, and scored 7 points **below** the executor alone.
  - Source: [cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).
  - "The consult rate is the fragile variable — lowering effort can drop a pairing from consulting on most tasks to almost none" ([local cost-optimization.md §2.7](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/cost-optimization.md)).
  - Pairing constraint: a Fable 5.2 executor accepts only a Fable 5.2 or Mythos 5.2 advisor ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-measured] **Time signals.** Telling Opus 5.5 at `medium` that time matters, and showing it the elapsed time, cut median DRACO time by 47% and cost by 60%, for 4.1 points of score ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)). For multi-agent teams, a time budget kept quality "comparable to the single agent's while finishing considerably sooner" ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-measured] **Bigger model at lower effort vs. smaller model at default.** Opus 5.5 at `low` ≈ Sonnet 5.5 at `high` on SWE-bench Pro, for about 7% more per solved task. Fable 5.2 at `low` solved 94.6% for $0.39 per solved task, beating Fable 5.1 at its default for about a third of the cost ([cost guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)).
- [A-guide] Switch models between conversations, not inside one. A mid-conversation switch cold-starts the cache, and earlier models cannot read Fable 5.2's thinking blocks ([local cost-optimization.md §2.7](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/cost-optimization.md); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [A-guide] Subagent delegation can run away. Fable 5.2 at `xhigh`/`max` spawns reviewer subagents. A cost-focused subagent tool description roughly halved subagent count at `high` ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)). Opus 5 guidance suggests a hard cap, such as "never more than 20 parallel agents" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [Anecdote, Snippet] Practitioners favour "Opus orchestrator, Sonnet code workers, Haiku read-only scouts" ([startdebugging.net](https://startdebugging.net/2026/10/claude-haiku-5-5-vs-sonnet-5-5-vs-opus-5-5-for-coding-agent-subagents/)). The hand-off overhead can dominate the workers' own cost ([beam.ai](https://beam.ai/agentic-insights/claude-haiku-5-5-subagents)).

### Inferences
- Order of payoff, based on Anthropic's measured data:
  1. Re-run failures, when tests or validators exist.
  2. An effort sweep on one model.
  3. A bigger model at low effort vs. a smaller model at its default.
  4. An orchestrator with cheap workers, only for big fan-out work.
  5. An advisor, only with a measured consult rate.
- The practitioner habit of "Haiku scouts" is consistent with Anthropic's data for **read-only** exploration. But Anthropic's coding measurement shows Haiku code-writing subagents simply trade accuracy for cost, as lowering effort would.
- Fable 5.2 as orchestrator did not beat Opus 5.5 as orchestrator on cost-adjusted score in the one published measurement. The "Fable plans, others execute" advice is backed only by early-tester reports.

### Gaps
- No published measurement for "plan at medium / execute at high" or `opusplan` against a single fixed setting.
- No current-model measurement of the "routine work with a long cost tail" orchestrator win; it was measured on earlier models.
- No practitioner A/B results on the advisor tool with 5.x models were found.

---

## Q4. Writing and design quality: which models produce the best prose and visual/UI output?

### Takeaway
On prose, Anthropic positions **Opus 5.5** as the clearest, most colleague-like writer, a deliberate fix to Opus 5's verbosity. **Fable 5.2** narrowly tops a crowd-voted creative-writing board and is praised for restraint, but reviewers call its everyday writing gain unproven and costly. On UI, the only current comparisons are single runs. They put **Opus 5.5 slightly ahead of Sonnet 5.5**, and all current models need explicit anti-pattern lists to avoid stock "AI" designs.

### Cited Findings
**Prose**
- [A-guide] Opus 5.5 "communicates more naturally than prior models… puts the most important information up front", is "less likely to use jargon or idiosyncratic phrases, and follows the writing rules you give it" ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)). Its reports on agentic work "say plainly what it did, what it found, and what it needs from you, with less jargon and fewer stock phrases" ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [Anecdote, customer quotes] Two customer quotes on the Opus 5.5 launch page ([Opus 5.5 launch](https://www.anthropic.com/news/claude-opus-5-5)):
  - "It writes like a good colleague, and follows our writing rules. A design spec came out usable with very minimal edits."
  - "Our pull requests and user-facing docs have needed almost no editing."
- [A-guide] Opus 5 produced longer responses and longer written files than prior models. It needs explicit concision prompts; a short instruction cut length by about 20% ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).
- [3P-measured, Snippet] Arena data reportedly shows Opus 5.5 uses about 95% fewer em dashes than before, but its answers are getting longer ([BleepingComputer](https://bleepingcomputer.com/news/artificial-intelligence/claude-opus-55-uses-95-percent-fewer-em-dashes-but-its-answers-are-getting-longer)). An Arena analysis reportedly found it improved on most writing measures vs Opus 5 ([tech-insider.org](https://tech-insider.org/anthropic-engineer-claude-writing-quality-worse-2026/)).
- [Anecdote, Snippet] An Anthropic fine-tuning engineer reportedly said he hadn't been as happy with a model's writing since Opus 4.6. This was cited as evidence of a debate over whether 5.x writing regressed in style ([tech-insider.org](https://tech-insider.org/anthropic-engineer-claude-writing-quality-worse-2026/)). A Towards AI piece compares Opus 4.6, Opus 5.5 and Fable 5.2 on fiction; its conclusion was not visible ([Towards AI](https://pub.towardsai.net/did-claude-get-worse-at-writing-opus-4-6-vs-5-5-vs-fable-5-2-c87c69d46c95)).
- [3P-measured, crowd vote] Arena Creative Writing ranks Fable 5.2 (Max) #1 with a score of 1,529 and Opus 5.5 (High) #3. The top six are within a few points ([Arena](https://arena.ai/leaderboard/chat/text/creative-writing/models/claude-fable-5.2-max-n8f7)).
- [Anecdote, Snippet] Reviews of Fable 5.2's writing:
  - It is "a writing brain — not a content engine", strong for long-form structure ([kompozy.io](https://kompozy.io/reviews/fable-5-2)).
  - "For everyday coding, writing, and product design, users may struggle to notice a transformative difference" ([uxplanet](https://uxplanet.org/why-nobody-is-talking-about-claude-fable-5-2-9395c67d1722)).
  - A community roundup calls its writing quality "unproven" ([oakgen.ai](https://oakgen.ai/blog/claude-fable-5-2-community-reactions)).
- [A-guide] Fable 5.2 follows hard style rules so closely that prose turns choppy. For reports, Anthropic suggests a "Communicating clearly" block that asks for plain, self-contained, progressively disclosed prose ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)).
- [A-guide] Effort barely changes reply length or tone on Fable 5.2 and Opus 5. Use prompts for both ([Prompting Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2); [Effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)).
- [A-guide] Sonnet 5.5 is listed for "content creation". `low` effort suits "content generation" ([Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model); [local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)).

**Visual and UI design**
- [A-guide] Opus 5.5 has frontend "default styles". Name the specific patterns to avoid, and iterate ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [A-guide] Opus 5 makes "visually strong PowerPoint decks" and does UI visual replication best when given crop/verify tools ([local model-migration.md](file:///tmp/claude-0/bundled-skills/2.1.334/b57e9a7047981d0206c0397966dcba84/claude-api/shared/model-migration.md)). Opus 5.5's slides and documents "need less editing before you share them" ([Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)).
- [Anecdote, single runs] Opus 5.5 ranked above Sonnet 5.5 (close second) above Sonnet 5 on a web design prompt at high effort ([thomas-wiegold.com](https://thomas-wiegold.com/blog/claude-sonnet-5-5-review/)). Opus 5.5 was more complete on a landing page ([uxplanet](https://uxplanet.org/sonnet-5-5-vs-opus-5-5-which-one-is-better-for-product-design-c2c9849f754f)). A uxplanet tester said Sonnet 5.5 gave "more interesting visual results than expected" ([uxplanet](https://uxplanet.org/claude-haiku-5-5-vs-sonnet-5-5-vs-opus-5-5-which-model-should-you-use-for-which-task-558e2b26cb3c)).
- [Anecdote, Snippet] ChatPRD says Fable 5.2 is "still bad at web design" (title only) ([chatprd.ai](https://www.chatprd.ai/how-i-ai/fable-5-2-review-creative-enough-to-build-a-typewriter-still-bad-at-web-design)). A uxplanet author tested Opus 5.5 at every effort level for UI design; the findings could not be read ([uxplanet](https://uxplanet.org/i-tested-opus-5-5-at-every-effort-level-for-ui-design-c19860ad8563)).

### Inferences
- For docs, emails and work reports, Opus 5.5 is the best-supported choice. Anthropic made writing a launch theme, and customers echo it. Fable 5.2 is a reasonable pick for long-form fiction or character work, where crowd votes slightly favour it, but the margin is within a few Arena points and costs are about 2x per token plus heavier verbosity.
- For UI, model choice matters less than prompting: named anti-patterns plus a screenshot-and-verify loop. Sonnet 5.5 is a cost-effective near-equal in the only head-to-heads found. Effort is not the lever for visual quality. Anthropic says tools beat extra thinking for visual work.

### Gaps
- No controlled, multi-rater prose study comparing Fable 5.2, Opus 5.5 and Sonnet 5.5 was found. Arena is crowd preference with tight margins.
- The Towards AI writing comparison and the uxplanet every-effort-level UI test were paywalled or unreadable; their conclusions are unknown.
- No WebDev Arena or similar UI leaderboard for current models was retrieved. Other researchers cover leaderboards.
