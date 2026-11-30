---
name: godaddy-cli
description: Set up, discover, script, or troubleshoot GoDaddy's gddy CLI. Use for CLI installation, OAuth or PAT sign-in, environments, command help, structured output, and API discovery with gddy.
---

# GoDaddy CLI

1. Start with `gddy --version`. If needed, use the [official installer](https://developer.godaddy.com/en/docs/api-users/cli/set-up) for the user's OS. Use `gddy update check` to diagnose a missing feature on older releases.
2. Check `gddy env get` and `gddy auth status` before a live change. Interactive commands can open a browser for OAuth, including additional consent for some scopes. Use `gddy auth login` for an intentional sign-in. Set a scoped `GDDY_PAT` via the secret store for non-interactive execution. Use `--env` for a one-command override when the target differs from the active environment.
3. Discover commands using `gddy search`, `gddy tree`, and `gddy guide`. Check the installed command's `--help` for syntax, flags, and dry-run support. The CLI version can differ from portal examples.
4. For scripts, pass `--json` and verify the command exit status and response shape. Inspect `--schema` where supported. Use `--fields` to limit returned data where appropriate. Keep credentials and raw debug traces out of shared output.
5. Use `--dry-run` on supported mutations when previewing changes. Verify the resulting resource or operation after an authorized write. Purchases and acceptance of terms require the user's explicit consent to the quoted purchase and terms.

## Discover an API operation

Use the local API catalog to inspect the operation and its parameters before calling it:

```sh
gddy api domain list
gddy api search availability
gddy api operation get --help
gddy api call --help
```

For installation and general CLI behavior, consult the [CLI reference](https://developer.godaddy.com/en/docs/api-users/cli/reference) and [official gddy skill](https://developer.godaddy.com/en/docs/api-users/cli/agent-skill).
