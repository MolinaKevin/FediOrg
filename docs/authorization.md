# Authorization

External platforms should be able to edit a profile only through explicit, profile-specific, revocable authorization. [OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) is the baseline family to evaluate; the final OAuth profile, grants, sender constraints, and discovery mechanism are undecided.

## Proposed boundaries

An authorization server should be discoverable from the profile's authority metadata. Grants should identify the profile and narrowly scoped operations, such as updating opening hours but not changing recovery policy. Users must be able to revoke grants.

Ordinary editorial permissions are distinct from critical operations: changing current authority, succession policy, recovery custodians, or legal identity attestations requires stronger, separately designed authorization.

The OAuth model used by [AT Protocol](https://atproto.com/specs/oauth) is a candidate for evaluation, not an adopted dependency. A transfer of authority must require authorization discovery and grants to be renewed or re-established; old credentials must not silently control the new authority.
