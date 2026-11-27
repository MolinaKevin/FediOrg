# Authorization

External modifications are made through OAuth at the current responsible server. The initial prototype tests this with one external test client. Grants must be profile-specific, scope-limited, revocable, and evaluated by that server; a grant may permit an editorial field update without permitting authority or successor-configuration changes.

Conditional writes use the document ETag (`If-Match`) so a stale client update is rejected instead of silently overwriting a newer revision. OAuth authorization boundaries, discovery metadata, token lifetime, and scopes are draft specification work.

During a transfer, external applications discover the destination server and obtain fresh authorization there. OAuth tokens must never be transferred to another server, and neither authenticated write requests nor credentials may be automatically forwarded to a different domain.
