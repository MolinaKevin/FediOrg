# Federation and replication

Public profiles replicate asynchronously between independent servers over HTTP. A replica fetches the responsible server's public document and authority history using ETag-based conditional requests (`If-None-Match` / `If-Match`) and retains its observed ETag and freshness information. The concrete endpoints and media types are drafts.

Replicas preserve available public documents, authority history, and previously trusted public instance keys needed to verify later records. They do not replicate private administrative contacts, OAuth credentials, or contact-verification evidence. A replica may serve its available public copy, including freshness status, during an outage; this is neither a promise of availability nor authority to accept writes.

Available public profiles should remain exportable. Recovery of profile data from a replica, recovery of administrative access, and recovery of authority over the original UUID are distinct. Importing an export does not authorize a server to claim that UUID.

Known replicas can synchronize after connectivity returns. This draft makes no guarantee of lossless replication, fixed replica count, or exclusive writes during partitions.
