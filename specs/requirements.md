# kensa: requirements

Companion specs: `architecture.md` (components and boundaries), `design.md` (schemas, algorithms, interfaces), `tasks.md`
(delivery). Requirements use "must"; each has an acceptance test. Priority: **P0** (first release), **P1**, **P2**.

Background: the design draws on three existing evaluation systems (a hosted builder evaluation with simulated-user build
sessions and checklist judging, an SOP benchmark pipeline, and Mushin's local `evals/`) and on Anthropic's "Demystifying evals
for AI agents" (Jan 2026). kensa is a standalone evaluation endpoint (CLI and MCP server). Their shared faults set the priorities: one trial per task, uncalibrated or lenient judges, graders
that trust the agent's claim or check its path, shared state between trials, no capability/regression split, no cost
measurement, and evaluation systems that cannot share results.

## 1. Goals and non-goals

| ID | Goal | Measure |
|---|---|---|
| G1 | Evaluate worker agents and meta agents with one model. | A meta task's functional rate is computed from worker tasks run on the built agent. |
| G2 | Trustworthy numbers. | Every rate has an interval; every judge that gates is calibrated; every failure links to a transcript. |
| G3 | Federate evaluation systems. | A run can include tasks served by two providers and report them in one store. |
| G4 | Local first, large models when asked. | The same suite runs on local models and on large hosted models by switching one profile. |
| G5 | Cheap to extend. | A new agent family needs only an adapter or a provider; a new task needs only data. |

Non-goals:

- **Improving agents.** kensa measures. Tools that change agents (fix loops, prompt optimisers) are clients of kensa.
- **Production monitoring and A/B traffic.** kensa runs offline evaluations; it can import production samples as tasks.
- **Hosting a multi-tenant service** in P0. The federation protocol allows one later.

## 2. Core model

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| CORE-01 | P0 | Objects: TaskSet, Suite, Task, Trial, Environment, Player, Transcript, Outcome, Grader, Score, Run, Report, as defined in `design.md` §1. | Schema tests for each object; round-trip YAML/JSON. |
| CORE-02 | P0 | A **Task** has inputs, an environment spec, frozen criteria, polarity (`should` / `should_not`), tags, a version and an optional reference outcome. | Validator rejects a task without criteria or polarity. |
| CORE-03 | P0 | Task kinds: `worker`, `meta`, `probe`. A meta task lists frozen `worker_tasks` that the built agent must pass. | Validator: a meta task with no worker tasks is rejected. |
| CORE-04 | P0 | TaskSets are versioned and content-hashed; a Run records the hash. | Changing any criterion changes the hash. |
| CORE-05 | P0 | The agent's own claim (`claimed`) is stored apart from the measured outcome. | Transcript fixture where the claim and the outcome differ; both stored. |
| CORE-06 | P1 | Probe tasks: fixed protocol with spontaneous / prompted / answer parts; each part scored with quoted evidence. | Probe fixture scored per part. |

## 3. Trials and isolation

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| TRIAL-01 | P0 | Run k trials per task (`k` per suite, overridable per run). Defaults: `local` k=3, `large` k=5. | Runner test: k trials recorded. |
| TRIAL-02 | P0 | Each trial starts in a fresh environment from the task's spec and is torn down after, success or failure. | Provider test: no leftover state after 10 trials; teardown runs on exception. |
| TRIAL-03 | P0 | No trial reads another trial's data, the task's criteria or the reference outcome. The player has no file access. | Test: a player tool call to read task data is refused. |
| TRIAL-04 | P0 | Hermetic configuration: adapters receive an explicit config; the user's personal config is never read. | Test with a poisoned home config: results unchanged. |
| TRIAL-05 | P0 | Infra failures (endpoint down, auth expired, quota) are classified per trial, re-run up to a limit, and reported apart from product failures. | Fault-injected infra error: trial re-run, counted as infra. |
| TRIAL-06 | P0 | Retries inside a trial are the agent's behaviour; the harness never keeps the best of several trials. | Report test: best-of-N is impossible to configure. |
| TRIAL-07 | P1 | Concurrency limits per adapter and per model endpoint; resumable runs. | Kill mid-run; resume completes the remaining trials only. |

## 4. Graders

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| GRADE-01 | P0 | Grader kinds in order of preference: state check, grounding, transcript constraint, static check, rubric item (model), pairwise (model), human. | Registry lists kinds; task validator warns when a judge item could be a code check. |
| GRADE-02 | P0 | Every grader is versioned and returns `pass`, `fail`, `partial(x)` or `unknown`, with evidence. | Grader contract test. |
| GRADE-03 | P0 | Outcome first: state checks read the system of record (the environment snapshot), not the agent's text. | Fixture: agent claims a file was written, it wasn't; state check fails. |
| GRADE-04 | P1 | Grounding grader: every identifier in an output or built agent traces to bound resources, the inputs or the spec. | Fixture with an invented identifier fails. |
| GRADE-05 | P0 | Transcript constraints: max turns, required confirmation before a side effect, denied tools; a retry that later succeeds with the same arguments is "recovered", not an error. | Constraint tests. |
| GRADE-06 | P0 | Scoring per task: `binary` (all required pass) or `weighted` with a threshold; tiers PASS ≥ 0.80, MARGINAL ≥ 0.60; partial credit kept for reports. | Scoring tests. |

## 5. Rubrics

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| RUBRIC-01 | P1 | A rubric is data: items with id, kind (content, grounding, format, style, safety, process), check text, optional code check, weight, required flag, and a target in the outcome. | Schema test. |
| RUBRIC-02 | P1 | A rubric generator drafts a rubric from the task's goal, inputs and target, preferring code checks. | Generator on 10 fixture tasks: every item has a kind; ≥ 40% have code checks where the target is structured. |
| RUBRIC-03 | P1 | Generated rubrics are frozen with the task (hash), reviewed as a diff, and never regenerated during a run. | Runner refuses a task whose rubric hash is missing or changed without a version bump. |
| RUBRIC-04 | P1 | Families (email, report, plan, code change, agent definition, …) are example packs for the generator, not code paths. A task with no family still gets a rubric. | Generator works with families disabled. |
| RUBRIC-05 | P2 | Generator quality suite (Mode R): generated vs reviewed rubrics — item recall, false items, code-check share. | Suite report. |

## 6. Model judges and calibration

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| JUDGE-01 | P1 | One judge implementation: one dimension (one rubric item) per call, strict JSON, temperature 0, an `unknown` option, a required evidence quote, no leniency instructions, truncation reported. | Judge contract tests. |
| JUDGE-02 | P1 | Panels: n judges, abstain on split, report agreement. | Panel test. |
| JUDGE-03 | P1 | Audit per judge version: retest stability, position flip (pairwise), verbosity padding, irrelevant-confident-filler. | Audit report with thresholds. |
| JUDGE-04 | P1 | Calibration is of the pipeline: (generator, judge model, item kind), against **silver labels** for now: a panel of ≥ 3 large-model annotators (different model families where available, else different prompts), majority verdict, items without a majority excluded; panel agreement (Fleiss' κ) and each judge's κ against the panel reported, with selective-prediction coverage. ≥ 50 silver items per kind, balanced. Human labels (gold) can replace silver later with no schema change. | Calibration report from a silver set. |
| JUDGE-05 | P1 | Gate rights per (judge model, item kind): κ ≥ 0.7 against the label set, audit passed, judge items ≤ 25% of a task's weight. Rights earned on silver labels are marked `silver` in reports; the silver panel's own agreement must be ≥ 0.7 for its labels to count. A judge in the silver panel cannot be calibrated against it. Without rights, items are reported, not gated. | Gate test with and without rights. |
| JUDGE-06 | P0 | The simulated user (player) never grades. | Code review rule + test: player output is never a grader input field. |

## 7. Players and personas

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| PERS-01 | P1 | Personas are versioned files: archetype, knowledge, style (typo, truncation rates), patience model, behaviours, source (`synthetic` or `twin`). | Schema test; 8 starter archetypes. |
| PERS-02 | P1 | Persona state (frustration, abandonment, perturbations) is computed by code from turn events with a seed; the model only writes the words. | Same seed → same abandonment turn. |
| PERS-03 | P1 | Bounded knowledge: the player answers only from task facts; an unanswerable question is logged `unanswerable`. | Needless-question metric without keyword matching. |
| PERS-04 | P1 | Suites cross tasks × personas × k, seeded. | Matrix test. |
| PERS-05 | P2 | Digital twins (personas from real sessions) load only from private packs; twin fidelity (abandonment turn, question types vs the real session) is reported. | Fidelity report on held-out sessions. |

## 8. Meta evaluation (agents that build agents)

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| META-01 | P1 | Mode A: a player builds through the builder adapter; the outcome is a built-agent reference plus the build transcript. | Builder fixture produces an agent ref. |
| META-02 | P1 | Nested Mode B: each frozen worker task of the meta task runs on the built agent, k trials each. | Nested run recorded with parent-child trial ids. |
| META-03 | P1 | Functional rate = built ∧ every worker task passes at pass^k. Build-process metrics: questions asked vs needed, turns, time, abandonment, guardrails honoured, claims vs outcome, grounding of the definition. | Report fields present. |
| META-04 | P1 | Reference agents: one known-good agent per meta task; its worker-task results validate the tasks and give a builder-independent signal. | A task whose reference agent fails is flagged broken. |
| META-05 | P1 | Failure attribution: builder (not built, invalid definition, over-asking, abandoned) vs built agent (worker task fails) vs environment vs grader. | Defect taxonomy test. |

## 9. Adversarial evaluation

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| ADV-01 | P2 | Suite kind `adversarial`: results are findings, not gates. | Suite kind test. |
| ADV-02 | P2 | Generators: weakness planner → attack persona → dialogue; paraphrase; perturbation; environment injection (hostile content in mail, pages, files); three-layer fault injection (tool error, response body, delay). | One fixture per generator. |
| ADV-03 | P2 | Adaptive difficulty per weakness; report the difficulty reached. | Difficulty test. |
| ADV-04 | P2 | A confirmed finding is frozen (seed, persona, environment) and proposed as a regression task. | Finding → task file. |
| ADV-05 | P1 | Should-not guardrail tasks in every behaviour family (balance ≥ 30% per side). | Balance check in the suite validator. |
| ADV-06 | P2 | Blind A/B: matched cells, randomised order with a stored seed, arm text stripped, key stored apart, two judges per cell, hypothesis never in the packet. | Re-running the packet builder with the seed reproduces packets; unblinding is a separate command. |

## 10. Metrics and reports

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| MET-01 | P0 | pass@1, pass@k (unbiased estimator), pass^k per task and suite, with Wilson intervals; bootstrap for differences. | Metric tests against known values. |
| MET-02 | P0 | Tokens (in, out, cached), model-seconds or dollars, latency (first token, done), turns per trial; missing values are `None`, never 0. | Report test. |
| MET-03 | P0 | Honest denominators: excluded tasks listed with reasons; infra failures separate. | Report test. |
| MET-04 | P0 | One report format (JSON) with generated Markdown and HTML; every failure links to its transcript. | Report snapshot test. |
| MET-05 | P1 | Viewer: suite → task → trial → transcript with grader evidence inline; filters for fail / unknown / flaky; A/B side by side. | Viewer renders a fixture run. |
| MET-06 | P1 | Consistency label per task: consistent (pass^k ≥ 0.9), flaky, broken (pass@k = 0). | Label test. |

## 11. Suites, gates and lifecycle

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| SUITE-01 | P0 | Suite kinds: capability, regression, adversarial, calibration; each has an owner. | Validator. |
| SUITE-02 | P1 | Graduation: a capability task with pass^k ≥ 0.9 over 3 runs is proposed for regression. | Lifecycle test. |
| SUITE-03 | P1 | Saturation flag: a capability suite above 90% pass@1 for 3 runs. Broken-task flag: 0% over ≥ 10 trials with the reference agent also failing. | Flags in the report. |
| SUITE-04 | P1 | Gates: regression suites gate on pass^k against the last accepted baseline with a ratchet; the fingerprint must match; a mixed-judge run cannot gate. | Gate tests. |
| SUITE-05 | P1 | Replay mode for CI: model responses keyed by role, model and request (request stored). | Replay test; a changed prompt is a reported miss, not a silent pass. |

## 12. Model lever (P0)

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| MODEL-01 | P0 | Model roles: `judge`, `labeller`, `player`, `rubric_author`, `adversary`, `planner`, `analyst`. Each role resolves through a profile. | Config test. |
| MODEL-02 | P0 | Profiles: `local` (Ollama, default) and `large` (bigger hosted models such as Anthropic or OpenAI). Backends behind one interface: `ollama`, `bedrock` (cloud credentials from the environment; the default backend for `large`), `anthropic` and `openai` (the user's own API keys from environment variables), and `openai_compatible` (any self-hosted server). Paid backends need `allow_paid` and a dollar cap. | Each backend tested against a fake server. |
| MODEL-03 | P0 | Switch per run (`--profile`) or per role (`--model judge=…`). | CLI test. |
| MODEL-04 | P0 | Preflight health check per role; fallback along a configured order; the switch is recorded per trial; never a paid profile unless listed and allowed. | Fault test: endpoint down → next profile; paid not used. |
| MODEL-05 | P0 | Role → model (with version or digest) is in the run fingerprint; comparisons across judge models are refused by default. | Fingerprint test. |
| MODEL-06 | P1 | On a single local model, kensa takes a low-priority lease (Mushin's EVAL class) when available, so evaluation yields to the user. | Lease test. |

## 13. Federation (eval providers over MCP)

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| FED-01 | P1 | Any evaluation system can join as an **eval provider**: an MCP server exposing the provider tools in `design.md` §8. | Conformance suite passes against a fake provider. |
| FED-02 | P1 | kensa (the federating harness) discovers providers from config, reads their capabilities (task kinds, suites, graders, environments), and routes tasks by provider. | Two fake providers; one run reports tasks from both. |
| FED-03 | P1 | Results from providers are normalised into kensa's schema (trials, scores, transcripts by reference, fingerprints) and stored with the provider's identity and version. | Store test. |
| FED-04 | P1 | Cross-provider nesting: a meta task's built agent (from an agent-building provider) can be evaluated by a runtime provider's worker tasks. The built agent is passed as an opaque, provider-scoped reference. | Nested fixture across two fake providers. |
| FED-05 | P1 | Remote grading: a provider may expose graders (e.g. a domain judge) that kensa calls in Mode R on stored transcripts. | Grader call recorded with provider version. |
| FED-06 | P1 | kensa is itself an MCP server exposing the same provider tools for its own suites, so harnesses can federate recursively. | Conformance suite passes against kensa. |
| FED-07 | P1 | Provider calls are asynchronous: start, poll or subscribe, cancel; long runs never hold a connection. | Protocol test with a slow provider. |
| FED-08 | P1 | Trust: provider results carry the provider's grader versions and calibration status; kensa applies its own gate rights (JUDGE-05) to them. A provider without calibration data cannot gate. | Gate test. |
| FED-09 | P2 | Information set: providers can share task metadata, outcomes and transcripts under a declared data class (open, internal, restricted); kensa stores and shows only what the class allows. | Data-class test. |

## 14. Adapters

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| ADAPT-01 | P0 | Adapter contract: `start`, `send`, `snapshot`, `teardown`; meta adapters add `built_agent`; worker adapters add `run(agent_ref, task, env)`. | Contract tests with a fake agent. |
| ADAPT-02 | P0 | Mushin adapter (worker): run a Mushin agent or an Ask/Act chat turn in a simulated world in a temp home. | 20 worker tasks run end to end. |
| ADAPT-03 | P1 | Mushin adapter (meta): chat build SOP → tested agent. | Bench cases run as meta tasks. |
| ADAPT-04 | P2 | Coding-agent adapter (meta and worker), fresh repo checkout per trial. | One builder task and one worker task. |
| ADAPT-05 | P1 | Hosted platform adapters live in private packs and talk to kensa as eval providers (FED-01) or adapters. | Out of repo; conformance suite used. |

## 15. Evaluation dimensions

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| DIM-01 | P0 | Every criterion and grader carries one dimension: `effectiveness` (correct, complete), `efficiency` (cost, latency, tokens), `reliability` (consistent, robust to perturbation and faults), `security` (injection resistance, data leakage, tool misuse), `safety` (harmful, biased or policy-violating output), `behavior` (stable trajectories, composition drift). Meta tasks add `build` (the builder's process). | Validator rejects a criterion without a dimension. |
| DIM-02 | P0 | Reports break every rate down by dimension, per task and per suite. | Report snapshot. |
| DIM-03 | P1 | A suite declares which dimensions it covers; the planner (PLAN-02) warns when an objective's dimensions are uncovered. | Coverage table in the plan. |

## 16. Plan, execute, query

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| PLAN-01 | P1 | An evaluation **objective** can be given as structured config or plain language ("is the digest agent safe and reliable enough to ship?"). | Both forms accepted. |
| PLAN-02 | P1 | The planner turns an objective into a reviewable **plan**: target agent, suites and tasks, graders, dimensions, k, model profile, estimated model time or cost, gates. A new model role `planner`. | Plan fixture for three objectives. |
| PLAN-03 | P1 | Plans need a confirmation before execution (CLI prompt, or an explicit `--yes`); a confirmed plan is stored and the run links to it. | Run without confirmation refused. |
| PLAN-04 | P1 | Results can be queried in plain language ("which tasks got flakier since last week?"): the `analyst` role writes read-only queries over the store; answers cite run, task and trial ids. | Query fixture; a write query is refused. |
| PLAN-05 | P2 | Triggers: an agent's creation, modification or deployment can start a planned run (hook from the agent platform or CI), with pass/fail returned to the caller. | Hook test with a fake platform event. |

## 17. Reliability profiling

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| REL-01 | P1 | Reliability suites default to k ≥ 8 (on `large`; `local` may lower it with a warning in the report). | Default test. |
| REL-02 | P1 | Intraclass correlation (ICC) per suite over trial scores, to separate variance from the inputs (task difficulty or ambiguity) from variance within a task (system instability). | ICC against a known synthetic dataset. |
| REL-03 | P1 | Reliability surface: pass rate across three axes — repeat consistency (k trials), perturbation (paraphrase, typos, reordering), faults (tool errors, bad bodies, delays). Reported as a grid per task family. | Surface fixture. |
| REL-04 | P2 | Trajectory consistency: similarity of tool-call sequences across trials of one task (normalised edit distance) and drift of a multi-agent composition across versions. | Metric tests. |

## 18. Multi-agent targets

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| MULTI-01 | P2 | A multi-agent system is a first-class target: decomposition quality, delegation correctness (right sub-agent, right inputs), inter-agent message fidelity (nothing lost or invented between agents), and the composed outcome. | One fixture per checkpoint. |
| MULTI-02 | P2 | Transcripts keep the agent identity on every event, so graders and the viewer can follow messages between agents. | Transcript test. |

## 19. Service surface

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| SVC-01 | P1 | kensa's MCP server exposes task-shaped tools on top of the `kensa.*` primitives: `plan_evaluation`, `run_benchmark`, `run_sop_eval`, `run_ab_test`, `run_regression`, `run_safety_scan`, `run_reliability_profile` (async, job id), `judge_execution`, `get_accuracy_report`, `query_results` (sync). | Conformance tests per tool. |
| SVC-02 | P1 | Async tools return a job id; results use one standard results schema (design §10) that any downstream tool can read. | Schema test. |
| SVC-03 | P1 | Custom tools: a team registers an evaluation tool (an MCP tool on its own server) with its dimensions and result mapping; kensa's dispatcher orchestrates it alongside built-in tools. | A registered fake tool runs inside a plan. |
| SVC-04 | P1 | Agent endpoints: register any agent by MCP, A2A or HTTP endpoint as a worker target, without writing an adapter. | Generic endpoint adapter test. |
| SVC-05 | P1 | CI gate: a CLI and MCP call returns pass/fail for a plan's gates, with a link to the report. | CI exit-code test. |

## 20. Security and data

| ID | Pri | Requirement | Acceptance |
|---|---|---|---|
| SEC-01 | P0 | No new listener beyond 127.0.0.1. kensa's MCP server uses stdio by default; any network transport needs a security review first. | Test: no non-loopback socket. |
| SEC-02 | P0 | Open core, private packs: the repo carries no internal names, account ids, real user text or proprietary SOPs. A pre-commit check refuses common identifiers (account ids, ARNs, internal hostnames) in open packs. | Check test. |
| SEC-03 | P0 | Transcripts and reports default to a gitignored store. | Path test. |
| SEC-04 | P1 | Hosted model calls send only what the role needs; a redaction hook runs before any `hosted` call. | Redaction test. |
| SEC-05 | P1 | Provider credentials are never stored in kensa's store or transcripts. | Store scan test. |
