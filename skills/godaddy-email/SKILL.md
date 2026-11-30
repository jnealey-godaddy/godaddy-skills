---
name: godaddy-email
description: Check GoDaddy mailbox eligibility, list mailboxes, and provision an email address using gddy or the GoDaddy Email API.
---

# GoDaddy Email

1. Confirm the target address and that the authenticated account owns its domain. Check eligibility with `gddy email check-eligibility --email "$EMAIL_ADDRESS"` or `GET /v1/email/check-mailbox-eligibility?email=…`. Use the endpoint's required scope.
2. If eligible, review the returned accounts or entitlements and their requirements. Choose the intended `accountId` from that response. If the entitlement includes auto-renewal or other terms, show the terms and capture the user's actual consent before including it.
3. Use `gddy email create --email "$EMAIL_ADDRESS" --account-id "$ACCOUNT_ID"` and add a `--consent` for each approved requirement type. See `gddy guide email` for details. For REST, submit `POST /v1/email/mailboxes` using the documented configuration and an `Idempotency-Key` UUID. Keep that key and payload for retries of the same request.
4. Save the returned `mailboxId` and use `gddy email get "$MAILBOX_ID"` or `GET /v1/email/mailboxes/{mailboxId}` to track it to `COMPLETED` or `FAILED`. On `409`, look up the existing mailbox. On an eligibility `422`, inspect the returned reason before trying to provision.

[Email API](https://developer.godaddy.com/en/docs/api-users/email) · [Provision mailboxes](https://developer.godaddy.com/en/docs/api-users/email/mailboxes/provision-mailboxes)
