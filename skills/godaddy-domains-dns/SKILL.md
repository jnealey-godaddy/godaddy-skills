---
name: godaddy-domains-dns
description: Work with GoDaddy domain availability, suggestions, registration quotes, domain management, DNS records, and nameservers through gddy or the Domains REST API.
---

# GoDaddy Domains and DNS

## Search and register

1. Start with `gddy domain available example.com` or `GET /v3/domains/check-availability`. Use `gddy domain suggest` for alternatives. Availability and indicative prices can change.
2. Get a registration quote with `gddy domain quote example.com` or `POST /v3/domains/registration-quotes` when the user wants exact purchase terms. Present the domain, term, currency, quoted price, applicable fees, renewal price if available, and links to required agreements.
3. Finalize only when the user explicitly approves the quoted charge and required terms. Use the current quote token. For REST, use the actual consent timestamp, the agreement keys from the quote, and the documented fee acknowledgments. Save the `Idempotency-Key` per logical registration. Track the registration to terminal success or failure via the returned `registrationId`; the CLI purchase command handles polling. [Registration guide](https://developer.godaddy.com/en/docs/api-users/domains/register)

## Update DNS

1. Identify the authoritative provider and exact zone. Read current records with `gddy dns list example.com --type TXT --name _verification` or `GET /v3/domains/zones/{zone}/dns-records`. Preserve values and TTLs needed for rollback.
2. Preview the exact change. CLI `add` appends, while `set` and `delete` affect the whole matching name/type set. Use `--dry-run` where available, for example `gddy dns add example.com --type TXT --name _verification --data "example-value" --ttl 600 --dry-run`. For an individual record, use the REST `PUT` or `DELETE` with its `recordId`. REST `PUT` requires the full writable record.
3. For a nameserver move, inventory the destination zone first and review the entire proposed delegation. Use the documented v3 nameserver operation or `gddy domain nameserver set` when available in the installed version. Pass one `--nameserver` per host and track any operation ID returned. Confirm the user authorized the full replacement before committing it.
4. Re-list the records after the write. Where propagation matters, check the authoritative DNS answer and distinguish that result from a recursive resolver's cached answer.

[Search domains](https://developer.godaddy.com/en/docs/api-users/domains/search) · [DNS records and nameservers](https://developer.godaddy.com/en/docs/api-users/domains/manage/dns) · [CLI reference](https://developer.godaddy.com/en/docs/api-users/cli/reference)
