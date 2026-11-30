# Managed WordPress site workflow

1. Check that the account meets the site requirements and has an Airo App Builder subscription with a free app slot. Publishing also needs a plan that allows published sites. [WordPress requirements](https://developer.godaddy.com/en/docs/api-users/hosting/about-wordpress-sites#requirements)
2. Look up the site, then create it if needed with `gddy hosting app create --app-type MHWP --name my-site`. Poll the returned operation with `gddy hosting operation get --operation-id "$OPERATION_ID"`. Read `app.id` from the completed operation. REST uses `POST /v1/hosting/apps?appType=MHWP`. Keep the documented UUID `Idempotency-Key` and payload stable if retrying a logical create.
3. Read the site using `gddy hosting app get --app-id "$APP_ID"`. New sites start unpublished. Sign in through the Airo UI to reach WordPress admin.
4. When publishing is requested, use `gddy hosting app publish --app-id "$APP_ID"` or `PUT /v1/hosting/apps/{appId}/publish-state` with `{"published": true}`. Track the operation to completion, re-read the record for `urls.publish`, and verify the live URL.

The [WordPress creation and publishing guide](https://developer.godaddy.com/en/docs/api-users/hosting/create-wordpress-site) documents status and plan-capacity errors and has CLI and REST examples.
