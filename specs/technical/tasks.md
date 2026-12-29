# kensa: task list

Requirements: `requirements.md`. Architecture: `architecture.md`. Design: `design.md`. Each task names its requirements and
its done-check. Tests first; hermetic tests (no real model, no network). `[ ]` open · `[~]` partial · `[x]` done.

## P0 · Core, model lever, two task tracks

Two tracks share the core. Track A is local and hermetic (proves the core). Track B uses the hosted platform's evaluation SOPs
(proves nesting on a real builder). Track B's adapter and data live in a separate internal package, **KensaHostedPlatformPack**; nothing
from it is copied into this repo.

### Core (both tracks)

- [x] T0.1 Package skeleton (pyproject, CLI entry `kensa`, tests). Done: `kensa --help`; tests pass.
- [x] T0.2 Object schemas (CORE-01..05) as pydantic models; YAML/JSON round trip; TaskSet hashing. Done: schema tests.
- [x] T0.3 Task loader and validator: criteria present, polarity, dimension, meta worker_tasks. Done: invalid fixtures rejected.
- [x] T0.4 Model lever (MODEL-01..05): roles, `local` and `large` profiles, backends `ollama`, `bedrock`, `anthropic`, `openai`,
  `openai_compatible`; preflight; fallback; fingerprint entries; paid only with `allow_paid` + cap. Done: fake-server tests.
- [x] T0.5 Runner (TRIAL-01..06): plan tasks × k, trial lifecycle, infra classification and re-run, teardown always, no best-of.
- [x] T0.5a Dimensions on criteria; reports by dimension (DIM-01/02).
- [x] T0.6 Code graders (GRADE-01..03, 05, 06): state checks with a safe evaluator, transcript constraints, scoring and tiers.
- [x] T0.7 Store (SQLite + transcript files) and metrics (MET-01..03): pass@1, unbiased pass@k, pass^k, Wilson intervals,
  cost/latency with None, honest denominators.
- [x] T0.8 Reports (MET-04): JSON + Markdown + HTML; every failure links to its transcript.
- [x] T0.8a Minimal meta nesting (P0 subset of META-01..03; the rest stays P1): a meta trial yields a built-agent ref; its
  frozen worker tasks run on it k times; functional rate = built ∧ worker tasks pass^k; builder vs built-agent attribution.
- [x] T0.11 Security and data (SEC-01..03): stdio only, gitignored store, pre-commit identifier check on open packs.

### Track A · Mushin (open pack, local)

- [x] TA.1 Mushin worker adapter (ADAPT-01/02): temp-world environment with cleanup, explicit config, EVAL model class, snapshot.
- [~] TA.2 ~20 worker tasks from real Mushin failures: bench b01–b17 run phase (frozen checklists, code checks first), the
  "copy the signed ones" Automate case, public cases with end-state checks; each with a reference outcome.
- [x] TA.3 Mushin builder adapter (minimal): chat build SOP → agent ref, for the cross-builder check.

### Track B · Hosted platform (KensaHostedPlatformPack, internal)

- [x] TB.1 Create the KensaHostedPlatformPack package (same workspace); its README states the data rules (no account ids or real user
  text in files; bindings from local config; twins from a local path).
- [x] TB.2 Converter: the SOP benchmark dataset (40 rows) and the best strata of the hosted builder evaluation (coverage SOPs, guard/should-not rows, probes) →
  kensa meta tasks; worker tasks from `task_input_schema` / `taskInputParameters` and the `expected` values (code checks where
  structured; rubric items reported, not gated, until P1).
- [x] TB.3 Builder adapter: chat-builder channel (local server first), player turns, built-agent ref from the control plane.
- [x] TB.4 Worker adapter: start an execution of the built agent on a worker task's input, read the outcome from the system of
  record (execution status, outputs), keep the agent's claim apart.
- [x] TB.5 Environment provider: unique agent names per trial, owned resources only, sweep on teardown.
- [ ] TB.6 First live meta run on 5 SOPs (k=1 build, k=3 worker), then the 20–30 task set.

Status 2026-11-08: core, Track A and Track B code done (KensaEvalHarness a4b6c29+, KensaHostedPlatformPack 79b29dc). TA.2: 20 worker
tasks + 17 bench meta tasks; reference outcomes not yet added. Live: Mushin worker suite on `local`, k=3: pass@1 0.85
[0.74, 0.92], 17 consistent, 3 broken (1 grader bug fixed as v2; 2 real Mushin bugs: Act misrouted to Build, judgment filter
moved signed contracts). Open: `large` profile needs an account with model access; TB.6 live run; meta bench live run.

### Cross-check and exit

- [~] T0.12 First live runs: Track A on `local` (k=3) and on `large`; Track B on its live builder; the same 5–10 SOPs as meta
  tasks against both builders (hosted chat builder and Mushin's compiler).

Exit: pass@1 / pass@k / pass^k with intervals on ≥ 20 Mushin worker tasks and ≥ 20 hosted-platform meta tasks; every failure
links to a transcript; hermetic Track A runs; profile switch works; builder vs built-agent failures separated on Track B.

## P1 · Rubrics, judges, calibration

- [ ] T1.1 Rubric schema and generator (RUBRIC-01..04) with family example packs (email, report, plan, agent definition).
- [ ] T1.2 Judge (JUDGE-01/02): one item per call, unknown, evidence, panels.
- [ ] T1.3 Judge audit (JUDGE-03).
- [ ] T1.4 Silver labelling (JUDGE-04): `labeller` panel on `large`, majority labels, Fleiss' κ, judge κ vs panel, ≥ 50 items per kind; a review helper to spot-check and later add gold labels.
- [ ] T1.5 Gate rights (JUDGE-05) and their use in gates.
- [ ] T1.6 Viewer (MET-05) and consistency labels (MET-06).

Exit: content and grounding items have gate rights on the local judge; generated rubrics reviewed for all P0 tasks.

## P1 · Meta layer and personas

- [ ] T1.7 Persona schema and engine (PERS-01..04): code state machine, seeded perturbations, bounded facts; 8 archetypes.
- [ ] T1.8 Meta tasks, rest (META-04/05 in full): reference agents, full failure taxonomy, build-process metrics (questions vs
  needed, guardrails, grounding) — the minimal nesting is T0.8a.
- [ ] T1.9 Port the bench as meta tasks with nested worker tasks.

Exit: builder vs built-agent failures separated on the bench; functional rate with intervals.

## P1 · Federation

- [ ] T1.10 Provider tool schemas (FED-01) and a conformance suite.
- [ ] T1.11 Provider client: discovery, capabilities, start/poll/cancel, results, normalisation (FED-02/03/07).
- [ ] T1.12 Cross-provider nesting with opaque agent refs (FED-04); remote grading (FED-05).
- [ ] T1.13 kensa's own MCP server over stdio (FED-06); recursive federation test (kensa → kensa).
- [ ] T1.14 Trust rules for provider results (FED-08).
- [ ] T1.15 Service surface (SVC-01..05): task-shaped tools over `kensa.*`, job ids, standard results schema, custom tool
  registry and dispatcher, generic agent-endpoint adapter (MCP, A2A, HTTP), CI pass/fail. Done: conformance tests per tool.
- [ ] T1.19 Dimensions (DIM-01..03): dimension on every criterion; reports by dimension; coverage warnings. *(Start in P0 with
  DIM-01/02.)*
- [ ] T1.20 Planner and analyst (PLAN-01..04): objective → reviewable plan with estimate; confirmation; plain-language queries
  over the store with cited ids, read-only.
- [ ] T1.21 Reliability profiler (REL-01..03): k ≥ 8 defaults, ICC with interval, reliability surface.

Exit: one report with tasks from two providers, including a built agent from one evaluated by the other.

## P1 · Suites and CI

- [ ] T1.16 Suite kinds, graduation, saturation, broken-task flags, balance check (SUITE-01..03, ADV-05).
- [ ] T1.17 Baselines with ratchet, fingerprint match, mixed-judge refusal (SUITE-04); replay mode with stored requests
  (SUITE-05).
- [ ] T1.18 Mushin gate on kensa regression suites in replay mode; retire or wrap overlapping `evals/` suites.

## P2 · Adversarial and comparison

- [ ] T2.1 Generators (ADV-02): weakness planner, attack personas, paraphrase, perturbation, environment injection, faults.
- [ ] T2.2 Adaptive difficulty (ADV-03); findings → regression tasks (ADV-04).
- [ ] T2.3 Blind A/B protocol (ADV-06): matched cells, seeded packets, separate unblinding, two judges per cell.
- [ ] T2.4 Digital twins in private packs and twin fidelity (PERS-05).
- [ ] T2.5 Information-set data classes (FED-09).
- [ ] T2.8 Trajectory consistency and composition drift (REL-04); multi-agent checkpoints (MULTI-01/02).
- [ ] T2.9 Platform triggers on agent create, modify, deploy (PLAN-05).

## P2 · More adapters

- [ ] T2.6 Coding-agent adapter, meta and worker (ADAPT-04).
- [ ] T2.7 Hosted-platform providers in private packs (ADAPT-05), using the conformance suite.

## Evidence layer · POC

From `../business/brd.md` Part C and `requirements.md` §21. These come before the remaining P1 and P2 work.
Stage 0 needs no code (`../business/product_research.md` §9.1).

### Stage 0 · Test the problem

- [ ] E0.1 Experiment 1: 20 interviews with engineering leads at agent vendors, using the guide in
  `../business/product_research.md` §4.10. Done: notes for 20; pass bar 8 of 20.
- [ ] E0.2 Experiment 2: manual evidence reports for 5 teams from their existing results. Done: decisions or tests
  changed are recorded.

### Stage 1 · POC

- [ ] E1.1 Harbor importer, ATIF v1 and v2 (IMPORT-01). Done: fixture jobs import, with source versions kept.
- [ ] E1.2 Extend T0.7 metrics with the "similar tasks" view and the display labels (MET-06, MET-07); existing
  Wilson output unchanged. Done: the 17-of-20 fixture gives both views; 3/3 displays "all 3 passed".
- [ ] E1.3 Policy file and three-way decision (DEC-01, DEC-02, SUITE-04 margin). Done: overlap → "not enough evidence".
- [ ] E1.4 Integrity flags and the hacked-trial rule with a sensitivity view (INTEG-01, INTEG-02). Done: fixture flip
  highlighted.
- [ ] E1.5 Signed evidence record, export and offline verify (REC-01). Done: tampering fails.
- [ ] E1.6 `store/` gitignored (SEC-03). Done: `.gitignore` contains `store/`.
- [ ] E1.7 Experiment 3 (ten outside users, time to first report) and Experiment 8 (three reviewers). Done: results
  recorded against the pass and kill bars.

### Stage 2 · Pilots

- [ ] E2.1 Inspect importer (IMPORT-02).
- [ ] E2.2 Human-labelled calibration with gate-right expiry (JUDGE-04, JUDGE-05 as changed).
- [ ] E2.3 Knowledge-base pipeline with provenance (KB-01, KB-02).
- [ ] E2.4 Live agent contract `kensa.agent/v1`, `outcome_source`, state endpoints and session limits (AGENT-01 to
  AGENT-03), with a simulated test CRM, billing and ticketing pack for the first domain.

## Open questions

| Question | Needed by |
|---|---|
| Should the task-shaped tools be the only public surface (and `kensa.*` internal), or both public? | T1.10, T1.15 |
| Which large models form the silver panel (families available on the company infrastructure) | T1.4 |
| When to add gold (human) labels, and for which item kinds first | after T1.4 |
| How Mushin depends on kensa (path, or a published package) | T0.9 |
