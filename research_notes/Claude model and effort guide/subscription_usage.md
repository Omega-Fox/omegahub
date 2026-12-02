# Model and effort choice on Claude subscriptions (Pro, Max, Ultra, Team, Enterprise): Claude Code and the Claude apps, as of 2026-12-02

Notes on sources: Most findings come from pages fetched on 2026-12-02: the live Claude Code docs (code.claude.com, Markdown versions), the Claude Help Center (support.claude.com, Markdown versions), claude.com/pricing and the platform.claude.com docs. Help Center pages show only relative dates such as "Updated over 3 weeks ago", so exact revision dates are unknown. Several third-party hosts did not resolve from this environment: wokey.ai, claude-monitor.com and claude.dev (Anthropic's "Spending your effort" blog). Claims from those sites come only from search-result summaries and are labeled as such.

**Naming change the chart must reflect:** "Max 5x" and "Max 20x" no longer exist under those names. On 2026-10-30 Anthropic renamed Max 5x to **Max** ($100) and Max 20x to **Ultra** ($200). The current plans are Free, Pro, Max, Ultra, Team (Standard and Premium seats) and Enterprise (seat-based or usage-based).

---

## 1. Which models are available on each plan, in Claude Code and in the Claude apps?

### Takeaway
On every paid plan, Opus, Sonnet and Haiku are included in plan limits. Fable is where plans differ:
- **Included (up to 50% of the weekly limit):** Max, Ultra, Team Premium seats and seat-based Enterprise Premium seats.
- **Billed only to usage credits (pay-as-you-go at API rates):** Pro, Team Standard seats and seat-based Enterprise Standard seats.
- **Not available:** Free, which also has no Opus and no Claude Code.

In Claude Code, the `default` model is now Opus 5.5 on every subscription plan. No plan defaults to Fable.

### Cited Findings
**Plan lineup and model access (claude.com/pricing)**
- Free is $0, with Sonnet and Haiku only ("No Opus or Fable") and no Claude Code. — [Claude pricing](https://claude.com/pricing)
- Pro costs $20/mo billed monthly, or $17/mo billed annually ($200 up front). It includes Opus, Sonnet and Haiku, and Fable is "paid with usage credits". — [Claude pricing](https://claude.com/pricing)
- Max is $100/mo with "5x Pro usage every 5 hours and every week". Ultra is $200/mo with "10x Pro usage every week", plus "No 5-hour limit for verified accounts". On both, "Fable included, up to half your weekly limit". — [Claude pricing](https://claude.com/pricing)
- Team Standard seats cost $25/mo monthly or $20/mo annually, and the pricing page doesn't list Fable for them. Team Premium seats cost $125/mo monthly or $100/mo annually, get "5x Standard seats" usage, and get Fable at "50% of weekly limits". — [Claude pricing](https://claude.com/pricing)
- On the pricing page, Enterprise is "Charged at API rates", lists Fable, Opus, Sonnet and Haiku, and says "Usage cost scales with model and task". — [Claude pricing](https://claude.com/pricing)
- Footnote on all plans: "Usage limits apply. How fast you reach a limit depends on the model you use." — [Claude pricing](https://claude.com/pricing)

**Fable access by plan (official Help Center)**

| Plan or seat | Fable access (Fable 5.2, 5.1 and 5) |
|---|---|
| Free | "Fable models aren't available on the Free plan." |
| Pro | Usage credits only |
| Max and Ultra | "included as a standard part of your plan" |
| Team Standard | Usage credits |
| Team Premium | Included |
| Seat-based Enterprise Standard | Usage credits, if the org enables them |
| Seat-based Enterprise Premium | Included |
| Usage-based Enterprise and API | Standard API rates |

Source: [Help Center: Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)

**Launch dates and offers**
- Fable 5.2 launched on **November 9, 2026**. The launch offers were as follows:
  - Pro and Team Standard got Fable included for one week (to Nov 16), up to 50% of weekly limits, plus one Fable reset.
  - Max, Ultra and Premium seats got one to three "Fable limit resets", depending on how long they had subscribed. These resets expire March 8, 2027.

  — [Help Center: Claude Fable 5.2 launch offers](https://support.claude.com/en/articles/17506494)
- The Fable 5 promotion that included Fable in Pro limits ended July 19, 2026. Pro and Team Standard then moved to credits for Fable. — [Help Center: Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)

**Where each model can be selected**
- In the Claude apps (web, Desktop, Mobile), users pick "Fable 5.2", "Fable 5.1" or "Fable 5" from the model picker. — [Help Center: Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)
- Claude Code needs a minimum version for each Fable model: v2.1.321+ for Fable 5.2, v2.1.255+ (Help Center) or v2.1.257+ (Claude Code docs) for Fable 5.1, and v2.1.170+ for Fable 5. — [Help Center](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan); [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- The Help Center's list of models supported in Claude Code: Fable 5.2, Haiku 5.5, Sonnet 5.5, Opus 5.5, Fable 5.1, Opus 5, Sonnet 5, Fable 5, Opus 4.8, Opus 4.7, Sonnet 4.6, Opus 4.6, Opus 4.5, Haiku 4.5 and Sonnet 4.5. — [Help Center: Claude Code model configuration](https://support.claude.com/en/articles/11940350)
- Claude Code also has minimum versions for the 5.5 models: Opus 5.5 needs v2.1.280+, Sonnet 5.5 needs v2.1.284+ and Haiku 5.5 needs v2.1.293+. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**How Claude Code handles defaults and Fable**
- The Claude Code `default` setting is described this way: "Pro, Max, Ultra, Team, Enterprise, and Anthropic API: defaults to Opus 5.5". — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Earlier defaults were different. "Before v2.1.280, `default` resolved to Sonnet 5 on Pro and Team Standard, and to Opus 5 on Max, Ultra, Team Premium, Enterprise…" In other words, Pro and Team Standard switched from a Sonnet default to an Opus default with v2.1.280. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- "No Fable model is the account-type default on any plan or provider. Select one explicitly." — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- When Fable bills to usage credits on your plan or seat, the `/model` picker marks the Fable row "Requires usage credits". Claude Code then shows a consent prompt: continue on Fable using credits, or switch to the default model. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- **Pitfall:** in non-interactive `-p` mode, and in an Agent SDK application that doesn't show the prompt, "Claude Code never asks for consent. When a Fable request there would bill to usage credits, Claude Code bills it without asking." — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Model aliases**
- On the Anthropic API (which includes subscription logins), `opus` resolves to Opus 5.5, `sonnet` to Sonnet 5.5, `haiku` to Haiku 5.5 and `fable` to Fable 5.2. `best` is the same as `opus`. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Context windows by surface**
- Claude Code runs Fable models, Sonnet 5+, Haiku 5.5 and Opus 4.7+ with a 1M window by default. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- In the chat apps, the paid-plan context windows are:
  - 1M tokens: Fable 5.2, Fable 5.1, Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5 and Haiku 5.5
  - 500K tokens: Fable 5 and Opus 4.6 through 4.8

  — [Help Center: context window on paid plans](https://support.claude.com/en/articles/8606394)
- The older `[1m]` variants depend on plan. Opus 4.6 [1m] is included on Max, Ultra, Team and Enterprise. Sonnet 4.6 [1m] requires usage credits on every subscription plan. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Team and Enterprise specifics**
- Claude Code is included in every Team seat. On new and self-serve Enterprise plans it comes with the single Enterprise seat. Older Enterprise plans need "Chat + Claude Code" seats or Premium seats. — [Help Center: Claude Code with Team or Enterprise](https://support.claude.com/en/articles/11845131)
- Enterprise admins can:
  - set an organization or per-role default model, and optionally force it on every new chat or session
  - restrict which models are available
  - cap the effort level per model and role

  — [Help Center: Set a default model for your organization](https://support.claude.com/en/articles/15330088-set-a-default-model-for-your-organization); [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Unplanned model switches (safety classifiers)**
- Fable models, Opus 5.5, Sonnet 5.5 and Opus 5 run with safety classifiers, so a flagged request can land on an older model:
  - On Fable or Opus 5.5, biology-flagged requests re-run on Opus 5 and cybersecurity-flagged requests re-run on Opus 4.8.
  - Sonnet 5.5 falls back to Sonnet 5 for cybersecurity, and refuses biology-flagged requests.
  - After a fallback, the session continues on the fallback model.

  — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

### Inferences
- For a decision chart, "Is Fable included?" is the first branch:
  - **Max, Ultra or Premium seat:** Fable is included, but capped at half the weekly budget.
  - **Pro, Team Standard or Enterprise Standard:** Fable is effectively pay-per-token. Treat it as an exception, used deliberately with credits.
  - **Free:** no Fable, Opus or Claude Code.
- Users on Claude Code versions before v2.1.280 may still be on a Sonnet 5 (Pro) or Opus 5 default. The chart should tell users to run `claude update` and `/model` to confirm which model they are on.
- Launch dates for Opus 5.5, Sonnet 5.5 and Haiku 5.5 are probably around Sept 22, Sept 28 and Oct 7, 2026. This is inferred from their "retirement not sooner than" dates on the [models overview](https://platform.claude.com/docs/en/about-claude/models/overview) (Sept 22, Sept 28 and Oct 7, 2027), which appear to be set one year after launch. It is not an official launch date.

### Gaps
- I found no official statement of which model new chats default to in the claude.ai apps (web, desktop, mobile) on each plan as of December 2026. Third-party search results said Sonnet 5 became the default for Free and Pro chat on July 1, 2026. That claim was not verified against an Anthropic page, is older than 3 months, and is possibly outdated now that Sonnet 5.5 and Opus 5.5 exist.
- Usage multipliers conflict between sources:
  - The Team plan article says Standard seats get "1.25x the Pro plan's per-session usage" and Premium seats "6.25x" ([Help Center: Team plan](https://support.claude.com/en/articles/9266767-what-is-the-team-plan)).
  - The pricing page states Premium as "5x Standard seats".
  - The two are consistent (6.25 / 1.25 = 5). Neither gives a weekly-limit multiplier for Team seats.
- Context-window figures conflict. The Team plan article still lists "200k context window" under "Everything in Pro", which contradicts the context-window article's 1M figure for newer models. The Team article is likely stale on this point.

---

## 2. How usage limits work per plan, and how model choice and effort level affect consumption

### Takeaway
**Limit structure:**
- Paid plans have a 5-hour session limit plus a weekly limit across all models. Verified Ultra accounts have no 5-hour limit.
- Max and Ultra also have a separate weekly Fable limit, equal to up to 50% of the weekly limit.
- Claude apps, Claude Code, Desktop and IDE usage all draw from one shared pool.

**What Anthropic says about consumption:**
- Model choice and effort level both change how fast limits drain.
- Fable "uses limits faster", and higher effort "use[s] more tokens, so you'll reach your usage limits faster".
- Anthropic publishes **no numeric multipliers** for subscription limits.
- API list prices (Fable 5.2 is 2x Opus 5.5, which is 2x Sonnet 5.5, per token) are the best available proxy for relative drain. That reading is an inference, not an official statement.

### Cited Findings
**Limit windows and resets (official)**
- "Paid plans have two types of usage limits: a session limit that resets every five hours, and weekly limits that reset once every week." — [Help Center: How do usage and length limits work?](https://support.claude.com/en/articles/11647753)
- The five-hour window "starts when you send your first message, and your limit resets in full five hours later." — [Help Center: usage and length limits](https://support.claude.com/en/articles/11647753)
- Weekly limits "reset at a fixed time each week that is assigned to your account". Users can see the reset time in Settings > Usage. — [Help Center: usage and length limits](https://support.claude.com/en/articles/11647753)
- "your usage of all different Claude product surfaces (claude.ai, Claude Code, Claude Desktop) counts towards the same usage limit." IDE usage is shared as well. — [Help Center: usage and length limits](https://support.claude.com/en/articles/11647753); [Help Center: Use Claude Code with Pro, Max, or Ultra](https://support.claude.com/en/articles/11145838)
- Anthropic "may adjust usage limits at our discretion… we may limit your usage with weekly and monthly caps or model and feature usage." — [Help Center: usage and length limits](https://support.claude.com/en/articles/11647753)

**Per-plan limits**

| Plan | 5-hour limit | Weekly limit | Separate Fable limit |
|---|---|---|---|
| Pro | Yes | Yes, across all models | No (Fable runs on credits) |
| Max | Yes, 5x Pro | Yes, 5x Pro | Yes |
| Ultra | None for verified accounts; temporary limit until verified | Yes, 10x Pro | Yes |
| Team Standard | 1.25x Pro per session | Yes, across all models | Not described |
| Team Premium | 6.25x Pro per session | Yes, across all models | Not described |
| Usage-based Enterprise | No per-seat limits (billed at API rates) | No | No |

- Pro: "a five-hour limit and a weekly usage limit that applies across all models." — [Help Center: Pro plan](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan)
- Max: "five times the Pro plan's usage every five hours and every week… a five-hour limit, a weekly usage limit that applies across all models, and a separate weekly limit for Fable." — [Help Center: Max plan](https://support.claude.com/en/articles/11049741-what-is-the-max-plan)
- Ultra: "10 times the Pro plan's usage every week". Verified accounts have no 5-hour limit, and unverified accounts get a temporary limit until verification. Ultra has "a weekly usage limit that applies across all models, and a separate weekly limit for Fable." — [Help Center: Ultra plan](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)
- The Ultra article explains the rename: "The Max 20x plan is now called the Ultra plan. Existing Max 20x subscribers move to Ultra automatically, with no price change." — [Help Center: Ultra plan](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)
- Press reports date the rename and the 5-hour change to Oct 30, 2026, with weekly limits unchanged. They say the old "20x" label described the 5-hour allowance, never the weekly cap. — [The Next Web](https://thenextweb.com/news/claude-ultra-max-plan-rename-five-hour-limit); [Windows Report](https://windowsreport.com/anthropic-renames-claude-max-5x-and-20x-plans-removes-ultras-5-hour-limit/). These are third-party reports, consistent with the official Ultra article.
- Team limits are per member, not pooled: Standard seats get 1.25x Pro per session and Premium seats 6.25x, each with a weekly limit across all models. — [Help Center: Team plan](https://support.claude.com/en/articles/9266767-what-is-the-team-plan)
- Usage-based Enterprise has "no per-seat usage limits—usage is based on consumption and billed at API rates." — [Help Center: Claude Code with Team or Enterprise](https://support.claude.com/en/articles/11845131)

**The Fable limit**
- On Max, Ultra and Premium seats, users can spend "up to 50% of your weekly usage limits on Fable models at no extra cost". Fable usage draws from the regular weekly limits, and Fable models "use them faster than other Claude models". No multiplier is given. — [Help Center: Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)
- How the two descriptions relate: one article calls it "a separate weekly limit for Fable", the other a 50% share of the regular weekly limit. The Fable launch-offer FAQ reconciles them: Fable is a capped sub-budget ("the cap of 50% of your weekly usage limits on Fable models") inside the overall weekly limit. — [Help Center: Use Claude Code with Pro, Max, or Ultra](https://support.claude.com/en/articles/11145838); [Help Center: Fable 5.2 launch offers](https://support.claude.com/en/articles/17506494)
- Example from the reset article: "say you've used 80% of your weekly limit: 50% on Fable models and 30% on other models. After a Fable reset, you're back to 30%". — [Help Center: Fable 5.2 launch offers](https://support.claude.com/en/articles/17506494)

**What makes usage climb (official factors)**
- The best-practices article lists: "Message length; File attachment size; Current conversation length; Tool usage (e.g., Research, web search); **Model choice; Effort level**; Artifact creation and usage; Multi-step tasks". — [Help Center: Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Effort: "Higher effort means more thorough responses, but they take longer and use more tokens, so you'll reach your usage limits faster." Low and Medium "work well for routine tasks and stretch your usage further." — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)
- Claude Code docs on thinking: "Thinking tokens are billed as output tokens, and the default budget can be tens of thousands of tokens per request". You are "charged for all thinking tokens generated, even when collapsed or redacted." — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs); [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Anthropic's blog (Lydia Hallie, Claude Code team, **July 7, 2026, so older than 3 months and from before Opus 5.5 and Fable 5.2**):
  - Effort controls total work ("files read, verification, and how far Claude proceeds before checking in"), not only thinking.
  - An illustrative high-effort path "generates roughly 7x more tokens".
  - Claude won't "artificially inflate usage for simple tasks".

  — [Claude blog: Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code)
- In Anthropic's testing, "Opus 5.5 at `medium` matches or exceeds Opus 5 at `high` on coding and knowledge-work evaluations. At a given level, Opus 5.5 tends to think more per turn than Opus 5." The effort scale "is calibrated per model, so the same level name does not represent the same underlying value across models." — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Claude Code features that consume extra usage**
- Ultracode: "a session with ultracode on reaches a session or weekly limit sooner than the same work with it off." — [Claude Code docs: Workflows](https://code.claude.com/docs/en/workflows)
- Agent teams "use approximately 7x more tokens than standard sessions when teammates run in plan mode". — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- "Why usage climbs in a long session" lists: long context re-sent each request, cache misses after breaks, scheduled tasks and `/loop`, background check-ins, subagents and workflows, teammates, and `/compact` itself ("`/clear` costs nothing"). — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)

**API prices as a proxy for relative drain**
- Usage credits beyond plan limits are billed "at standard API rates". Usage-based Enterprise is also billed at API rates. — [Help Center: Manage usage credits](https://support.claude.com/en/articles/12429409); [Help Center: Claude Code with Team or Enterprise](https://support.claude.com/en/articles/11845131)
- Standard API list prices per MTok (input / output / cache read):

| Model | Input | Output | Cache read |
|---|---|---|---|
| Fable 5.2 | $8 | $40 | $0.20 |
| Fable 5.1 | $10 | $50 | $0.25 |
| Opus 5.5 | $4 | $20 | $0.20 |
| Opus 5 | $5 | $25 | $0.50 |
| Sonnet 5.5 | $2 | $10 | $0.10 |
| Sonnet 5 | $2 | $10 | $0.20 |
| Haiku 5.5 (prompts ≤100K) | $0.10 | $0.50 | $0.01 |
| Haiku 5.5 (prompts >100K) | $0.50 | $2.50 | $0.05 |

  — [Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- The cache-read rate is a lower share of the input price on the newest models: Fable 5.2 and 5.1 at 0.025x, Opus 5.5 and Sonnet 5.5 at 0.05x, versus 0.1x elsewhere. — [Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Latency classes: Fable 5.2 and Opus 5.5 "Moderate", Sonnet 5.5 "Fast", Haiku 5.5 "Fastest". — [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)

**Community estimates (low confidence; search summaries only, pages not fetched)**
- A third-party page titled "Claude Usage Limits (November 2026): Pro ≈ 23.6M Tokens a Week, Measured" exists ([wokey.ai](https://wokey.ai/claude-usage-limits), title only; the host did not resolve here).
- A search summary attributed to the same site an estimate that the Max weekly limit equals roughly 12 full 5-hour windows. This could not be verified.
- Search summaries of Fable-vs-Opus blogs ([Lindy](https://www.lindy.ai/blog/fable-5-2-vs-opus-5-5), [ContextBolt](https://contextbolt.com/blog/fable-vs-opus/)) found no controlled measurement of limit consumption by model. The only number was one unattributed anecdote: four Max runs moved a weekly bar from 20% to 23%.

### Inferences
- **Relative drain per token, if limits are weighted by API price (not stated by Anthropic):** Fable 5.2 ≈ 2x Opus 5.5 ≈ 4x Sonnet 5.5 ≈ 80x Haiku 5.5 on prompts under 100K. Supporting this: Anthropic caps Fable at 50% of the weekly budget, says it uses limits faster, and says "how fast you reach a limit depends on the model".
- **Cache reads narrow the Fable–Opus gap in long sessions (inference):** cache reads cost the same on Fable 5.2 and Opus 5.5 ($0.20/MTok). Long Claude Code sessions are dominated by cache reads, so there the real gap may be smaller than 2x. Output and thinking tokens still cost 2x.
- **Per-token price is not per-task drain.** The July 2026 blog notes a larger model can finish hard multi-step work in fewer tokens. On hard tasks, Fable or Opus may cost less per completed task.
- **Weekly budgets compared:** Ultra is 10x Pro weekly and Max is 5x Pro weekly, so Ultra has only 2x Max's weekly budget. Ultra's main extra benefit is removing the 5-hour throttle, not a 4x bigger weekly pool.
- **Effort level likely matters as much as the model.** A roughly 7x token spread between effort levels (illustrative, July 2026) is larger than the 2x price step between adjacent model tiers. Dropping effort one level may save more than dropping one model tier, for tasks that don't need the depth.

### Gaps
- No official numeric multiplier exists for how fast Fable, Opus, Sonnet or Haiku consume subscription limits. The same goes for effort levels (e.g., "xhigh = N x medium").
- No official absolute sizes are published for 5-hour or weekly budgets, in tokens or messages, for any plan.
- Weekly-limit multipliers for Team Standard and Premium seats are not published (only per-session multipliers). Nor is it stated whether Team Premium has a separate Fable limit beyond "50% of weekly limits".
- I could not verify any third-party measurements of tokens per window, because the hosts were unreachable.

---

## 3. In Claude Code: choosing model and effort, defaults, hybrid modes and subagents

### Takeaway
**Defaults on subscriptions:** Opus 5.5 at `medium` effort. Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 all default to `medium` in Claude Code. Opus 4.7's default was `xhigh`, which is the "xhigh default" the brief refers to.

**How to change them:**
- Model: `/model` (saves as default; press `s` for this session only), `--model`, `ANTHROPIC_MODEL`, or `model` in settings.
- Effort: `/effort`, `--effort`, `CLAUDE_CODE_EFFORT_LEVEL`, or the `modelSettings` per-model setting.

**Cost-saving levers:**
- `opusplan`: Opus plans, Sonnet executes.
- The advisor tool: a cheaper main model consults a stronger one.
- Subagents: inherit the main model unless their `model` or `effort` is set, so pinning cheap subagents to Haiku or Sonnet saves usage.

### Cited Findings
**Selecting a model**
- Model selection priority: `/model` during the session, then `--model` at startup, then the `ANTHROPIC_MODEL` env var, then `model` in settings, then `ANTHROPIC_DEFAULT_MODEL`. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- "`/model` saves your choice as the default for new sessions". In the picker, `Enter` switches and saves, and `s` switches "for this session only". `--model` and `ANTHROPIC_MODEL` apply only to that launch. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Aliases: `default`, `best`, `fable`, `opus`, `sonnet`, `haiku`, `sonnet[1m]`, `opus[1m]` and `opusplan`. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- The Help Center also documents `/model`, `--model` and `ANTHROPIC_MODEL`, and suggests `/status` to check the current model. — [Help Center: Claude Code model configuration](https://support.claude.com/en/articles/11940350)

**Hybrid modes**
- `opusplan` "uses `opus` during plan mode, then switches to `sonnet` for execution… pairs Opus's reasoning for planning with Sonnet's efficiency for execution." — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Advisor tool (experimental): `/advisor`, `--advisor` or the `advisorModel` setting let the main model "consult a second, typically stronger model at key moments". It is available to subscription accounts. "advisor usage counts toward your plan's usage limits, except that a Fable advisor bills to usage credits on plans where Fable usage does". — [Claude Code docs: Advisor](https://code.claude.com/docs/en/advisor)
- Advisor pairing rules: an advisor must rank at or above the main model. Sonnet 5.5 can use Fable, Opus 5+ or Sonnet 5.5 as advisor. Opus 5.5 can use Fable or Opus 5+. Fable 5.2 can use only Fable 5.2. — [Claude Code docs: Advisor](https://code.claude.com/docs/en/advisor)
- The advisor "fits long, multi-step tasks where most turns are routine but plan quality determines the outcome". — [Claude Code docs: Advisor](https://code.claude.com/docs/en/advisor)

**Effort levels and their defaults**

| Model | Effort levels in Claude Code | Claude Code default |
|---|---|---|
| Fable 5.2 | low, medium, high, xhigh, max | medium |
| Opus 5.5, Sonnet 5.5, Haiku 5.5 | low, medium, high, xhigh, max | medium |
| Opus 5, Sonnet 5, Opus 4.8 | low, medium, high, xhigh, max | high |
| Opus 4.7 | low, medium, high, xhigh, max | xhigh |
| Opus 4.6, Sonnet 4.6 | low, medium, high, max | high |

  — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- **Discrepancy:** the API defaults differ from Claude Code's. The platform models table lists the API default effort as Fable 5.2 `high`, Opus 5.5 `medium`, Sonnet 5.5 `high` and Haiku 5.5 `medium`. — [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- Opus 5.5 "starts at `medium` unless one of the sources above sets a level for it, and a top-level `effortLevel` in your user settings file doesn't count for Opus 5.5". Levels are saved per model under `modelSettings`. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Effort resolution order: `CLAUDE_CODE_EFFORT_LEVEL` env var, then a level picked in the session (`/effort` or the `/model` slider), then `--effort`, then settings, then the model's default. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- `max` "applies to the current session only" unless it is set by the env var. The docs warn that it "may show diminishing returns and is prone to overthinking". — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**When to use each effort level (official table)**

| Level | Official guidance |
|---|---|
| `low` | "Quick exchanges where you review each result… brainstorming, a first sketch, or a small change like a rename" |
| `medium` | The default on Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5; "day-to-day engineering work with a clear scope, such as implementing a new feature" |
| `high` | "Work where verification matters or edge cases are likely, such as fixing a bug in an existing codebase" |
| `xhigh` | "Deeper reasoning at higher token spend" |
| `max` | "Hard problems you want Claude to work through without you, such as finding security vulnerabilities" |

  — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**One-off and per-feature effort controls**
- `ultrathink` in a prompt requests deeper reasoning for one turn. In the terminal (v2.1.311+), VS Code or the desktop Code tab (v2.1.316+), it raises that turn to `xhigh` without changing the session level. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Ultracode, a toggle in `/effort` or `--effort ultracode`, orchestrates dynamic workflows for substantive tasks. `--effort ultracode` also sets `xhigh`. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- Thinking can't be turned off on Opus 5.5, Sonnet 5.5, Haiku 5.5 or Fable models. Lower effort is the way to reduce thinking on them. — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Subagents**
- By default a subagent "runs on the same model as the conversation that starts it". The model can be set with the `model` frontmatter (`sonnet`, `opus`, `haiku`, `fable`, a full ID, or `inherit`), a per-invocation parameter, or `CLAUDE_CODE_SUBAGENT_MODEL`. — [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents)
- To force one model onto every subagent, teammate and workflow agent, set `CLAUDE_CODE_SUBAGENT_MODEL=haiku` and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`. — [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents)
- A `/model` switch "also reaches subagents that inherit the main conversation's model… Switch to Opus before Claude delegates research or test runs… and that work runs on Opus too. To keep a custom subagent on a smaller model, set `model` in its definition." — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)
- The built-in Explore subagent inherits the parent model. When the parent runs Fable on a Claude subscription, Explore runs on Opus instead. Defining your own `Explore` with `model: haiku` makes exploration cheaper. Built-in helpers: claude-code-guide and web-fetch use Haiku, and statusline-setup uses Sonnet. — [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents)
- Subagent effort can be set with the `effort` frontmatter, a per-invocation `effort` parameter (v2.1.292+) or `CLAUDE_CODE_SUBAGENT_EFFORT`. A subagent on a model different from the session's does not inherit the session's `/effort` level. — [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents); [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**Fable guidance in the docs**
- "Fable models are the most capable models in Claude Code, suited to tasks larger than a single sitting." Hand it "ambiguous problems: root-cause investigations, outage debugging, and architecture decisions". Give it "work you would normally break into pieces". — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

### Inferences
- Setups a subscription user could put in the chart:
  - **Default (all plans):** Opus 5.5 at medium.
  - **Routine edits on Pro or Team Standard, or near the weekly cap:** drop to Sonnet 5.5, Haiku 5.5, or a lower effort level.
  - **Ambiguous or long-horizon work on Max, Ultra or Premium:** Fable 5.2, at default medium effort before raising it.
  - **Big tasks with mostly routine turns:** `opusplan`, or Sonnet 5.5 with an Opus or Fable advisor.
  - **Subagents:** pin search and test-running subagents to Haiku or Sonnet.
- Because `/model` changes propagate to inheriting subagents, switching to Fable mid-session can multiply Fable consumption through delegated work. The exception is Explore, which drops to Opus on subscriptions.
- The docs' stated default is `medium` for Fable 5.2 in Claude Code, unlike the API's `high`. A user who moves a Claude Code habit to the API (or the reverse) may see different behavior and usage.

### Gaps
- No official guidance compares, for subscribers, the usage cost of `opusplan` against plain Opus 5.5 or plain Sonnet 5.5.
- I could not access the Anthropic blog post "Spending your effort" (claude.dev did not resolve). It reportedly shows the same tasks run at each effort level on Opus 5.5 and Fable 5.1, and may contain token-per-level data.

---

## 4. In Claude Code: fast mode, and what happens when limits are hit

### Takeaway
**Fast mode** (`/fast`) is never covered by subscription limits. It:
- bills only to usage credits, at 2x the standard per-token price;
- runs up to 2.5x faster;
- covers Fable 5.2, Opus 5.5 and Opus 5;
- needs Owner enablement on Team and Enterprise.

**When a 5-hour or weekly limit is hit**, Claude Code does not automatically fall back to a cheaper model (fallback chains ignore rate-limit errors). Instead it:
- may finish the in-progress step (the "wrap-up allowance");
- then waits and auto-continues after the reset (up to 3 times), or continues on usage credits if they are enabled.

### Cited Findings
**Fast mode**
- Fast mode makes "the model up to 2.5x faster at a higher cost per token". It uses "the same model with a different API configuration", so quality is the same. — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode)
- "For Claude Code users on subscription plans (Pro/Max/Ultra/Team/Enterprise), fast mode is available via usage credits only and not included in the subscription rate limits." Also: "Fast mode usage draws directly from usage credits, even if you have remaining usage on your plan." — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode)
- Fast-mode prices per MTok are Fable 5.2 $16/$80, Opus 5.5 $8/$40 and Opus 5 $10/$50. That is exactly 2x the standard API prices for Fable 5.2 and Opus 5.5. — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode); [Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Fast mode for Opus 4.8 was "deprecated on October 30, 2026, and removed on November 30, 2026". Opus 5.5 is the fast-mode default in v2.1.280+. — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode)
- Turning fast mode on mid-conversation charges the full fast-mode uncached input price for the whole conversation context. "The deeper into a conversation you are, the more this costs." Fast and standard modes keep separate caches. — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode)
- Team and Enterprise: "fast mode is disabled by default… An Owner must explicitly enable fast mode". Pro, Max and Ultra must turn on usage credits first, or they see "Fast mode requires usage credits". — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode)
- Anthropic recommends fast mode for "Rapid iteration… Live debugging… Time-sensitive work" and standard mode for "Long autonomous tasks… Batch processing… Cost-sensitive workloads". Fast mode can be combined with lower effort "for maximum speed on straightforward tasks." — [Claude Code docs: Fast mode](https://code.claude.com/docs/en/fast-mode)

**At the limit: wrap-up allowance**
- If the 5-hour limit is reached mid-response, Claude Code "may keep working briefly so it can finish the step in progress". The message is "Usage limit reached · wrapping up".
  - On Pro it applies up to once per weekly period. On Max it can apply at each 5-hour limit.
  - It doesn't apply to verified Ultra accounts.
  - It is "rolling out gradually".

  — [Help Center: Use Claude Code with Pro, Max, or Ultra](https://support.claude.com/en/articles/11145838)

**At the limit: auto-continue after reset**
- "When a claude.ai usage limit stops Claude mid-task, Claude Code waits in the open session and continues the task on its own after the limit resets. Automatic continue is on by default in interactive sessions signed in with a claude.ai subscription" (v2.1.234+). — [Claude Code docs: Interactive mode](https://code.claude.com/docs/en/interactive-mode)
- It stops after three automatic continuations, and `/rate-limit-options` offers choices. It can be turned off with `autoContinueAtUsageLimit: false`. — [Claude Code docs: Interactive mode](https://code.claude.com/docs/en/interactive-mode)
- Switching models with `/model` during the wait makes Claude Code check "whether usage is available again and continues right away if it is". — [Claude Code docs: Interactive mode](https://code.claude.com/docs/en/interactive-mode)
- Dynamic workflows pause at a usage limit and resume after reset (v2.1.271+). — [Claude Code docs: Workflows](https://code.claude.com/docs/en/workflows)

**At the limit: no automatic model fallback**
- Fallback model chains (`--fallback-model`, `fallbackModel`) cover overload and unavailability only. "Authentication, billing, rate-limit… errors… never trigger a switch". — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

**At the limit: usage credits and plan options**
- With usage credits enabled, requests switch to pay-as-you-go at API rates when any 5-hour, weekly or Fable weekly limit is exhausted. The notice changes to "Now using credits", and use continues until the monthly spend limit or balance runs out. — [Help Center: Manage usage credits](https://support.claude.com/en/articles/12429409)
- `/usage-credits` opens Settings > Usage (Pro, Max, Ultra). Team and Enterprise members without billing access can use it to send a request to admins. — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- On the Fable weekly limit, Max, Ultra and Premium users "can keep using Fable with usage credits or switch to another Claude model". — [Help Center: Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)
- Per-plan options at the limit:
  - Pro: upgrade to Max, enable usage credits, use a Console account with API credits, or wait.
  - Max: upgrade to Ultra, enable credits, or wait.
  - Monthly API credits included with Max ($100), Ultra ($200) and Team plans "can't be used in Claude Code or the Claude apps".

  — [Help Center: Use Claude Code with Pro, Max, or Ultra](https://support.claude.com/en/articles/11145838); [Claude pricing](https://claude.com/pricing)
- Limit resets ("Reset for free") restore 5-hour, weekly or Fable usage. The button is not available in Claude Code in the terminal or IDE; use the web, Desktop or mobile app. — [Help Center: What is a limit reset?](https://support.claude.com/en/articles/17007452)

**Checking where usage goes**
- On subscriptions, `/usage` shows plan usage bars and an attribution of usage to skills, subagents, plugins and MCP servers. It recommends changes, for example "Switch from max to high effort · /effort high". Pressing `f` applies the fixes it can. — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- A warning on credentials: "If you have an ANTHROPIC_API_KEY environment variable set on your system, Claude Code will use this API key… resulting in API usage charges rather than using your subscription's included usage." — [Help Center: Use Claude Code with Pro, Max, or Ultra](https://support.claude.com/en/articles/11145838)

### Inferences
- For a subscription user, fast mode is a pure money-for-speed trade. It never uses plan limits, so it is "free" with respect to limits but costs real dollars at 2x API rates. A chart node could read: "Latency-critical and willing to pay? Use `/fast`, ideally turned on at session start."
- Claude Code does not auto-downgrade at the limit. To stretch a nearly exhausted window, users must switch models manually (for example, Fable to Opus 5.5 or Sonnet 5.5) or lower effort.

### Gaps
- No official statement says whether the Fable weekly sub-limit, once exhausted, triggers a Claude Code prompt to switch models automatically. The docs describe a consent prompt only for plans where Fable bills to credits. Max and Ultra behavior at the Fable cap is described only in the Help Center ("use credits or switch").

---

## 5. In the Claude apps (web, desktop, mobile): effort and thinking controls, research mode, model picker

### Takeaway
The apps have a model menu next to the send button with:
- a model picker ("More models" shows additional options);
- an **Effort** selector (Low, Medium, High, Extra high, Max) on current models, each model with its own "Default";
- a "Thinking/Extended" toggle, only on models where thinking can be turned off.

Changes apply from the next response, and the iPhone app has the same controls. **Research** runs on Opus 5.5 regardless of the selected model, and uses limits faster.

### Cited Findings
**Model menu and picker**
- "The model menu next to the send button controls three settings: which Claude model you're chatting with, how much effort it puts into each response, and whether it uses thinking." Users can change "the model, effort level, or thinking setting at any point in a conversation. Changes apply starting with Claude's next response." — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)
- On iPhone: tap the model name in the message box, then "Effort". — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)

**Effort selector**
- The effort selector is available for Fable 5.2, Haiku 5.5, Sonnet 5.5, Opus 5.5, Fable 5.1, Opus 5, Sonnet 5, Fable 5, Opus 4.7, Opus 4.6 and Sonnet 4.6. "Each model has a recommended effort level, marked as 'Default' in the menu". — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)
- Official descriptions of each level:
  - "**Low** and **Medium** work well for routine tasks and stretch your usage further."
  - "**High** offers the best overall balance of quality and speed."
  - "**Extra high** (xhigh) is designed for long-running coding and agentic tasks, offering deeper reasoning than high without the full token cost of max."
  - "**Max** is the most thorough option".

  — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)

**Thinking toggle**
- "Thinking cannot be turned off in Claude when using Claude Fable 5.2, Claude Haiku 5.5, Claude Sonnet 5.5, Claude Opus 5.5, Claude Fable 5.1, or Claude Opus 5." On those models the toggle is hidden: "To make Claude think less on these models, choose a lower effort level." — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)

**Official task guidance for the apps**
- "For everyday tasks, the defaults work well… lower effort stretches your usage further. For complex tasks, raise the effort level, turn on thinking, or both". Examples given: math proofs, competition coding, project planning, detailed document analysis and multi-step technical problems. — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)
- "For complex coding and agentic tasks on Opus 4.7 or newer, try Extra high (xhigh) first. For the most difficult, correctness-critical work, choose Max effort and expect longer response times." — [Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678)

**Research mode**
- Research is available on paid plans (Pro, Max, Ultra, Team, Enterprise) on web, Desktop and Mobile, and requires web search to be on. On Mobile it searches only the web, not connectors. — [Help Center: Use research on Claude](https://support.claude.com/en/articles/11088861-using-research-on-claude-ai)
- "Research runs on Claude Opus 5.5 and falls back to Claude Opus 4.8 when needed. It uses these models no matter which model you've selected for your chat." — [Help Center: Use research on Claude](https://support.claude.com/en/articles/11088861-using-research-on-claude-ai)
- "Research is subject to the same limits as standard Claude conversations. However, research sessions can use up your limits faster". — [Help Center: Use research on Claude](https://support.claude.com/en/articles/11088861-using-research-on-claude-ai); see also [Help Center: Manage usage credits](https://support.claude.com/en/articles/12429409)

**Enterprise admin controls**
- Admins can set a default model and default effort, force new chats to start on them, and cap effort per model and role. "By default, Claude remembers each user's last selection, so their next conversation starts on whichever model they last used." — [Help Center: Set a default model for your organization](https://support.claude.com/en/articles/15330088-set-a-default-model-for-your-organization)

**Long chats**
- Longer conversations that trigger automatic context management "consume more of your usage limit. Try starting a new conversation if you're approaching your usage limit in a longer chat." — [Help Center: usage and length limits](https://support.claude.com/en/articles/11647753)

### Inferences
- In the apps, the picker remembers the last-used model (this is the documented behavior for Enterprise and likely general). A user who switches to Fable or Opus for one hard question keeps paying that rate in later chats unless they switch back.
- Choosing Sonnet in the chat does not make Research cheaper, because Research always runs on Opus 5.5. Research-heavy users should budget for it as an Opus workload.

### Gaps
- The Help Center does not list the specific "Default" effort shown in the apps for each model. The API defaults (Fable 5.2 high, Opus 5.5 medium, Sonnet 5.5 high, Haiku 5.5 medium; [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)) may or may not match the app defaults.
- No official source was found for the default model of new chats on Free, Pro, Max or Ultra in December 2026 (see Section 1 Gaps).

---

## 6. Anthropic's own recommendations for stretching subscription limits

### Takeaway
Anthropic's advice to subscribers:
- Use smaller models (Sonnet or Haiku) for routine work.
- Keep the larger models (Opus, and especially Fable) for hard, ambiguous or long-horizon work.
- Leave effort at the model default and lower it for routine tasks.
- Keep context small: `/clear` between tasks, `/compact` with instructions, trim CLAUDE.md, disable unused MCP servers and tools.
- Delegate verbose work to cheap subagents.
- Use plan mode to avoid rework.
- Watch `/usage` and Settings > Usage.

Some of this advice ("Sonnet handles most coding tasks") predates Opus 5.5 becoming the default on all plans and may be stale.

### Cited Findings
**Model choice**
- "Choose smaller models for more routine tasks and larger models for more complex or ambiguous tasks." The July 2026 blog adds:
  - Use larger models for "subtle bugs, unfamiliar domains, and architecture decisions", and smaller ones for "precisely described edits, mechanical changes, and questions about code already in context".
  - Fable is worth "saving for the tasks that genuinely need it".
  - On hard multi-step work a larger model can cost less per task.

  — [Claude blog: Choosing a Claude model and effort level](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) (July 7, 2026; older than 3 months)
- Diagnose a bad result first: if Claude "did not know enough", use a bigger model; if it "did not try hard enough", raise effort. — [Claude blog: Choosing a Claude model and effort level](https://claude.com/blog/claude-model-and-effort-level-in-claude-code)
- Claude Code costs page: "Sonnet handles most coding tasks well and costs less than Opus. Reserve Opus for complex architectural decisions or multi-step reasoning… For simple subagent tasks, specify `model: haiku`". — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- Usage-credits tips: "Use our most efficient Haiku model, or the most recent Sonnet model for most tasks… lower token costs than Opus models"; "plan intensive work sessions around your five-hour usage windows"; "Start new conversations". — [Help Center: Manage usage credits](https://support.claude.com/en/articles/12429409)
- API-level guidance: "If you're unsure which model to use, start with Claude Opus 5.5 for most workloads. Use Claude Fable 5.2 for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.5 at higher effort still fall short." — [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)

**Effort**
- Effort: "for most tasks you should use the model's default effort level". Treat effort as a general preference for your type of work, not a per-task decision. — [Claude blog: Choosing a Claude model and effort level](https://claude.com/blog/claude-model-and-effort-level-in-claude-code)
- "Choose a lower effort level for routine tasks… Higher effort uses more tokens." "Turn off tools you don't need… ask Claude not to search the web when you don't need current information." — [Help Center: usage and length limits](https://support.claude.com/en/articles/11647753)
- For thinking in Claude Code: lower effort with `/effort`, or disable thinking on models that allow it. — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)

**Context hygiene**
- Claude Code context habits:
  - `/clear` between unrelated tasks ("Stale context wastes tokens on every subsequent message")
  - `/compact Focus on…` with custom instructions
  - keep CLAUDE.md under 200 lines, and move workflow-specific instructions into skills
  - disable unused MCP servers and prefer CLI tools
  - use hooks to pre-filter logs and test output
  - write specific prompts
  - use plan mode for complex tasks, and course-correct early with Esc or `/rewind`

  — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- `/compact` "is itself a large request… When you want a fresh start instead of continuity, `/clear` costs nothing". A first message after a break longer than the cache lifetime "misses the cache and reprocesses your full context". — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- Delegate verbose operations to subagents. "The subagent's own requests still draw on your usage. To spend less on them, choose a smaller model for a subagent or run every subagent on one model." — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- Agent teams use roughly 7x more tokens with plan-mode teammates, so keep team tasks small. — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)

**Claude apps habits**
- Plan conversations, be specific and concise, batch related questions into one message, edit prompts before sending, use Projects (cached content "counts less against your limits"; "Caches expire after a period of inactivity"), and monitor Settings > Usage. — [Help Center: Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)

**Monitoring**
- `/usage` recommendations flag behaviors behind ≥10% of recent usage, such as long context and cache misses, and can apply `/effort` changes automatically with `f`. — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)

**Fable-specific guidance**
- For Fable in Claude Code: "Describe the outcome, not the steps… Hand it ambiguous problems… Skip the verification reminders… Size up larger tasks". — [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config)

### Inferences
- **Some official guidance is in tension.**
  - Since v2.1.280, the Claude Code default on every plan (including Pro) is Opus 5.5 at medium, while the costs page still says "Sonnet handles most coding tasks well".
  - A defensible reading for a chart: Opus 5.5 at medium is Anthropic's general-purpose default.
  - Sonnet 5.5 (half Opus 5.5's per-token API price) and Haiku 5.5 are the limit-stretching choices for well-specified or mechanical work.
  - Fable is reserved for ambiguous, long-horizon or previously failed tasks, especially where it is included (Max, Ultra, Premium) and the user is under the 50% Fable cap.
- **Draft decision-chart rules for subscribers.** These are synthesized from the cited guidance, not official:
  1. Routine or mechanical work (rename, small edit, question about code already in context): Sonnet 5.5 or Haiku 5.5 at low or medium.
  2. Clear-scope feature work: Opus 5.5 at medium (the default), or Sonnet 5.5 at medium when conserving limits (always sensible on Pro).
  3. Bug-fixing or edge-case-heavy work: raise to high.
  4. Ambiguous, root-cause or architecture work, or tasks Opus failed: Fable 5.2 at default medium, on Max, Ultra or Premium. On Pro and Standard seats this costs credits, so consider Opus 5.5 at high or xhigh first.
  5. Security audits or "work through it without me" tasks: xhigh or max, with the warning that max overthinks.
  6. Latency-critical sessions with spare cash: `/fast` on Opus 5.5 or Fable 5.2, billed to credits only.
  7. Near the weekly cap: drop model tier and effort, `/clear`, pin subagents to Haiku, and avoid ultracode, agent teams and Research.

### Gaps
- No current (post-Opus 5.5 / Fable 5.2) official Anthropic guide written specifically for subscription users ranks models by limit consumption. The most recent model-choice blog I could read dates from July 2026 and predates Opus 5.5 and Fable 5.2.
- The "Spending your effort" blog (claude.dev) and the Opus 5.5 prompting guide's "Calibrate effort" section were not read. claude.dev was unreachable. The prompting guide (platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) was not fetched within the tool budget.
