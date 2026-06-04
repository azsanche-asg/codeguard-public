# Project Status

CodeGuard currently exists as a deterministic local authorization layer for coding-agent actions.

Implemented project areas:

- pre-execution decisions for proposed file, command, git, validation, and release-like actions
- deterministic `PROCEED`, `DEFER`, `ESCALATE`, and `BLOCK` semantics
- local dashboard implementation
- demo scenario fixtures and demo recording workflow
- synthetic benchmark and evidence scaffolding
- production-routing gate design completed as design only

Current boundaries:

- real-agent evidence has not started
- real calibration has not started
- production-authoritative calibrated or advisory routing is not enabled
- deterministic CodeGuard decisions remain authoritative
