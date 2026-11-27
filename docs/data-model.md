# Data model

## Draft portable profile document

The provisional format is JSON-LD based on Schema.org and is constrained by the draft [JSON Schema](../schema/profile.schema.json) and [context](../context/fediorg-context.jsonld). A profile document contains:

- a UUID profile identifier, document version, and schema version;
- an organization type, name, and description;
- public contact information, websites, and other public links;
- location and opening hours where applicable; and
- extensible public metadata.

`documentVersion` is an optimistic-concurrency revision of the content document. `authorityEpoch` belongs to the authority history and changes only on a valid authority transition; it is not a substitute for a document revision. UUIDs are identifiers, not evidence of legal identity.

## Public and private data

Only public profile fields are represented in the portable document and replicated by default. Private administrative contacts, contact-verification evidence, OAuth grants/tokens, account-recovery data, and server operational records are separate and must not be replicated as profile data. The examples are fictitious drafts.

The `metadata` object is deliberately extensible. Implementations should namespace extensions and must not reinterpret unknown data as authority or authentication proof.
