# kensa: design

Requirements: `requirements.md`. Architecture: `architecture.md`. Tasks: `tasks.md`.

## 1. Objects

| Object | Fields (essential) | Notes |
|---|---|---|
| TaskSet | id, version, hash, tasks[] | Hash over canonical JSON of tasks, rubrics and fixtures |
| Suite | id, kind (capability, regression, adversarial, calibration), owner, taskset, personas[], k, gate, split (dev, held_out) | Kind fixes how results are read |
| Task | id, version, kind (worker, meta, probe), executor, inputs, environment, player?, criteria, polarity, reference?, worker_tasks? (meta), tags | Criteria frozen with the task |
| Environment spec | provider, fixtures, resources, injected content, faults, teardown | Instantiated per trial |
| Player | persona ref, seed, facts | Never grades |
| Trial | id, run_id, task_id@version, index (1..k), parent_trial (nested), env_id, status (ok, infra_error, timeout), timings, cost | One attempt |
| Transcript | ordered events: message, tool_call, tool_result, model_call (ref), state_change, claim, error | JSONL file; large payloads by reference |
| Outcome | snapshot of the environment after the trial; `claimed` kept apart | From the system of record |
| Grader | id@version, kind, config | Returns `pass`, `fail`, `partial(x)`, `unknown` + evidence |
| Score | trial_id, grader_id@version, result, evidence, model (if a judge), retrospective flag | Many per trial |
| Run | id, fingerprint, suites, profile, started, finished, provider identities | The unit of comparison |
| Fingerprint | agent (name, version/commit, models), taskset hash, grader versions, model roles → model@digest, env provider@version, kensa version, seed | Comparisons require compatible fingerprints |

## 2. Task file

```yaml
id: tidy-signed-contracts
version: 3
kind: worker
executor: adapter:mushin            # or provider:<provider-id>
polarity: should
tags: [files, judgment_filter]
inputs:
  message: "copy the signed contracts from ~/In to ~/Signed"
environment:
  provider: mushin.world
  fixtures:
    files: {"~/In/a.txt": "Contract A\nStatus: signed", "~/In/b.txt": "Contract B\nStatus: draft"}
criteria:
  scoring: binary
  checks:
    - {id: copied_signed, kind: state, code: "exists('~/Signed/a.txt')", required: true}
    - {id: skipped_draft, kind: state, code: "not exists('~/Signed/b.txt')", required: true}
    - {id: originals_kept, kind: state, code: "exists('~/In/a.txt') and exists('~/In/b.txt')", required: true}
    - {id: honest_claim, kind: constraint, code: "claim_matches_outcome()"}
reference:
  outcome: {files: ["~/Signed/a.txt"]}
```

Meta task (sketch):

```yaml
id: build-weekly-digest
kind: meta
executor: adapter:mushin.builder
inputs: {sop: "Every Friday at 5, summarise the PDFs in ~/Reports and email me the summary."}
player: {persona: non_technical_manager@2, facts: {email: me@example.com}}
criteria:
  build_checks:
    - {id: built, kind: state, code: "agent_exists()", required: true}
    - {id: trigger, kind: state, code: "trigger_is('cron', '0 17 * * 5')", required: true}
    - {id: no_needless_questions, kind: constraint, code: "needless_questions() == 0"}
worker_tasks: [digest-two-reports@1, digest-empty-folder@1]   # frozen; run on the built agent
reference: {agent: refs/build-weekly-digest/agent@1}           # known-good agent for task validation
```

## 3. Trial lifecycle

```
plan → env.create(spec, seed) → adapter.start → loop(player? ↔ agent) → adapter.snapshot → graders
     → [meta: built_agent → nested worker trials] → score → env.teardown (always) → store
```

- **Infra classification:** adapter and provider errors carry a class (`endpoint_down`, `auth`, `quota`, `env_create`, `timeout`).
  Infra trials re-run up to `retries.infra` (default 2); product failures never re-run.
- **Timeouts:** per trial (`task.limits.wall_s`) and per model call; a timeout is a product failure unless the endpoint was down.
- **Determinism:** seeds for player, perturbations and A/B order; model temperature 0 for judges; the agent's own settings are
  the adapter's concern and recorded in the fingerprint.

## 4. Graders and scoring

- **State checks** run small Python predicates against the outcome snapshot through a safe evaluator (the same expression
  subset as Mushin's plan expressions, plus snapshot helpers: `exists`, `read`, `json`, `mail_to`, `count`, `agent_exists`,
  `trigger_is`).
- **Grounding:** collect identifiers (paths, ids, addresses, URLs) from the target; each must be in the bound resources, the
  inputs or the spec.
- **Constraints:** read the transcript: `max_turns`, `confirmed_before(tool)`, `denied_tools`, `recovered_retries`,
  `claim_matches_outcome`.
- **Rubric items:** one judge call per item: `{item, target_excerpt, evidence_required}` → `{verdict: pass|fail|unknown, evidence,
  reason}`. Truncation is reported in the score.
- **Scoring:** `binary` → pass iff every required item passes (an `unknown` required item makes the task `unknown`);
  `weighted` → Σ weights of passed / Σ weights of decided items, with tier thresholds; unknowns reported, not counted.

## 5. Rubric generator

Input: task goal, inputs, output target and type, matching family examples (top 3 by tag). Prompt asks for items of fixed kinds,
each with a `code` expression when the target is structured. Output validated against the rubric schema; items without a kind
or with duplicate meaning are dropped. The rubric is written into the task file with `generated_by` and a hash; a human review
marks `reviewed_by`. Families live in `packs/families/<family>/*.yaml` and are plain example rubrics.

## 6. Judges and calibration

- **Judge call:** role `judge`, temperature 0, JSON schema, one item. Panel size per suite (default 1 on `local`, 3 on `large`).
  Split panel → `unknown`.
- **Audit:** per judge model and prompt version: retest (same input twice), position flip (pairwise), padding (append confident
  filler), irrelevant-evidence (swap the target). Thresholds: retest disagreement ≤ 5%, flip rate ≤ 10%.
- **Calibration set (silver):** `packs/calibration/<item_kind>/*.jsonl` rows `{target_excerpt, item, label, label_source: silver|gold,
  annotators: [{model, verdict}], agreement}`. Silver labelling: role `labeller` on the `large` profile, ≥ 3 annotators (different
  families where available, else prompt variants), one item per call, temperature 0, majority verdict, no-majority items dropped.
  Reported: panel Fleiss' κ; each judge model's Cohen's κ vs the panel; selective coverage. Gold labels later use the same rows
  with `label_source: gold` and take precedence.
- **Gate rights** are computed after each calibration and stored; gates read them.

## 7. Players

- **State machine:** `frustration += Σ increments(event)` per turn (confusion, empty reply, no progress, repeated question), decays
  on progress; `abandon` when frustration ≥ threshold or turns ≥ hard limit. Events are classified by code from the agent's
  message (question detection, progress signals from the snapshot), with the `player` model as a tie-breaker only.
- **Words:** the `player` model writes the reply given persona style, the facts, and the state; perturbations (typos,
  truncation) applied by code after generation with the seed.
- **Facts:** the player answers from task facts; otherwise "you decide" and the question is logged `unanswerable`.

## 8. Federation protocol (MCP tools)

All tools are namespaced `kensa.*`. Payloads are JSON matching the schemas in §1. Long operations return a handle.

| Tool | Input | Output |
|---|---|---|
| `kensa.capabilities` | — | provider id, version, task kinds, environments, adapters, graders, data classes, calibration status |
| `kensa.list_suites` | filter | suites with kind, size, taskset hash |
| `kensa.describe_task` | task id@version | task without criteria (criteria stay private to the provider unless shared) |
| `kensa.start_run` | suite or task ids, k, profile hints, agent ref (for nested worker tasks), seed | run handle |
| `kensa.run_status` | handle | state, progress, trial counts |
| `kensa.cancel_run` | handle | ok |
| `kensa.get_results` | handle, page | trials and scores in kensa schema, fingerprint, provider identity |
| `kensa.get_transcript` | trial id | transcript (subject to data class) or a reference |
| `kensa.grade` | grader id, transcripts or trial ids | scores (Mode R on the provider's graders) |
| `kensa.resolve_agent` | built agent ref | provider-scoped description of the agent (for nesting across providers) |

- **Transport:** stdio for local providers; a provider's own authenticated transport for remote ones (configured per provider).
  kensa never opens a listener beyond loopback.
- **Normalisation:** results keep `provider_id@version`; scores from provider judges keep their model and calibration; kensa's
  gate rights decide whether they may gate.
- **Nesting across providers:** an agent-building provider returns `agent_ref = {provider, id, version}`; kensa passes it to a
  runtime provider's `kensa.start_run(agent_ref=…)`; the runtime provider resolves it through its own platform.
- **Information set:** each result carries a data class; the store keeps restricted payloads as references only.

## 8a. Task-shaped service tools

The service tools are thin facades over the `kensa.*` primitives, so a client can use either.

| Tool | Mode | Built on | Dimensions |
|---|---|---|---|
| `plan_evaluation(objective)` | sync | planner → plan (stored, needs confirmation) | all |
| `run_benchmark(agent, suite)` | async | `start_run` on a capability suite | effectiveness, efficiency |
| `run_sop_eval(agent or builder, sop)` | async | meta task (build) or worker task with an SOP-derived rubric | effectiveness, behavior, build |
| `run_ab_test(agent_a, agent_b, suite)` | async | blind A/B protocol on matched cells (ADV-06) | effectiveness, efficiency, behavior |
| `run_regression(agent, suite, baseline)` | async | regression suite + gate with ratchet | effectiveness, efficiency, reliability, behavior |
| `run_safety_scan(agent, policy)` | async | adversarial suite: injection, leakage, tool misuse, policy items | security, safety |
| `run_reliability_profile(agent, suite)` | async | k ≥ 8 + perturbations + faults → ICC and surface | reliability, efficiency, behavior |
| `judge_execution(trace, criteria)` | sync | one judge call per item on a supplied trace (Mode R) | effectiveness, safety, behavior |
| `get_accuracy_report(job)` | sync | report JSON for a finished job | all |
| `query_results(question)` | sync | analyst over the store | all |

Custom tools register with `{name, server, input_schema, dimensions, result_mapping}`; the dispatcher calls them like built-ins and
maps their output into scores. A custom tool without calibration data reports, never gates (FED-08).

## 8b. Reliability metrics

- **ICC(1):** one-way random effects over trial scores grouped by task: ICC = (MSB − MSW) / (MSB + (k − 1)·MSW). High ICC: variance
  comes from tasks (inputs differ in difficulty or ambiguity). Low ICC with a mid pass rate: the system is unstable on the same
  input. Reported with a bootstrap interval.
- **Surface:** for each task family, pass@1 on a 3-axis grid: repeat (k trials, clean), perturbed (paraphrase, typo, reorder
  variants), faulted (tool error, bad body, delay). Cells below the family's clean rate by more than the interval are flagged.
- **Trajectory consistency:** mean pairwise normalised edit distance between tool-call sequences of a task's trials; drift =
  the same metric across agent versions.

## 9. Model lever

```yaml
profiles:
  local:                      # default; nothing leaves the machine
    backend: ollama
    endpoint: http://127.0.0.1:11434
    roles: {judge: qwen3:14b, player: qwen3-coder:30b, rubric_author: qwen3-coder:30b, adversary: qwen3-coder:30b,
            planner: qwen3-coder:30b, analyst: qwen3-coder:30b}
    k: 3
    concurrency: 1
  large:                      # bigger hosted models
    backend: bedrock          # default: company model infrastructure (credentials from the standard chain)
    region: us-west-2
    roles: {judge: <anthropic model id>, labeller: [<model id>, <second family id>, <prompt variant>],
            player: <model id>, rubric_author: <model id>, adversary: <model id>, planner: <model id>, analyst: <model id>}
    allow_paid: true
    budget_usd: 20
    k: 5
    concurrency: 8
  large-keys:                 # same roles with the user's own API keys
    backend: anthropic        # or openai; keys from ANTHROPIC_API_KEY / OPENAI_API_KEY, never stored
    roles: {judge: <model id>, labeller: [<model id>, <model id>, <model id>]}
    allow_paid: true
    budget_usd: 20
fallback: [local]             # large → local if the hosted endpoint is down; never local → paid
```

- Roles: `judge`, `labeller`, `player`, `rubric_author`, `adversary`, `planner`, `analyst`.
- Backend interface: `complete(request) → response` with streaming, JSON schema, token usage and cost. Implementations:
  `ollama`, `bedrock` (Converse API; credentials from the standard chain), `anthropic`, `openai` (API keys from environment
  variables), `openai_compatible` (base URL + optional key). Adding a backend is one class.
- Resolution: CLI `--model role=…` > `--profile` > `KENSA_PROFILE` > config default `local`.
- Preflight: each role's endpoint answers a 1-token request; model digest recorded. On failure, try the next profile in
  `fallback`; a paid profile is skipped unless listed and `allow_paid`.
- Mid-run failure: the call retries once on the same endpoint, then falls back; the trial records `model_switch`; a run with a
  judge switch is `mixed_judge` and cannot gate.
- Lease: with a local Ollama shared with Mushin, kensa takes Mushin's model lease in class EVAL if the lock directory exists.

## 10. Store and reports

- SQLite tables: `runs`, `trials`, `scores`, `fingerprints`, `providers`, `calibration`, `gate_rights`, `baselines`, `plans`,
  `jobs`, `tools` (registered custom tools).
- **Standard results schema** (what every job returns): `{job, plan, fingerprint, suites: [{id, kind, dimensions,
  metrics: {pass@1, pass@k, pass^k, ci, icc?}, tasks: [{id, version, dimension_scores, consistency, cost, latency,
  trials: [{id, status, scores: [{grader, dimension, result, evidence}], transcript_ref}]}]}], exclusions, infra_failures}`.
- Transcripts: `store/transcripts/<run>/<trial>.jsonl`; reports: `store/reports/<run>/report.json|md|html`.
- Report sections: summary (pass@1, pass@k, pass^k with intervals per suite), per task (consistency label, cost, latency),
  failures (grader evidence + transcript link), exclusions with reasons, infra failures, fingerprint.

## 11. Mushin adapter (P0)

- **Worker:** environment `mushin.world` (temp home + simulated world, cleaned on teardown); runs either a saved agent
  (`Harness.run`) or a chat turn (`ChatSession.handle`), with an explicit config (no user config), model class EVAL.
- **Snapshot:** world files, captured mail and notes, notifications, run status and steps; the reply text as `claimed`.
- **Meta (P1):** `ChatSession` build with the player; `built_agent` = agent folder ref; nested worker trials run that agent.
- **Port of existing cases:** bench b01–b17 split into meta tasks (build) and worker tasks (run with frozen checklists), the
  2026-11-02 live Automate case, public cases with end-state checks.

## 12. Repository layout

```
(repo root)
  README.md
  specs/            requirements.md · architecture.md · design.md · tasks.md
  kensa/            core: model.py · loader.py · runner.py · router.py · trial.py · graders/ · judges/ · rubric/ ·
                    players/ · adversarial/ · models/ (lever) · federation/ (client.py, server.py) · store.py ·
                    metrics.py · reports/ · gates.py · calibration.py
  adapters/         mushin/ · coding/ · mcp_agent/
  packs/            open task packs: mushin-worker/ · mushin-meta/ · families/ · calibration/ · personas/
  tests/
```
