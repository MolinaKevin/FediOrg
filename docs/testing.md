# Testing approach

No tests have been run because no implementation exists. A reference implementation should publish reproducible acceptance evidence for at least the following scenarios.

| Scenario | Acceptance criterion |
| --- | --- |
| Two separate instances | A profile created on one instance can be retrieved and verified on the other using documented interfaces. |
| Authorized external edit | A platform with a valid scoped grant updates only its permitted profile fields. |
| Unauthorized edit | Missing, expired, revoked, or insufficient authorization is rejected without state change. |
| Synchronization | A public authoritative update reaches a replica and preserves its version and signature metadata. |
| Concurrent writes | A stale conditional write is rejected or explicitly resolved without silent overwrite. |
| Responsible-server outage | A replica remains readable with visible freshness status and does not gain write authority. |
| Authorized transfer | Required recovery authorization produces one valid new authority generation. |
| Identity continuity | The stable profile identifier resolves to the new authority after transfer. |
| Revoked authority | A post-transfer update signed by the previous authority is rejected. |

Each scenario should state fixtures, topology, commands, expected results, observed results, and limitations. Passing these tests would validate only those scenarios, not general security or production readiness.
