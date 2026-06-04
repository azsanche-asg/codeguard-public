# Architecture

CodeGuard sits between a coding agent and the local execution environment. The agent proposes an action. CodeGuard evaluates the action before execution, using deterministic policy and local runtime evidence, then returns one of four decisions.

```text
Coding Agent
-> Proposed Action
-> CodeGuard Authorization Layer
-> Policy / Context / Git / Validation / Risk Checks
-> PROCEED / DEFER / ESCALATE / BLOCK
-> Execution Environment only if authorized
```

Core ideas:

- `PROCEED` means the deterministic checks allow the proposed action.
- `DEFER` means controlled uncertainty reduction: gather missing evidence, refresh context, or run validation before retrying.
- `ESCALATE` means human review is required before the action should proceed.
- `BLOCK` means a prohibited or critical-risk action should not execute.

Diagrams:

- [CodeGuard high-level flow](assets/diagrams/codeguard-flow.svg)
- [Authorization decision flow](assets/diagrams/authorization-decision-flow.svg)
- [Local dashboard architecture](assets/diagrams/local-dashboard-architecture.svg)
