# Trust model

## Proposed succession policy

Each profile may publish a signed, replicated ordered list of authorized successor servers. This policy is a proposal, not a deployed mechanism. It should be controlled by the profile's legitimate responsible parties and include its version and authorization generation.

Recovery keys should be held by independent custodians. A policy could require a signature quorum—for example, two out of three custodians—to approve a controlled authority transfer. The transfer must create a signed record, activate one new authority, and revoke the prior authority for subsequent updates.

A server outage must never activate succession automatically. This avoids treating an availability incident as proof that authority should move.

## Institutional trust

Cryptographic identifiers alone do not establish that a keyholder represents an institution. FediOrg may support signed attestations from suitable issuers, but issuer selection, verification rules, legal effect, and revocation semantics are not specified. Operators retain local trust policies: they may accept, limit, or defederate other servers based on security, legal, or operational criteria.
