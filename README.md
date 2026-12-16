# EXTERNAL VALIDATION — the three things that would prove the name

**Status (updated 16 December 2026): requirement 3 is met with limits; requirements 1 and 2 are not met.**
No claim is upgraded. `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.`

| Requirement | Status | Artifact |
|---|---|---|
| 1. Third-party AGI benchmark, human level, external evaluator, rows + harness published | **Not met** | ARC-AGI-2 rows published: **0/120 public**, 47/1,000 training — the opposite of human level |
| 2. External replication of compounding beyond two steps at a matched budget | **Not met** | Replication kit + pinned rows published for RSI-PD-1 / RSI-SEL-1 / RSI-REP-1; no outside replication yet |
| 3. One signed external attestation | **Obtained, with limits** | [Darla Brown](https://zenodo.org/records/25246277), 15 December 2026: signed run of the frozen KSR-81R engine ([record](https://github.com/cainstudio/cain-43-independent-reproduction/tree/main/external_reproductions/2026-12-15-darla-brown)); run output not public yet. An earlier [paid scoped review](https://github.com/cainstudio/cain-42-external-review-ledger) is also signed; its independence is not established |

## What is public now

- **ARC2-1** — `cainstudio/cain-42-frontier-arc2-1` — 1,120 per-task rows; verifier 12/12.
- **CLADDER-1** — `cainstudio/cain-42-frontier-cladder-1` — 10,560 per-task rows; verifier 12/12.
- **RSI-PD-1 / RSI-SEL-1 / RSI-REP-1** — sealed experiments with rows and verifiers.

## What is missing

An evaluator who does not report to this team, an outside replication of compounding
beyond two steps, and the public run output for the KSR-81R reproduction. Those cannot be produced by this repository; they must be
obtained.

## Run the replication yourself

See `REPLICATION.md`. If you are outside this team and you run it, publish the result
and sign `ATTESTATION/TEMPLATE.json`. A FAIL is published with the same weight as a PASS.
