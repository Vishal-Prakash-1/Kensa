# kensa: high-level design

Requirements: `requirements.md`. Architecture: `architecture.md`. Design: `design.md`.
Research: `../business/product_research.md`. Business requirements: `../business/brd.md`.

kensa as an evaluation service for AI agent systems: an evidence layer that turns trial results into a release decision.
`architecture.md` describes the full harness; this document covers the evidence layer, the agent contract, live runs
against an agent's own MCP endpoint, and the knowledge-base pipeline (§3.3, §6). kensa does not host or sandbox the
agent.

## 1. System context

```mermaid
flowchart LR
    subgraph Customer["Customer side"]
        Eng["Engineering lead / eval engineer"]
        CI["CI pipeline"]
        H["Existing harness<br/>(Harbor, Inspect)"]
        AUT["Agent under test<br/>(runs where the customer runs it;<br/>exposes an MCP endpoint)"]
        TS["Test system<br/>(read-only state endpoint)"]
    end
    subgraph kensa["kensa (evaluation service)"]
        K["Evidence layer"]
    end
    subgraph Outside["Outside parties"]
        Rev["Reviewer<br/>(buyer, risk team, auditor, AIUC-1)"]
        MP["Model providers<br/>(judges, simulated users, KB drafters)"]
        HD["Hack and grader detectors<br/>(Harbor, HUD, Inspect Scout)"]
    end
    Eng -->|"tasks, policy"| K
    CI -->|"gate call (SVC-05)"| K
    H -->|"results to import"| K
    K -->|"kensa.agent/v1 over MCP (SVC-04)"| AUT
    AUT -->|"acts on"| TS
    K -->|"reads outcome"| TS
    K --> MP
    K --> HD
    K -->|"decision + evidence record"| Eng
    K -->|"portable evidence record"| Rev
```

kensa never owns the agent, the customer's harness or the reviewer's process. It owns the test, the grading, the
decision and the record.

## 2. Components

```mermaid
flowchart TB
    subgraph IF["Interfaces"]
        CLI["CLI"]
        MCP["MCP server (stdio)"]
        GATE["CI gate"]
    end
    subgraph IN["Inputs"]
        IMP["Importers<br/>Harbor/ATIF · Inspect · OTel"]
        RUN["Runner"]
        BRK["Agent client<br/>(kensa.agent/v1)"]
        PLY["Simulated user"]
        ENV["Environment providers<br/>(temp world · platform namespace ·<br/>customer test system · checkout)"]
    end
    subgraph VER["Verification"]
        GRD["Graders<br/>(state · output · command · constraint)"]
        JDG["Judges with gate rights"]
        INT["Integrity<br/>(detectors + policy)"]
    end
    subgraph KB["Knowledge base"]
        DRF["Drafters (3+ model families)"]
        TRI["Triage by agreement"]
        REF["Reference and no-op runs"]
        HRQ["Human review queue"]
        PRV["Provenance:<br/>code · human · silver"]
    end
    subgraph EV["Evidence"]
        STO["Store"]
        STA["Statistics<br/>(tasks as unit, pass^k)"]
        CAL["Calibration<br/>(with expiry)"]
        DEC["Decision engine<br/>(policy, baseline)"]
        REC["Evidence record<br/>(signed, portable)"]
        RPT["Reports and viewer"]
    end
    ML["Model lever"]

    CLI & MCP & GATE --> DEC
    CLI & MCP --> RUN
    CLI & MCP --> IMP
    IMP --> STO
    RUN --> ENV
    RUN --> BRK
    RUN --> PLY
    ENV -->|"outcome snapshot"| GRD
    BRK -->|"reply = claim"| STO
    GRD & JDG --> STO
    INT --> STO
    DRF --> TRI --> REF --> PRV
    TRI --> HRQ --> PRV
    PRV --> GRD
    STO --> STA --> DEC
    CAL --> JDG
    CAL --> DEC
    DEC --> REC --> RPT
    ML --> JDG & PLY & DRF
```

| Component | Responsibility | Requirement |
|---|---|---|
| CLI, MCP server, CI gate | Entry points; job ids for long work; MCP over stdio, loopback only | SVC-01, SVC-02, SVC-05, SEC-01 |
| Importers | Normalise Harbor job directories, ATIF v1 and v2, Inspect logs and OTel traces into one record; keep the source's grader versions and calibration status | FED-03, FED-08, IMPORT-01, IMPORT-02 |
| Runner | Plan tasks × k, schedule trials, classify infrastructure failures, resume; never keep the best of several trials | TRIAL-01 to TRIAL-07 |
| Agent client | Calls `kensa.agent/v1` on the agent's own MCP endpoint; records the reply as the claim | SVC-04, ADAPT-01, AGENT-01 |
| Simulated user | Plays the customer in multi-turn tasks; never grades | PERS-01 to PERS-04, JUDGE-06 |
| Environment providers | Fresh environment per trial, or a per-trial scope on a customer test system. Snapshot the outcome from the system of record; tear down only what the trial created | TRIAL-02, TRIAL-03, ADAPT-01, AGENT-02 |
| Graders | State, output, command, transcript-constraint and static checks first; `outcome_source` per task | GRADE-01 to GRADE-06, AGENT-02 |
| Judges | Rubric items only; only judges with current gate rights may gate | JUDGE-01 to JUDGE-05 |
| Integrity | Runs external detectors; applies the scoring policy for hacked trials declared before the run; labels suspected and confirmed cases | INTEG-01, INTEG-02, CORE-05, MET-03 |
| Knowledge-base pipeline | Drafts expected outcomes, triages by agreement, verifies with reference and no-op runs, routes disputed items to humans, stamps provenance | KB-01, KB-02, RUBRIC-01, RUBRIC-03 |
| Store | Runs, trials, scores, fingerprints, attempts, integrity status; transcripts as files in a gitignored store | MET-04, SEC-03, CORE-04 |
| Statistics | pass@1 and pass^k; intervals computed with tasks as the sample unit; two labelled views | MET-01, MET-06, MET-07 |
| Calibration | Human-labelled, held-out sets; lower-bound rule; rights expire when the judge model, prompt or item kind changes | JUDGE-04, JUDGE-05, MODEL-05 |
| Decision engine | Compares a candidate with the accepted baseline under a declared policy; returns ready, not ready or not enough evidence | DEC-01, DEC-02, SUITE-04 |
| Evidence record | A portable, signed record of the decision, its policy, inputs, fingerprints and integrity status | REC-01 |
| Reports and viewer | JSON, Markdown and HTML; every failure links to its transcript | MET-04, MET-05 |
| Model lever | Roles, profiles, backends, fingerprints; no judge fallback in gating runs | MODEL-01 to MODEL-06 |

## 3. Key flows

### 3.1 Import → decision (Stage 1)

```mermaid
sequenceDiagram
    actor E as Engineer or CI
    participant K as kensa
    participant S as Store
    E->>K: import harbor-job/ (candidate) --baseline accepted@v12 --policy release.yaml
    K->>K: normalise trials, keep source grader versions
    K->>K: run integrity detectors; apply the declared hack policy
    K->>S: store trials, fingerprints, integrity status
    K->>K: intervals with tasks as the unit, pass^k, comparison with baseline
    K->>K: check judge gate rights and reference provenance
    K-->>E: ready / not ready / not enough evidence, with the evidence record
```

### 3.2 Live run against an agent's MCP endpoint (Stage 2)

```mermaid
sequenceDiagram
    participant R as Runner
    participant EP as Environment provider
    participant A as Agent (customer's MCP endpoint)
    participant U as Simulated user
    participant G as Graders
    R->>EP: create a fresh environment or a per-trial scope
    R->>A: kensa.agent.start(task_input, session_limits, environment_ref)
    loop until done or limit
        U->>A: kensa.agent.send(message)
        A->>EP: acts on the test system
        A-->>U: reply (stored as the claim)
    end
    R->>EP: snapshot the outcome (read-only)
    EP->>G: outcome; criteria held only by kensa
    G-->>R: scores with evidence
    R->>EP: teardown: only what the trial created
```

### 3.3 Building the knowledge base

The knowledge base holds the inputs and their expected outcomes. Several LLMs draft it, but **only items verified by
code or by a human may gate** (KB-01, KB-02).

**Why model agreement alone is not enough.**

| Evidence | Source |
|---|---|
| A six-judge ensemble scored 79.5%, matching the best single judge (79.8%) to within 0.4 points, "confirming correlated" errors | [ACL 2026](https://aclanthology.org/2026.emnlp-main.659.pdf) |
| Judges agree with human experts mainly on questions they can answer themselves | [No Free Labels](https://arxiv.org/html/2503.05061v2) |
| A judge can repeat itself 98.1% of the time yet agree with state-based scoring only 56.2% of the time | `../business/product_research.md` §3.2 |
| LLM-generated ground truth "isn't a substitute for use case SME involvement" | [AWS](https://aws.amazon.com/blogs/machine-learning/ground-truth-generation-and-review-best-practices-for-evaluating-generative-ai-question-answering-with-fmeval) |
| Counterpoint: in one agent-memory benchmark, annotators agreed with 98.25% of LLM-generated answers | [arXiv 2601.10702](https://arxiv.org/pdf/2601.10702) |

Agreement between models measures consensus, not correctness. It is a good signal for triage and a poor one for a gate.

```mermaid
flowchart LR
    S["Seed inputs<br/>(SOPs, tickets, traces, redacted)"] --> D["3+ model families draft<br/>expected outcome + checks"]
    D --> A{"Agree?"}
    A -->|yes| R["Run reference solution<br/>and a no-op through the checks"]
    R -->|reference passes,<br/>no-op fails| CV["code-verified"]
    R -->|otherwise| H
    A -->|no| H["Human review queue"]
    H --> HV["human-verified"]
    A -->|yes, not code-checkable| SV["silver (advisory)"]
    SV -->|10% sample| H
```

1. **Seed** inputs from real sources: SOPs, support tickets and production traces, with redaction (SEC-02).
2. **Draft.** At least three model families each draft the expected outcome and the checks independently.
3. **Triage by agreement.** Unanimous items go to verification; disputed items go to humans.
4. **Verify by execution.** Run a reference solution (Harbor's "oracle" pattern,
   [NVIDIA](https://docs.nvidia.com/nemo-helix/documentation/evaluate-models/agent-eval/harbor-runner)) and a no-op
   through the checks. The reference must pass and the no-op must fail.
5. **Human review** of every disputed item and a random 10% of unanimous items, which measures the silver error rate.
6. **Provenance** on every item: `code-verified`, `human-verified` or `silver`.

| Cost item (illustrative; *assumptions*) | Assumption | Cost |
|---|---|---|
| Drafting | 200 items × 3 models × $0.05 to $0.50 | $30 to $300 |
| Reference and no-op runs | 400 runs | Small; passed through at cost |
| Human review | About 80 items (30% disputed plus a 10% sample) × 5 to 15 minutes | 7 to 20 hours of a domain expert |

The expensive part is expert time. Review should therefore be fast, with a diff view and cited evidence, and verified
items should be reused across releases.

### 3.4 A judge model changes

```mermaid
sequenceDiagram
    participant M as Model lever
    participant C as Calibration
    participant D as Decision engine
    M->>C: judge fingerprint changed (retirement or new version)
    C->>D: suspend gate rights for (judge, item kind)
    C->>C: run held-out human-labelled set
    alt lower bound of agreement ≥ threshold
        C->>D: restore gate rights (new version recorded)
    else
        C->>D: judge stays advisory
    end
```

## 4. Trust boundaries

| Boundary | What crosses it | What must not cross | Control |
|---|---|---|---|
| kensa → agent | Task input, messages, limits, environment reference | Criteria, reference outcomes, other trials' data | TRIAL-03 |
| Agent → kensa | Replies and status, stored as the claim | Anything treated as the outcome | CORE-05, GRADE-03, AGENT-02 |
| kensa → test system | Read-only snapshot calls, scoped to the trial | Writes, except creating and deleting the trial's own resources | AGENT-02; cleanup rule D7 |
| kensa → hosted judges | The item to grade, redacted | Unneeded transcript text | SEC-04 |
| kensa → reviewer | The evidence record | Raw transcripts, unless the data class allows it | FED-09, REC-01 |
| Store → repository | Nothing | Transcripts, reports | SEC-03 |
| Network | Outbound client calls to the agent, models and detectors | Inbound connections beyond loopback | SEC-01 |

## 5. Deployment

### 5.1 Shapes

| Shape | Who | Status |
|---|---|---|
| **Local** (CLI, MCP over stdio) | One engineer; open core; the POC | The current specification. Loopback only (SEC-01) |
| **Team, self-hosted** | Regulated or data-restricted teams | Shared store, baselines and calibration history inside the customer's network. Same engine |
| **Hosted control plane** (later) | Most S1 and S2 customers | kensa hosts decisions, records, baselines and reviewer verification. Transcripts and test data stay in the customer's data plane. **Needs an owner decision, a change to the non-goal "a multi-tenant service in the first release", and a security review of SEC-01** |

### 5.2 Recommendation (`../business/product_research.md` §7.7)

Build the POC and Stage 1 as **local and self-hostable**, as specified. Design the store and the evidence record so that a
**hosted control plane with a customer-run data plane** can be added in Stage 2. This is the split Braintrust offers
today. It is an architecture change and needs the owner's approval when Stage 2 starts.

## 6. Design decisions and rationale

These settle the open design questions: the agent contract, where outcomes are read from, grading and the knowledge
base. Schemas are in `design.md` §13.

### 6.1 Two input paths

**Import is the default (Stage 1).** kensa reads results that a harness has already produced, so teams keep their
harness. **Live runs come second (Stage 2, SVC-04).** kensa drives the agent through `kensa.agent/v1`. The contract is
small because everything that decides a result happens outside the agent.

| Alternative | Why not first |
|---|---|
| Live runs only | Forces teams to change harness; fails the "better than a script in 30 minutes" test (Experiment 3) |
| A2A instead of MCP | Possible later; SVC-04 already allows both |
| The agent reports its own outcome | Breaks CORE-05, GRADE-03 and decision D2; the main failure of the evaluation systems the spec started from |
| kensa's own task format | Rejected in `../business/product_research.md` §7.6; Harbor is the de facto format |

*Risks:* an agent inside a proprietary platform may not expose MCP; import or a provider adapter (FED-01) covers it.
ATIF v2 becomes Harbor's default on 1 April 2027, so the importer must read both versions.

### 6.2 No VM; kensa owns the environment and the outcome

Running agents in a VM is not part of kensa (owner, 29 December 2026). The agent runs where the customer runs it.
Outcome-first grading still needs a known environment, so each task names an environment provider:

| Environment provider | Where the outcome is read | Example |
|---|---|---|
| Temporary world | A temporary home and simulated services that kensa creates and deletes (TRIAL-02) | Local agents (Mushin) |
| Platform namespace | The platform's records, in a namespace the evaluation owns, with per-trial names | Hosted agent platforms |
| Customer test system | A read-only state endpoint (MCP) on the customer's test or staging system, scoped to the trial | A customer-service agent acting on a test CRM and billing system |
| Fresh checkout | The repository after the run | Coding agents |
| Imported run | The harness's own verifier result, kept with its version (FED-08) | Harbor, Inspect |

**Outcome sources.** The specification already fixes the principle: the outcome is "read from the system of record,
never from the reply" (`eval_harness_design.html` §2.1; GRADE-03; D2). It also allows output checks where the output is
the deliverable, through `output_value(...)` (`eval_harness_design.html` §3.1). Each task therefore declares
`outcome_source`:

| Value | Used when |
|---|---|
| `state` | The task changes records, files, messages or tickets |
| `output` | The deliverable is the output: an answer, a summary or an extracted value |
| `both` | Both apply |

A task that changes state gates only on a required state check (AGENT-02).

**Controls.**
- kensa sends session limits to the agent and enforces them itself (AGENT-03). Cost is recorded where the agent reports
  it; otherwise it is `None`.
- The agent receives only the task input (TRIAL-03).
- Calls to the agent are outbound, so kensa still listens only on loopback (SEC-01).
- Imported Inspect runs keep their own limits and checkpoints ([Inspect](https://inspect.aisi.org.uk/setting-limits.html)).
- A broken live connection is an infrastructure failure (TRIAL-05).

*Risks:* live `state` tasks need the customer to provide a test environment with a state endpoint. The mitigation is an
open task pack with simulated CRM, billing and ticketing services for the first domain. Simulations are also hard to keep
current when an agent gains a tool ([The New Stack](https://thenewstack.io/raindrop-simulations-ai-agents/)).

### 6.3 Grading the outcome

1. Checks test properties and invariants ("exactly one refund, of the amount charged"), so several valid answers can
   pass. Path checks are diagnostics only.
2. Rubric items cover only what code cannot check. They carry at most 25% of a task's weight and are graded only by
   judges with gate rights (JUDGE-05).
3. On long tasks, strict completion is the headline and checkpoints are diagnostics. Milestone credit inflated scores by
   0.252 on average in one study (`../business/product_research.md` §3.2).
4. Command verifiers run test suites, for example `tests/test.sh` in Harbor tasks.

*Risk:* policy-bound tasks need a policy written in a form code can check, and customers may resist writing one
(`../business/product_research.md` §3.7, pain point 6).

### 6.4 Corrections to the first design sketch

1. The knowledge base is drafted by judges and verified by code and humans; provenance controls what may gate (§3.3).
2. There is no VM. The outcome is read from the task's environment, never from the agent's report (§6.2).
3. Import comes first, and the live MCP path second (§6.1).

## 7. Open decisions

1. A hosted control plane at Stage 2 (§5.2).
2. Signing keys for the evidence record: held by kensa, by the customer, or both.
3. Contributing to the IETF evaluation drafts once the implementation works. The decision so far is to implement first.

## Sources

Read on 29 December 2026 (UTC). Further evidence is in `../business/product_research.md`.

- **aclanthology.org:** [2026.emnlp-main.659.pdf](https://aclanthology.org/2026.emnlp-main.659.pdf)
- **arxiv.org:** [html/2503.05061v2](https://arxiv.org/html/2503.05061v2), [pdf/2601.10702](https://arxiv.org/pdf/2601.10702)
- **aws.amazon.com:** [ground-truth-generation-and-review-best-practices](https://aws.amazon.com/blogs/machine-learning/ground-truth-generation-and-review-best-practices-for-evaluating-generative-ai-question-answering-with-fmeval)
- **docs.nvidia.com:** [harbor-runner](https://docs.nvidia.com/nemo-helix/documentation/evaluate-models/agent-eval/harbor-runner)
- **inspect.aisi.org.uk:** [setting-limits](https://inspect.aisi.org.uk/setting-limits.html)
- **thenewstack.io:** [raindrop-simulations-ai-agents](https://thenewstack.io/raindrop-simulations-ai-agents/)
