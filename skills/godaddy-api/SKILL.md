---
name: godaddy-api
description: Build or debug GoDaddy REST API integrations. Use for endpoint and OpenAPI discovery, PAT or Classic Developer Key authentication, account eligibility, permissions, pagination, rate limits, and retry behavior.
---

# GoDaddy API

1. Find the operation in the [REST API reference](https://developer.godaddy.com/en/docs/references/rest). Check the HTTP method, host, version, required scope, account eligibility, and request schema. Use the operation's own OpenAPI spec when endpoint guides disagree.
2. Choose the credential documented for that operation. Domains v3 and Hosting use scoped PATs as `Authorization: Bearer …` for direct API calls. Classic Developer Keys use `Authorization: sso-key KEY:SECRET` for APIs that accept them. Auctions requires Classic keys, and Domains v1/v2 still support them. For Commerce requests against a customer's store, follow the customer OAuth flow. [Authentication](https://developer.godaddy.com/en/docs/api-users/auth)
3. Keep credentials server-side and load them from the existing secret store. Use the smallest scope that meets the task. Confirm account and environment from configuration or a read before a write. Verify endpoint and credential support before targeting OTE.
4. Validate with a relevant read. For changes, use the endpoint's documented retry and verification rules. A successful `202 Accepted` gives you an operation to track.

## First call

Load `GODADDY_PAT` into the environment with `domains.domain:read` for this read-only request. Replace the example with the domain the user wants to check.

```sh
curl --silent --show-error --fail-with-body --max-time 20 --get \
  'https://api.godaddy.com/v3/domains/check-availability' \
  --data-urlencode 'domain=example.com' \
  --header "Authorization: Bearer ${GODADDY_PAT:?Set GODADDY_PAT first}"
```

Read [reliable requests](references/reliable-requests.md) when implementing pagination, retries, or HTTP error handling. The [quickstart](https://developer.godaddy.com/en/docs/api-users/quickstart) has examples in curl, JavaScript, Python, and Go.
