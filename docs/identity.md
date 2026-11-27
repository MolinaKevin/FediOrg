# Identity and discovery

Each profile has a stable UUID, represented in draft JSON-LD examples as a `urn:uuid:` identifier. The UUID persists when the responsible server changes, but it is not a legal identity, an account, a domain name, or proof that a holder represents an organization.

FediOrg intentionally defines no global UUID resolver. A document remains usable by itself; an application can obtain a hosted profile from a known server or an available replica. Discovery of the current responsible server is a federation question based on replicated authority history and forwarding references, not a universal lookup service.

Server authenticity is established through trusted instance keys and verified authority records, not simply by accepting a public key embedded in an incoming record. Legal organizational identity verification is outside the initial threat model. Initial trust establishment, instance-key rotation, and key-loss recovery remain open specification questions.
