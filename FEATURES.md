# Features

CodeGuard is a local pre-execution authorization layer for coding agents.

Feature overview:

- pre-execution authorization for file, command, git, validation, and release-like actions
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

The central design behavior is DEFER: the agent is not told that work has failed. It is told what evidence is missing so it can reduce uncertainty and retry authorization.
