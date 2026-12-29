# kensa: architecture

Requirements: `requirements.md`. Detailed design: `design.md`. Tasks: `tasks.md`. High-level design of the evidence
layer (agent contract, outcome sources, decision and evidence record): `hld.md`.

## 1. System context

```
                    ┌───────────────────────────────── kensa (federating harness) ─────────────────────────────────┐
  CLI · CI · MCP ──▶│ Runner ─▶ Router ─┬─▶ Local adapters (Mushin, coding agent, generic MCP/A2A agent)             │
  clients (other    │   │               └─▶ Provider client ──MCP──▶ Eval providers (agent-building eval,            │
  harnesses,        │   │                                            runtime eval, domain graders, other kensas)     │
  improvers)        │   ├─▶ Environment providers (temp world, unique namespace, repo checkout)                    │
                    │   ├─▶ Players (persona engine) ─┐                                                            │
                    │   ├─▶ Graders (code · rubric · judge · pairwise · human queue)                               │
                    │   │                              └─▶ Model lever (roles → profiles → backends: Ollama, large)     │
                    │   └─▶ Store (SQLite + transcript files) ─▶ Metrics ─▶ Reports · Viewer · Gates               │
                    │ MCP server (provider tools for kensa's own suites)                                            │
                    └───────────────────────────────────────────────────────────────────────────────────────────────┘
  Task packs (open, in repo)  ·  Private packs (out of repo: hosted-platform adapters, SOPs, twins, bindings)
```

kensa is a standalone evaluation endpoint: a CLI and an MCP server with a tool registry and dispatcher, plan-then-execute from
an objective, async jobs, one results schema, registrable custom tools. It is built local-first, and it plays three roles at once:

1. **Harness:** runs its own suites against local adapters.
2. **Federator:** runs tasks on eval providers through MCP and merges the results.
3. **Provider:** exposes its suites as an MCP eval provider, so other harnesses can federate it.

## 2. Components

| Component | Responsibility | Depends on | Req |
|---|---|---|---|
| Task model and loader | Parse and validate task packs; hash TaskSets; enforce criteria freeze | — | CORE-*, RUBRIC-03 |
| Runner | Plan a run (tasks × personas × k), schedule trials, resume, classify infra failures | Router, store | TRIAL-* |
| Router | Send each trial to a local adapter or a provider by the task's `executor` | Adapters, provider client | FED-02 |
| Adapters | Drive one agent family: start, send, snapshot, teardown; built_agent; run | Environment providers | ADAPT-* |
| Environment providers | Create and destroy a fresh environment per trial | Adapter-specific | TRIAL-02 |
| Player engine | Persona state machine (code), words from the `player` model, seeded | Model lever | PERS-* |
| Grader registry | Code checks, grounding, constraints, static, rubric items, pairwise, human queue | Model lever (judges) | GRADE-*, JUDGE-* |
| Rubric generator | Draft rubrics from task goals with family examples; freeze on review | Model lever (`rubric_author`) | RUBRIC-* |
| Adversarial generators | Weakness planner, attack personas, paraphrase, perturbation, injection, faults, difficulty | Model lever (`adversary`) | ADV-* |
| Model lever | Roles → profiles → backends; preflight; fallback; lease; fingerprint | Ollama, OpenAI-compatible, hosted APIs | MODEL-* |
| Provider client | MCP client for eval providers: discovery, capabilities, start/poll/cancel, fetch, normalise | MCP SDK | FED-* |
| MCP server | Provider tools over kensa's own suites | Store, runner | FED-06 |
| Store | Runs, trials, scores, fingerprints, provider identities; transcripts as files | SQLite | MET-*, FED-03 |
| Metrics | pass@1/@k/^k, intervals, consistency labels, cost and latency, denominators | Store | MET-* |
| Reports and viewer | JSON report, Markdown/HTML, local transcript viewer | Store | MET-04/05 |
| Gates | Baselines with ratchet, fingerprint match, gate rights | Store, calibration | SUITE-04, JUDGE-05 |
| Calibration | Silver label sets (large-model panel) now, human labels later; κ, audits, gate rights per (judge model, item kind) | Store, graders | JUDGE-03..05 |
| Planner | Objective (plain language or config) → reviewable plan: suites, graders, dimensions, k, profile, cost estimate, gates | Model lever (`planner`), suite catalog | PLAN-01..03, DIM-03 |
| Analyst | Plain-language questions → read-only store queries with cited ids | Model lever (`analyst`), store | PLAN-04 |
| Dispatcher and tool registry | Built-in task-shaped tools and registered custom tools; maps each to runner jobs | Runner, provider client | SVC-01..03 |
| Reliability profiler | k ≥ 8 trials, ICC, reliability surface (consistency × perturbation × faults), trajectory consistency | Runner, adversarial generators, metrics | REL-* |

## 3. Key flows

**Worker run (Mode B).** Loader validates the suite → runner plans tasks × k → for each trial: environment provider creates a
world → adapter runs the agent → snapshot → graders (code first, then judges) → score → teardown → store. Metrics and gates read
the store.

**Meta run (Mode A + nested B).** Trial: environment → player (persona) ↔ builder adapter until built or abandoned → build
graders → `built_agent` ref → for each frozen worker task: k nested worker trials on the ref (possibly on another provider) →
functional rate → teardown of every environment and the built agent.

**Federated run.** Config lists providers → discovery (`kensa.capabilities`) → tasks routed by `executor: provider:<id>` →
`kensa.start_run` on the provider → poll or subscribe → `kensa.get_results` → normalise → store with provider identity → local
graders may re-grade transcripts in Mode R → one report.

**Plan → execute → query (service flow).** Objective → planner proposes a plan (target, suites, graders, dimensions, k, profile,
estimate, gates) → user or CI confirms → dispatcher starts jobs (built-in and registered tools) → results in the standard schema
→ analyst answers plain-language questions with cited ids; gates return pass/fail.

**Retrospective (Mode R).** Select stored trials → apply graders (new rubric, new judge model, calibration) → grades tagged
`retrospective`, never mixed with live results.

## 4. Boundaries and trust

| Boundary | Rule |
|---|---|
| Player ↔ task data | The player sees only the persona and the task facts; no tools for files or the store. |
| Agent ↔ criteria | The agent never sees criteria, rubrics or reference outcomes. |
| kensa ↔ providers | Providers are untrusted for gating until they publish calibration; kensa applies its own gate rights. Credentials stay with the provider client config, never in the store. |
| Open ↔ private | Open packs in the repo; private packs by path. The pre-commit check guards open packs. |
| Local ↔ hosted models | `local` by default; hosted only with `allow_paid` and a cap; a redaction hook before hosted calls. |
| Network | stdio MCP by default; no listener beyond 127.0.0.1; any network transport needs a security review. |

## 5. Deployment shapes

| Shape | What runs where | Use |
|---|---|---|
| Laptop | kensa CLI + Ollama + local adapters; providers over stdio | Mushin development; P0 |
| Laptop + large models | Same, with the `large` profile (company model infrastructure, or the user's API keys) | Bigger judges, players and silver labelling |
| Federated | kensa connects to remote eval providers (each behind its own auth) | Agent-building eval + runtime eval in one report |
| Service (later) | kensa as a hosted provider/federator for a team | After a security review; out of P0 scope |

## 6. Technology choices

| Choice | Decision | Why |
|---|---|---|
| Language | Python 3.11 | Same as Mushin and the existing harnesses |
| Task format | YAML (authoring), JSON (stored, hashed) | Diffable; reviewable |
| Store | SQLite + JSONL transcript files | Local, zero-ops, queryable; a service shape can swap the backend later |
| Federation protocol | MCP tools (`kensa.*`) | Every agent platform already speaks it; works over stdio locally |
| Model backends | Ollama; Bedrock; Anthropic and OpenAI APIs with the user's keys; OpenAI-compatible HTTP | Local by default; large models through the company's infrastructure or the user's own keys |
| Viewer | Static HTML generated from the store | No server needed |
