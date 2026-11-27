# Open technical questions

1. How should a server instance key obtain initial trust without a central authority?
2. How should instance-key rotation and key loss be recorded and recovered?
3. Which HTTP discovery and authority-history endpoints are sufficient without creating a global resolver?
4. What OAuth profile, scopes, consent flow, and authorization-server discovery best fit external editing?
5. How should interrupted cooperative transfers, stale backups, and incomplete destination activation recover safely?
6. What retention period and confirmation semantics are appropriate for deleted data and conflicting historical versions?
7. Can manual and automatic emergency takeover converge reliably enough in the planned partition simulations?
8. How should successor priorities remain stable when a concurrent successor-configuration change is excluded from takeover scope?
9. What account-recovery process is safe at an available responsible server without confusing it with authority recovery?

Answers require evidence, simulation or prototype results, privacy/security impact, and an explicit statement of remaining limitations.
