# Open questions

The following questions require research, public discussion, and possibly small experiments before a final specification can be proposed:

1. Which underlying architecture best meets the MVP constraints: a composed profile of existing standards, ActivityPub, NGSI-LD, AT Protocol components, or another approach?
2. Which identity mechanism preserves portability without imposing unacceptable domain, registry, or service dependencies?
3. How can authority transfers be coordinated safely and auditable across replicas?
4. How can split brain and simultaneous authorities be prevented or deterministically resolved?
5. What protections are meaningful when the responsible server is compromised?
6. How should recovery keys be held, rotated, and recovered without concentrating power in a custodian?
7. How can unknown replicas be discovered or invalidated without building a global tracker?
8. Is the outlined MVP technically and socially feasible within 520 development hours?

Answers should be recorded with evidence, implementation cost, threat-model consequences, and reversibility.
