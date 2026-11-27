# Alternatives and prior art

This comparison is a research map, not an interoperability, maturity, or suitability claim. Entries marked **investigate** require primary-source review during the funding period.

| Approach | Existing contribution | FediOrg's proposed contribution / question |
| --- | --- | --- |
| Google Business Profile | Centralized business-profile management. | Portable, provider-independent public documents; no claim of integration. |
| OpenStreetMap | Open, collaborative geographic data. | Organization-controlled portable profiles and administration are a different scope. |
| Wikidata | Community-curated linked data and identifiers. | Not a hosted, organization-administered profile authority system. |
| Schema.org | Widely used descriptive vocabulary. | Reuse it as the JSON-LD vocabulary; it does not itself define replication or authority transfer. |
| Open Business Record | **Investigate** its format, governance, licensing, and interoperability. | Determine whether it can be reused for business data rather than duplicate it. |
| Human Services Data Specification (HSDS) | Structured human-services data exchange. | **Investigate** reuse for service-oriented fields; it is not assumed to solve general authority transfer. |
| ActivityPub account migration | Federated account-migration mechanisms in a social-protocol context. | **Investigate** transferable lessons; FediOrg is not adopting ActivityPub by default. |
| Hubzilla nomadic identities | Portable/nomadic identity concepts. | **Investigate** operational and trust assumptions before comparison. |
| did:webvh | Versioned web-based DID approach. | **Investigate** whether its resolver, key, and hosting assumptions conflict with the no-global-resolver/no-personal-key goals. |
| AT Protocol | Repository, identity, and OAuth ecosystem. | No mandatory adoption of AT Protocol or PDS; evaluate only reusable ideas and dependencies. |

FediOrg's distinct proposal is a standalone, UUID-based public profile document plus optional HTTP replication, OAuth editing, cooperative server transfer, and explicitly experimental successor takeover without a central authority.
