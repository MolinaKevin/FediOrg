# Architecture

## Design direction

FediOrg proposes a language-independent federated architecture. A profile has one server with current **write authority** at a time; multiple other servers may keep local read replicas. Standardized interfaces should allow independent implementations rather than require one codebase.

Synchronization is a required design concern, but its wire protocol is **not yet selected**. A replica can serve known public data during an interruption at the responsible server, subject to freshness information. Replication never grants write authority.

## Roles to keep separate

The design separates:

- **Hosting**: where a copy is stored or served.
- **Profile ownership/control**: the organization or person entitled to govern the profile.
- **Write authority**: the server currently allowed to publish a new authoritative version.
- **Recovery authority**: people or custodians able to authorize a transfer under a signed policy.

These roles may coincide in a small deployment but must not be conflated by the protocol.

## Proposed minimum interfaces

Pending validation, interoperable implementations may need interfaces for public profile retrieval, capability/discovery metadata, authenticated edits, replica synchronization, and signed authority-transition records. Their media types, endpoints, and trust semantics are open questions. See [identity](identity.md), [authorization](authorization.md), and [replication](replication.md).

## Non-binding design constraints

The architecture should reuse existing Web and Open Source standards where they meet the need, preserve a stable profile identifier across a hosting change, and avoid requiring global consensus. It is not a final protocol specification.
