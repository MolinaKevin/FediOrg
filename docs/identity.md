# Identity and discovery

FediOrg needs a profile identity that can survive a change of hosting provider. This is a requirement; no identifier scheme has been selected.

## Options to evaluate

- [DID Core](https://www.w3.org/TR/did/) defines decentralized identifiers and DID documents, but each DID method brings distinct dependencies and governance.
- `did:plc` should be evaluated for its AT Protocol-specific registry and operational assumptions.
- `did:web` should be evaluated for its dependence on continued control of a web domain and HTTPS hosting.
- [WebFinger (RFC 7033)](https://datatracker.ietf.org/doc/html/rfc7033) can discover information for an entity using HTTP, but is not itself a portable authority model.

Domain names, registries, and external resolution services are dependencies with failure, transfer, and cost implications. The design must also support profiles without a domain controlled by the profile owner.

## Identity is not legal representation

Cryptographic control of an identifier proves control of keys or a method-specific mechanism; it does not automatically prove legal representation of an organization. Institutional identity may require separately verifiable, signed attestations; see [trust model](trust-model.md).

## Discovery proposal

Discovery should return the responsible server and known replicas without making the identifier inseparable from a current host. The exact resolution sequence, cache rules, signed metadata, and handling of unknown replicas remain open.
