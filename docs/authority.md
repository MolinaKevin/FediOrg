# Authority records and transfer

## Common draft record

Cooperative transfer and experimental emergency takeover use a common signed authority record. It conceptually includes the profile UUID, monotonically increasing authority epoch, responsible-server identifier, predecessor authority reference, authorized server information, successor configuration, and relevant signatures. A record's embedded public key is not trusted merely because the record contains it.

Replicas keep the authority chain and previously trusted instance keys to verify records. How first trust is established, keys rotate, and a lost instance key is handled remains unresolved.

## Cooperative transfer — core functionality

A transfer requires an authenticated organization request, destination confirmation through a verified private contact channel, signatures from both server instances, and a new record with a higher epoch. Before activation, the old server permanently stops writes; it then publishes a forwarding reference to the destination. The UUID remains unchanged. Interrupted transfers, stale backups, and incomplete-transfer recovery remain specification questions.

## Emergency takeover — experimental only

Organizations may optionally configure an ordered list of consenting successor servers. Previously authorized successors may attempt manual takeover after verified private-contact confirmation or automatic takeover after prolonged unavailability. Higher valid epochs take precedence; equal epochs are resolved deterministically using the previously established successor priority and stable server identifiers. Unauthorized records are rejected regardless of epoch.

Servers should converge after communication returns, but partitions can create temporary conflicting authorities and data loss. Available conflicting document versions should be retained for manual review, subject to deletion and retention requirements. Concurrent successor-configuration changes during takeover are outside the experiment. No fixed server count is required; three independent instances are sufficient for experimental testing.
