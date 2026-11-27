# Testing strategy

No functional prototype exists, so no protocol validation has been performed. The reference implementation should publish fixtures, topology, commands, expected and observed results, and limitations for these draft acceptance scenarios.

| Scenario | Draft acceptance evidence |
| --- | --- |
| Portable document | The schema validates association, small-business, and self-employed examples; the editor imports and exports them without a backend. |
| Replication | Independent instances synchronize a public document asynchronously with ETags and expose freshness. |
| External edit | One OAuth test client may change only authorized fields; stale `If-Match` writes fail. |
| Cooperative transfer | Authenticated request, independently verified private contact, both instance signatures, old-server write stop, higher epoch, forwarding reference, and UUID continuity are observed. |
| Post-transfer access | External clients obtain new OAuth authorization; no token or authenticated request crosses domains. |
| Data recovery | An available replica exports a public document without thereby claiming original UUID authority. |
| Partition simulation | Experimental instances test recovery, simultaneous takeover, higher-epoch precedence, deterministic equal-epoch outcomes, and convergence after reconnection. |
| Privacy | Deletion propagation, bounded retention, and conflicting deleted-data versions are exercised and documented. |

The partition simulation is the Month-2 Go/No-Go input. Passing a scenario is not a general security, legal-identity, availability, or production-readiness claim.
