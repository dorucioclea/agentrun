---
packages: @parcha/agentrun-serve, @parcha/agentrun-client, @parcha/agentrun
kind: feature
---
Record tasks executed by existing Claude Agent SDK and Codex SDK backends through scoped, idempotent run receipts. Keep execution and cancellation in the application while the server records bounded evidence, independently checks opt-in notes and skills, pins accepted context for later tasks, and accounts for SDK and reflection usage without inventing unknown counters.

Keep completed, failed and cancelled SDK runs in the learning cost series by persisting their canonical execution path with terminal usage. A failed or stalled terminal read leaves cost and metrics unknown, and a stop received during that read is taken with the end rather than lost.

When the backend marks its evidence incomplete, retain valid cost and token aggregates but leave its execution path unknown, so the learning cost series counts and excludes that partial trace.

Failed or cancelled SDK runs record why learning stopped alongside their final state, without asking a reflection model or leaving learning shown as seeded.
