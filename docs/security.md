# Security considerations

This draft addresses unauthorized profile edits, stale writes, erroneous transfers, lost availability, stale backups, and partitioned networks. It does not claim a validated authority protocol.

Controls under consideration are OAuth scope and revocation, conditional HTTP writes, server-instance signatures on authority records, verified private-contact confirmation, replicated authority history, and retention of conflicting public versions for review. Implementations must reject authority records that fail verification or are unauthorized under the prior valid configuration, even if their epoch is higher.

Emergency takeover can create simultaneous apparent authorities during a partition. Higher valid epochs and deterministic equal-epoch tie-breaking are convergence rules, not a guarantee that two servers never accept conflicting writes. Operators must document stale-data and data-loss risks.

Private administrative data must not move with replicas. OAuth credentials must not cross domains during transfer. Security claims require prototype implementation, review, and tests.
