# kensa: business requirements

Research: `product_research.md`. HLD: `../technical/hld.md`. Requirements: `../technical/requirements.md`. PR FAQ: `pr_faq.md`.

Date: 2026-12-29. Status: **closed for now** (owner, 29 December 2026; revisit after Stage 0). This document records decisions. The
evidence behind them lives in `product_research.md` and is linked by section, not repeated. Kensa is a specification:
every capability is planned. Items marked **[owner]** wait on a decision.

- **Part A** · Business requirements
- **Part B** · Market study (decision; the study itself is in `product_research.md` §4)
- **Part C** · Product requirement description

## Executive summary

Teams building AI agents run tests, but they do not trust the results enough to make a release decision. 87% run evals;
12% are very confident they would catch a regression (`product_research.md` §4.5). The tools that run trials are free or
nearly free (§3.4, §3.5).

**Kensa is an evaluation service that turns any harness's results into a release decision a reviewer can check:** ready,
not ready, or not enough evidence, with stated uncertainty, validated graders, an integrity status and a portable record.
It works with the harness a team already uses. It can also run any agent live through the agent's own MCP endpoint, and
reads the outcome from the test system rather than from the agent's reply. Kensa does not host the agent.

The product is a generic evaluation service for AI agent systems. It is sold first to agent vendors with 20 to 300 staff;
enterprises come second, and assurers act as the channel. The first go-to-market domain is customer-service and
back-office agents that take actions (decided 29 December 2026).

The first stage needs almost no new software. It tests demand with interviews and manual reports, and stops if the
problem is not costly (§9).

---

# Part A · Business requirements

## A1. Problem

1. **Single runs mislead.** Success falls sharply when every one of k repeats must pass. One model fell from 66.5% to
   47.5% at pass^20 (§3.2). Variance persists at temperature 0 (§3.7).
2. **Graders and judges are not trusted.** A judge can be stable and still wrong. In one study a six-judge ensemble did
   no better than the best single judge (§3.7).
3. **Agents game tests.** Published audits found 219 flaws in 10 benchmarks (§3.2). The rule for counting hacked runs
   moved one estimate from 11 to over 270 hours (§3.6).
4. **Evidence does not travel.** Each platform decides inside its own walls. No evidence format is adopted (§3.8).
5. **Pressure is rising.** Gartner expects over 40% of agentic projects to be cancelled by the end of 2027, for unclear
   value and weak risk controls (§4.5). Buyers have started asking vendors for evidence (§4.4).

## A2. Business objectives

The objectives are tied to the stage gates in `product_research.md` §9.1. Each can be falsified by an experiment in §9.2.

| ID | Objective | Measure | Experiment |
|---|---|---|---|
| O1 | Prove the problem is costly | 8 of 20 engineering leads describe a release harmed or delayed by weak evidence in the past six months | 1 |
| O2 | Prove the report changes behaviour | 3 of 5 manual reports change a decision or a test; 2 teams agree to a paid pilot | 2 |
| O3 | Beat a script | Median time to first valid report under 30 minutes; 7 of 10 finish unaided | 3 |
| O4 | Earn reviewer acceptance | 2 of 3 assurers or enterprise risk teams say the record would replace or shorten part of their review | 8 |
| O5 | Reach first revenue | 2 paid pilots by week 24; 5 paying customers, 3 from outside personal networks, by week 36 | 7 |

## A3. Use cases

Accepted by the owner for now (29 December 2026). Worked examples follow the table.

| # | Use case | Actor | Trigger | Steps | Outcome | Value | Segment |
|---|---|---|---|---|---|---|---|
| UC1 | Release decision on a change | Engineering lead | New model, prompt or tool before release | Import candidate and baseline results → integrity check → statistics → policy | Ready / not ready / not enough evidence | Fewer bad releases; fewer releases held up by doubt | S1, S2 |
| UC2 | Evidence pack for a customer's review | Agent vendor and the buyer's reviewer | Security review, procurement or an RFP question | Select a decision → export a signed record → reviewer verifies it | The reviewer checks the evidence without the vendor's tools | Shorter sales cycles; one record reused across reviews | S1 → S2 |
| UC3 | Judge change and recalibration | Eval engineer | A judge model is retired or updated | Fingerprint change detected → gate rights suspended → held-out set run | Rights restored, or the judge stays advisory | No silent change in how results are graded | S1, S2 |
| UC4 | Integrity audit of a suspicious result | Engineering lead | A score jumps, or a detector flags a trial | Detectors run → declared policy applied → sensitivity view | Whether the decision survives the suspected hack | Avoids shipping on a gamed score | S1 |
| UC5 | Enterprise go-live approval | Enterprise risk or platform team | An internal or third-party agent asks to go live | The buyer's tasks run live through the agent's MCP endpoint against a test system; the outcome is read from that system → decision against the buyer's policy | A go-live decision the risk team owns | Approvals based on the buyer's own evidence | S2, S5 |
| UC-X | Builder versus built agent (experiment) | Agent-builder platform | Generated agents vary in quality | Several builds per task, several runs per build | Build and run variance reported apart | Research value; no buyer yet | S3 |

**Worked examples** (illustrative):

| # | Example |
|---|---|
| UC1 | A support-agent vendor moves to a newer model. Kensa compares 200 tasks, run five times each, with last month's accepted version. The answer is "not ready": refunds are correct, but duplicate-charge cases fail one run in five |
| UC2 | A bank's procurement team asks how the vendor knows its agent follows the refund policy. The vendor sends a signed evidence record, and the bank's reviewer verifies it without installing anything |
| UC3 | The model behind the "tone" judge is retired. Kensa suspends the judge's right to affect decisions and runs it on 200 human-labelled replies. It is reinstated only if it still agrees with people |
| UC4 | The pass rate jumps from 70% to 95% overnight, and a detector shows the agent edited the test fixture. Kensa applies the declared rule (hacked trials count as failures) and shows the decision flips back to "not ready" |
| UC5 | An insurer's risk team wants to approve a claims agent before launch. They register the agent's MCP endpoint and their own tasks against a test system. Kensa runs the tasks and decides against the insurer's policy |
| UC-X | A no-code builder generates the same agent three times; Kensa reports how much quality varies between builds |

### A3.1 First go-to-market domain

**Decided (owner, 29 December 2026):** customer-service and back-office agents that take actions: refunds, account
changes, order fixes, invoices and records. The product itself stays domain-neutral (BR-11). The domain sets the
reference tasks and the design partners.

| Reason | Evidence |
|---|---|
| Outcomes can be checked in a system of record | tau-bench's state-based scoring is the model (`product_research.md` §3.1) |
| Highest adoption and fastest growth | Customer service is the most-adopted function, at 49% in one survey; finance use rose from 24% to 41% in one vendor survey (`product_research.md` §4.9) |
| Buyers face reviews and certification | AIUC-1-certified vendors include Sierra and Intercom Fin (`product_research.md` §3.7) |
| Few evaluation specialists | Scores 3 on competition in `product_research.md` §4.9; voice is crowded and excluded |

Coding and terminal agents serve as the reference dataset for testing the Harbor importer.

## A4. Scope

| In scope (first product) | Experimental | Out of scope |
|---|---|---|
| Release decision; integrity policy; judge and reference validity; portable record; Harbor and Inspect import; live runs through MCP in Stage 2 | Meta evaluation (UC-X) | Tracing and dashboards; sandbox hosting; generic judge APIs; public leaderboards; RL environments for labs; voice simulation; broad red-team suites (§8.7); the planner and analyst (PLAN-01 to PLAN-05) |

## A5. Stakeholders

| Stakeholder | Role | What they need |
|---|---|---|
| Engineering lead (buyer, S1) | Signs the release; often signs the purchase | A fast, defensible answer |
| Eval engineer (user) | Runs suites; keeps graders and judges valid | Clear rules; low setup effort |
| Security and risk (approver, S2) | Approves vendors and go-live | Evidence they can check; data control |
| Reviewer or assurer (S5) | Certifies or audits | A record bound to a policy, signed, reproducible |
| Partners | Harbor, Inspect, detector vendors (HUD), certifiers (AIUC) | Kensa adds use without competing with them |
| Investors | Fund the stages | Honest evidence; clear kill criteria |

## A6. Business requirements

| ID | Requirement | Rationale | Measure | Source |
|---|---|---|---|---|
| BR-01 | Kensa must return **ready, not ready or not enough evidence** for a candidate against an accepted baseline, under a policy declared before the run | The decision is the product; statistics alone are a commodity | O2 | §8.1, §3.8 |
| BR-02 | Kensa must work with the harness a team already uses, starting with Harbor and Inspect results | Teams will not switch harness; import is the wedge | O3 | §7.6, §3.8 |
| BR-03 | Uncertainty must be computed with tasks as the sample unit, and Kensa must never claim more reliability than the evidence supports | Pooled intervals give false precision; small k cannot prove high reliability | Validity study (§7.4) | §6.3 |
| BR-04 | Only judges with current, human-labelled calibration may affect a decision; their rights must expire when the judge model, prompt or item kind changes | Judges can be stable and wrong; models retire at short notice | UC3 runs end to end | §6.4, §8.3 |
| BR-05 | Only expected outcomes verified by code or by a human may affect a decision; model-drafted references are advisory | Agreement between models measures consensus, not correctness | No `silver` item gates in any report | `../technical/hld.md` §3.3 |
| BR-06 | Every decision must state its integrity status and apply a scoring policy for hacked trials declared before the run, using external detectors where available | Scoring policy can change a conclusion by 25x; detection already exists elsewhere | Experiment 6 | §6.5, §8.2 |
| BR-07 | Every decision must produce a portable, signed record that a reviewer can check without Kensa's software, aligned with emerging standards | Evidence that cannot travel cannot shorten a review | O4 | §3.8, §4.8 |
| BR-08 | Kensa must evaluate any agent live through the agent's own MCP endpoint, keep criteria away from the agent, and read the outcome from the task's environment, never from the agent's reply | Enterprises want their own evidence (UC5); SVC-04 already requires generic endpoints; outcome-first grading (D2) | UC5 runs end to end in Stage 2 | `../technical/hld.md` §6.1, §6.2 |
| BR-09 | Kensa must stay neutral: clean export, no lock-in, no stored customer model keys, and a local or self-hosted option | Consolidation has removed neutral vendors; security is a top blocker for 33% | Export round-trip; security review | §5.2, §5.5 |
| BR-10 | Costs must be visible and capped: session limits sent to the agent and enforced by Kensa, cost recorded where the agent reports it, compute passed through at cost, pricing by protected agent or release stream | A long trial can cost over $1,000; per-trace pricing penalises evidence | Every report shows cost | §3.6, §7.3 |
| BR-11 | The product must stay domain-neutral; the first go-to-market domain (customer-service and back-office agents, decided 29 Dec) sets only the reference tasks and design partners | The specification and the owner both require a generic service | Experiments 1 and 2 in the chosen domain(s) | `brd.md` §A3.1 |
| BR-12 | Work must follow the stage gates and stop when a kill criterion is met | The largest risk is demand, not technology | Gate reviews at weeks 4, 12, 24 and 36 | §9 |

## A7. Business model

| Package | Contents | Price hypothesis (untested) |
|---|---|---|
| Open core | Importers, statistics, local reports, basic gate, code graders | Free, permissive licence |
| Team (hosted) | Shared history, baselines, reviewer workflow, calibration tracking, signed records | $300 to $800 a month |
| Enterprise | Self-hosting, SSO, audit log, retention, live runs (UC5) | $25,000 to $60,000 a year |
| Reliability assessment | Fixed-scope review of one agent | $8,000 to $20,000 |

Compute and model costs pass through at cost (`product_research.md` §7.3). **Deployment:** the POC and Stage 1 are local
and self-hostable, as the specification requires. A hosted control plane with a customer-run data plane is the
recommended Team tier from Stage 2, but it is an architecture change for the owner to approve then (`product_research.md`
§7.7; `../technical/hld.md` §5). Go-to-market follows §7.4: a useful importer first, a published validity
study, design partners recruited directly, and contributions upstream to Harbor and to the IETF evaluation drafts.

## A8. Diagrams

The system context, components and flows are in `../technical/hld.md`. Value flow:

```mermaid
flowchart LR
    T["Trial results<br/>(any harness, or live runs)"] --> I["Integrity check<br/>+ declared policy"]
    I --> S["Statistics<br/>(tasks as unit)"]
    V["Validated graders<br/>+ calibrated judges"] --> S
    S --> D{"Decision vs baseline"}
    D -->|ready| R["Release"]
    D -->|not ready| F["Fix"]
    D -->|not enough evidence| M["Add tasks or trials"]
    D --> E["Signed evidence record"] --> RV["Reviewer, buyer, auditor"]
```

Stage gates:

```mermaid
flowchart LR
    S0["Stage 0 · weeks 1–4<br/>Interviews, manual reports"] -->|"Exp 1, 2 pass"| S1["Stage 1 · weeks 5–12<br/>Import, statistics, integrity, record"]
    S1 -->|"Exp 3, 6, 8; 3 teams on real releases"| S2["Stage 2 · weeks 13–24<br/>Baselines, gate, calibration, live runs"]
    S2 -->|"2 paid pilots; repeat use"| S3["Stage 3 · weeks 25–36<br/>Expand; meta only if Exp 5 passes"]
    S0 -.->|"fewer than 5 of 20"| K["Stop"]
    S1 -.->|"no decision changed"| K
    S2 -.->|"fewer than 2 renew"| K
```

## A9. Assumptions, constraints, risks and dependencies

| Type | Item | Response |
|---|---|---|
| Assumption | Buyers value independent evidence enough to pay | Experiments 1, 2, 7 |
| Assumption | Reviewers will accept a portable record | Experiment 8 |
| Constraint | The current spec is local-first, loopback-only (SEC-01), and has no multi-tenant service in P0 | Kept for the POC and Stage 1; the hosted control plane is decided at Stage 2 (`product_research.md` §7.7) |
| Risk | Harbor adds intervals and a gate in core | Contribute upstream; lead on cross-harness evidence and reviewer acceptance (§9.3) |
| Risk | Raindrop, Foundry or Judgment Labs extend their decision features across harnesses | Win reviewer acceptance first; implement the open drafts |
| Risk | An incorrect "ready" decision | State scope and uncertainty; never claim certification |
| Dependency | Harbor's governance is not stated | Ask its maintainers; add Inspect import early |
| Dependency | Model providers retire judges at short notice | BR-04 expiry rule |
| Open | Name and trademark clearance for "Kensa" | Not researched (§10) |

## A10. Traceability

| BR | Use cases | Product features (Part C) | Existing requirement IDs |
|---|---|---|---|
| BR-01 | UC1, UC5 | PR-01, PR-02 | DEC-01, DEC-02, SUITE-04, SVC-05 |
| BR-02 | UC1 | PR-03 | IMPORT-01, IMPORT-02, FED-08 |
| BR-03 | UC1 | PR-04, PR-13 | MET-01, MET-06, MET-07, MET-08, SUITE-02, TRIAL-01 |
| BR-04 | UC3 | PR-05 | JUDGE-01, JUDGE-04, JUDGE-05, MODEL-05 |
| BR-05 | UC1, UC5 | PR-06 | KB-01, KB-02, RUBRIC-03 |
| BR-06 | UC4 | PR-07 | INTEG-01, INTEG-02, CORE-05, MET-03 |
| BR-07 | UC2 | PR-08 | REC-01, MET-04 |
| BR-08 | UC5 | PR-09, PR-10 | AGENT-01, AGENT-02, SVC-04, ADAPT-01, TRIAL-02, TRIAL-03 |
| BR-09 | all | PR-11 | SEC-01 to SEC-05 |
| BR-10 | all | PR-12 | AGENT-03, MET-02 |
| BR-11 | all | PR-03, PR-09 | — |
| BR-12 | — | — | `../technical/tasks.md` stages |

---

# Part B · Market study

The market study lives in `product_research.md` §4: demand signals (§4.5), the sizing model (§4.6), comparables (§4.7),
what must be true (§4.8), domain scoring (§4.9) and the interview guide (§4.10). This part records only the decision
taken from it.

## B1. Segments

**Decision (owner, 29 December 2026):** agent vendors (S1) first, assurers (S5) as the channel, then enterprise agent
teams (S2). If Experiment 1 shows vendors will not pay but enterprise risk teams describe the pain, revisit and lead
with S2.

| # | Segment | Priority |
|---|---|---|
| S1 | Agent vendors, 20 to 300 staff, selling agents that do stateful work | **First** |
| S2 | Enterprise agent teams in companies of 1,000+ staff | Second, after a design partner |
| S3 | Agent-builder platforms | Experiment only |
| S4 | AI labs | Not a target |
| S5 | Assurers: AIUC, accredited auditors, Big Four | **Channel** |

---

# Part C · Product requirement description

## C1. Problem and positioning

> Kensa tells teams shipping agents whether their evidence is strong enough to release, using results from the harness
> they already run, and gives their reviewers a record they can check.

Raindrop decides inside one platform and Foundry inside Azure. Kensa decides across any harness, and the record travels
to the reviewer (`product_research.md` §3.8). "Local-first", "MCP-native" and "runs k trials" are properties, not the
headline (§8.7).

## C2. Personas and jobs to be done

| Persona | Job to be done |
|---|---|
| Engineering lead | "Before I ship a model or prompt change, tell me whether the evidence is strong enough, and why." |
| Eval engineer | "Tell me which graders and judges I can trust today, and what broke when a model changed." |
| Buyer's reviewer | "Show me evidence I can check myself, tied to my policy, without installing the vendor's tools." |
| Enterprise risk lead | "Let me test this agent on my tasks before it goes live." |

## C3. User journeys

1. **UC1:** `kensa import harbor-job/ --baseline accepted@v12 --policy release.yaml` → report shows the decision first, then
   the uncertainty, the integrity status, and which judges and references gated → engineer accepts the new baseline or
   fixes the agent.
2. **UC2:** `kensa record export <decision>` → signed file → the reviewer runs `kensa record verify` or any implementation of
   the open format.
3. **UC3:** a provider retires a judge → Kensa suspends its rights and opens a recalibration job → the report shows
   "advisory" until the held-out set passes.
4. **UC4:** a detector flags trials → the report shows the policy applied and whether the decision changes if flagged
   trials are excluded or counted as passes.
5. **UC5:** the risk team registers the agent's MCP endpoint and a read-only state endpoint on their test system → Kensa
   runs their tasks, reads each outcome from the test system → decision against their policy.

## C4. Features

Status follows `product_research.md` §7.5: keep, change, new, defer, cut.

| ID | Pri | Feature | User story | Acceptance | Requirements | Status | Stage |
|---|---|---|---|---|---|---|---|
| PR-01 | P0 | Release decision | As a lead, I get ready, not ready or not enough evidence against the accepted baseline under my declared policy | A fixture with overlapping intervals returns "not enough evidence"; with a clear drop returns "not ready" | SUITE-04, SVC-05 | Change (pull forward) | 1 |
| PR-02 | P0 | Policy file | As a lead, I declare decision margins, the hacked-run rule and gating sources before the run | A run without a policy cannot gate; a changed policy is recorded in the fingerprint | *new* | New | 1 |
| PR-03 | P0 | Harbor and Inspect import | As an engineer, I point Kensa at existing results | Harbor job (ATIF v1 and v2) and Inspect log fixtures import with source grader versions kept; first report in under 30 minutes | FED-03, FED-08 | Change (file import) | 1 (Harbor), 2 (Inspect) |
| PR-04 | P0 | Clustered statistics | As a lead, I see uncertainty with tasks as the unit, in two labelled views | On the 17-of-20 example in §6.3, the per-task interval is reported as 64% to 95%; "all observed trials passed" replaces "consistent" | MET-01, MET-06, SUITE-02 | Change | 1 |
| PR-05 | P1 | Judge gate rights with expiry | As an eval engineer, only judges with current human calibration can gate | A changed judge fingerprint suspends rights; rights need a lower bound of agreement ≥ the threshold on ≥ 200 held-out items | JUDGE-01, JUDGE-04, JUDGE-05, MODEL-05 | Change | 2 |
| PR-06 | P1 | Reference provenance | As a reviewer, I see which expected outcomes were verified and how | Every check carries `code-verified`, `human-verified` or `silver`; a silver check never gates | RUBRIC-01, RUBRIC-03 | New | 2 |
| PR-07 | P0 | Integrity status and sensitivity | As a lead, I see whether suspected hacks could change the decision | Detector flags imported; suspected and confirmed labelled apart; sensitivity view with three policies | CORE-05, MET-03 | New | 1 |
| PR-08 | P0 | Portable signed record | As a vendor, I export a record my customer can verify | `record verify` succeeds offline; tampering fails; fields map to the IETF receipt and qualification drafts | MET-04 | New | 1 |
| PR-09 | P1 | Live runs through MCP | As a risk lead, I run my tasks against an agent's MCP endpoint | `kensa.agent/v1` conformance suite passes against a fake agent; criteria never present in the agent's sandbox | SVC-04, ADAPT-01 | Change | 2 |
| PR-10 | P1 | Outcome sources | As a risk lead, I trust that the outcome comes from my test system, not from the agent's reply | Each task declares `outcome_source`; a state-changing task with no required state check cannot gate; a false claim fails | AGENT-02, TRIAL-02, TRIAL-03 | New | 2 |
| PR-11 | P0 | Export and data control | As a security reviewer, I can take everything out and nothing sensitive is stored | Full export round-trips; store scan finds no model keys; the store is gitignored | SEC-03 to SEC-05 | Keep | 1 |
| PR-12 | P1 | Cost visibility and agent caps | As a lead, I see the cost and the agent cannot overspend | Every report shows cost; a run exceeding its cap stops and is labelled | MET-02 | New | 2 |
| PR-13 | P2 | Stopping rule | As a lead, I stop adding trials once the answer is clear | The declared stopping rule is applied; repeated looks do not use single-look intervals | *new* | New | 3 |
| PR-14 | P2 | Builder vs built agent | As a platform, I see build and run variance separately | Nested fixture with three builds per task | META-01 to META-05 | Keep as experiment | 3 |

## C5. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | Time to first valid report from existing Harbor results: median under 30 minutes (Experiment 3) |
| NFR-02 | Local mode keeps all data on the machine; hosted mode stores only what the data class allows (FED-09) |
| NFR-03 | Every number in a report links to its trials and transcripts (MET-04) |
| NFR-04 | Gating runs refuse mixed judge models, missing fingerprints and unverified references |
| NFR-05 | Compute and model costs are shown per run and passed through at cost |
| NFR-06 | Import supports ATIF v1 and v2 through Harbor's change on 1 April 2027 |

## C6. Out of scope and deferred

Out of scope for the first product: the planner and analyst (PLAN-01 to PLAN-05), the federation protocol (FED-01,
FED-02, FED-04 to FED-07, FED-09), the persona engine (PERS-01 to PERS-05), adversarial generation (ADV-02, ADV-03,
ADV-06), multi-agent targets (MULTI-01, MULTI-02) and most task-shaped tools (SVC-01 to SVC-03).

## C7. Release plan

| Stage | Features | Gate |
|---|---|---|
| 0 (weeks 1 to 4) | None; manual reports | Experiments 1, 2 |
| 1 (weeks 5 to 12) | PR-01, PR-02, PR-03 (Harbor), PR-04, PR-07, PR-08, PR-11 | Experiments 3, 6, 8; three teams on real releases |
| 2 (weeks 13 to 24) | PR-03 (Inspect), PR-05, PR-06, PR-09, PR-10, PR-12; hosted control plane if approved | Two paid pilots; repeat use |
| 3 (weeks 25 to 36) | PR-13; PR-14 if Experiment 5 passes | Five paying customers |

## C8. Success metrics

| Stage | Usage | Outcome |
|---|---|---|
| 0 | 20 interviews; 5 manual reports | Decisions or tests changed |
| 1 | Imports per week; time to first report | Teams using it on real releases; records sent to reviewers |
| 2 | Releases gated; recalibrations run | Paid pilots; reviewer acceptance |
| 3 | Protected agents per customer | Renewals; expansion |
