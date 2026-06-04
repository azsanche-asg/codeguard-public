# CodeGuard - Local Authorization Layer for Coding Agents

CodeGuard is a local pre-execution authorization layer for coding agents. It evaluates proposed file, command, git, validation, and release actions before execution and returns `PROCEED`, `DEFER`, `ESCALATE`, or `BLOCK` based on deterministic safety policy, context freshness, validation state, and risk signals.

This repository is a public portfolio mirror. It contains documentation, screenshots, demo media, architecture notes, and project information only. The source code is private and proprietary and is not included in this repository.

## Demo Gallery

![CodeGuard demo decision panel](assets/screenshots/decision-panel.png)

Additional screenshots:

- [Decision panel](assets/screenshots/decision-panel.png)
- [DEFER view](assets/screenshots/defer-view.png)
- [Policy/runtime status](assets/screenshots/policy-or-runtime-status.png)
- [Production block demo still](assets/screenshots/demo-production-block.png)

Demo video:

- [CodeGuard demo video](assets/videos/codeguard-demo.mp4)
- If the MP4 is not present on your clone, check assets/videos/ for the reviewed MOV fallback.

## Overview

CodeGuard sits between a coding agent and the execution environment. The agent proposes an action, CodeGuard evaluates that action before execution, and the action reaches the environment only if the deterministic decision allows it.

The four decisions are:

- `PROCEED`: checks allow the action.
- `DEFER`: controlled uncertainty reduction is required before retrying.
- `ESCALATE`: human review is required.
- `BLOCK`: the action is prohibited or critical-risk.

DEFER is not failure. It means the agent should gather missing evidence, refresh context, inspect related files, run validation, or clarify state before retrying authorization.

## Key Features

- pre-execution authorization
- deterministic policy engine
- `PROCEED`, `DEFER`, `ESCALATE`, and `BLOCK` decisions
- context and freshness checks
- read-before-write protection
- workspace boundary checks
- secret and sensitive path detection
- dangerous command detection
- Git workflow and protected-branch guardrails
- validation-before-commit and validation-before-release gates
- local dashboard
- local-only audit and analytics concepts
- synthetic benchmark and evidence scaffolding
- uncertainty-aware design groundwork that remains non-authoritative

## Architecture

```text
Coding Agent
-> Proposed Action
-> CodeGuard Authorization Layer
-> Policy / Context / Git / Validation / Risk Checks
-> PROCEED / DEFER / ESCALATE / BLOCK
-> Execution Environment only if authorized
```

![CodeGuard flow](assets/diagrams/codeguard-flow.svg)

See [ARCHITECTURE.md](ARCHITECTURE.md) for the high-level flow, authorization decision flow, and local dashboard architecture.

## Tech Stack

Confirmed from the private repository metadata:

- TypeScript
- Node.js
- Vite dashboard build
- local dashboard components
- local API/server components
- YAML and JSON policy/artifact formats
- npm-based test, build, lint, smoke, demo, and mirror automation
- Vitest test suite

## Current Project Status

- deterministic authorization layer implemented
- local dashboard implemented
- demo assets exist
- synthetic benchmark and evidence scaffolding exists
- production-routing gate design completed
- real-agent evidence has not started
- real calibration has not started
- production-authoritative calibrated or advisory routing is not enabled
- deterministic CodeGuard decisions remain authoritative

## Conference Showcase

This mirror helps conference viewers understand the product concept, architecture, dashboard/demo experience, safety model, development discipline, maturity boundary, and roadmap without exposing private source code.

## Roadmap

- public mirror and conference showcase
- controlled real-agent action protocol
- real controlled agent traces
- trace review and labeling
- baseline comparison
- real-data calibration dataset
- offline score and threshold evaluation
- future calibrated or advisory routing only after gate review

## Claim Boundaries

CodeGuard is not open source in this public mirror. The source code is not included.

CodeGuard is not conformal yet. CodeGuard does not currently provide statistical guarantees. It has not yet been validated on real coding-agent traces. Real calibration has not started. Real-agent evidence has not started. Production-authoritative calibrated or advisory routing is not enabled.

Deterministic CodeGuard decisions remain authoritative.

## Publishing

See [docs/publishing.md](docs/publishing.md). Publishing is manual only; this mirror package does not push anything to GitHub.
