# Data model

## Semantic baseline

FediOrg proposes [Schema.org](https://schema.org/) as the primary descriptive vocabulary and [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) as a compatible representation. The baseline covers contact points, addresses and locations, opening hours, descriptions, services, and external links.

Profiles should distinguish an `Organization`, a self-employed `Person`, and a physical `Place` or `LocalBusiness`; a legal organization may operate several establishments. This prevents a location from being mistaken for its operator.

Persistent identifiers are a requirement, but their syntax and resolution method are not yet chosen. See [identity](identity.md).

## Proposed FediOrg metadata

The following concepts are needed but are not Schema.org terms and are therefore proposed extensions, prefixed `fediorg:` in preliminary examples:

- current write authority and authority generation;
- monotonic profile version and signed update metadata;
- known replica references and their observed freshness;
- signed succession/recovery policy;
- visibility classification and administrative metadata.

The namespace, JSON-LD context, cardinalities, and cryptographic representation are pending specification work. [Examples](../examples/) are illustrative only.

## Public and private data

Public profile data is intended for discovery and replication. Administrative data—operator contacts, authorization grants, recovery materials, audit details, and private legal records—must be separate and must not be assumed publicly replicable. Implementations must expose only the fields selected for publication and account for the privacy constraints in [privacy](privacy.md).
