---
name: godaddy-commerce
description: Integrate with GoDaddy Commerce stores, catalog, orders, and customers using REST or GraphQL, or use GoDaddy Shopping to browse products and complete an authorized purchase.
---

# GoDaddy Commerce and Shopping

## Work with a merchant store

1. Identify the GoDaddy Payments store and its `storeId`. Read the store with `GET /v1/commerce/stores/{storeId}` and `commerce.store:read` for an account-owned store. Use customer-authorized OAuth for a customer's store. [Set up a store](https://developer.godaddy.com/en/docs/api-users/commerce/set-up-a-store)
2. Use the REST reference for stores, customers, channels, and transactions. Catalog, Orders, and Tax expose GraphQL subgraphs. Match the documented `x-store-id` header, path, and mutation context to the intended store. Inspect GraphQL `errors` as well as HTTP status.
3. Validate integrations with a scoped read. When creating or updating records, verify the exact store, action, and affected IDs. Match error codes and pagination to the operation. [Commerce API](https://developer.godaddy.com/en/docs/api-users/commerce) · [Manage orders and customers](https://developer.godaddy.com/en/docs/api-users/commerce/manage-orders-and-customers)

## Shop for GoDaddy products

1. Use the Shopping catalog to look up eligible products and variants. Start in the CLI with `gddy guide shopping` if available or inspect `gddy shopping catalog search --help`. Shopping REST calls require a `Request-Id`; checkout writes also require an `Idempotency-Key` scoped to each logical write.
2. Review the current checkout total, currency, renewal terms if applicable, selected payment instrument, and required agreements. Finalize the charge only after explicit user approval of the purchase and terms.
3. Record the order ID from the completion response. If order lookup returns a transient `order_not_found`, retry the read within a deadline. After an ambiguous checkout response, reconcile the session, order, or idempotent write before a new purchase. [Shopping API](https://developer.godaddy.com/en/docs/api-users/shopping)
