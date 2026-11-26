# Security

This preliminary threat model considers malicious servers, unauthorized modifications, impersonation of organizations, compromised responsible servers, stolen or lost keys, malicious custodians, split brain (simultaneous authorities), and stale replicas.

## Proposed mitigations to validate

Signed updates, authority generations, conditional writes, narrowly scoped revocable authorization, signed succession policies, and independent recovery custodians are candidate controls. A transfer must revoke prior authority and be independently verifiable. Recovery after an attack should rotate keys, publish a signed transition, notify replicas, and preserve enough evidence for clients to reject revoked authorities.

Operational profile editing must remain separate from control of the identifier, authority, and recovery policy. This limits a compromised editor token but does not eliminate harm from a compromised authoritative server.

## Limits

No current design eliminates endpoint compromise, coercion, legal disputes, client implementation flaws, or a coordinated quorum of malicious custodians. Network partitions can still create conflicting views; preventing and resolving split brain is an open architectural issue. Security claims require implementation, review, and testing before they can be made.
