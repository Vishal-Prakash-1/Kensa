# Kensa product research

Date: 2026-12-23. Revised: 2026-12-29.

**Revision of 29 December 2026.** Every link in §5 was re-opened and given a verdict (§5.9); four claims were softened.
Added: competitor profiles, including entrants this report had missed (§3.7); a coverage check of the proposed wedge
(§3.8); a bottom-up market model, demand signals, comparables and an interview guide (§4.5 to §4.10); separate Porter
ratings for a general harness and a focused evidence layer (§5.8); a deployment comparison (§7.7); and Experiment 8
(§9.2). The recommendation stands,
on a narrower basis: run integrity on its own is no longer a gap (§3.8, §8.2).

## 1. Executive summary

**Recommendation: do not build Kensa as another general evaluation harness. Fund a short, gated test of a narrower product: a neutral reliability and evidence layer that reads results from existing harnesses and says whether an agent is dependable enough to ship.** Meta-agent evaluation, meaning scoring agents that build other agents, should run alongside as an experiment. It should not carry the business case yet.

**What exists.** There is no shortage of solutions. Benchmarks now set tasks with 1 to 20 hour budgets. Open-source harnesses such as Harbor and Inspect AI already provide isolated trials, repeats and outcome grading. Commercial platforms and the three large clouds sell or bundle tracing, judges, simulated users and release checks. What stays hard is trust in the numbers: broken graders, reward hacking, judge error, few repeats and high cost.

**How Kensa could become a product.** Three pieces of the specification look useful in combination:

- One release gate that joins repeat success (pass^k), uncertainty and judge-calibration status. No open-source tool in our review documents all three together.
- Evaluation of a built agent by running fixed tasks on it, with failures attributed to the builder or to the built agent.
- Combining results from several evaluation systems under one set of statistics.

"Not found in the docs we read" is not proof that a feature is missing. A competent team could also script most of this on top of Harbor or Inspect.

**What the current design needs.** Its principles are sound, but it is not ready for multi-hour trials. It has no within-trial checkpointing, no cap on the tested agent's spending and no policy for hacked runs. Its default of three to five trials cannot support a claim that pass^k is at least 0.9. Kensa should use existing sandboxes and task formats and spend its effort on statistics, run integrity and judge validity.

**Where it could stand out.** The best first product combines a release decision with an integrity check. Judge calibration that expires when models change is a likely next feature. *Revised 29 December:* each piece now exists somewhere. Raindrop posts a pre-merge verdict, Foundry labels comparisons "Inconclusive", and HUD and Harbor detect reward hacking. Only the combination is uncovered: a decision across harnesses, bound to a declared policy, recorded in a form a reviewer can check (§3.8). No evidence format is adopted yet. Four IETF drafts from 2026 propose one, and Kensa should implement them rather than invent its own.

**What the Porter analysis says.** Rivalry, buyer power and substitutes are high. Entry is easy for basic tools and moderately hard for trusted long-horizon evaluation. Supplier power is moderate. The general category is unattractive for a new small vendor. A narrow position is moderately attractive if Kensa complements the popular harnesses and earns trust that larger bundles do not. *Revised 29 December:* the narrow position is moderate but under pressure. In 2026, Judgment Labs, Raindrop and Vals AI raised over $100M between them for agent evaluation. Harbor has moved into cheating detection (§5.8, §5.9).

**What the market looks like.** Our bottom-up base case puts 2026 spending on agent release evidence at about $256M gross, or about $190M after spend locked into cloud bundles; the range is $34M to $1.2B (§4.6). To grow beyond a niche tool, Kensa must become the release-evidence record that buyers, auditors and insurers accept (§4.8).

**Main reasons not to proceed:**

1. **The core features are free elsewhere.** Harbor documents isolated trials, pass@k, simulated users and an MCP server. Its hosted service [starts at $0 and charges $200 a month for teams](https://hub.harborframework.com/pricing).
2. **Clouds price evaluation near cost.** AWS's example scores 15,000 conversations with one built-in evaluator for [$45.75 a month](https://aws.amazon.com/bedrock/agentcore/pricing/).
3. **The meta-agent wedge has no confirmed buyer.** We found no builder platform purchasing third-party evaluation. Several have built their own.
4. **Kensa is a specification.** The repository holds documents and no code, so every capability in this report is planned.
5. **Independents have mostly been absorbed.** Acquisitions show strategic value, but we found no audited revenue for a stand-alone evaluation vendor.

The first decision point should come before a large build: at least three teams should agree to use the evidence layer on a real release, and at least two should pay. Section 9 sets the kill criteria.

## 2. Scope, method and evidence quality

This report covers tools that test whether an agent completes long, multi-step work. It draws on five sets of research notes, the Kensa specification, and direct checks of the claims that matter most. Prices and leaderboards were read on 23 December 2026. Repository facts were read on 23 to 24 December (UTC). The revision added on 29 December re-opened every source in §5, profiled competitors and re-checked each coverage cell that supports a gap. Third-party figures from aggregators and review sites are named as such.

- **Facts** carry a link. **Vendor claims** are named as such. **Inference** marks our own judgement, including all force ratings.
- We read documentation and source. We ran no competing product, so quality and setup effort are untested.
- Many long-horizon papers are preprints. Market-size reports disclose little method. Practitioner evidence is thin.
- Several top benchmark results concern Claude models, and this report was drafted with a Claude model. We prefer independent sources and flag developer-reported figures.
- No customer interviews were done. Statements about willingness to pay are hypotheses.

## 3. Landscape: what already exists

### 3.1 Benchmarks have moved to longer tasks and constant repair

"Long-horizon" has two meanings that are easy to confuse. METR's time horizon measures how long a task takes a *human*, at a given agent success rate. It [does not measure agent run time](https://github.com/METR/eval-analysis-public). Other benchmarks set the agent's own time budget.

METR's November 2026 update estimates a 50% horizon of 40 hours for GPT-6 Astra, with a 95% interval of [13 to 2,645 hours](https://metr.org/blog/2026-11-20-q4-2026-capability-update/). That interval matters more than the headline. At this length, human baselines are scarce and tasks are few.

| Benchmark | What it tests | Recent result | How to read it |
|---|---|---|---|
| Terminal-Bench 4.1 | 66 terminal tasks, 8-hour limit | [GPT-6.3 Astra 71.7%, Claude Opus 5.6 67.2%](https://www.vals.ai/benchmarks/terminal-bench-4-1) | Independent run on one common harness |
| FrontierSWE v2 | 34 software tasks, [up to 20 hours](https://epoch.ai/benchmarks/frontierswe) | [Claude Fable 5.2 69.9% ±8.6; GPT-6 Astra 65.5% ±8.9](https://www.frontierswe.com/) | Maintainer's figures; the ranges overlap |
| SWE-Marathon | 20 tasks, 2 to 10 hour limit | [No configuration above 30%](https://arxiv.org/abs/2606.07682) | June 2026; newer models not covered |
| OSWorld 2.0 | 108 computer-use workflows | [20.6% strict, 54.8% partial](https://arxiv.org/abs/2606.29537) at launch | Same agent; the scoring rule changes the story |
| τ³-Banking (tau-bench family) | Policy-bound customer service | [Best single-try score 55.2%](https://taubench.com/) | Versions are not interchangeable |
| Remote Labor Index | 240 freelance projects | [Best 52.9%](https://labs.scale.com/leaderboard/rli) | Maintainer's figure; no interval stated and no replication found |

Older tests lose value quickly. OpenAI [stopped reporting SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) after finding material flaws in 59.4% of 138 audited hard problems. Vending-Bench 2 was [retired after models exploited its demand model](https://andonlabs.com/evals/vending-bench-2). Inference: versioning, repair and re-grading are normal work for an evaluation product.

### 3.2 Methods: repeat, grade the outcome, audit the grader

**Repeats expose unreliability.** pass@k is the chance that at least one of k tries succeeds. pass^k is the chance that all k succeed. On 507 business workflows, Claude Opus 5 fell from [66.5% on one try to 47.5% on pass^20](https://arxiv.org/abs/2608.19741). Kimi K3 fell from 57.4% to 17.6%. Agents that look close on one try can differ widely in use.

**Outcome checks are safer than opinions.** In one study of 2,160 tau²-bench episodes, a model judge repeated its verdict 98.1% of the time but agreed with state-based scoring on [only 56.2%](https://arxiv.org/abs/2611.14581). A stable judge can be consistently wrong. There is counter-evidence: judges do better on narrow, structured rubrics, and on hard tool-calling queries judges of all sizes converged to [77% to 82% alignment](https://aclanthology.org/2026.emnlp-main.659.pdf).

**Partial credit needs care.** Rewarding any milestone ever reached [inflated scores by 0.252 on average](https://arxiv.org/abs/2609.29578) in an 18-task study and missed all 14 rollbacks. Strict completion should be the headline, with final-state checkpoints as a diagnostic.

**Graders and infrastructure are part of the experiment.** One audit found [219 flaws in 10 agent benchmarks](https://arxiv.org/abs/2605.12673) and reached near-perfect scores on most without solving a task. This shows exposure and does not prove that published entries cheated. Resource limits alone moved Terminal-Bench 2.0 by [6 points](https://www.anthropic.com/engineering/infrastructure-noise), according to Anthropic.

### 3.3 Evaluation of agents that build agents is new, but not empty

Kensa cannot claim to have invented this category. At least three research efforts score a builder through the agent it produces:

- **τ^τ-bench (Sierra and Princeton):** 53 tasks with an eight-hour build limit. The best configuration passed [23.9% of evaluation simulations against 82.2% for an expert-written reference](https://arxiv.org/abs/2609.04611). Each task was built once.
- **Meta-Agent Challenge:** agents are written within 12 to 24 hours and scored on hidden tests in five domains. Results [vary widely between runs](https://arxiv.org/html/2606.04455).
- **HER-Bench:** builders write and refine a research-agent harness, scored on [164 tasks from 37 papers](https://arxiv.org/abs/2612.09903).

These validate the measurement problem. They do not validate a budget. None was seen to measure build variance and deployment variance together with enough repeats, which leaves a methodological gap for Kensa's nested design.

### 3.4 Commercial platforms are broad, funded and cheap to start

LangSmith, Braintrust, Arize, Langfuse, Datadog, Splunk (Galileo), Weave and others cover tracing, datasets, judges and experiment comparison. Several connect to Harbor for sandboxed tasks, including [LangSmith](https://docs.langchain.com/langsmith/harbor-integrations) and [Braintrust](https://www.braintrust.dev/blog/harbor-agent-evals).

It would be false to say that nobody does statistics. Microsoft Foundry compares runs with [t-tests, p-values and an "Inconclusive" label](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results). AWS reports [p-values and confidence intervals for live A/B tests](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/ab-testing.html). Confident AI says significance is [built into every comparison](https://www.confident-ai.com/docs/changelog/2026/7/3.md). Weaker spots exist: Langfuse's data model [assumes experiments contain no repetitions](https://github.com/langfuse/langfuse-docs/blob/HEAD/content/docs/evaluation/experiments/data-model.mdx).

**Published prices, read 23 December 2026**

| Vendor | Free tier | Published paid entry | Main usage charge |
|---|---|---|---|
| [LangSmith](https://www.langchain.com/pricing) | 1 seat, 5k base traces/month | $39 per seat/month | Usage units at $1 |
| [Braintrust](https://www.braintrust.dev/pricing) | 1 GB, 10k scores/month | $249/month | $3/GB; $1.50 per 1,000 scores (Pro) |
| [Arize AX](https://arize.com/pricing/) | 25k spans, 1 GB | $50/month | Overage not listed |
| [Langfuse](https://langfuse.com/pricing) | 50k units/month; free self-hosting | $29, $199 and $2,499/month | $8 per 100k units, falling to $6 |
| [Datadog](https://www.datadoghq.com/pricing/?product=llm-observability) | 40k LLM spans/month | $160/month, billed annually, for 100k LLM spans | $3.50 per 10k spans (annual) |
| [Confident AI](https://www.confident-ai.com/pricing) | 2 seats, 5 test runs/week | $200 and $2,000/month | From $1/GB; $1 per 1,000 evaluations |
| [Comet Opik](https://www.comet.com/site/pricing/) | 25k spans/month; free self-hosting | $19/month | $5 per 100k spans |
| [Harbor Hub](https://hub.harborframework.com/pricing) | $0 plus usage; $50 credits/month | $200/month plus usage | Sandbox time; 8% on Harbor-billed inference |
| [AWS AgentCore Evaluations](https://aws.amazon.com/bedrock/agentcore/pricing/) | None stated for evaluation runs | Usage only | $0.50 per 1,000 tasks; built-in judge tokens $0.20/$1.00 per million in/out |
| [Coval (voice)](https://www.coval.ai/pricing) | Not checked | $100/month | $0.25 per simulated minute |
| [LangSmith agent runs](https://docs.langchain.com/langsmith/pricing-faq) (29 Dec) | — | — | $0.005 per agent run; AWS Marketplace listing has a [$150,000 annual minimum](https://aws.amazon.com/marketplace/pp/prodview-vmzygmggk4gms) |
| [HUD](https://docs.hud.ai/platform/introduction) (29 Dec) | Not stated | Credits | Fixed credit price per QA analysis |
| AIUC-1 certification (29 Dec) | — | Not published | 4 to 8 weeks per certification (third-party, [Wipfli](https://www.wipfli.com/insights/articles/getting-to-know-aiuc-1-certification)) |

Units differ, so the table cannot rank vendors by total cost. Prices are also moving down: on 1 December AWS cut built-in evaluator prices [10x and custom evaluator prices 3x](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/).

### 3.5 Open-source harnesses cover most of Kensa's planned base

The table compares the closest projects. "NF" means not found in the documentation or source we searched. "Partial" means a recipe, a plugin or limited scope. **The Kensa column shows the specification, not working software.**

| Capability | Harbor | Inspect AI | promptfoo | MLflow | Google ADK | NeMo Gym | Kensa (planned) |
|---|---|---|---|---|---|---|---|
| Isolated environment per trial | [Yes](https://github.com/Arize-ai/phoenix/blob/HEAD/docs/phoenix/evaluation/integrations/harbor-ci.mdx) | [Yes](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/sandboxing.qmd) | [Partial](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/guides/evaluate-coding-agents.md) | NF | Not checked | [Yes](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/README.md) | P0; fresh environment, container not specified |
| pass@k | [Yes](https://github.com/harbor-framework/harbor/blob/HEAD/src/harbor/utils/pass_at_k.py) | [Yes](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/src/inspect_ai/scorer/_reducer/reducer.py) | NF | NF | [Yes](https://github.com/google/adk-python/blob/HEAD/docs/guides/evaluation/eval_config/index.md) | Yes | P0 |
| pass^k | [One adapter](https://github.com/harbor-framework/harbor/blob/HEAD/adapters/tau3-bench/metric.py) | Derivable | NF | [Recipe](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/running-evaluation/eval-examples.mdx) | [Yes](https://github.com/google/adk-python/blob/HEAD/docs/guides/evaluation/eval_config/index.md) | One benchmark | P0 |
| Intervals or tests | NF in core | [Yes, clustered](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/metrics.qmd) | [Yes](https://github.com/promptfoo/promptfoo/blob/HEAD/src/util/eval/summary.ts) | [Yes](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/comparing-evaluation-runs.mdx) | NF | [Yes, with power planning](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/fern/versions/latest/pages/evaluation/plan-repeats.mdx) | P0 |
| Judge calibration | NF | [Partial](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/metrics.qmd) | [Workflow](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/guides/llm-as-a-judge.md) | [Yes](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/scorers/llm-judge/alignment.mdx) | Not checked | Partial | P1, tied to gate rights |
| Simulated users | [Yes](https://github.com/harbor-framework/harbor/blob/HEAD/rfcs/0002-simulated-users.md) | Partial | [Yes](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/providers/index.md) | [Experimental](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/running-evaluation/conversation-simulation.mdx) | Yes | Yes | P1 |
| MCP control of runs | [Yes](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/harbor-serve/api-server.mdx) | NF as a server | [Yes](https://github.com/promptfoo/promptfoo/blob/HEAD/src/commands/mcp/server.ts) | Traces only | Not checked | NF | P1 |
| Results from other systems | NF | Export only | [Partial](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/usage/command-line.md) | Partial | Not checked | Runs others' tasks | P1 |
| Scores the agent a builder produced | NF | NF | NF | NF | Not checked | NF | Minimal P0; full P1 |

"Local, multi-trial, MCP-enabled harness" already describes several projects. Depending on any one project is risky: the [NeMo Evaluator repository](https://github.com/NVIDIA-NeMo/Evaluator/blob/HEAD/README.md) is due to be archived on 30 December 2026, and Princeton's [HAL harness](https://github.com/princeton-pli/hal-harness/blob/HEAD/README.md) is already archived.

### 3.6 The unsolved problems are about evidence

- **Cost limits repeats.** FrontierSWE v2 reports [$1,029.65 per trial for GPT-6 Astra](https://www.frontierswe.com/). Five trials on 34 tasks would cost about $175,000 by our arithmetic. The same sweep is about $29,000 for Fable 5.2.
- **No shared rule for hacked runs.** METR's estimate for GPT-5.6 Sol was [about 11 hours if cheating counted as failure, 71 if those runs were dropped, and over 270 if counted as success](https://metr.org/blog/2026-06-26-gpt-5-6-sol/).
- **Two-level variance is poorly measured.** A builder may build a good agent once and a bad one next time.
- **Results do not travel.** [Every Eval Ever](https://github.com/evaleval/every_eval_ever/blob/HEAD/README.md) is a promising results schema, but it is pre-1.0 with a breaking change planned. OpenTelemetry's generative-AI conventions had a [first standalone release (v0.1.0) in November](https://github.com/open-telemetry/semantic-conventions-genai/releases), and the evaluation page is still marked ["Development"](https://github.com/open-telemetry/semantic-conventions-genai/blob/HEAD/docs/gen-ai/evaluation.md).

### 3.7 Competitor profiles (added 29 December)

Sources were read on 29 December 2026. Where public evidence of user pain is thin, the profile says so. A vendor documenting its own limit is evidence of the limit, not of how much users mind it.

**Five changes to the picture.**

1. **Integrity checking is less open than §8.2 assumed.** Harbor hosts [RewardHackBench](https://hub.harborframework.com/datasets/harbor/rewardhackbench/latest), 1,000 trials for detecting cheating on Terminal-Bench 2 runs. HUD sells QA agents that [flag reward hacking and grader mistakes](https://docs.hud.ai/platform/introduction).
2. **Well-funded entrants target agent evaluation directly.**
   - Judgment Labs raised [$32M](https://www.judgmentlabs.ai/blogs/announcing-32m-led-by-lightspeed) for evaluating "deep agents".
   - Raindrop reached [$50M in total funding](https://thenextweb.com/news/raindrop-series-a-50m-crv-agent-failures-simulations) and launched pre-release Simulations.
   - Vals AI raised [$40M at a reported $400M](https://techcrunch.com/2026/09/19/vals-backed-by-andreessen-horowitz-is-looking-to-become-the-gold-standard-for-ai-benchmarking/) for independent benchmarks.
3. **Statistics are spreading.** Langfuse added a judge-calibration skill that reports [accuracy, F1, precision and recall](https://langfuse.com/blog/2026-05-31-langfuse-may-update). Showing an interval is no longer a differentiator. What the interval is computed over, and whether it decides anything, still is.
4. **Consolidation is nearly complete.** Galileo [closed into Cisco on 22 May 2026](https://www.cisco.com/site/us/en/about/corporate-development/acquisitions/galileo/index.html) and is now Splunk Agent Observability. Braintrust is the largest remaining independent, at an [$800M post-money valuation](https://siliconangle.com/2026/02/17/braintrust-breaks-80m-series-b-funding-round-become-observability-layer-ai/).
5. **Harbor is the default task substrate, and its owner is not named.** It has [8.5k stars, an Apache-2.0 licence and nine named sandbox providers](https://github.com/harbor-framework/harbor). The README names only "the creators of Terminal-Bench". The [website](https://harborframework.com) links to `laude-institute/harbor`, while the repository lives at `harbor-framework/harbor`.

**Tier 1.**

| Product | Owner and funding | Strengths | Pain points and limits | Relation to Kensa |
|---|---|---|---|---|
| **Harbor** | Owner not stated; Apache-2.0; Hub (alpha) [$0 or $200/month plus usage, inference at cost plus 8%](https://hub.harborframework.com/pricing) | De facto task format; nine sandbox providers; cheap hosting; cheating detection | No intervals in core; pass^k in one adapter (§3.5); unclear governance; ATIF v2 becomes default on 1 April 2027; 781 open pull requests on 29 Dec. No user complaints found on verifiers or resume | Complementor and largest feature threat |
| **Inspect AI** | UK AI Security Institute; MIT | Within-trial checkpoints, with [selectable snapshot strategies since 0.3.292 (23 Nov 2026)](https://inspect.aisi.org.uk/CHANGELOG.html); clustered errors; [per-sample token, cost and working-time limits](https://inspect.aisi.org.uk/setting-limits.html) | Checkpoints do not restore processes or side effects; no MCP server; no release-gate workflow found. Little complaint evidence | Complementor; second importer |
| **Braintrust** | $80M Series B, Iconiq, $800M post | Developer experience; Loop agent; Patterns and Debugger (preview); Harbor integration | Price step to $249/month and billing on data volume (third-party reviews: [autogpt.net](https://autogpt.net/ai-tool/braintrust-review/), [aitrendtool](https://aitrendtool.com/tools/braintrust)); 14-day free retention; [key-rotation incident](https://techcrunch.com/2026/05/06/ai-evaluation-startup-braintrust-confirms-breach-tells-every-customer-to-rotate-sensitive-keys/); preview features unpriced | Rival; import source |
| **LangSmith** | LangChain, $3B valuation | Ecosystem reach; [trajectory evaluation](https://www.langchain.com/resources/agent-evals); Engine proposes fixes; Expedia reference | Own guidance names judge "bias and variance until calibrated"; dataset effort; [trace quota broke one project's evals](https://github.com/konica/agent-tutor/issues/347) (one anecdote); [unit pricing renamed and repriced](https://docs.langchain.com/langsmith/changelog.md) | Rival for LangChain users |
| **Langfuse** | ClickHouse | Free self-hosting; judge calibration against human labels; CI experiments | No repetitions in the data model (§3.4); its handbook says ClickHouse joins ["rarely optimize the queries to their full potential"](https://langfuse.com/handbook/product-engineering/infrastructure/clickhouse.md) | Rival on calibration; import source |
| **Arize** | Dynatrace, closed Oct 2026; [AX standalone, Phoenix open source](https://dynatrace.com/news/blog/dynatrace-completes-acquisition-of-arize) | Enterprise distribution; OpenInference | Integration "over time" with no dated roadmap ([TechTarget](https://www.techtarget.com/it-strategy/news/366648773/Dynatrace-acquires-Arize-for-AI-agent-development)) | Rival in enterprises |
| **AWS AgentCore Evaluations** | GA 31 Mar 2026, nine regions | Near-cost price; native to many agents; CI regression testing | [1,000 evaluation configurations per region by default](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html); AWS-bound; [no Gartner reviews yet](https://www.gartner.com/reviews/product/amazon-bedrock-agentcore-evaluations) | Substitute |
| **Microsoft Foundry** | Microsoft | [t-test comparisons; "Inconclusive" when too few examples or p ≥ 0.05; baseline runs](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results); PyRIT red teaming | Comparison view is not saved; pairing method not stated; Azure-bound | Substitute; closest to a statistical gate |
| **HUD** | Funding not found | QA agents cite trace steps; isolated grader | Aimed at training-data teams; no complaint evidence | Closest rival on integrity |
| **Promptfoo** | OpenAI (announced; no closing notice found) | [350k developers have used it, 130k monthly](https://www.promptfoo.dev/blog/promptfoo-joining-openai/); red teaming | No pass@k found; owned by a model vendor | Free substitute; weak neutrality |
| **Judgment Labs** (new) | $32M seed and Series A (Lightspeed, Greenoaks), May 2026; about $175M valuation per [one anonymous source](https://feature.theinformation.com/newsletters/ai-agenda/lightspeed-backed-agent-evaluation-startups-back-back-rounds) | Long traces, tool use and memory for deep agents ([JustAI](https://justainews.com/ai-compliance/ai-development/judgment-labs-raises-32m-to-build-the-improvement-layer-for-ai-agents/)); judge alignment; forward-deployed engineers | None public; services-heavy model (*inference*) | Direct rival for long-horizon teams |
| **Raindrop** (new) | CRV-led Series A, $50M in total, Sep 2026 | Production anomaly detection; **Simulations** replays production traces per pull request and [posts a verdict before merge](https://thenewstack.io/raindrop-simulations-ai-agents/); customers Vercel, Framer, Clay | Pass/fail criteria not published; single platform | **Closest rival on the release decision** |

**Tier 2.**

| Product | Note | Relation |
|---|---|---|
| Google Gemini Enterprise Agent Platform | [Evaluation GA 31 Jul 2026](https://developers.googleblog.com/en/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga/): case generation, user and environment simulators, failure clustering, per-case rubrics | Substitute |
| Splunk Agent Observability (Galileo) | [Evaluate, observe and guardrail agents](https://www.splunk.com/en_us/about-splunk/acquisitions/galileo.html) inside Splunk | Rival in enterprises |
| Patronus AI | [$50M Series B led by Greenfield Partners](https://patronus.ai/blog/announcing-our-50m-series-b), Jun 2026; Percival trace debugger; generated environments | Rival |
| Coval | [$28M Series A led by Norwest](https://thenextweb.com/news/coval-28m-series-a-voice-ai-testing); voice and chat simulation; ranked behind Evalion on simulation quality [in one study](https://arxiv.org/pdf/2511.04133v2) | Owns voice; avoid |
| Vals AI | Private benchmarks; Vals Index 2.0; Vals Smith; revenue up 8x on 2025 (vendor claim) | Closest on "independent evidence" |
| AIUC | AIUC-1 certified vendors reported to include ElevenLabs, Intercom Fin, UiPath, Cursor, Harvey and Sierra ([Zeltser](https://zeltser.com/aiuc-1-cert)); a joint engagement with the AICPA pairing SOC 2 with AIUC-1 is due in early 2027 ([Wipfli](https://www.wipfli.com/insights/articles/getting-to-know-aiuc-1-certification)); criticised for writing the standard, accrediting auditors and selling insurance | **Partner or channel** |
| Confident AI (DeepEval) | YC; $2.2M seed (2025, [CB Insights](https://cbinsights.com/company/confident-ai)) | Rival |
| Maxim AI, Scorecard, Laminar | [Maxim](https://www.getmaxim.ai/product/agent-simulation-evaluation) $3M seed in 2024, a $16M Series A unconfirmed; [Scorecard](https://ai.engineer/orgs/scorecard) $3.75M seed; Laminar $3M seed (aggregator) | Rivals |
| Galtea, Asymptote Labs, Nebuly, Tuner, Bay | Listed only by [aggregators](https://aifunding.me/ai-agent-funding) | Watch list |
| MLflow, NeMo Gym, Datadog, W&B Weave, Comet Opik | As in §3.4 and §3.5 | Unchanged |

**Pain points Kensa could address, ranked** by how many independent sources raise the theme and how directly it bears on a release decision:

1. **Single runs mislead; repeats are not first-class.** Variance persists at temperature 0, with gaps of [up to 24.9 points between best and worst runs](https://arxiv.org/html/2602.07150v2). Langfuse's data model assumes no repetitions.
2. **Judges are not trusted.** In one study, a [six-judge ensemble matched the best single judge to within 0.4 points](https://aclanthology.org/2026.emnlp-main.659.pdf) because the judges' errors were correlated.
3. **Grader and run integrity.** Agents game verifiers by [deleting failing tests or monkey-patching](https://arxiv.org/html/2606.08960).
4. **Cost at volume.** Billing on data volume draws complaints; one long trial can exceed $1,000 (§3.6).
5. **Lock-in and neutrality after acquisitions.**
6. **Effort to build datasets and rubrics.**
7. **Security of model keys.**

### 3.8 Coverage of the wedge (added 29 December)

Cells: **Y** documented · **P** partial · **N** documented absence · **NF** not found in what we read · **—** not checked.

| Capability | Harbor | Inspect | Langfuse | AWS | Foundry | MLflow | HUD | Raindrop | Judgment | Kensa (planned) |
|---|---|---|---|---|---|---|---|---|---|---|
| Task-clustered intervals | NF | **Y** | NF | NF | NF | NF | NF | NF | NF | Add (§6.3) |
| Significance test between versions | NF | P | NF | Y (live A/B) | **Y** | Y | NF | P | — | P1 |
| Release verdict on a change | NF | NF | P | P | P | P | NF | **Y** | NF | Wedge |
| "Not enough evidence" as an outcome | NF | NF | NF | NF | **Y** | NF | NF | NF | NF | Wedge |
| Judge calibration against human labels | NF | P | **Y** | NF | NF | **Y** | NF | NF | **Y** | P1 |
| Calibration that expires on a model change | NF | NF | NF | NF | NF | NF | NF | NF | NF | Add |
| Reward-hack or grader-flaw detection | **Y** | P | NF | NF | NF | NF | **Y** | P | — | Use detectors |
| Hack-scoring policy declared before the run | NF | NF | NF | NF | NF | NF | NF | NF | NF | Add (§6.5) |
| Import from other harnesses | N | P | P | P | NF | P | NF | NF | NF | Stage 1 |
| Builder versus built agent | NF | NF | NF | NF | NF | NF | NF | NF | NF | Experiment |
| Agent cost caps | NF | **Y** | — | — | — | — | — | — | — | Import Inspect's; add |
| Portable, signed evidence record | NF | P | NF | NF | NF | NF | P | NF | NF | Wedge |

Sources: the profiles in §3.7. Small open-source tools also gate CI on the [lower bound of a pass-rate interval](https://pypi.org/project/cigate/), and NeMo Evaluator has a [quality-gate tutorial](https://docs.nvidia.com/nemo/evaluator/tutorials/quality-gate.md). A basic statistical gate is now a commodity.

**Workflow coverage.**

| Design tests | Run trials | Grade | Calibrate judges | Check integrity | Decide | Document | Re-certify |
|---|---|---|---|---|---|---|---|
| Crowded | Commodity | Crowded | Covered by four or more | Emerging (HUD, Harbor) | Thin (Raindrop, Foundry, small OSS) | **Open** | AIUC-1 |

The value is commoditising on the left and forming on the right. *Inference:* the defensible ground is **decide → document → assure**, where neutrality matters and no one owns the format.

**The evidence-format race.** No format is adopted. Four individual IETF Internet-Drafts from 2026 propose parts of one:

- [signed evaluation receipts](https://datatracker.ietf.org/doc/html/draft-gruszka-signed-evaluation-receipts-04), which notes that a signature shows who signed, not that the result is true;
- [agent qualification statements](https://datatracker.ietf.org/doc/draft-schrock-agent-qualification-statements/), which bind evidence to a relying party's policy;
- [evaluation claim preservation](https://www.ietf.org/ietf-ftp/internet-drafts/draft-abak-ai-evaluation-claim-preservation-01.html), which warns that converting a record "can retain a score while losing whether the measurement ran";
- [agent execution evidence](https://www.ietf.org/archive/id/draft-thaha-scitt-agent-execution-evidence-01.html), a SCITT profile.

Every Eval Ever is still before 1.0 (§3.6). *Inference:* the qualification statement is Kensa's release decision expressed as a standard. Kensa should be a reference implementation of these drafts and contribute to them.

**Gaps ranked by durability.**

1. A release decision across harnesses, bound to a declared policy, with a portable record. **Medium-high** durability if reviewers accept the format first.
2. A scoring policy for integrity inside the decision. **Medium.**
3. Judge calibration with gate rights that expire. **Low to medium** on its own.
4. Builder versus built-agent reliability. **Medium**, but no buyer has been found.
5. Stopping rules. **Low.**
6. Task-clustered pass^k uncertainty. **Low:** it is a feature.

**Segments.** Agent vendors (S1) and enterprise teams (S2) are only partly served: nothing turns their results into a decision they can show to someone else. Assurers (§4.3) have no neutral evidence tool designed for reviewers.

## 4. Market and demand

### 4.1 Size estimates are weak

No estimate specific to long-horizon agent evaluation was found. Syndicated estimates for nearby categories disagree by more than six times:

| Publisher | Scope | 2026 | Forecast |
|---|---|---|---|
| [Knowledge Sourcing Intelligence](https://www.knowledge-sourcing.com/report/ai-agent-evaluation-market) | Agent evaluation | $150M | $990M in 2031 |
| [Fact.MR](https://www.factmr.com/report/ai-agent-evaluation-and-simulation-platforms-market) | Evaluation, simulation, red-teaming and observability software | $980M | $11.04B in 2036 |
| [Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/ai-agent-testing-and-validation-market) | Testing and validation, including services | $1.01B | $2.58B in 2031 |

The scopes differ, the methods are largely undisclosed, and one publisher says some segment tables are illustrative. They should not support a revenue plan.

Transactions are better evidence of strategic value. Dynatrace agreed to acquire Arize for [$915 million, about $815 million in cash plus replacement equity awards](https://www.dynatrace.com/news/press-release/dynatrace-to-acquire-arize/), and announced [completion on 1 October](https://www.dynatrace.com/news/blog/dynatrace-completes-acquisition-of-arize/). LangChain announced a [$300 million round at a $3 billion valuation](https://www.langchain.com/blog/series-c) on 13 November. Neither disclosed evaluation revenue in the pages we read.

**A bottom-up check is more useful than a market forecast.** At a hypothetical average of $6,000 a year, 100 customers bring in $0.6 million. At $30,000, the same number brings in $3 million. Inference: self-serve pricing alone supports a small business unless adoption is very broad, so evidence for higher-value contracts must come early. The full bottom-up model is in §4.6.

### 4.2 Teams run evaluations but do not trust them much

LangChain's survey of 1,106 respondents, fielded in November and December 2026, found that [87% of teams run evaluations, but only 12% are very confident they would quickly detect a quality regression in production](https://www.langchain.com/state-of-agent-engineering). A smaller survey of 228 testing-community members found that [37% of agent builders had no systematic evaluation, 15% gate continuous integration on it, and only 4% said evaluation and observability tooling takes most of their AI testing budget](https://www.testmuai.com/research/state-of-ai-in-quality-engineering/).

Both surveys come from vendors, and their samples are not comparable. Together they suggest a confidence and workflow problem. They do not show that buyers want to pay a new vendor to fix it. Practitioner complaints cover [setup effort, price at volume and tools that product teams cannot use](https://news.ycombinator.com/item?id=44194187), but this evidence is anecdotal.

### 4.3 Likely buyers

| Segment | Need | Evidence for buying | View |
|---|---|---|---|
| Small and mid-size agent vendors | Ship changes and answer customer reviews | Several hold [third-party certification](https://siliconangle.com/2026/09/15/ai-agent-certification-startup-aiuc-raises-40m-to-begin-auditing-frontier-models/) | Best first test |
| Regulated enterprise teams | Documented testing, data control | Supervisory pull; long sales cycles likely | Later, unless a design partner appears |
| Agent-builder platforms | Check generated agents | [Microsoft](https://techcommunity.microsoft.com/blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392), [Sierra](https://sierra.ai/blog/simulations-the-secret-behind-every-great-agent), [Replit](https://frontier.replit.com/evaluating-and-improving-agent-at-scale/) and [ServiceNow](https://www.servicenow.com/docs/r/SRy58xeijUUqttfwLgfrHQ/PeDgPNRSbQ2ZGIIOAdiblw) offer or built their own | Real need, unproven purchase |
| AI labs | Environments and hard tasks | Interview-based prices of [$200 to $2,000 per task](https://epoch.ai/gradient-updates/state-of-rl-envs) | Different business; not first |
| Assurers (added 29 Dec) | Repeatable evidence to certify against | AIUC-1 certifications; SOC 2 pairing due in early 2027 (§3.7) | **Channel**, not customer |

### 4.4 Regulation helps later and unevenly

The EU has moved its high-risk obligations. They now apply from [2 December 2027 for Annex III systems and 2 August 2028 for Annex I systems](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng). That removes a 2026 deadline from any sales argument.

Nearer signals are softer. FINRA's 2027 oversight report describes testing against known answers and documenting results and reasons to proceed, but it [does not create new AI-specific rules](https://www.debevoise.com/insights/publications/2026/12/finras-2027-ai-guidance-key-takeaways-on-ai-test). US bank model-risk guidance [excludes generative and agentic AI](https://occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) for now. NIST's [agent standards work](https://www.nist.gov/caisi/ai-agent-standards-initiative) is voluntary. Private certification may matter sooner: AIUC tests about 5,000 risk and attack combinations and [recertifies quarterly](https://siliconangle.com/2026/09/15/ai-agent-certification-startup-aiuc-raises-40m-to-begin-auditing-frontier-models/). We found no evidence that auditors or insurers accept a third-party tool's evaluation report.

Public buyers are starting to ask. Texas DIR published [AI vendor questions in December 2026](https://dir.texas.gov/sites/default/files/2026-12/AI%20Vendor%20Questions.pdf). A third-party claim of an ["August 2, 2026 enforcement deadline"](https://dev.to/t49qnsx7qtkpanks/what-enterprise-ai-procurement-teams-are-actually-asking-for-in-2026-and-how-to-not-fail-the-rfp-2pd6) conflicts with the amended EU regulation above and is not used.

### 4.5 Demand signals (added 29 December)

| Signal | Evidence | Reading |
|---|---|---|
| Evaluation is common; trust is not | 87% run evals, up from 71%; 12% are very confident of catching a regression; 70% use model judges. Survey of 1,106, run 3 Nov to 7 Dec 2026 ([LangChain](https://www.langchain.com/state-of-agent-engineering)) | Strongest signal; vendor survey |
| Agents are in production | 71% of 513 US leaders report agents in production in 2026, up from 40% (vendor survey, [Zapier](https://zapier.com/blog/ai-agents-survey/)) | Loose definitions; the direction is clear |
| Agent projects are at risk | Gartner expects up to [40% of enterprise apps to have task-specific agents by end-2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025), and [over 40% of agentic projects to be cancelled by end-2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | Both point to the need for proof before go-live |
| New agent companies keep forming | 74 of 239 companies in YC's Fall 2026 batch pitch an agent (third-party count, [FourWeekMBA](https://fourweekmba.com/ai-nearly-1-in-3-new-yc-startups-pitch-an-ai-agent-up-from-17/)); 145 agent rounds worth $9.6B from 1 Jul to 3 Dec 2026 (one tracker, [aifunding.me](https://aifunding.me/ai-agent-funding)) | S1 is growing fast |
| Evaluation is becoming a job | AI-evaluation postings grew about 24x in a year from a small base (one tracker, [FourWeekMBA](https://fourweekmba.com/new-ai-jobs/)); Scale AI and OpenAI advertise evals roles ([Accel jobs](https://jobs.accel.com/companies/scale-ai/jobs/72061344-evals-engineer-applied-ai)) | Budget follows headcount |
| Buyers ask for evidence | Texas DIR questions (§4.4); procurement "needs ongoing testing, decision logging, and evidence of mitigation" ([SC World](https://www.scworld.com/perspective/why-traditional-procurement-breaks-down-for-ai-risk-and-governance)) | Pull exists; no standard format |

**What the data cannot show.** Every survey above is from a vendor. None asks whether teams would pay a separate vendor for release evidence. The funding trackers disagree by up to 3x.

### 4.6 Bottom-up sizing model (added 29 December)

Every input is an *assumption* unless it is linked.

| Input | Low | Base | High | Basis |
|---|---|---|---|---|
| S1 agent vendors with a product in market (global) | 1,000 | 2,500 | 6,000 | About 300 to 350 funded agent rounds a year over three cohorts, plus about 200 YC agent companies a year (§4.5), less failures |
| Share of S1 running repeatable suites | 30% | 45% | 60% | 87% run evals; 15% gate CI (§4.2) |
| S2: Forbes Global 2000 as a proxy | 2,000 | 2,000 | 2,000 | A fixed list |
| Share of S2 with production agents needing sign-off | 30% | 50% | 70% | 71% in production per one vendor survey (§4.5), discounted |
| Agent teams per S2 company | 2 | 4 | 8 | — |
| Mid-size enterprises (1,000 to 10,000 staff) with agent teams | 1,000 | 3,000 | 8,000 | — |
| S1 annual contract value | $4,000 | $10,000 | $25,000 | §7.3; Braintrust Pro is $2,988 a year |
| S2 annual contract value per agent team | $15,000 | $35,000 | $60,000 | §7.3; LangSmith's AWS listing has a $150,000 minimum for its whole platform |

```
S1 spend = vendors × share running suites × ACV
S2 spend = (G2000 × share × teams per company + mid-size companies) × ACV per team
TAM      = S1 spend + S2 spend
```

| Case | S1 spend | S2 spend | TAM 2026 |
|---|---|---|---|
| Low | 1,000 × 30% × $4k = $1.2M | (2,000 × 30% × 2 + 1,000) × $15k = $33M | **$34M** |
| Base | 2,500 × 45% × $10k = $11M | (2,000 × 50% × 4 + 3,000) × $35k = $245M | **$256M** |
| High | 6,000 × 60% × $25k = $90M | (2,000 × 70% × 8 + 8,000) × $60k = $1,152M | **$1,242M** |

The base case sits between the syndicated estimates in §4.1, which were not used as inputs. Removing the roughly 25% of S2 spend we judge locked into cloud bundles gives **about $190M**. **SAM**, meaning English-speaking markets, teams already using Harbor, Inspect or their own suites, and not tied to one cloud, is about 30% of base TAM: **$60M to $80M**. **SOM** over three years is 60 to 150 customers at $15,000 to $25,000, or **$1M to $4M ARR**. That is a seed-stage business on its own.

### 4.7 Comparables and multiples (added 29 December)

| Company | Event | Figure | Source quality |
|---|---|---|---|
| Arize | Acquired by Dynatrace | $915M; ARR about $25M, so about 37x | ARR from one aggregator ([PrimitivesAI](https://primitivesai.substack.com/p/the-ai-agent-infrastructure-stack)) |
| Braintrust | Series B, Feb 2026 | $800M post; revenue grew "more than 15 times" (vendor claim); ARR estimates range from $4M to $36M | Conflicting ([enterprisedna](https://enterprisedna.co/resources/ai-map/company/braintrust/)) |
| LangChain | Series C, Nov 2026 | $3B; earlier ARR $12M to $16M (third-party, [arr.club](https://www.arr.club/langchain)) | Mixed |
| Vals AI | Series A, Aug 2026 | $40M at $400M; revenue up 8x on 2025 (vendor claim) | Valuation reported widely |
| Judgment Labs | Seed and Series A, May 2026 | $32M; valuation about $175M | One anonymous source |

*Inference:* investors pay 30x to 100x revenue for evaluation and observability, which makes this a strategic-asset market. The most visible exit today is acquisition by an observability, security or cloud company.

### 4.8 What must be true for Kensa to lead a large category (added 29 December)

This is a forecast, not a finding.

| # | Condition | Leading indicator |
|---|---|---|
| 1 | Agents in production keep multiplying, several per company | Gartner's tracking of the share of apps with agents |
| 2 | Buyers, auditors or insurers require repeatable release evidence | AIUC-1 or SOC 2 referencing evidence formats; evidence clauses in RFPs |
| 3 | Kensa's record becomes the accepted format across harnesses | Two assurers or enterprise buyers accept it (Experiment 8) |
| 4 | Neutrality is valued after consolidation | Buyers cite independence as a reason to buy (Experiment 1) |
| 5 | Evidence data compounds: calibration sets, failure libraries, baselines | Counts per customer grow |

*Illustrative scenario:* 30,000 agent teams worldwide needing release evidence by 2030 at $60,000 a year makes a $1.8B category. A leader with 25% share at 8x to 10x revenue would be worth $3.6B to $4.5B. Every input is an assumption.

### 4.9 Domain inputs for the first market (added 29 December)

Scores run from 1 (weak) to 3 (strong). Lower competition scores higher.

| Domain | Pain and spend | Checkable by code | Competition | Fit with Harbor | Note |
|---|---|---|---|---|---|
| Coding and terminal agents | 3 | 3 | 1 | 3 | The largest category for technical teams ([Anthropic report](https://resources.anthropic.com/hubfs/The%202026%20State%20of%20AI%20Agents%20Report.pdf)); crowded |
| Customer-service chat agents that take actions | 3 | 2 | 2 | 2 | The most-adopted function, at 49% in one survey ([Atlan](https://atlan.com/know/ai-agent/how-enterprises-use-ai-agents.md)) |
| Finance and back-office workflows | 3 | 3 | 3 | 2 | Finance use rose from 24% to 41% (vendor survey, [CFO Dive](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/)) |
| Computer-use agents | 2 | 2 | 2 | 2 | 20.6% strict success on OSWorld 2.0 (§3.1) |
| Voice agents | 2 | 1 | 1 | 1 | Coval, Cekura, Evalion and Tuner; avoid |

### 4.10 Customer-discovery guide for Experiment 1 (added 29 December)

**Recruit** 20 engineering leads in S1 and 5 in S2. Find them through Harbor and Inspect contributors, YC agent companies, AIUC-1-certified vendors, and published case studies. Ask about past events, never about Kensa.

1. Tell me about the last time you changed the model or a prompt in production. What did you check first?
2. How many trials did you run per task, and who chose that number?
3. Has a release passed your tests and then failed in use? What did it cost?
4. Has a release been delayed because you could not tell whether a change helped?
5. Which graders do you trust least? Have you checked them against human labels?
6. Have you caught an agent gaming a test? How?
7. Has a customer, reviewer or auditor asked for reliability evidence? What did you send?
8. Which tools did you try for this, and why did you keep or drop each one?
9. Who would sign the purchase order, and from which budget?
10. If this problem vanished, what would you do with the time or money saved?

## 5. Detailed Porter analysis

### 5.1 Industry boundary

**Included:** software and closely related services used to define, run, grade, compare and document offline tests of agents, particularly long, stateful tasks. Customers are teams that build, buy or approve agents.

**Outside, but treated as substitutes or neighbours:** production monitoring, live A/B tests, human review, public benchmarks, reinforcement-learning environments sold to labs, and certification. Observability suites sit across the boundary because they bundle offline evaluation.

The ratings below are our judgement for a small new entrant. "High" means the force reduces likely profit.

### 5.2 Rivalry: high

**Drivers.** Many products share similar features, basic tiers are free, and large owners can use evaluation to sell something else.

**Evidence.** In 2026, [Langfuse joined ClickHouse](https://langfuse.com/blog/joining-clickhouse), [Galileo went to Cisco](https://blogs.cisco.com/news/cisco-announces-the-intent-to-acquire-galileo), [closing on 22 May](https://www.cisco.com/site/us/en/about/corporate-development/acquisitions/galileo/index.html) as Splunk Agent Observability, and Arize went to Dynatrace. OpenAI [announced a deal for Promptfoo](https://openai.com/index/openai-to-acquire-promptfoo/) in March; the project now says it is [part of OpenAI and still MIT licensed](https://github.com/promptfoo/promptfoo), although we found no formal closing announcement. Independents remain well funded. Braintrust raised [$80 million](https://www.braintrust.dev/blog/announcing-series-b).

**Counter-evidence.** Evaluation use is rising, and large financings show that investors still see room. Some deals reduce independent choice: Helicone was to [continue in maintenance mode](https://www.mintlify.com/blog/mintlify-acquires-helicone) after its sale. Neutrality may therefore have value, though we have no buyer evidence for that.

**Trend, 12 to 24 months: rising.** Expect more bundling and lower prices for judge calls and hosted runs.

**Implication for Kensa.** Do not compete on tracing, dashboards, generic judges or sandbox hosting. Work with those products and compete on one decision: is this evidence strong enough to release?

### 5.3 Threat of new entrants: high for basic tools, moderate for trusted evaluation

**Drivers.** Coding agents and open components lower the cost of a first version. Customers can also use them to build their own. Trust, distribution, good task data and validated graders take longer to acquire.

**Evidence.** One engineer describes a useful harness of [about 200 lines of Python](https://tanayshah.dev/blog/building-my-own-agent-eval-harness/). This is one anecdote, but it fits the spread of open tools. New money continues to arrive, including [$50 million for Patronus AI](https://patronus.ai/blog/announcing-our-50m-series-b). Entrants aimed squarely at agent evaluation raised more than $100 million between them in 2026: Judgment Labs ($32M), Raindrop ($50M in total) and Vals AI ($40M) (§3.7).

**Counter-evidence.** Promptfoo claimed [more than 350,000 developers](https://www.promptfoo.dev/blog/promptfoo-joining-openai/) when it was sold. Security also raises the bar: Braintrust confirmed [unauthorised access to an account holding customer model keys](https://techcrunch.com/2026/05/06/ai-evaluation-startup-braintrust-confirms-breach-tells-every-customer-to-rotate-sensitive-keys/) and asked customers to rotate them, while saying there was no evidence of a breach.

**Trend: rising for basic tools, stable for trusted evidence.** Software gets easier to copy. A record of validated decisions does not.

**Implication.** Kensa itself is one of these easy entrants. Its code will not protect it. Published validity studies, hard-to-collect failure cases and accepted report formats might.

### 5.4 Supplier power: moderate

**Drivers.** Kensa depends on model providers for judges and simulated users, on compute, and sometimes on experts for labels. Price pressure is easing, but suppliers control model retirement and behaviour.

**Evidence.** Anthropic promises [at least 60 days' notice](https://platform.claude.com/docs/en/about-claude/model-deprecations) before retiring a public model. Its 2026-10-21 API version also [rejects temperature settings](https://platform.claude.com/docs/en/api/migration-2026-10-21), even at default values. OpenAI gave notice on 14 October that GPT-4.1 and GPT-4o would [shut down on 14 January](https://developers.openai.com/api/docs/deprecations). Each change can break comparison with an older baseline. For a focused evidence layer, Harbor is also a supplier: it provides the task substrate, and its pages do not name an owner (§3.7).

**Counter-evidence.** Several model and sandbox suppliers compete. GPT-OSS-120B was the most human-aligned judge in [one tool-calling study](https://aclanthology.org/2026.emnlp-main.659.pdf). That result covers structured plans, not long trajectories, and a 120B model is not a typical laptop model.

**Trend: falling on price, stable or rising on continuity risk.**

**Implication.** Prefer code checks, pin open-weight judges where possible, and make re-calibration after a model change a product feature. JUDGE-01 needs to change for this reason (section 6).

### 5.5 Buyer power: high

**Drivers.** Buyers can self-host, use a cloud bundle, or write scripts. Many already have a tool. Entry prices are public and trials are free.

**Evidence.** Langfuse, promptfoo, MLflow, Harbor and Inspect are free to run. Dedicated evaluation tools were used by 21% of agent builders in the TestMu sample, and only [6% named one when asked](https://www.testmuai.com/research/state-of-ai-in-quality-engineering/).

**Counter-evidence.** Switching has a cost. OpenAI's guide for leaving its hosted Evals product asks users to [recreate prompts, cases and graders in Promptfoo](https://developers.openai.com/api/docs/guides/evals). Datasets, baselines and calibrated judges are more embedded than traces. Security and compliance is the leading blocker for [33% of LangChain respondents](https://www.langchain.com/state-of-agent-engineering), which may favour vendors with strong evidence.

**Trend: stable at high.** Better standards make switching easier, while audit histories may make it harder.

**Implication.** Offer clean export and avoid lock-in as a sales tactic. Charge for ongoing work that customers dislike doing: calibration upkeep, evidence review and release history.

### 5.6 Threat of substitutes: high

**Drivers.** The common alternatives are doing little, human review, internal scripts, cloud bundles, production monitoring and A/B tests. Each can be good enough, and all compete for the same time.

**Evidence.** The [37% with no systematic evaluation](https://www.testmuai.com/research/state-of-ai-in-quality-engineering/) are a competitor called "later". Google bundles [user and environment simulation](https://developers.googleblog.com/en/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga/) with its agent platform. AWS offers [regression checks in delivery pipelines](https://aws.amazon.com/about-aws/whats-new/2026/03/agentcore-evaluations-generally-available).

**Counter-evidence.** Monitoring sees a failure after a user does, and A/B tests need traffic. Anthropic argues that [no single evaluation layer catches every issue](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Bundles can also disappear: OpenAI's hosted Evals [shut down on 30 November 2026](https://developers.openai.com/api/docs/guides/evals).

**Trend: rising.** Cloud features are improving and prices are falling.

**Implication.** The product must beat a spreadsheet and a 200-line script on time to a trusted decision. If it cannot do that in a pilot, stop.

### 5.7 Complementors: strong but conflicted

Complementors make Kensa more useful. They include Harbor and Inspect, agent frameworks, build pipelines, trace standards, auditors and certifiers. Harbor is the most important. Its tasks are used by [Verifiers](https://github.com/PrimeIntellect-ai/verifiers/blob/HEAD/docs/harbor.md) and [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/environment_servers/harbor/README.md), and its trajectory format is [exported by Inspect](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/eval-logs.qmd).

**Counter-evidence.** Complementors can become rivals. Harbor could add intervals and pass^k to its core, and AIUC both sets a standard and tests against it. This is already happening: Harbor now hosts [RewardHackBench](https://hub.harborframework.com/datasets/harbor/rewardhackbench/latest) for detecting cheating, and runs a paid Hub. Build-pipeline demand is also immature, with only 15% gating in the TestMu sample.

**Trend: strengthening, with higher dependence.**

**Implication.** Be useful to at least two harness ecosystems and contribute upstream. Do not base the company on one missing Harbor feature.

### 5.8 Summary and overall attractiveness

Revised on 29 December to rate each force twice, because the report draws two conclusions.

| Force | General harness | Focused evidence layer | Trend, 12 to 24 months | Strongest counterpoint | Response for Kensa |
|---|---|---|---|---|---|
| Rivalry | High | Medium-high | Rising | Few products issue a release decision | Complement harnesses; stay neutral |
| New entrants | High | Moderate-high (raised on 29 Dec) | Rising | Trust and distribution are slow to earn | Publish validity evidence; win reviewers first |
| Suppliers | Moderate | Moderate-high (raised on 29 Dec) | Price falling; continuity risk rising | Open-weight judges; several sandbox providers | Code first; re-calibration; Inspect importer early |
| Buyers | High | Moderate-high | Stable | Baselines and audit history are sticky, if adopted | Clean export; sell ongoing assurance |
| Substitutes | High | High | Rising | Bundles leave multi-system gaps | Win on time to a trusted decision |
| Complementors (sixth lens) | Helpful | Helpful, conflicted | Strengthening, with more dependence | Partners can absorb the feature | Support at least two ecosystems |

**Overall: low attractiveness for a general harness, moderate but under pressure for a focused evidence layer.** The moderate rating now rests on two untested conditions. Customers must value independent, repeatable evidence enough to pay. And Kensa's evidence record must be accepted by assurers or enterprise buyers before Harbor, a cloud or a funded entrant sets the format.

### 5.9 Validation of this analysis (added 29 December)

**Sources.** Every link in this section was re-opened on 29 December. Of 28 claims checked, 24 were confirmed and 4 held only in part; none was contradicted. The four were reworded above, along with two related claims in §4:

- Helicone's maintenance mode was a stated plan, not a reported status.
- Braintrust said there was no evidence of a breach.
- Anthropic's temperature rule applies "even at default values"; zero is not mentioned.
- TestMu's 4% is the share of respondents who name eval tooling as their main AI testing spend, not a share of budget (§4.2).
- The Arize price was about $815M in cash plus equity (§4.1).
- Galileo's sale has closed (§5.2).

**Boundary.** §5.1 places observability suites outside the industry, but §5.2 counts Langfuse, Galileo and Arize as rivals. Both readings hold: these suites are rivals for offline evaluation and substitutes for release evidence.

**Factors not rated above.**
- **Switching costs:** these exist for datasets, calibrated judges and baselines. OpenAI's Evals shutdown forced users to migrate by hand.
- **Data and network effects:** none exist today. The candidates are a confirmed-failure library, calibration sets kept across model versions, and an evidence format that reviewers accept. This is the only durable moat available, and it must be designed in from Stage 1.
- **Capital:** building is cheap; earning trust is expensive, through assurer relationships and validity studies.

**Stress test.**
- *For higher attractiveness:* consolidation leaves few neutral vendors. Model vendors and observability owners cannot credibly grade themselves. Gartner's cancellation forecast creates pressure for proof, and certification needs evidence. Two reviewers accepting the format would raise the rating to moderate-high.
- *For lower attractiveness:* Harbor ships intervals and a gate; the clouds give statistics away; Raindrop or Judgment Labs adds cross-harness decisions; buyers accept certificates without looking at evidence. Harbor shipping pass^k and intervals in core in 2027, or Experiment 2 changing no decision, would lower the rating to low.
- Neither case changes the recommendation. Both point to one test: can Kensa's record be accepted by reviewers before incumbents copy the features? Experiments 1, 2 and 8 answer it.

**SWOT cross-check (Kensa, planned).**

| Strengths | Weaknesses | Opportunities | Threats |
|---|---|---|---|
| Sound measurement principles; neutral by design; local-first data handling | No code, customers or data; small team; depends on Harbor; statistical rules overstate small samples (§6.3) | Neutrality gap after consolidation; certification needs evidence; long-horizon agents make single runs useless; EU duties from Dec 2027 | Incumbents or funded entrants ship the decision layer; certificates replace evidence; price compression |

The SWOT agrees with the five forces. It adds one point the forces understate: Kensa's limiting factor is time to evidence of demand, not technology.

## 6. Assessment of the current architecture and design against the research

This section assesses the specification, not working software. The repository contains no code. The task file marks core items complete and reports a pilot result, but neither can be verified from the repository. References such as "A §4" and "D §3" mean the architecture and design files. Verdicts are our judgement.

**Overall verdict:** the measurement principles are sound: grade the outcome, store the agent's claim separately, never keep the best of several trials, and control which judges may gate. The execution model suits short local tasks better than multi-hour work. The statistical rules promise more than small samples can support, and the custom protocols add work before there is adoption.

### 6.1 Component by component

| Component | What the spec says | What the research shows | Verdict | Concrete change |
|---|---|---|---|---|
| Runner and trial lifecycle | Fresh k trials, wall limit, infrastructure re-runs, run-level resume (TRIAL-01 to 07; D §3) | Inspect can [resume within a sample](https://inspect.aisi.org.uk/checkpointing.html); NeMo Gym [restarts an interrupted attempt](https://docs.nvidia.com/nemo/gym/evaluation/resume) | **Change** | Add token and dollar limits for the agent; delegate long runs to a harness; record attempts and resumes |
| Environment providers | Temporary worlds, unique namespaces, repository checkouts (TRIAL-02; A §1) | Containers are standard in sandbox harnesses. Harbor can run a [separate verifier](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/tasks/separate-verifier.mdx) | **Adopt** Harbor or Inspect sandboxes | Declare an isolation level per environment; require container grade for untrusted or gating runs |
| Adapters | Start, send, snapshot, teardown; Mushin first (ADAPT-01, 02) | Teams already have harness results | **Change** | Keep the contract; put a results importer before new live adapters |
| Graders and scoring | Outcome first, then constraints and judges; weighted partial credit (GRADE-01 to 06; D §4) | State checks beat trust in claims; crediting past milestones can [inflate scores](https://arxiv.org/abs/2609.29578) | **Keep, extend** | Add a command verifier for test suites; final-state checkpoints as diagnostics only |
| Rubric generator | Drafts frozen rubrics, reviewed as a diff (RUBRIC-01 to 05) | Structured rubrics help, [not uniformly](https://aclanthology.org/2026.emnlp-main.659.pdf). Foundry [generates rubrics too](https://learn.microsoft.com/azure/foundry/observability/how-to/evaluate-agent) | **Defer** generation; keep freezing | Keep RUBRIC-01 and 03; require named human review for gating |
| Judges, calibration, gate rights | Silver panel, kappa ≥ 0.7, at least 50 items (JUDGE-01 to 05; D §6) | Judges can be [stable and wrong](https://arxiv.org/abs/2611.14581); hosted interfaces are [dropping temperature](https://platform.claude.com/docs/en/api/migration-2026-10-21) | **Keep** gate rights; **change** the test | Human labels for gating, lower-bound rule, error rates by class, optional temperature |
| Players | Seeded state machine; the model writes the words; players never grade (PERS-01 to 05; JUDGE-06) | Simulator choice can move results by [up to 9 points](https://aclanthology.org/2026.acl-long.2192/) | **Keep** separation; **defer** persona engine | Import existing simulators; repeat key results with a second simulator |
| Federation | Custom `kensa.*` tools over MCP (FED-01 to 09; D §8) | Harbor already offers [job control by MCP](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/harbor-serve/api-server.mdx); no neutral results exchange has wide use | **Defer** protocol; **keep** trust rules | File import first; FED-08 applies to every import |
| Task-shaped tools | Ten service tools (SVC-01; D §8a) | Clouds and platforms sell similar suites | **Cut** most | Start with import, compare, gate and report |
| Reliability metrics | ICC, three-axis surface, k ≥ 8 (REL-01 to 04; D §8b) | Recent work separates [execution noise from task differences](https://arxiv.org/abs/2611.19614) | **Change** | Use variance components for intervals and planning; defer the surface |
| Model lever | Roles, profiles, fallback, fingerprints (MODEL-01 to 06; D §9) | Models retire quickly, so recorded identity matters | **Keep, simplify** | No judge fallback in gating runs; trigger re-calibration when a judge changes |
| Store and results | SQLite, JSONL transcripts, own JSON schema (MET-04; D §10) | [Every Eval Ever](https://github.com/evaleval/every_eval_ever/blob/HEAD/README.md) and ATIF exist but are changing | **Keep** internal store; **adopt** exchange formats | Versioned import and export; store task clusters, attempts and integrity status |
| Planner and analyst | Plain-language plans and queries (PLAN-01 to 05) | No evidence that this is a buying reason | **Cut** from first product | Use a config file and fixed reports |
| Trust boundaries | Player and agent cannot see criteria; loopback only; redaction (A §4; TRIAL-03; SEC-01 to 05) | [Audits show](https://arxiv.org/abs/2605.12673) many agent benchmarks can be exploited | **Keep, enforce** | Add verifier isolation, outbound network policy, canaries and an integrity audit |

### 6.2 Long-horizon fitness: suitable for short stateful work, not yet for multi-hour work

The specification has useful basics. It sets a wall-clock limit per trial, tears down each environment, stores transcripts as files, and separates infrastructure failures. It can also resume a run by completing the remaining trials (TRIAL-07).

That is not the same as resuming inside a trial. No checkpoint requirement was found. If an endpoint fails in hour nine of a ten-hour trial, the design discards the attempt and re-runs it, up to twice. As an illustration, a 2% chance of infrastructure failure per hour gives a 22% chance of at least one failure in 12 hours. Dropping those attempts can also bias results, because longer attempts are more likely to disappear.

Inspect's feature shows both the value and the limits. It saves agent state and selected sandbox files at turn boundaries, but [running processes and external side effects are not restored](https://inspect.aisi.org.uk/checkpointing.html). Kensa should use such support where it exists and mark resumed trials. It should not build its own checkpoint system.

**Budgets are incomplete.** The dollar cap sits in the model profile, which covers Kensa's own roles such as judge and player. We found no token or dollar cap for the agent under test. MET-02 records cost after the fact. Harness limits should be imported or enforced before execution.

**Sampling should adapt.** Fixed k wastes money when the answer is already clear. A UK AISI study removed [57% to 97% of planned trials](https://www.aisi.gov.uk/research/knowing-when-to-stop-bayesian-optimal-stopping-for-llm-evaluations) across nine validation settings. A separate retrospective study of agent maintenance tests found savings of only [4% of all scheduled pairs](https://neurips.cc/virtual/2026/173022). Savings depend on the decision. Ordinary intervals must not be checked repeatedly as if only one look occurred. Kensa needs a declared stopping rule.

**Context growth is mostly hidden.** The transcript has message and tool events but no named event for context compaction. For long work, record compaction, context size and handover between sessions. Judge calls should receive cited evidence, with any truncation shown.

**Temporary worlds are not a security boundary.** They are reasonable for trusted local simulation. They are too weak for unrestricted code or a claim that an agent could not reach the answer.

### 6.3 Statistics: small k can show unreliability, but cannot prove high reliability

If trials of one task are independent with success rate p, pass^k equals p to the power k. For pass^3 to reach 0.9, p must be about 96.5%. For pass^5, it must be about 97.9%.

| Observation for one task | 95% Wilson interval for p | What it supports |
|---|---|---|
| 3 of 3 pass | 44% to 100% | No obvious failure; not "consistent" |
| 5 of 5 pass | 57% to 100% | Still weak evidence |
| 8 of 8 pass | 68% to 100% | Useful screening |
| 9 of 9 pass, or three runs at k=3 | 70% to 100% | Not proof of pass^3 ≥ 0.9 |

A task with a true 80% success rate passes three of three 51% of the time and nine of nine 13% of the time. To show with 95% one-sided confidence that pass^3 is at least 0.9 would take about 86 consecutive passes. For pass^5 it would take about 143. This is unrealistic for costly tasks.

**Three rules therefore need to change.** MET-06 should say "all observed trials passed" and show the bound. SUITE-02 can propose a task for regression, but should not call it proven. SUITE-04 should compare suites with a declared acceptable loss. A gate that requires every trial to pass will also raise false alarms: 20 tasks, each with a 97% success rate and k=3, all pass only 16% of the time.

**Pooled intervals answer a limited question.** MET-01 names Wilson intervals but does not define the sampling unit. Trials within a task share its difficulty, so they are clustered. Consider 17 tasks that pass all three trials and three that fail all three. Pooling gives 51 of 60, or 85%, with an interval of 74% to 92%. Treating tasks as the sample gives 64% to 95%.

If the 20 tasks are the entire target, pooled trial noise can be a defensible, often cautious, summary. If the team wants to generalise to similar work, it is misleading. In our simple simulation with 20 tasks, 80% true success and an intraclass correlation (ICC) of 0.5, nominal 95% pooled intervals covered the truth 87% of the time at k=3 and 72% at k=5. More repeats made the false precision worse.

Kensa should report two labelled views: this fixed suite, and similar tasks. It should resample whole tasks for the second view. Unbiased pass^k estimates also need an uncertainty method suited to that estimator; a Wilson interval on pooled trials is not automatically one.

**Meta evaluation compounds the issue.** META-03 requires every worker task to pass at pass^k. Two tasks with 90% success and k=3 all pass only 53% of the time, even after a sound build. Report build variation and worker variation separately, and require several builds.

### 6.4 Judge validity: gate rights are a strong idea with a weak first test

Silver labels measure agreement with a panel. They do not establish correctness, because models can share training patterns and preferences. Different model families help but do not make errors independent. Silver labels are useful for triage and development. They should not grant release-gating rights.

With 50 balanced items, an observed kappa of 0.7 has an approximate 95% margin of ±0.2. The true agreement could be near 0.5. With 200 items the margin is roughly ±0.1. Kensa should gate on a lower bound and on false-pass and false-fail rates, using a held-out human-labelled set.

The proposed audit is necessary but insufficient. A judge that repeats itself 98.1% of the time would clear the design's 5% retest-disagreement limit. The study with that figure found only 56.2% agreement with state-based scores.

Local judge quality is unproven. One study found the strongest open-weight judge had about [88% human agreement on error location and 65% on reasoning](https://arxiv.org/abs/2606.21627), using far larger models than a typical laptop runs. The default local judge should advise until it passes the customer's own test. Silver labelling also relies on the large profile, which conflicts with local-only use. Human labels must work from the first release.

### 6.5 Reward hacking: prevention is partial, detection and scoring policy are absent

The spec blocks access to criteria and prevents best-of-several reporting. It also compares claims with outcomes. These are good controls. However, we found no requirement to detect test tampering, answer leakage or grader exploits, and no rule for how such trials count.

Detection is improving but is not solved. RH-Detect reports a best pooled AUROC of [0.965, while performance varies substantially by data source](https://arxiv.org/abs/2610.10947). A detector should flag trials for review and should not silently rewrite scores.

Every gating report should state one primary policy before the run. Confirmed hacks should count as failures for a claim of legitimate task completion. The report should also show how results change if those trials are excluded or counted as passes. Suspected and confirmed cases need separate labels.

### 6.6 Standards and internal consistency

Kensa's own schema can remain an internal record because nested builds and gate rights need fields that existing formats were not seen to express. Its public task format and provider protocol should not come first. Harbor should be the task route. OpenTelemetry can carry traces, but it does not replace a test-result schema. Every Eval Ever is a sensible export target, but [the documentation we read did not describe repeated-trial support](https://github.com/evaleval/every_eval_ever/blob/HEAD/README.md).

We verified these inconsistencies in the specification:

| Finding | Why it matters | Fix |
|---|---|---|
| DIM-01 (P0) requires a dimension on every criterion; neither example in D §2 has one | The documented examples should fail validation | Add dimensions or a stated default |
| META-01 to 03 are P1, but T0.8a includes a minimal version in P0 | Release scope is unclear | Split minimal P0 behaviour from full P1 requirements |
| SEC-03 (P0) needs a gitignored store; `.gitignore` has no store path | Transcripts could be committed if stored in the repository | Default outside the repository and add the ignore rule |
| P1 A/B, safety and reliability tools rely on P2 functions (SVC-01, REL-03; ADV-01, 02, 06) | P1 cannot be completed as written | Defer the tools or move their dependencies |
| D §3 lists `timeout` as an infrastructure class, then says most timeouts are product failures | The same trial could be counted differently | Separate task timeout from infrastructure timeout |
| JUDGE-01 requires temperature 0 | Some supported providers can reject it | Record sampling settings and measure repeat stability |

## 7. Kensa as a product

### 7.1 Positioning

A testable positioning statement:

> Kensa tells teams shipping long-running agents whether their test results are strong enough to release, using results from the harness they already run.

"Local-first" is a useful property for data control, but free local tools are common, so it should support the message and not lead it. "Evaluates agents that build agents" is a second message for a small audience until Experiment 5 in section 9 succeeds.

### 7.2 Target customer and first wedge

**First target:** an engineering lead at a company with roughly 20 to 300 staff that sells an agent performing stateful work. The team already runs Harbor, Inspect or its own test suite, changes models or prompts often, and faces customer questions about reliability. This profile is a hypothesis.

**First wedge: a release evidence report.** The user points Kensa at existing trial results. Kensa returns:

1. Success on one try, pass^k and task-clustered intervals.
2. A comparison with the last accepted version, including "not enough evidence".
3. Exclusions, infrastructure failures and suspected grader or hacking problems.
4. Which judges are calibrated, on what labels, and whether they may gate.
5. A portable report with links to the evidence.

**Second experiment:** a fixed-task evaluation for smaller agent-builder platforms, described in section 8.4.

### 7.3 Packaging and pricing hypotheses

| Package | Contents | Price hypothesis (untested) |
|---|---|---|
| Open core | Importers, statistics, local reports, basic gate, code graders and minimal nested runs | Free under a permissive licence |
| Team | Shared history, accepted baselines, reviewer workflow, calibration tracking and signed reports | $300 to $800 per month |
| Enterprise | Self-hosting, single sign-on, audit log, retention policy and support | $25,000 to $60,000 per year |
| Reliability assessment | A fixed-scope review of one agent, its tests and graders | $8,000 to $20,000 each |

The team price sits above basic Harbor and Braintrust plans, so it needs a distinct job. The assessment is mainly a way to learn and could become a consulting trap. Charge by protected agent or release stream, not by trace or trial, because Kensa should not penalise users for collecting more evidence. Model and sandbox costs should pass through visibly.

The basic statistics should stay open, because hiding the method would weaken trust.

### 7.4 Go-to-market

- **Start with a useful utility.** Release an importer and report that works on existing Harbor results in minutes.
- **Publish a validity study.** Show where pooled intervals, uncalibrated judges or low repeats change a release decision. Include cases where Kensa makes no difference.
- **Recruit design partners directly.** Seek teams with a recent regression or customer review. Do not rely on stars as proof of demand.
- **Contribute upstream.** A Harbor-to-Every-Eval-Ever converter would be useful even if Kensa fails.

### 7.5 What to prioritise, change, defer or cut

| Decision | Items | Reason |
|---|---|---|
| **Build first** | CORE-04, CORE-05, GRADE-02, GRADE-03, TRIAL-05 to TRIAL-07, MODEL-05, MET-01 to MET-04, SEC-03 | Minimum base for credible evidence |
| **Pull forward from P1** | FED-03 as file import, FED-08, SUITE-04, SVC-05, MET-06, JUDGE-03 to JUDGE-05 | These form the wedge |
| **Add; no requirement ID yet** | Harbor import, task-clustered intervals, isolated verifier, hacked-run policy, agent budget caps, declared stopping rule, results export | Needed for validity, cost control and adoption |
| **Change** | TRIAL-01, MET-01, MET-06, SUITE-02, SUITE-04, JUDGE-01, JUDGE-04, JUDGE-05 | Current rules overstate small samples or depend too much on model labels |
| **Keep as a small experiment** | META-01 to META-05, ADAPT-01 to ADAPT-03 | Tests differentiation at limited cost |
| **Defer** | PERS-01 to PERS-04, REL-02 as a headline metric, REL-03, RUBRIC-02, FED-01, FED-02, FED-04 to FED-07, most of SVC-01 to SVC-04 | Useful after repeat use is shown |
| **Cut from the first product** | PLAN-01 to PLAN-05, ADV-02, ADV-03, ADV-06, PERS-05, MULTI-01, FED-09 | Broad, costly and available in part elsewhere |

### 7.6 Interoperability: adopt Harbor for tasks, keep a small internal record

**Recommendation: do not create a competing public task format.** Use Harbor for sandboxed worker tasks. Keep Kensa's own YAML only for what Harbor was not seen to express: links from a builder to its built agent, judge gate rights, evidence policy and nested trials. Store these as an extension beside the Harbor task.

| Layer | Choice | Caution |
|---|---|---|
| Tasks | Harbor format | One project governs it, and its legal owner was not established |
| Trajectories | ATIF, Harbor's format | [Version 2 becomes Harbor's default on 1 April 2027](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/news.mdx); support both during the change |
| Results | Kensa's internal schema, with Every Eval Ever export | The external schema is still changing |
| Traces | OpenTelemetry import | Pin versions while conventions are in development |

This choice gives up some control and makes Harbor a dependency. An Inspect importer should follow soon after to reduce that risk. The full MCP federation protocol should wait until two outside systems ask to use it.

### 7.7 Deployment: hosted or self-hosted (added 29 December)

**What competitors do.**

| Vendor | Model | Source |
|---|---|---|
| Braintrust | Three options: SaaS; bring-your-own-cloud, where Braintrust runs the data plane in the customer's account; and self-hosted data plane with Braintrust's control plane | [Braintrust docs](https://docs.braintrust.dev/admin/deployment/index) |
| LangSmith | Managed by default. Self-hosting is an add-on to the Enterprise plan "for its largest, most security-conscious customers", needing a licence key and Kubernetes | [LangChain docs](https://docs.langchain.com/langsmith/self-hosted) |
| Langfuse | Open core: MIT-licensed self-hosting. Revenue comes from Langfuse Cloud and enterprise modules (SCIM, audit log, retention) | [Langfuse](https://langfuse.com/handbook/chapters/monetization) |
| Arize | Phoenix is open source and self-hostable; AX offers private deployment | [Arize](https://arize.com/resources/self-hosted-ai-observability/) |

**What buyers need.**

- *Data residency.* Data residency, self-hosting mandates and air-gapped environments rule out SaaS-only platforms for many regulated organisations ([Olson](https://randalolson.com/2026/02/20/top-ai-evaluation-tools-for-enterprises-2026)).
- *Hosted judges.* With a SaaS evaluator, every prompt and tool output sent for grading leaves the organisation's boundary ([Splunk](https://www.splunk.com/en_us/blog/observability/ai-on-premises.html)).
- *Security.* Security and compliance is the top blocker for 33% of teams (§4.5).
- *Stored keys.* Braintrust's key-rotation incident shows the cost of holding customer keys (§5.3).
- *Managed features.* The deepest managed features, such as hosted judges and CI gates, sit with SaaS-first platforms ([Groundcover](https://www.groundcover.com/guides/ai-observability-evaluation-platforms-compared)).
- *Open-core adoption.* A third-party teardown reports 8,000+ self-hosted Langfuse instances ([DEV](https://dev.to/beton/langfuse-pricing-teardown-2026-2pi9)).

**Options for Kensa.**

| Option | For | Against |
|---|---|---|
| Hosted first | Recurring revenue; shared history and baselines; easy reviewer verification | Conflicts with the spec's local-first design, SEC-01 and the non-goal "a multi-tenant service in the first release"; blocks regulated buyers; Kensa would hold customer transcripts |
| Local and self-hosted first | Matches the spec; no data leaves the customer; open core drives adoption, as at Langfuse; fastest POC | Revenue needs a paid tier; no shared history across customers |
| **Hybrid later: a hosted control plane with a customer-run data plane** | Proven by Braintrust; Kensa hosts decisions and records, while transcripts and test data stay with the customer | Hardest to build; needs an architecture change and a security review |

**Recommendation.** Build the POC and Stage 1 as local and self-hostable, as the specification already requires. Design the store and the evidence record so that a hosted control plane can be added at Stage 2 as the paid Team tier. Transcripts stay in the customer's data plane. *Inference:* this keeps Kensa trustworthy to the buyers who most need neutral evidence, and still leaves room for recurring revenue. The hosted step is an architecture change, and the owner decides it when Stage 2 starts.

## 8. Where Kensa could differentiate

The ranking weighs evidence of need, distance from alternatives, fit with the design and the chance of a paid test. These are inferences. No area has confirmed willingness to pay.

### 8.1 Rank 1: release decisions with stated uncertainty

- **Idea and buyer:** turn results from an existing harness into "ready", "not ready" or "not enough evidence" for a declared use. For engineering leads at agent vendors.
- **Need:** only [12% are very confident](https://www.langchain.com/state-of-agent-engineering) of quickly detecting a production regression. That suggests a need but does not show purchase intent.
- **Closest alternative:** MLflow has paired tests and regression checks; Inspect has clustered errors; NeMo Gym plans repeats. They are close on statistics. We did not find the full combination with pass^k and judge gate rights documented in one tool. *Added 29 December:* Raindrop posts a pre-merge verdict within its own platform, and Foundry labels thin evidence "Inconclusive" within Azure (§3.8). Kensa's distance from these is neutrality across harnesses, plus a record bound to a declared policy.
- **Already in the design:** MET-01 to 04, SUITE-04, JUDGE-05 and SVC-05.
- **Build or change:** Harbor import, clustered intervals, declared decision margins and FED-03 by file.
- **Defensibility:** low for code, medium if reports and baselines become trusted.
- **Test and kill rule:** Experiments 2 and 3 in section 9. Stop if no more than one of five reports changes a decision or test.
- **Confidence:** medium.

### 8.2 Rank 2: run integrity that a reviewer can inspect

- **Idea and buyer:** show whether hacks, leakage, faulty graders, exclusions or infrastructure failures could change the conclusion. For agent vendors and teams that approve outside agents.
- **Need:** scoring policy moved one METR estimate from [about 11 to over 270 hours](https://metr.org/blog/2026-06-26-gpt-5-6-sol/). That is strong technical evidence, but commercial evidence is limited.
- **Closest alternative:** [HUD](https://www.hud.ai/) audits graders and flags hacks for training-data teams, and is close technically. Harbor can [regrade saved trials](https://docs.harborframework.com/core-concepts/jobs/regrade). Inspect's companion Scout supports [custom transcript scanners](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/scanners.qmd).
- **Already in the design:** CORE-05, GRADE-03, TRIAL-05, TRIAL-06, MET-03 and retrospective grading.
- **Build or change:** hack labels, scoring policy, sensitivity view and isolated verifier. These need new requirement IDs.
- **Defensibility:** medium if Kensa builds a permissioned set of confirmed failures.
- **Test and kill rule:** Experiment 6: audit 30 existing trials from each of five teams. Drop it as a selling point if fewer than two audits find a confirmed issue that changes a task result or decision.
- **Confidence:** medium. *Revised 29 December: low as a standalone offer.* Harbor's RewardHackBench and HUD's QA agents now cover detection (§3.7). Kensa should use their detectors and own the scoring policy and its effect on the decision.

### 8.3 Rank 3: judge calibration that survives model changes

- **Idea and buyer:** keep a versioned record of where each judge is reliable, and suspend its gate rights when the model, prompt or task type changes. For teams with subjective criteria.
- **Need:** [70% of surveyed companies](https://www.langchain.com/state-of-agent-engineering) use model judges, and [retirement notice can be 60 days](https://platform.claude.com/docs/en/about-claude/model-deprecations).
- **Closest alternative:** Langfuse offers [Cohen's kappa and other agreement measures](https://langfuse.com/docs/evaluation/scores/score-analytics); [Arize](https://arize.com/docs/ax/evaluate/align-evals-to-human-feedback.md) and MLflow support alignment. They are close on measurement. Enforced, expiring gate rights were not found in the pages we read.
- **Already in the design:** JUDGE-03 to 05, MODEL-05 and SUITE-04.
- **Build or change:** human labels, held-out tests, lower bounds and expiry rules.
- **Defensibility:** medium with error data across versions; low otherwise.
- **Test and kill rule:** Experiment 4, plus one judge-model change at three teams. Stop a separate offer if fewer than two teams would block a release on expired calibration.
- **Confidence:** medium.

### 8.4 Rank 4: builder versus built-agent reliability

- **Idea and buyer:** repeat the build and the built agent's work, then show which layer causes failure. For smaller agent-builder platforms and internal platform teams.
- **Need:** research shows [a large gap between automated builders and an expert reference](https://arxiv.org/abs/2609.04611). Buying evidence is absent.
- **Closest alternative:** τ^τ-bench is very close in concept but built each task once. Meta-Agent Challenge repeats runs. Neither was presented as a neutral product for a platform's own tasks.
- **Already in the design:** META-01 to 05, FED-04 and ADAPT-01.
- **Build or change:** several builds per task, two-level intervals, cost caps and a portable built-agent reference.
- **Defensibility:** medium with private failure data; low for the method.
- **Test and kill rule:** Experiment 5. Keep it as research only if there is no payment after 15 contacts and three pilots.
- **Confidence:** high in the technical gap, low in the market.

### 8.5 Rank 5: the cheapest valid next trial

- **Idea and buyer:** choose whether to add a task, repeat a task or stop, within a fixed budget. For teams with costly multi-hour tests.
- **Need:** one FrontierSWE trial can [cost over $1,000](https://www.frontierswe.com/). Early-stopping studies show savings from small to very large.
- **Closest alternative:** NeMo Gym has [repeat and power planning](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/fern/versions/latest/pages/evaluation/plan-repeats.mdx), and published stopping methods can be copied. The distance is small.
- **Already in the design:** TRIAL-01, REL-01, REL-02 and MET-02.
- **Build or change:** valid stopping rules, agent cost caps and task-level variance estimates.
- **Defensibility:** low. This is a feature.
- **Test and kill rule:** replay ten completed evaluations. Drop the custom method if the median saving is below 25%, or if more than one decision differs from the full run.
- **Confidence:** medium as a feature, low as a business.

### 8.6 Rank 6: evidence for data that cannot leave

- **Idea and buyer:** run grading, calibration and reporting inside a restricted environment. For regulated enterprises and public-sector suppliers.
- **Need:** vendors report air-gapped users, but no independent demand figure was found.
- **Closest alternative:** self-hosted [Langfuse](https://langfuse.com/resources/engineering/air-gapped-llm-observability), MLflow, promptfoo and Inspect are very close on local operation.
- **Already in the design:** local profiles, a local store, redaction and loopback rules (MODEL-02, SEC-01 to 05).
- **Build or change:** human-first calibration, offline installation, audit records and tested local judges.
- **Defensibility:** low for local software, medium after customer security approval.
- **Test and kill rule:** interview ten restricted-data teams. Defer if fewer than three have a funded need that their current self-hosted tools cannot meet.
- **Confidence:** low.

### 8.7 Ranked summary

| Rank | Area | Need evidence | Distance from alternatives | Defensibility | Confidence | Role |
|---|---|---|---|---|---|---|
| 1 | Release decision | Medium | Medium | Low to medium | Medium | **Lead product** |
| 2 | Run integrity | Strong technical, weak commercial | Small (revised 29 Dec) | Medium as policy; low as detection | Low on its own | **Part of the lead product, never sold alone** |
| 3 | Calibration lifecycle | Medium | Small to medium | Medium | Medium | Next paid feature |
| 4 | Builder and built agent | Strong technical, no buyer | Medium | Medium | Low (market) | Separate experiment |
| 5 | Efficient trials | Strong cost evidence | Small | Low | Medium | Feature |
| 6 | Restricted-data evidence | Vendor evidence only | Small | Low to medium | Low | Wait for a partner |

**Pursue ranks 1 and 2 first, as one report.** The decision gives the user a reason to act; the integrity check gives them a reason to trust it. Their data also supports later calibration work. *Added 29 December:* the report should implement the emerging IETF evidence drafts (§3.8), so that the record can travel to a reviewer.

**Do not compete in** tracing and dashboards, general sandbox hosting, generic model-judge APIs, public leaderboards, reinforcement-learning environments for labs, voice simulation, or broad red-team suites. These areas have established or better-funded suppliers. "Local-first", "MCP-native" and "runs k trials" should be product properties, not headline differentiators.

## 9. Roadmap, stage gates and risks

### 9.1 Roadmap

The time boxes are proposed limits for a small team, not delivery estimates.

| Stage | Time box | Work | Gate to continue |
|---|---|---|---|
| 0. Test the problem | Weeks 1 to 4 | Interviews, manual reports on real results, name clearance | Experiments 1 and 2 pass |
| 1. Evidence utility | Weeks 5 to 12 | Harbor import, clustered statistics, integrity status and scoring policy, comparison, portable report | Experiment 3 passes; Experiment 6 sets the integrity scope; three teams use it on real releases |
| 2. Paid pilot | Weeks 13 to 24 | Baselines, gate, human calibration with expiry, Inspect import, shared history | Two paid pilots and evidence of repeat use |
| 3. Choose a direction | Weeks 25 to 36 | Expand the evidence layer; add meta evaluation only if Experiment 5 passes | Five paying customers, at least three not from personal networks |

Stage 0 needs almost no new software, because the largest uncertainty is demand.

### 9.2 Validation experiments and kill criteria

| # | Question | Test | Pass | Kill or change |
|---|---|---|---|---|
| 1 | Is this a costly problem? | Interview 20 target engineering leads; ask about past events, not opinions of Kensa | At least 8 describe a release decision harmed or delayed by weak evidence in the past six months | Fewer than 5: stop this wedge |
| 2 | Will they act? | Produce manual evidence reports for 5 teams from existing results | At least 3 change a decision or a test, and 2 agree to a paid pilot | No more than 1 changes anything: stop |
| 3 | Is it better than a script? | Ten outside users import results, with a notebook as comparison | Median time to first valid report under 30 minutes; at least 7 finish unaided | More than 60 minutes, or users prefer the notebook: redesign once, then stop |
| 4 | Can judges be trusted? | At least 200 human-labelled items per item kind, with a held-out set | Lower 95% bound of kappa at least 0.6 and an agreed false-pass limit | Miss on two model versions: judge results remain advisory |
| 5 | Is meta evaluation a business? | Contact 15 smaller builder platforms; run a 10-task pilot with 3 builds per task | Three share real tasks and one pays at least $8,000 | No payment after 15 contacts and 3 pilots: keep as research only |
| 6 | Do integrity checks matter? | Audit 30 existing trials from each of 5 teams | At least 2 audits find a confirmed issue that changes a task result or decision | Fewer than 2 do: drop it as a selling point |
| 7 | Does the paid product stick? | Follow the first 5 paid pilots for 90 days | At least 3 use it on two or more releases and renew | Fewer than 2 renew: stop commercial work |
| 8 | Will reviewers accept the record? (added 29 Dec) | Take one evidence record to three assurers or enterprise risk teams | At least 2 say it would replace or shorten part of their review | None would accept it: keep it internal and rethink the format |

These thresholds are decision rules chosen by us. The samples are too small to estimate the wider market. Agree the thresholds before the tests begin. A result between pass and kill allows one revision and one repeat.

**Budget the meta test carefully.** Twenty meta tasks, three builds each, two worker tasks and three worker trials create 60 builds and 360 worker runs for one configuration. τ^τ-bench's single pass cost [about $3,000 per configuration](https://arxiv.org/abs/2609.04611). Start with ten tasks and a spending cap.

**Plan sample size before running.** To detect a fall from 70% to 60% success with 80% power, a simple comparison needs about 350 independent results per version. Paired tasks can reduce the number, but small suites should often answer "not enough evidence".

### 9.3 Main risks

| Risk | Early sign | Response |
|---|---|---|
| Harbor adds the same features | Intervals and gates appear in its core | Contribute; move to cross-harness evidence or stop |
| Incorrect "safe to ship" decision | A gated release fails in use | State scope, show uncertainty and never claim certification |
| Sensitive data exposure | Reviews stall on transcripts or keys | Local processing, redaction and no stored model keys (SEC-04, SEC-05) |
| Services overwhelm product | Every pilot needs custom tasks | Fixed scope; stop if imports cannot be repeated |
| Scope growth | Planner, federation and adversarial work start before paid use | Enforce the stage gates |

## 10. Open questions

1. Who owns the budget for release evidence: engineering, security or product?
2. Will customers or auditors accept a Kensa report, and what must it contain?
3. Does neutrality change a purchase decision after recent acquisitions?
4. Do smaller builder platforms need outside meta evaluation, or only a reusable library?
5. Which licence and governance model will users trust?
6. Is the name available? **Name and trademark clearance is still open** and was not researched here.
7. Can Kensa collect real failures without taking on sensitive customer data?
8. How should refused and partly resumed runs count, beside the proposed rule for hacked runs?
9. Can a judge small enough to run locally grade long trajectories? We found no independent test of judges below about 20B parameters.
10. Who legally owns and governs Harbor?

**Claims left out or unconfirmed.** Braintrust's reported $800 million valuation could not be opened at source, so it is not used. Estimated deal prices for Langfuse, Promptfoo, Galileo, Humanloop and Helicone are guesses and are excluded. Private-company revenue estimates are also omitted.

## Sources

Links were read on 23 to 24 December 2026 (UTC) for the research notes or for this report. Links to repository files point to the current version and may change. Sources added in the 29 December revision are listed separately at the end.

- **aclanthology.org:** [2026.emnlp-main.659.pdf](https://aclanthology.org/2026.emnlp-main.659.pdf), [2026.acl-long.2192](https://aclanthology.org/2026.acl-long.2192/)
- **aisi.gov.uk:** [research/knowing-when-to-stop-bayesian-optimal-stopping-for-llm-evaluations](https://www.aisi.gov.uk/research/knowing-when-to-stop-bayesian-optimal-stopping-for-llm-evaluations)
- **andonlabs.com:** [evals/vending-bench-2](https://andonlabs.com/evals/vending-bench-2)
- **anthropic.com:** [engineering/infrastructure-noise](https://www.anthropic.com/engineering/infrastructure-noise), [engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- **arize.com:** [pricing](https://arize.com/pricing/), [docs/ax/evaluate/align-evals-to-human-feedback.md](https://arize.com/docs/ax/evaluate/align-evals-to-human-feedback.md)
- **arxiv.org:** [abs/2606.07682](https://arxiv.org/abs/2606.07682), [abs/2606.29537](https://arxiv.org/abs/2606.29537), [abs/2608.19741](https://arxiv.org/abs/2608.19741), [abs/2611.14581](https://arxiv.org/abs/2611.14581), [abs/2609.29578](https://arxiv.org/abs/2609.29578), [abs/2605.12673](https://arxiv.org/abs/2605.12673), [abs/2609.04611](https://arxiv.org/abs/2609.04611), [html/2606.04455](https://arxiv.org/html/2606.04455), [abs/2612.09903](https://arxiv.org/abs/2612.09903), [abs/2611.19614](https://arxiv.org/abs/2611.19614), [abs/2606.21627](https://arxiv.org/abs/2606.21627), [abs/2610.10947](https://arxiv.org/abs/2610.10947)
- **aws.amazon.com:** [bedrock/agentcore/pricing](https://aws.amazon.com/bedrock/agentcore/pricing/), [about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/), [about-aws/whats-new/2026/03/agentcore-evaluations-generally-available](https://aws.amazon.com/about-aws/whats-new/2026/03/agentcore-evaluations-generally-available)
- **blogs.cisco.com:** [news/cisco-announces-the-intent-to-acquire-galileo](https://blogs.cisco.com/news/cisco-announces-the-intent-to-acquire-galileo)
- **braintrust.dev:** [blog/harbor-agent-evals](https://www.braintrust.dev/blog/harbor-agent-evals), [pricing](https://www.braintrust.dev/pricing), [blog/announcing-series-b](https://www.braintrust.dev/blog/announcing-series-b)
- **comet.com:** [site/pricing](https://www.comet.com/site/pricing/)
- **confident-ai.com:** [docs/changelog/2026/7/3.md](https://www.confident-ai.com/docs/changelog/2026/7/3.md), [pricing](https://www.confident-ai.com/pricing)
- **coval.ai:** [pricing](https://www.coval.ai/pricing)
- **datadoghq.com:** [pricing](https://www.datadoghq.com/pricing/?product=llm-observability)
- **debevoise.com:** [insights/publications/2026/12/finras-2027-ai-guidance-key-takeaways-on-ai-test](https://www.debevoise.com/insights/publications/2026/12/finras-2027-ai-guidance-key-takeaways-on-ai-test)
- **developers.googleblog.com:** [en/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga](https://developers.googleblog.com/en/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga/)
- **developers.openai.com:** [api/docs/deprecations](https://developers.openai.com/api/docs/deprecations), [api/docs/guides/evals](https://developers.openai.com/api/docs/guides/evals)
- **docs.aws.amazon.com:** [bedrock-agentcore/latest/devguide/ab-testing.html](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/ab-testing.html)
- **docs.harborframework.com:** [core-concepts/jobs/regrade](https://docs.harborframework.com/core-concepts/jobs/regrade)
- **docs.langchain.com:** [langsmith/harbor-integrations](https://docs.langchain.com/langsmith/harbor-integrations)
- **docs.nvidia.com:** [nemo/gym/evaluation/resume](https://docs.nvidia.com/nemo/gym/evaluation/resume)
- **dynatrace.com:** [news/press-release/dynatrace-to-acquire-arize](https://www.dynatrace.com/news/press-release/dynatrace-to-acquire-arize/), [news/blog/dynatrace-completes-acquisition-of-arize](https://www.dynatrace.com/news/blog/dynatrace-completes-acquisition-of-arize/)
- **epoch.ai:** [benchmarks/frontierswe](https://epoch.ai/benchmarks/frontierswe), [gradient-updates/state-of-rl-envs](https://epoch.ai/gradient-updates/state-of-rl-envs)
- **eur-lex.europa.eu:** [eli/reg/2026/1744/oj/eng](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng)
- **factmr.com:** [report/ai-agent-evaluation-and-simulation-platforms-market](https://www.factmr.com/report/ai-agent-evaluation-and-simulation-platforms-market)
- **frontier.replit.com:** [evaluating-and-improving-agent-at-scale](https://frontier.replit.com/evaluating-and-improving-agent-at-scale/)
- **frontierswe.com:** [frontierswe.com](https://www.frontierswe.com/)
- **github.com:** [METR/eval-analysis-public](https://github.com/METR/eval-analysis-public), [langfuse/langfuse-docs/content/docs/evaluation/experiments/data-model.mdx](https://github.com/langfuse/langfuse-docs/blob/HEAD/content/docs/evaluation/experiments/data-model.mdx), [Arize-ai/phoenix/docs/phoenix/evaluation/integrations/harbor-ci.mdx](https://github.com/Arize-ai/phoenix/blob/HEAD/docs/phoenix/evaluation/integrations/harbor-ci.mdx), [UKGovernmentBEIS/inspect_ai/docs/sandboxing.qmd](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/sandboxing.qmd), [promptfoo/promptfoo/site/docs/guides/evaluate-coding-agents.md](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/guides/evaluate-coding-agents.md), [NVIDIA-NeMo/Gym/README.md](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/README.md), [harbor-framework/harbor/src/harbor/utils/pass_at_k.py](https://github.com/harbor-framework/harbor/blob/HEAD/src/harbor/utils/pass_at_k.py), [UKGovernmentBEIS/inspect_ai/src/inspect_ai/scorer/_reducer/reducer.py](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/src/inspect_ai/scorer/_reducer/reducer.py), [google/adk-python/docs/guides/evaluation/eval_config/index.md](https://github.com/google/adk-python/blob/HEAD/docs/guides/evaluation/eval_config/index.md), [harbor-framework/harbor/adapters/tau3-bench/metric.py](https://github.com/harbor-framework/harbor/blob/HEAD/adapters/tau3-bench/metric.py), [mlflow/mlflow/docs/docs/genai/eval-monitor/running-evaluation/eval-examples.mdx](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/running-evaluation/eval-examples.mdx), [UKGovernmentBEIS/inspect_ai/docs/metrics.qmd](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/metrics.qmd), [promptfoo/promptfoo/src/util/eval/summary.ts](https://github.com/promptfoo/promptfoo/blob/HEAD/src/util/eval/summary.ts), [mlflow/mlflow/docs/docs/genai/eval-monitor/comparing-evaluation-runs.mdx](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/comparing-evaluation-runs.mdx), [NVIDIA-NeMo/Gym/fern/versions/latest/pages/evaluation/plan-repeats.mdx](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/fern/versions/latest/pages/evaluation/plan-repeats.mdx), [promptfoo/promptfoo/site/docs/guides/llm-as-a-judge.md](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/guides/llm-as-a-judge.md), [mlflow/mlflow/docs/docs/genai/eval-monitor/scorers/llm-judge/alignment.mdx](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/scorers/llm-judge/alignment.mdx), [harbor-framework/harbor/rfcs/0002-simulated-users.md](https://github.com/harbor-framework/harbor/blob/HEAD/rfcs/0002-simulated-users.md), [promptfoo/promptfoo/site/docs/providers/index.md](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/providers/index.md), [mlflow/mlflow/docs/docs/genai/eval-monitor/running-evaluation/conversation-simulation.mdx](https://github.com/mlflow/mlflow/blob/HEAD/docs/docs/genai/eval-monitor/running-evaluation/conversation-simulation.mdx), [harbor-framework/harbor/docs-mintlify/harbor-serve/api-server.mdx](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/harbor-serve/api-server.mdx), [promptfoo/promptfoo/src/commands/mcp/server.ts](https://github.com/promptfoo/promptfoo/blob/HEAD/src/commands/mcp/server.ts), [promptfoo/promptfoo/site/docs/usage/command-line.md](https://github.com/promptfoo/promptfoo/blob/HEAD/site/docs/usage/command-line.md), [NVIDIA-NeMo/Evaluator/README.md](https://github.com/NVIDIA-NeMo/Evaluator/blob/HEAD/README.md), [princeton-pli/hal-harness/README.md](https://github.com/princeton-pli/hal-harness/blob/HEAD/README.md), [evaleval/every_eval_ever/README.md](https://github.com/evaleval/every_eval_ever/blob/HEAD/README.md), [open-telemetry/semantic-conventions-genai/releases](https://github.com/open-telemetry/semantic-conventions-genai/releases), [open-telemetry/semantic-conventions-genai/docs/gen-ai/evaluation.md](https://github.com/open-telemetry/semantic-conventions-genai/blob/HEAD/docs/gen-ai/evaluation.md), [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo), [PrimeIntellect-ai/verifiers/docs/harbor.md](https://github.com/PrimeIntellect-ai/verifiers/blob/HEAD/docs/harbor.md), [NVIDIA-NeMo/Gym/environment_servers/harbor/README.md](https://github.com/NVIDIA-NeMo/Gym/blob/HEAD/environment_servers/harbor/README.md), [UKGovernmentBEIS/inspect_ai/docs/eval-logs.qmd](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/eval-logs.qmd), [harbor-framework/harbor/docs-mintlify/tasks/separate-verifier.mdx](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/tasks/separate-verifier.mdx), [harbor-framework/harbor/docs-mintlify/news.mdx](https://github.com/harbor-framework/harbor/blob/HEAD/docs-mintlify/news.mdx), [UKGovernmentBEIS/inspect_ai/docs/scanners.qmd](https://github.com/UKGovernmentBEIS/inspect_ai/blob/HEAD/docs/scanners.qmd)
- **hub.harborframework.com:** [pricing](https://hub.harborframework.com/pricing)
- **hud.ai:** [hud.ai](https://www.hud.ai/)
- **inspect.aisi.org.uk:** [checkpointing.html](https://inspect.aisi.org.uk/checkpointing.html)
- **knowledge-sourcing.com:** [report/ai-agent-evaluation-market](https://www.knowledge-sourcing.com/report/ai-agent-evaluation-market)
- **labs.scale.com:** [leaderboard/rli](https://labs.scale.com/leaderboard/rli)
- **langchain.com:** [pricing](https://www.langchain.com/pricing), [blog/series-c](https://www.langchain.com/blog/series-c), [state-of-agent-engineering](https://www.langchain.com/state-of-agent-engineering)
- **langfuse.com:** [pricing](https://langfuse.com/pricing), [blog/joining-clickhouse](https://langfuse.com/blog/joining-clickhouse), [docs/evaluation/scores/score-analytics](https://langfuse.com/docs/evaluation/scores/score-analytics), [resources/engineering/air-gapped-llm-observability](https://langfuse.com/resources/engineering/air-gapped-llm-observability)
- **learn.microsoft.com:** [en-us/azure/foundry/how-to/evaluate-results](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results), [azure/foundry/observability/how-to/evaluate-agent](https://learn.microsoft.com/azure/foundry/observability/how-to/evaluate-agent)
- **metr.org:** [blog/2026-11-20-q4-2026-capability-update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), [blog/2026-06-26-gpt-5-6-sol](https://metr.org/blog/2026-06-26-gpt-5-6-sol/)
- **mintlify.com:** [blog/mintlify-acquires-helicone](https://www.mintlify.com/blog/mintlify-acquires-helicone)
- **mordorintelligence.com:** [industry-reports/ai-agent-testing-and-validation-market](https://www.mordorintelligence.com/industry-reports/ai-agent-testing-and-validation-market)
- **neurips.cc:** [virtual/2026/173022](https://neurips.cc/virtual/2026/173022)
- **news.ycombinator.com:** [item](https://news.ycombinator.com/item?id=44194187)
- **nist.gov:** [caisi/ai-agent-standards-initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative)
- **occ.gov:** [news-issuances/bulletins/2026/bulletin-2026-13.html](https://occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html)
- **openai.com:** [index/why-we-no-longer-evaluate-swe-bench-verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/), [index/openai-to-acquire-promptfoo](https://openai.com/index/openai-to-acquire-promptfoo/)
- **patronus.ai:** [blog/announcing-our-50m-series-b](https://patronus.ai/blog/announcing-our-50m-series-b)
- **platform.claude.com:** [docs/en/about-claude/model-deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations), [docs/en/api/migration-2026-10-21](https://platform.claude.com/docs/en/api/migration-2026-10-21)
- **promptfoo.dev:** [blog/promptfoo-joining-openai](https://www.promptfoo.dev/blog/promptfoo-joining-openai/)
- **servicenow.com:** [docs/r/SRy58xeijUUqttfwLgfrHQ/PeDgPNRSbQ2ZGIIOAdiblw](https://www.servicenow.com/docs/r/SRy58xeijUUqttfwLgfrHQ/PeDgPNRSbQ2ZGIIOAdiblw)
- **sierra.ai:** [blog/simulations-the-secret-behind-every-great-agent](https://sierra.ai/blog/simulations-the-secret-behind-every-great-agent)
- **siliconangle.com:** [2026/09/15/ai-agent-certification-startup-aiuc-raises-40m-to-begin-auditing-frontier-models](https://siliconangle.com/2026/09/15/ai-agent-certification-startup-aiuc-raises-40m-to-begin-auditing-frontier-models/)
- **tanayshah.dev:** [blog/building-my-own-agent-eval-harness](https://tanayshah.dev/blog/building-my-own-agent-eval-harness/)
- **taubench.com:** [taubench.com](https://taubench.com/)
- **techcommunity.microsoft.com:** [blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392](https://techcommunity.microsoft.com/blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392)
- **techcrunch.com:** [2026/05/06/ai-evaluation-startup-braintrust-confirms-breach-tells-every-customer-to-rotate-sensitive-keys](https://techcrunch.com/2026/05/06/ai-evaluation-startup-braintrust-confirms-breach-tells-every-customer-to-rotate-sensitive-keys/)
- **testmuai.com:** [research/state-of-ai-in-quality-engineering](https://www.testmuai.com/research/state-of-ai-in-quality-engineering/)
- **vals.ai:** [benchmarks/terminal-bench-4-1](https://www.vals.ai/benchmarks/terminal-bench-4-1)

### Sources added on 29 December 2026

Read on 29 December 2026 (UTC). Aggregator and review sites are third-party and are used only where the text says so.

- **accel.com:** [jobs/scale-ai/evals-engineer-applied-ai](https://jobs.accel.com/companies/scale-ai/jobs/72061344-evals-engineer-applied-ai)
- **ai.engineer:** [orgs/scorecard](https://ai.engineer/orgs/scorecard)
- **aifunding.me:** [ai-agent-funding](https://aifunding.me/ai-agent-funding)
- **aitrendtool.com:** [tools/braintrust](https://aitrendtool.com/tools/braintrust)
- **anthropic.com:** [The 2026 State of AI Agents Report](https://resources.anthropic.com/hubfs/The%202026%20State%20of%20AI%20Agents%20Report.pdf)
- **arr.club:** [langchain](https://www.arr.club/langchain)
- **arxiv.org:** [html/2602.07150v2](https://arxiv.org/html/2602.07150v2), [html/2606.08960](https://arxiv.org/html/2606.08960), [pdf/2511.04133v2](https://arxiv.org/pdf/2511.04133v2)
- **atlan.com:** [how-enterprises-use-ai-agents](https://atlan.com/know/ai-agent/how-enterprises-use-ai-agents.md)
- **autogpt.net:** [ai-tool/braintrust-review](https://autogpt.net/ai-tool/braintrust-review/)
- **aws.amazon.com:** [marketplace/pp/prodview-vmzygmggk4gms](https://aws.amazon.com/marketplace/pp/prodview-vmzygmggk4gms)
- **cbinsights.com:** [company/confident-ai](https://cbinsights.com/company/confident-ai)
- **cfodive.com:** [finance-teams-ramp-agentic-ai-adoption-zapier-survey](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/)
- **cisco.com:** [acquisitions/galileo](https://www.cisco.com/site/us/en/about/corporate-development/acquisitions/galileo/index.html)
- **datatracker.ietf.org:** [draft-gruszka-signed-evaluation-receipts-04](https://datatracker.ietf.org/doc/html/draft-gruszka-signed-evaluation-receipts-04), [draft-schrock-agent-qualification-statements](https://datatracker.ietf.org/doc/draft-schrock-agent-qualification-statements/)
- **dev.to:** [what-enterprise-ai-procurement-teams-are-actually-asking-for-in-2026](https://dev.to/t49qnsx7qtkpanks/what-enterprise-ai-procurement-teams-are-actually-asking-for-in-2026-and-how-to-not-fail-the-rfp-2pd6)
- **developers.googleblog.com:** [agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga](https://developers.googleblog.com/en/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga/)
- **dir.texas.gov:** [AI Vendor Questions (Dec 2026)](https://dir.texas.gov/sites/default/files/2026-12/AI%20Vendor%20Questions.pdf)
- **docs.aws.amazon.com:** [bedrock-agentcore/latest/devguide/evaluations.html](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)
- **docs.hud.ai:** [platform/introduction](https://docs.hud.ai/platform/introduction)
- **docs.langchain.com:** [langsmith/pricing-faq](https://docs.langchain.com/langsmith/pricing-faq), [langsmith/changelog.md](https://docs.langchain.com/langsmith/changelog.md)
- **docs.nvidia.com:** [nemo/evaluator/tutorials/quality-gate.md](https://docs.nvidia.com/nemo/evaluator/tutorials/quality-gate.md)
- **enterprisedna.co:** [company/braintrust](https://enterprisedna.co/resources/ai-map/company/braintrust/)
- **feature.theinformation.com:** [lightspeed-backed-agent-evaluation-startups-back-back-rounds](https://feature.theinformation.com/newsletters/ai-agenda/lightspeed-backed-agent-evaluation-startups-back-back-rounds)
- **fourweekmba.com:** [nearly-1-in-3-new-yc-startups-pitch-an-ai-agent](https://fourweekmba.com/ai-nearly-1-in-3-new-yc-startups-pitch-an-ai-agent-up-from-17/), [new-ai-jobs](https://fourweekmba.com/new-ai-jobs/)
- **gartner.com:** [task-specific agents in 40% of enterprise apps](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025), [over 40% of agentic projects cancelled by 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), [reviews/amazon-bedrock-agentcore-evaluations](https://www.gartner.com/reviews/product/amazon-bedrock-agentcore-evaluations)
- **getmaxim.ai:** [product/agent-simulation-evaluation](https://www.getmaxim.ai/product/agent-simulation-evaluation)
- **github.com:** [harbor-framework/harbor](https://github.com/harbor-framework/harbor), [konica/agent-tutor/issues/347](https://github.com/konica/agent-tutor/issues/347)
- **harborframework.com:** [home](https://harborframework.com), [RewardHackBench](https://hub.harborframework.com/datasets/harbor/rewardhackbench/latest)
- **ietf.org:** [draft-abak-ai-evaluation-claim-preservation-01](https://www.ietf.org/ietf-ftp/internet-drafts/draft-abak-ai-evaluation-claim-preservation-01.html), [draft-thaha-scitt-agent-execution-evidence-01](https://www.ietf.org/archive/id/draft-thaha-scitt-agent-execution-evidence-01.html)
- **inspect.aisi.org.uk:** [CHANGELOG](https://inspect.aisi.org.uk/CHANGELOG.html), [setting-limits](https://inspect.aisi.org.uk/setting-limits.html)
- **judgmentlabs.ai:** [blogs/announcing-32m-led-by-lightspeed](https://www.judgmentlabs.ai/blogs/announcing-32m-led-by-lightspeed)
- **justainews.com:** [judgment-labs-raises-32m](https://justainews.com/ai-compliance/ai-development/judgment-labs-raises-32m-to-build-the-improvement-layer-for-ai-agents/)
- **langchain.com:** [resources/agent-evals](https://www.langchain.com/resources/agent-evals)
- **langfuse.com:** [blog/2026-05-31-langfuse-may-update](https://langfuse.com/blog/2026-05-31-langfuse-may-update), [handbook/.../clickhouse.md](https://langfuse.com/handbook/product-engineering/infrastructure/clickhouse.md)
- **learn.microsoft.com:** [azure/foundry/how-to/evaluate-results](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results)
- **primitivesai.substack.com:** [the-ai-agent-infrastructure-stack](https://primitivesai.substack.com/p/the-ai-agent-infrastructure-stack)
- **pypi.org:** [cigate](https://pypi.org/project/cigate/)
- **scworld.com:** [why-traditional-procurement-breaks-down-for-ai-risk-and-governance](https://www.scworld.com/perspective/why-traditional-procurement-breaks-down-for-ai-risk-and-governance)
- **siliconangle.com:** [braintrust-breaks-80m-series-b](https://siliconangle.com/2026/02/17/braintrust-breaks-80m-series-b-funding-round-become-observability-layer-ai/)
- **splunk.com:** [acquisitions/galileo](https://www.splunk.com/en_us/about-splunk/acquisitions/galileo.html)
- **techcrunch.com:** [vals-backed-by-andreessen-horowitz](https://techcrunch.com/2026/09/19/vals-backed-by-andreessen-horowitz-is-looking-to-become-the-gold-standard-for-ai-benchmarking/)
- **techtarget.com:** [Dynatrace-acquires-Arize-for-AI-agent-development](https://www.techtarget.com/it-strategy/news/366648773/Dynatrace-acquires-Arize-for-AI-agent-development)
- **thenewstack.io:** [raindrop-simulations-ai-agents](https://thenewstack.io/raindrop-simulations-ai-agents/)
- **thenextweb.com:** [raindrop-series-a-50m](https://thenextweb.com/news/raindrop-series-a-50m-crv-agent-failures-simulations), [coval-28m-series-a](https://thenextweb.com/news/coval-28m-series-a-voice-ai-testing)
- **wipfli.com:** [getting-to-know-aiuc-1-certification](https://www.wipfli.com/insights/articles/getting-to-know-aiuc-1-certification)
- **zapier.com:** [ai-agents-survey](https://zapier.com/blog/ai-agents-survey/)
- **zeltser.com:** [aiuc-1-cert](https://zeltser.com/aiuc-1-cert)
- **arize.com:** [resources/self-hosted-ai-observability](https://arize.com/resources/self-hosted-ai-observability/)
- **dev.to:** [beton/langfuse-pricing-teardown-2026](https://dev.to/beton/langfuse-pricing-teardown-2026-2pi9)
- **docs.braintrust.dev:** [admin/deployment](https://docs.braintrust.dev/admin/deployment/index)
- **docs.langchain.com:** [langsmith/self-hosted](https://docs.langchain.com/langsmith/self-hosted)
- **groundcover.com:** [ai-observability-evaluation-platforms-compared](https://www.groundcover.com/guides/ai-observability-evaluation-platforms-compared)
- **langfuse.com:** [handbook/chapters/monetization](https://langfuse.com/handbook/chapters/monetization)
- **randalolson.com:** [top-ai-evaluation-tools-for-enterprises-2026](https://randalolson.com/2026/02/20/top-ai-evaluation-tools-for-enterprises-2026)
- **splunk.com:** [blog/observability/ai-on-premises](https://www.splunk.com/en_us/blog/observability/ai-on-premises.html)
