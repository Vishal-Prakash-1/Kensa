# kensa: PR FAQ - Draft

BRD: `brd.md`. Research: `product_research.md`. HLD: `../technical/hld.md`.

Date: 2026-12-29. Status: **draft, approved in outline by the owner**. This is a working-backwards document: a press release written as if the product had
launched, followed by the questions customers and the team would ask. Kensa is a specification. **Every customer, quote
and result in the press release is illustrative.** Figures in the FAQ are sourced from `product_research.md`, or marked
as hypotheses.

---

## Press release

### Kensa tells teams whether their AI agent is ready to ship, and gives their customers proof they can check

*An evaluation service for AI agent systems. It works with the test harness teams already use and returns a release
decision with a signed evidence record.*

**[City], [launch date].** Kensa today launched an evaluation service that answers the question every team shipping AI
agents asks before a release: *is the evidence strong enough?* Kensa reads results from the harness a team already runs,
such as Harbor or Inspect, or tests the agent live through its own MCP endpoint. It returns one of three answers: **ready**,
**not ready** or **not enough evidence**. Each decision comes with a signed record that a customer, security reviewer or
auditor can verify on their own.

**The problem.** Most teams building agents run evaluations, yet few trust them. In a survey of 1,106 practitioners, 87%
ran evals but only 12% were very confident they would quickly catch a quality regression in production. Agents behave
differently from run to run. AI judges can be consistent and still wrong. Agents sometimes game their own tests. And when
a customer asks "how do you know it works?", the answer usually lives in a dashboard the customer cannot see.

**The solution.** Kensa turns raw test results into a decision that holds up:

- **Repeats that count.** Kensa measures how often an agent succeeds on every attempt, not just once. Its uncertainty
  treats each task as the unit, so a small test suite is never presented as proof.
- **Graders that earned the right.** An AI judge affects a decision only after it has matched human labels. That right
  lapses automatically when the judge's model changes.
- **Verified answers.** Expected outcomes drafted by AI are used only after code or a person has verified them.
- **Integrity on the record.** Suspected cheating is flagged. The rule for counting it is fixed before the run, and the
  report shows whether that rule changes the decision.
- **Outcome, not claim.** Kensa reads what actually happened in the test system and keeps the agent's own account apart.
- **Evidence that travels.** Every decision exports as a signed record that a reviewer can check without installing
  anything. The record follows emerging open drafts for evaluation evidence.

*"Our biggest customer's security team asked how we knew our refund agent followed policy. We sent them a Kensa record
instead of screenshots, and they verified it themselves in an afternoon."*
— Head of Engineering, a customer-service automation company (illustrative)

*"We stopped arguing about whether the new model was better. Kensa told us we didn't have enough evidence yet, and
showed us which tasks to add."*
— Engineering lead, an agent startup (illustrative)

**Getting started.** Kensa is open core. The command-line tool and MCP server run locally: point them at an existing
Harbor job and a policy file, and get a decision and a record. Teams that want shared baselines, reviewer workflows and
calibration history can use the Team and Enterprise plans.

---

## External FAQ (customers)

**What is Kensa?**
An evaluation service for AI agent systems: single agents, multi-agent systems and agents that build agents. It turns
test results into a release decision, ready, not ready or not enough evidence, with a record a reviewer can check.

**Do I have to change my test harness?**
No. Kensa imports results from Harbor first and from Inspect next. It can also run your agent live through the agent's
own MCP endpoint (`../technical/hld.md` §6.1).

**Does Kensa run or host my agent?**
No. Your agent runs wherever you run it. Kensa sends it tasks through its MCP endpoint and reads the outcome from your
test system through a read-only connection (`../technical/hld.md` §6.2).

**How is this different from Braintrust, LangSmith or Langfuse?**
Those products trace, score and compare agents, and some show statistics. Kensa starts where they stop. It applies a
declared policy, checks that the graders and reference answers are valid, and states the integrity status. It then
issues a decision and a record that someone outside your team can verify. It reads results from several harnesses, not
only its own (`product_research.md` §3.7, §3.8).

**How is it different from Raindrop or Microsoft Foundry?**
Raindrop posts a verdict on pull requests inside its own platform. Foundry compares runs and labels thin evidence
"Inconclusive" inside Azure. Kensa makes the decision across harnesses and clouds, and the record goes to your reviewer
(`product_research.md` §3.8).

**What does "not enough evidence" mean?**
It means the candidate and the baseline cannot be told apart at the margin you declared. Kensa does not guess. It tells
you how much more evidence would settle the question.

**Why don't you trust a perfect score on three runs?**
Three passes out of three are consistent with a true success rate as low as 44%. Proving that an agent succeeds on every
one of three attempts at least 90% of the time takes about 86 passes in a row (`product_research.md` §6.3). Kensa
reports what was observed and never claims more.

**Can I use AI judges?**
Yes. A judge affects decisions only after it agrees with human labels on held-out examples, and that right expires when
its model, prompt or item kind changes (JUDGE-04, JUDGE-05).

**Does my data leave my machine?**
Not in local or self-hosted mode. Transcripts stay in your own store, which is never committed to your repository. If you choose hosted
judges, only the item being graded is sent, after redaction (SEC-03, SEC-04). Kensa never stores your model keys.

**What is the evidence record?**
A signed file containing the decision, the policy used, what was tested, the numbers, the integrity status and links to
every trial. Anyone can check that it has not been altered. A signature proves who issued the record, not that the
result is true; that is why the record links to the evidence (`../technical/design.md` §13).

**What does it cost?**
The open core is free. Price hypotheses, not yet tested: Team $300 to $800 a month; Enterprise $25,000 to $60,000 a year;
a fixed-scope reliability assessment $8,000 to $20,000. Compute and model costs pass through at cost. Pricing is per
protected agent or release stream, never per trace, so collecting more evidence is not penalised
(`product_research.md` §7.3).

**Which agents work best today?**
Agents whose outcomes can be checked in a system of record. Kensa's first reference tasks cover customer-service and
back-office agents: refunds, account changes, invoices and records (`brd.md` §A3.1).

---

## Internal FAQ (team and future investors)

**Why now?**
Agents are moving into production faster than trust in them is growing. 87% of teams run evals, but only 12% are
confident in them. Gartner expects over 40% of agentic projects to be cancelled by the end of 2027, partly for weak risk
controls. Buyers have started to ask for evidence: Texas DIR published AI vendor questions in December 2026. Certification
is forming, with AIUC-1 and its SOC 2 pairing due in early 2027. And no evidence format has been adopted yet
(`product_research.md` §3.8, §4.4, §4.5).

**How big is the market?**
Small today. The bottom-up base case is about $256M gross for 2026, or about $190M after excluding spend locked into cloud
bundles; the range is $34M to $1.2B. SAM for the first product is about $60M to $80M. A realistic three-year SOM is
$1M to $4M in annual revenue (`product_research.md` §4.6). The category becomes large only if buyers, auditors or
insurers come to require repeatable release evidence (§4.8).

**Who is the first customer?**
Agent vendors with 20 to 300 staff selling agents that do stateful work, starting with customer-service and back-office
agents. Assurers (certifiers and auditors) are the channel. Enterprises come next, often brought in by a vendor whose
customer has seen a Kensa record (`brd.md` §B1).

**What is the competition, and why won't they just do this?**
Running and grading trials is a commodity: Harbor, Inspect, the three clouds and a dozen platforms. Each piece of Kensa's
wedge exists somewhere. What is missing is the combination: a decision across harnesses, bound to a declared policy,
with validated graders and an integrity status, recorded in a form a reviewer can check. Harbor could add intervals.
Raindrop or Judgment Labs could extend their verdicts. Our answer is speed to reviewer acceptance and neutrality, which
model vendors and observability owners cannot credibly offer (`product_research.md` §5.8, §5.9).

**What is the moat?**
There is none today. Code is easy to copy. The defensible assets are:
- an evidence format that reviewers accept;
- calibration sets kept across model versions;
- a library of confirmed failures;
- release history and baselines.

These have to be designed in from the POC (`product_research.md` §5.9).

**What is the business model?**
An open core for adoption. Paid Team and Enterprise tiers for shared history, reviewer workflows, calibration upkeep and
self-hosting. Reliability assessments for learning. The POC is local and self-hostable. A hosted control plane, with
customer data kept in the customer's environment, is the proposed paid tier later and needs an architecture decision
(`product_research.md` §7.7).

**What are the biggest risks?**
- Buyers do not pay for evidence.
- Reviewers do not accept the record.
- Harbor or a funded entrant ships the decision layer first.
- An incorrect "ready" causes harm.
- Dependence on Harbor, whose ownership is not stated.

Each risk has an experiment or a response in `product_research.md` §9.

**What would make us stop?**
The kill criteria come before building much:
- Fewer than 5 of 20 interviewed leads describe a costly release problem.
- No more than 1 of 5 manual reports changes anything.
- Users prefer a notebook to Kensa.
- No reviewer would accept the record.
- Fewer than 2 of 5 paid pilots renew.

(`product_research.md` §9.2)

**What has been validated, and what has not?**
*Validated by desk research:* the measurement problems (single runs, judge error, test gaming); the gap in the
combination; and investor appetite for the category (`product_research.md` §3.7, §4.7).
*Not validated:* that anyone will pay, that reviewers will accept the record, and that Kensa beats a script on time to
a trusted decision. No customer interviews have been run.

**What has to be true for this to work?**
1. Agents in production keep multiplying.
2. Buyers or assurers start requiring repeatable evidence.
3. Kensa's record becomes the accepted format across harnesses.
4. Neutrality is valued after this year's consolidation.
5. The evidence data compounds.

(`product_research.md` §4.8)

**What happens first?**
A proof of concept: the Harbor importer, statistics with tasks as the unit, the policy file and three-way decision,
integrity flags with the hacked-trial rule, and the signed record. Alongside it, the problem is tested with 20
interviews and 5 manual reports (`../technical/tasks.md`, Evidence layer · POC). Investor conversations wait for the POC.

---

## Hard questions review

The ten toughest questions a sceptical investor or buyer would ask. Each answer here is honest, and each is covered above.

| # | Question | Answer | Where |
|---|---|---|---|
| 1 | "Isn't this a feature Harbor ships next quarter?" | Partly yes: intervals and pass^k are features. The defensible part is reviewer acceptance and neutrality across harnesses | Internal FAQ: competition, moat |
| 2 | "Who has paid for this?" | Nobody yet. Stage 0 tests it before building | Validated and not validated |
| 3 | "The market is $190M. Why is it interesting?" | It is interesting only if evidence becomes required. That is the bet, tested by Experiment 8 | How big is the market |
| 4 | "Why would a vendor show customers evidence that could hurt them?" | Because customers already ask, and an unchecked answer loses deals. Not yet validated | Why now; Experiment 1 |
| 5 | "Raindrop already gives a verdict. Why you?" | It works inside one platform, and its criteria are not published. Kensa is cross-harness, with a policy declared in advance | External FAQ |
| 6 | "Why trust your statistics over Microsoft's?" | Foundry tests are good. Kensa's difference is tasks as the unit, pass^k and gate rights, applied across clouds | External FAQ |
| 7 | "What if an AI judge is wrong in your 'ready'?" | Judges gate only with current human calibration; unverified references never gate; a "ready" states its scope | External FAQ: AI judges |
| 8 | "Why open core? Won't people just self-host free?" | Many will, which drives adoption. Revenue comes from shared history, reviewer workflow and calibration upkeep | Business model |
| 9 | "What if AIUC-1 certificates replace evidence?" | Then certifiers need evidence to certify against. Assurers are our channel | Who is the first customer |
| 10 | "What is the moat in two years?" | The evidence format, calibration history, failure library and baselines. None exists today | Moat |
