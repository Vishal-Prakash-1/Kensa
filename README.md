# Kensa

*検査, "inspection".*

Kensa is a local-first evaluation harness for AI agents. It runs isolated multi-trial tests, grades them with calibrated
judges, and reports pass rates with confidence intervals and cost. It evaluates both worker agents and meta agents (agents
that build agents) with one model, runs on local models or large hosted models by switching one profile, and works as a
CLI or an MCP server that can federate results from other eval systems.

## Specs

| Doc | What it covers |
|---|---|
| [`specs/technical/requirements.md`](specs/technical/requirements.md) | Goals, non-goals, requirements with IDs, priorities and acceptance tests |
| [`specs/technical/architecture.md`](specs/technical/architecture.md) | System context, components and boundaries |
| [`specs/technical/design.md`](specs/technical/design.md) | Schemas, algorithms and interfaces |
| [`specs/technical/tasks.md`](specs/technical/tasks.md) | Delivery plan and status |
| [`specs/business/product_research.md`](specs/business/product_research.md) | Market research, competitors, coverage, Porter analysis, design assessment and differentiation options |
| [`specs/business/brd.md`](specs/business/brd.md) | Business requirements, market study summary and product requirement description |
| [`specs/technical/hld.md`](specs/technical/hld.md) | High-level design of the evaluation service: context, components, flows, trust boundaries, deployment (draft) |
| [`specs/business/pr_faq.md`](specs/business/pr_faq.md) | PR FAQ - Draft: working-backwards press release and FAQ |
| [`specs/technical/eval_harness_design.html`](specs/technical/eval_harness_design.html) | Eval harness design (open in a browser) |
