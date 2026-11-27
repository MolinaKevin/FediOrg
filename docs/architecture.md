# Architecture

## Draft design

FediOrg is a storage- and programming-language-independent, document-first specification. Its portable public profile format uses JSON-LD based on Schema.org and JSON Schema validation. An application may implement only this format; federation is optional.

A hosted profile has exactly one **responsible server** for an authority epoch and may have any number of **replica servers**. A **client application** reads profiles and, when authorized, edits through the responsible server. These roles must remain distinct: a replica is not automatically a successor, and a client never gains server authority.

The profile UUID is stable across cooperative transfers. It identifies the profile record, not the legal identity or representation of an organization. FediOrg has no central registry, central authority, or global identity resolver.

## Boundaries

Servers manage their own instance signing keys. Organizations and individuals do not need personal cryptographic keys or dedicated infrastructure. Standalone documents require no signature merely to be created, edited, imported, or exported.

The design does not mandate a database, AT Protocol/PDS infrastructure, blockchain, Raft, etcd, quorum, leases, or synchronized clocks. It also does not promise exclusive write authority during a network partition.

See [data model](data-model.md), [replication](replication.md), [authorization](authorization.md), and [authority records](authority.md).
