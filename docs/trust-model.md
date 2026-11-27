# Trust and security model

FediOrg separates server authenticity from legal organizational identity. A verified instance key and authority record establish that a recognized server made a protocol statement; they do not prove legal representation of an organization. Malicious server operators and legal identity verification are outside the initial threat model.

Server software manages instance keys and signs authority records. Trust in a key comes from prior trusted state or an unresolved initial-trust procedure, never only from the key appearing inside a new record. Replicas retain previously trusted public keys to verify history. Key rotation and key loss are unresolved.

The core security boundaries are private-contact verification for cooperative transfer, OAuth scopes for edits, ETag conditional writes, and a persistent old-server write stop. Network partitions, stale backups, compromised servers, and implementation flaws remain risks. Emergency takeover is experimental and does not guarantee exclusive authority or lossless recovery.
