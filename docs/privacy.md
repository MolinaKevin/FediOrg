# Privacy

FediOrg separates public profile data from private administrative contact information. Each participating successor verifies the private contact channel independently; that contact information and its verification evidence must not be replicated between servers. This document is technical guidance, not legal advice.

The specification must define confirmed deletion propagation, bounded replica retention, and treatment of conflicting versions that include deleted data. Compliant replicas should confirm withdrawal/deletion handling, while retained conflicting copies must be restricted or deleted according to the applicable retention rules. Offline, non-compliant, or independently archived copies cannot be erased by protocol.

OAuth authorization data, account-recovery evidence, instance-key material, and authority-verification state require separate access controls and minimization. Users should be able to recover an account at an available responsible server under its recovery policy; this does not automatically recover authority over an unavailable original server or UUID.
