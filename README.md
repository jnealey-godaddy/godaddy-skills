# GoDaddy Skills

Six installable [Agent Skills](https://agentskills.io/specification) for working with GoDaddy's REST APIs and the `gddy` CLI. The playbooks use the public [GoDaddy Developer Platform docs](https://developer.godaddy.com/) and reference GoDaddy's [official CLI and agent skill](https://github.com/godaddy/cli).

| Skill | Use it for | Example request |
| --- | --- | --- |
| [`godaddy-api`](skills/godaddy-api/SKILL.md) | REST authentication, endpoint discovery, and reliable integrations | “Help me make a GoDaddy Domains v3 API call in CI.” |
| [`godaddy-cli`](skills/godaddy-cli/SKILL.md) | Setting up, scripting, and troubleshooting `gddy` | “Show me which GoDaddy environment `gddy` is targeting.” |
| [`godaddy-domains-dns`](skills/godaddy-domains-dns/SKILL.md) | Domain search, quotes, registration, DNS records, and nameservers | “Preview adding a TXT verification record to my domain.” |
| [`godaddy-hosting`](skills/godaddy-hosting/SKILL.md) | Node.js previews and deploys, Managed WordPress creation and publishing | “Deploy this Node.js app to a private GoDaddy preview.” |
| [`godaddy-email`](skills/godaddy-email/SKILL.md) | Mailbox eligibility and provisioning | “Check whether this domain has a mailbox slot.” |
| [`godaddy-commerce`](skills/godaddy-commerce/SKILL.md) | Store, catalog, and order integrations, plus GoDaddy product shopping | “Read my GoDaddy store settings with a scoped token.” |

## Install

Clone the repository somewhere accessible to your agent:

```sh
gh repo clone jnealey-godaddy/godaddy-skills
```

For Codex, run this from the root of the project where you want to use the skills:

```sh
mkdir -p .agents/skills
cp -R /path/to/godaddy-skills/skills/godaddy-api .agents/skills/
```

Copy any other skill folder the same way, including its references. Invoke a skill by name, for example: `Use $godaddy-api to check domain availability with a PAT.`

If your agent supports the [Skills CLI](https://github.com/vercel-labs/skills), install from the local checkout. Run this example from the project that will use the skill:

```sh
npx skills add /path/to/godaddy-skills --skill godaddy-hosting --agent codex
```

## Credentials and tools

- REST examples use the documented GoDaddy hostname and a scoped `GODADDY_PAT` for endpoints that accept PATs. Load it from your shell's secret store or CI secret manager. [Authentication guide](https://developer.godaddy.com/en/docs/api-users/auth)
- CLI workflows use GoDaddy's `gddy` binary with browser sign-in or `GDDY_PAT` in CI. [CLI setup](https://developer.godaddy.com/en/docs/api-users/cli/set-up)
- GoDaddy's hosted MCP server offers read-only domain search and availability. [MCP guide](https://developer.godaddy.com/en/docs/api-users/mcp)
