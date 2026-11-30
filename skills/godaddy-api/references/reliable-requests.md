# Reliable GoDaddy API requests

Use the operation's error schema. Keep the HTTP status, machine-readable error code, relevant field errors, and request ID where provided. Redact credentials and customer data from diagnostic output.

| Status | What to check |
| --- | --- |
| `401` | Header syntax, credential type, expiry, and environment. |
| `403` | Required scope, ownership, account eligibility, or billing. For v2 operations taking `customerId`, verify it is the customer UUID. |
| `409` | Re-read resource state and resolve the conflict before retrying. |
| `422` | Inspect the error details for field validation, eligibility, or payment issues. |
| `429` | Honor `Retry-After` or the applicable reset header. Hosting can send `X-RateLimit-*`. Use bounded backoff with jitter. |

- Retry transient read failures within the caller's deadline. For a mutation with a lost response, look up its operation or resource first. If the operation documents idempotency keys, keep the same key and payload for retries of one logical request. DNS record creation and Node.js app creation can duplicate resources when replayed.
- For async operations, preserve the returned ID and poll its documented status endpoint until terminal success, failure, or the caller's deadline. If the deadline expires, return the ID and last observed state so polling can resume.
- Follow each endpoint's pagination contract. Domains v1 uses a marker. Several v3 Domains, Hosting, and Email lists return `links` with `rel=next`. Reuse the returned paging query on the known GoDaddy endpoint, preserving page size as required. Shopping catalog search returns a cursor, and Commerce GraphQL connections can use `pageInfo.endCursor`.
- Keep credentials attached only to the documented API origin. Resolve pagination links against that origin and validate the destination before sending a token.

[Errors and retries](https://developer.godaddy.com/en/docs/api-users/errors) · [Rate limits](https://developer.godaddy.com/en/docs/api-users/rate-limits) · [Pagination](https://developer.godaddy.com/en/docs/api-users/pagination)
