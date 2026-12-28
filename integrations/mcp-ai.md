# MCP / AI Integration

Bella Baxter exposes an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server that lets AI assistants — Claude, GitHub Copilot, Cursor — manage secrets on your behalf. All secret access is governed by the same RBAC as the REST API.

## Authentication

`bella mcp` needs an API key. It does not use a browser sign-in (`bella login` without a key), because `bella mcp` is a long-running process and a browser session expires within minutes. It looks for a key in this order:

| Method | How | Best for |
|--------|-----|----------|
| **API key in config** (recommended) | `BELLA_BAXTER_API_KEY` env var | VS Code, Cursor, Claude Desktop with `bella mcp` — no prior login needed |
| **Stored API key** | `bella login --api-key bax-...` once | Shared developer machines |

The API key option is recommended for AI host configs because you set it once in the config file and never need to run `bella login` again.

Create an API key in the console. `bella mcp` does not require a particular kind of key:

- An **environment API key**: open the environment and go to its **API Keys** tab, then click **Create API Key**. It can read only that environment.
- A **personal API key**: open **My Profile**, go to the **Personal API Keys** tab and click **New Key**.

### claude.ai and Claude Desktop connector

claude.ai and Claude Desktop can connect to Bella without `bella mcp` and without an API key. You sign in to your Bella account instead:

1. In claude.ai or Claude Desktop, open **Settings → Connectors** and add a custom connector.
2. Set the connector address to your Bella address followed by `/mcp`, for example `https://your-bella.example.com/mcp`.
3. In the advanced settings, set the OAuth Client ID to `bella-mcp-connector`. Leave the client secret empty.
4. Sign in to your Bella account when asked.

The connection then appears in the console under **My Profile → Connected AI clients**, where you can revoke it. A revoked connector stops working within 5 minutes.

## Setup

### 1. Print the Configuration Snippet

```sh
bella mcp --print-config
```

This outputs ready-to-paste configuration for Claude Desktop, VS Code, or any MCP-compatible host, with the API key env var pre-filled.

### 2. Configure Your AI Host

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "bella-baxter": {
      "command": "bella",
      "args": ["mcp"],
      "env": {
        "BELLA_BAXTER_API_KEY": "bax-<your-api-key>"
      }
    }
  }
}
```

**VS Code / GitHub Copilot** (`.vscode/mcp.json` in your project, or User settings):

```json
{
  "servers": {
    "bella-baxter": {
      "type": "stdio",
      "command": "bella",
      "args": ["mcp"],
      "env": {
        "BELLA_BAXTER_API_KEY": "bax-<your-api-key>"
      }
    }
  }
}
```

**Cursor** (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "bella-baxter": {
      "command": "bella",
      "args": ["mcp"],
      "env": {
        "BELLA_BAXTER_API_KEY": "bax-<your-api-key>"
      }
    }
  }
}
```

::: tip No login required
When `BELLA_BAXTER_API_KEY` is set, `bella mcp` starts immediately — no `bella login` step needed.
:::

### 3. Self-Hosted Instance

```json
{
  "mcpServers": {
    "bella-baxter": {
      "command": "bella",
      "args": ["mcp"],
      "env": {
        "BELLA_BAXTER_URL": "https://your-bella.example.com",
        "BELLA_BAXTER_API_KEY": "bax-<your-api-key>"
      }
    }
  }
}
```

## Available MCP Tools

| Tool | Description |
|------|-------------|
| `list_projects` | List projects you have access to |
| `list_environments` | List environments for a project |
| `list_providers` | List secret providers for an environment |
| `list_secret_keys` | List secret key names (values never exposed in the list) |
| `get_secret` | Retrieve a specific secret value |
| `set_secret` | Create or update a secret |
| `delete_secret` | Permanently delete a secret |
| `get_totp_code` | Generate a current TOTP/2FA code |
| `list_totp_keys` | List stored TOTP key names |
| `sign_ssh_key` | Sign an SSH public key via Vault SSH CA |
| `list_ssh_roles` | List available SSH CA signing roles |
| `bella_issue_token` | Issue a short-lived, scope-limited token for the current task |

## What AI Agents Can Do

Once Bella is configured as an MCP server, you can ask your AI:

> "Rotate the Stripe API key in my production environment and update the webhook signing secret."

> "Check what secrets are in the staging environment of my-api and compare them to production."

> "Sign my SSH key with the `ops` role so I can log into the deployment server."

> "Generate a 30-minute token scoped to the payment secrets and give it to the deployment agent."

## Security Design

- **Per-request HMAC signing** — `bella mcp` signs every request to Bella with HMAC-SHA256, a timestamp and a request signature. It never sends the raw key in an `Authorization: Bearer` header
- **RBAC enforced** — if you can't access a secret in the CLI, the AI can't either
- **Values only when asked** — `list_secret_keys` and `list_totp_keys` list names only, without values. `get_secret` returns one value when asked, `get_totp_code` returns a live one-time code, and `bella_issue_token` returns a short-lived credential. Whatever these return is then in the assistant's context like anything else it reads. When only the app needs a secret, have the agent start it with `bella sdk run` or `bella run` (see [AI coding agents](/integrations/ai-coding-agents)): the value goes to the process, and stays out of the conversation as long as the command does not print it. This keeps an agent that follows your rules from handling values. It does not stop one that sets out to read them, because the same credential can read values. Within one `bella mcp` session, a repeated `get_secret` for the same key may be answered from memory after Bella confirms that nothing changed. Bella logs the first read, not each repeat.
- **Scoped tokens for agents** — `bella_issue_token` lets the AI issue a short-lived credential for a subtask, scoped to specific secret names, so it never needs your full API key
- **API key scope** — create a dedicated API key for each AI host with only the environments it needs access to

## AI Agents in CI/CD (Keyless)

For automated agents (GitHub Actions, Kubernetes) that need to call Bella via MCP without a stored key, use **Trust Domains**. The agent exchanges its platform OIDC token (GitHub Actions JWT, Kubernetes ServiceAccount) for a short-lived `bax-...` key:

```
Agent starts (e.g. GitHub Actions job)
  → Requests OIDC token from platform (no secret needed)
  → Sends to POST /api/v1/environments/{id}/token
  → Bella verifies against Trust Domain rules
  → Returns short-lived bax-... key (expires in TTL minutes)
  → Agent uses key for MCP / REST API calls
```

See [Keyless / Workload Identity](/features/keyless) for setup.

## `bella mcp` Options

```sh
bella mcp                          # start MCP server (auto-detected by AI host)
bella mcp --api-url <url>          # override API URL (or set BELLA_BAXTER_URL env var)
bella mcp --print-config           # print config snippets for all supported hosts
```
