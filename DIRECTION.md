# Driftlog development plan

Show what two people see while disconnected and explain the merge after reconnection.

**Design reference** · [Automerge](https://automerge.org/docs/reference/concepts/)

These are proposed milestones. Each stage includes a check that demonstrates the result.

## Next · Replica notebook

Record edits on two replicas and visualize causal dependencies, concurrent values and merge results.

**Acceptance check** · Check that shuffled, duplicated and delayed deliveries converge on the same state and retain the documented conflicts.

## Then · Restartable sync

Persist a per-peer checkpoint and resume a partially delivered history after restart.

**Acceptance check** · Interrupt every batch boundary and verify no lost operations. Reject an incompatible checkpoint version.

[Back to the README](README.md)
