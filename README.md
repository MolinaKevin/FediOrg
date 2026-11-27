# FediOrg

FediOrg is an open, draft specification for portable and federated public profiles of organizations, associations, small businesses, and self-employed people. It lets an organization maintain public information independently of any one software provider and share it interoperably.

FediOrg is document-first: a JSON-LD profile can be created, edited, imported, and exported without adopting federation. The proposed federation layer adds asynchronous replication and server-mediated administration; it does not require a central registry, a global identity resolver, AT Protocol infrastructure, a database choice, organization-held private keys, or dedicated infrastructure.

## Status

This repository is in the conceptual and specification phase. There is no functional prototype and every schema, protocol message, and example here is a **draft**, not a stable standard or interoperability claim. FediOrg is independent of [SOMOS](https://somos.social/); SOMOS is the planned first pilot integration and responsible pilot server.

## Architecture at a glance

- Profiles have stable UUIDs, but a UUID is not proof of legal identity.
- Public profile documents use JSON-LD based on Schema.org and are validated with JSON Schema.
- A hosted profile has one responsible server and zero or more replica servers. Client applications edit only through OAuth authorization at the responsible server.
- Replication uses HTTP and ETag-based conditional requests. It is asynchronous and does not guarantee availability, exclusive writes during partitions, or lossless recovery.
- Cooperative transfer is core functionality. Emergency takeover is a separate experimental proposal.

## Documentation

- [Architecture](docs/architecture.md), [data model](docs/data-model.md), and [identity](docs/identity.md)
- [Federation and replication](docs/replication.md), [authorization](docs/authorization.md), and [authority records](docs/authority.md)
- [Trust and security](docs/trust-model.md), [privacy](docs/privacy.md), and [testing strategy](docs/testing.md)
- [Alternatives](docs/alternatives.md), [non-goals](docs/non-goals.md), and [open questions](docs/open-questions.md)
- Draft [JSON Schema](schema/profile.schema.json), [JSON-LD context](context/fediorg-context.jsonld), [profile examples](examples/), and [authority-record examples](examples/authority-records/)

See the six-month [roadmap](ROADMAP.md) and [contribution guide](CONTRIBUTING.md).
