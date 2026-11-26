# Alternatives and reuse

FediOrg should not assume it needs a new protocol. The MVP research must compare and reuse existing technologies where possible.

| Candidate | Reusable value | Limitation for this problem |
| --- | --- | --- |
| Google Business Profile | Familiar business-profile workflow | Centralized service and platform dependency. |
| OpenStreetMap | Open geographic data and community governance | Not a profile authority, recovery, or delegated-editing protocol. |
| Wikidata | Open linked identifiers and statements | Community-curated knowledge base, not organization-controlled profile hosting. |
| Schema.org on a site's own pages | Established semantic vocabulary and search consumption | Does not define portable authority, synchronization, or authorization. |
| [ActivityPub](https://www.w3.org/TR/activitypub/) | Federated client/server and server/server model | Optimized for social activity delivery; authority transfer and profile replication need analysis. |
| [NGSI-LD](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.08.01_60/gs_CIM009v010801p.pdf) | Linked-data context information APIs | Scope and deployment complexity may not fit a small organization-profile MVP. |
| [AT Protocol](https://atproto.com/specs/) | Portable identity, repositories, OAuth work | Ecosystem and method-specific assumptions require careful evaluation. |
| [Certified](https://certified.earth/) | Potential model for shared administration of institutional accounts | Must be assessed for governance fit, maturity, and interoperability. |
| [Open Referral](https://openreferral.org/) | Human-service directory vocabulary and exchange practice | Domain-specific and not a general authority/replication solution. |
| OBR and DeDi | Relevant European interoperability initiatives to investigate | Exact specifications, maturity, licensing, and reuse suitability need evidence-based review. |

This table is an initial research map, not a compatibility claim or endorsement. Research should document the functionality already provided, dependencies introduced, gaps remaining, and reuse path before designing new components.
