# Replication

FediOrg proposes replication and synchronization of public profile data between independent servers. The transport and cryptographic formats are pending selection.

## Proposed integrity rules

Each authoritative update should carry a digital signature, a monotonic version, and an authority generation. The generation changes on a valid authority transfer, allowing receivers to reject later-looking updates from a revoked authority. Concurrent writes should use conditional requests such as `ETag` / `If-Match` defined by [HTTP Semantics (RFC 9110)](https://www.rfc-editor.org/rfc/rfc9110), or an equivalent optimistic-concurrency mechanism.

Replicas should expose their version, authority generation, and observation time so consumers can identify stale data. A replica may provide a readable public copy during an interruption of the responsible server, but cannot accept authoritative writes merely because the responsible server is unavailable.

Known replica references should be stored independently of any single replica where possible. Discovering replicas that were never recorded remains an open question.
