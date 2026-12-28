
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-light.png">
    <img src="logo-dark.png" width="180" alt="dashboardbase">
  </picture>
</p>

<h1 align="center">dashboardbase MCP</h1>

<p align="center">
  <strong>Ask your AI tool for a dashboard. Or just ask it whether your JSON is right.</strong>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@dashboardbase/mcp"><img src="https://img.shields.io/npm/v/@dashboardbase/mcp?color=2563eb" alt="npm version"></a>
  <a href="https://registry.modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP%20Registry-com.dashboardbase%2Fmcp-2563eb" alt="MCP Registry"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e" alt="MIT License"></a>
  <a href="https://www.dashboardbase.com"><img src="https://img.shields.io/badge/dashboardbase.com-0a0a0a" alt="dashboardbase"></a>
</p>

This is the official home of the [MCP servers](https://modelcontextprotocol.io) for [dashboardbase](https://www.dashboardbase.com). There are two, and you only need one:

| | **Hosted server** | **Local validator** (this repo) |
| --- | --- | --- |
| **What your agent can do** | Create, build, wire, change and share dashboards | Check widget responses and setup files, and make an import link |
| **Account** | Sign in with dashboardbase | None |
| **Where it runs** | `https://api.dashboardbase.com/mcp` | On your machine, through `npx` |
| **Validation tools** | Included | Included |

Have an account, or want a whole dashboard? Use the [hosted server](#hosted-server). Just checking JSON? Use the [local validator](#local-validator).

---

## Hosted server

Connect it, sign in, and ask: _"Make me a dashboard with MRR, signups and churn."_ Your agent looks at the data your project has, plans the board, writes one read-only endpoint per widget in your own code and wires them up. dashboardbase hosts the result.

**Claude Code**

```bash
claude mcp add --transport http dashboardbase https://api.dashboardbase.com/mcp
```

Then type `/mcp`, pick `dashboardbase` and sign in.

**Claude** (web, desktop and phone): Settings → Connectors → Add custom connector, with the URL `https://api.dashboardbase.com/mcp`. You can plan, share and check boards here. Building the endpoints takes a coding agent with your repository open.

**Codex**

```bash
codex mcp add dashboardbase --url https://api.dashboardbase.com/mcp
```

If the sign-in doesn't open by itself, run `codex mcp login dashboardbase`.

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dashboardbase": {
      "url": "https://api.dashboardbase.com/mcp"
    }
  }
}
```

**VS Code**, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "dashboardbase": {
      "type": "http",
      "url": "https://api.dashboardbase.com/mcp"
    }
  }
}
```

Or in one click:

<a href="https://insiders.vscode.dev/redirect/mcp/install?name=dashboardbase&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.dashboardbase.com%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_hosted-0098FF?logo=visualstudiocode&logoColor=white" alt="Install the hosted server in VS Code"></a>
<a href="cursor://anysphere.cursor-deeplink/mcp/install?name=dashboardbase&config=eyJ1cmwiOiJodHRwczovL2FwaS5kYXNoYm9hcmRiYXNlLmNvbS9tY3AifQ%3D%3D"><img src="https://img.shields.io/badge/Cursor-Install_hosted-000000?logo=cursor&logoColor=white" alt="Install the hosted server in Cursor"></a>

Other tools can't sign in yet: we turn them on one at a time. [Tell us](mailto:support@dashboardbase.com) which one you use.

**Good to know**

- The assistant can only do what you can do yourself in dashboardbase. Billing, removing members and deleting a workspace stay in the app.
- API keys never go through the chat. When an endpoint needs one, you get a link and enter it in dashboardbase.
- Disconnect a tool any time under Settings → Connected tools.
- Already installed the local validator as `dashboardbase`? Remove it first (`claude mcp remove dashboardbase`). The hosted server has the same checks.

The hosted server's code isn't in this repo. More at [dashboardbase.com/mcp](https://www.dashboardbase.com/mcp).

---

## Local validator

Everything from here on is about the package in this repo. Add it to your AI tool and it can check a widget endpoint's response — or a whole dashboard setup file — against the contract dashboardbase actually enforces, before you ever open the app.

> The [dashboardbase skill](https://github.com/dashboardbase/skills) teaches your agent the JSON contract. This MCP lets it **check its own work**. Use both: the skill gets the shape right, the MCP proves it.

### What it does

It gives your agent three tools:

| Tool | What it checks |
| --- | --- |
| `validate_setup_file` | A dashboardbase setup file — the JSON that provisions a whole dashboard's widgets and datasources. Reports errors and warnings with the field, line and column. |
| `validate_widget_response` | The JSON body a widget endpoint returns, against the widget contract. Reports the path and message for each problem. |
| `create_setup_link` | Uploads a finished setup file and returns a link that opens straight into its import preview — only when you ask for one. Refuses a file carrying credentials and lists the offending fields. |

All three call the public dashboardbase tools API. **No account, no API key, nothing to configure.**

### Before / after

**Without it** — your agent writes an endpoint, you deploy it, you wire it into dashboardbase, the widget shows an error, you go read the docs, you fix it, you deploy again.

**With it** — your agent writes the endpoint, validates the response, fixes the two things that were wrong, and hands you something that renders the first time.

```
Invalid setup file — 2 errors, 1 warning

  mappings[0].type  14:9  Unknown widget type "guage"
  mappings[1].path  22:5  Path must start with "/"

  warning  mappings[2]  No refreshInterval set
```

---

## Install the local validator

### Claude Code

```bash
claude mcp add dashboardbase -- npx -y @dashboardbase/mcp
```

### One click

<a href="https://insiders.vscode.dev/redirect/mcp/install?name=dashboardbase&config=%7B%22name%22%3A%22dashboardbase%22%2C%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40dashboardbase%2Fmcp%22%5D%7D"><img src="https://img.shields.io/badge/VS_Code-Install-0098FF?logo=visualstudiocode&logoColor=white" alt="Install in VS Code"></a>
<a href="cursor://anysphere.cursor-deeplink/mcp/install?name=dashboardbase&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBkYXNoYm9hcmRiYXNlL21jcCJdfQ=="><img src="https://img.shields.io/badge/Cursor-Install-000000?logo=cursor&logoColor=white" alt="Install in Cursor"></a>

### Claude Desktop

Download `dashboardbase-mcp.mcpb` from the [latest release](https://github.com/dashboardbase/mcp/releases/latest) and drag it into Claude Desktop's extensions settings. The bundle is self-contained — you don't even need Node.

### Cursor, Windsurf, and most other clients

These use the `mcpServers` shape. Add it to `~/.cursor/mcp.json` (Cursor), `~/.codeium/windsurf/mcp_config.json` (Windsurf), or your client's equivalent:

```json
{
  "mcpServers": {
    "dashboardbase": {
      "command": "npx",
      "args": ["-y", "@dashboardbase/mcp"]
    }
  }
}
```

### VS Code

VS Code is the exception — it uses `servers` rather than `mcpServers`, and requires an explicit `type`. In `.vscode/mcp.json` (workspace) or your user profile:

```json
{
  "servers": {
    "dashboardbase": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@dashboardbase/mcp"]
    }
  }
}
```

### Codex CLI

Codex uses TOML. Easiest is the CLI:

```bash
codex mcp add dashboardbase -- npx -y @dashboardbase/mcp
```

Or by hand in `~/.codex/config.toml`:

```toml
[mcp_servers.dashboardbase]
command = "npx"
args = ["-y", "@dashboardbase/mcp"]
```

Requires **Node.js 20 or newer** — that's the only prerequisite, and only for the `npx` routes. Nothing else to configure: the validation API is public, so there's no account, key or environment variable to set.

### Staying up to date

Two different things arrive by two different routes, which is worth knowing:

**Better error messages arrive on their own.** The server holds no schemas — it calls the live API — so as validation messages improve, you see them immediately. Nothing to update.

**New tools need a package update.** If a release adds a tool, you get it once the package updates *and* your client restarts the server. A running server's tool list is fixed for the session.

| How you installed | How you update |
| --- | --- |
| `npx` (Claude Code, Cursor, VS Code, Windsurf, Codex) | Automatic — restart your client and the next server start picks up the newest version. |
| Claude Desktop `.mcpb` | Pinned at install. Download the new bundle from [releases](https://github.com/dashboardbase/mcp/releases/latest) and drag it in again. |
| Docker | `docker pull` / rebuild the image. |

Check what you're running:

```bash
npx -y @dashboardbase/mcp --version
```

If that reports an older version than [the latest release](https://github.com/dashboardbase/mcp/releases/latest), npm is serving cached registry metadata — a just-published version can take a few minutes to show up. Force it:

```bash
npx -y @dashboardbase/mcp@latest --version
```

Releases follow [semver](https://semver.org): new tools are a minor bump and never break existing calls, so updating is safe by default.

---

## Using the local validator

### First, check it's connected

```bash
claude mcp list
```

You should see `dashboardbase` listed as connected. Inside a Claude Code session, `/mcp` shows the server and its three tools. In other clients, look for `dashboardbase` in the MCP or tools panel.

If it isn't there, the server never started — check that `node --version` is 20 or newer, and that your config file has valid JSON.

### Then just ask

**You don't call these tools yourself.** Describe what you want and the agent decides to call them, the same way it decides to read a file. There's no special syntax and nothing to remember.

Validating something you already have:

- _"Validate my dashboardbase setup file"_
- _"Is `.dashboardbase/revenue.json` valid?"_
- _"Check this against the dashboardbase contract"_ — then paste the JSON

Validating as part of building:

- _"Build a KPI endpoint for MRR, then validate the response it returns"_
- _"Add a gauge widget to my setup file and make sure it still validates"_

Debugging something broken:

- _"My gauge widget shows an error in dashboardbase — check what my endpoint returns against the contract"_
- _"Why is dashboardbase rejecting my setup file?"_

### What it looks like

> **You:** My revenue widget isn't rendering. Check `.dashboardbase/revenue.json`.
>
> **Agent:** *calls `validate_setup_file`*
>
> ```
> Invalid setup file — 2 errors
>
>   mappings[0].type  14:9  Unknown widget type "guage"
>   mappings[1].path  22:5  Path must start with "/"
> ```
>
> **Agent:** Two problems — `guage` is a typo for `gauge`, and the second mapping's
> path is missing its leading slash. Fixing both now.
>
> *edits the file, calls `validate_setup_file` again*
>
> ```
> Valid setup file — no errors.
> ```

That loop — validate, fix, re-validate — is the whole point. The agent closes it without you opening dashboardbase.

### Or invoke it directly

In Claude Code, the server adds a slash command — type `/` and it's in the menu:

```
/mcp__dashboardbase__validate .dashboardbase/revenue.json
```

Leave the path off and it validates whatever you're working on, or whatever you paste next. This is the deterministic route: it doesn't depend on the agent deciding the tool is relevant.

> The middle segment comes from the name you installed under. If you ran `claude mcp add dashboardbase …` it's `/mcp__dashboardbase__validate`; install it as something else and that segment changes to match.

In clients that don't support MCP prompts, just name the tool in plain language:

- _"Use validate_setup_file on .dashboardbase/revenue.json"_
- _"Use validate_widget_response to check this"_

Agents sometimes need the nudge the first time; after that they usually pick it up on their own.

### The three tools

| Tool | Arguments | Notes |
| --- | --- | --- |
| `validate_setup_file` | `content` — the file text<br>`path` — read from disk instead | Give one or the other. |
| `validate_widget_response` | `response` — the endpoint's JSON body<br>`path` — read from disk instead<br>`widgetType` — optional, e.g. `kpi` | Inferred from the response when `widgetType` is omitted. |
| `create_setup_link` | `content` — the file text<br>`path` — read from disk instead | The link expires after 48 hours and anyone holding it can read the file, so share it directly. |

Two things worth knowing:

- **`path` only exists over stdio.** A hosted HTTP deployment has no access to your disk, so the parameter isn't offered there — pass `content` / `response` instead.
- **`validate_widget_response` wants the full response body** — the `title` / `actions` / `data` / `alert` envelope your endpoint actually returns, not just the inner `data` payload.

### Configuration

Everything is optional.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DASHBOARDBASE_API_URL` | `https://api.dashboardbase.com` | Point at a different environment. |
| `DASHBOARDBASE_API_KEY` | _unset_ | Sent as `x-api-key`. Not needed for the public API. |
| `DASHBOARDBASE_TIMEOUT_MS` | `15000` | Request timeout in milliseconds. |

### Running it as an HTTP server

For containers or a shared internal deployment:

```bash
npx @dashboardbase/mcp --http --port 3000
# or
docker build -t dashboardbase-mcp . && docker run -p 3000:3000 dashboardbase-mcp
```

Serves Streamable HTTP at `/mcp` and a health check at `/health`. It's fully stateless, so it scales horizontally with no session affinity. Browser origins are refused unless you allowlist them with `--allowed-origin https://example.com`. The file-reading `path` parameter is **not** exposed in this mode.

---

## What's in the repo

```
mcp/
├── src/
│   ├── index.ts            # CLI entry — stdio by default, --http optional
│   ├── server.ts           # Registers the three tools
│   ├── api.ts              # Client for the dashboardbase Tools API
│   ├── format.ts           # Renders results as readable text
│   ├── http.ts             # Stateless Streamable HTTP handler
│   └── tools/              # One file per tool
├── test/                   # Unit tests, no network required
├── tools.json              # OpenAPI spec for the validation API
├── server.json             # MCP Registry manifest for this package
├── server.hosted.json      # MCP Registry manifest for the hosted server
├── manifest.json           # Claude Desktop bundle manifest
└── Dockerfile
```

## How validation works

The server doesn't carry a copy of the schemas — it calls the live dashboardbase validation API. So it **can't drift from what the platform accepts**, and error messages get better as the API does, with nothing to upgrade on your side.

That applies to the validation rules and messages, not to the server itself — a release that adds a tool still needs a package update. See [Staying up to date](#staying-up-to-date).

## Related

- **[dashboardbase](https://www.dashboardbase.com)** — the product. Build, host, and share dashboards from your APIs.
- **[dashboardbase skill](https://github.com/dashboardbase/skills)** — free to install; teaches your agent the JSON contract so it writes correct endpoints in the first place. Pairs directly with this MCP.
- **[Documentation](https://app.dashboardbase.com/documentation)** — widget reference, JSON contract, webhook setup.

## Contributing

Found a gap or a confusing error? Open an issue. Note that the validation rules themselves live in the dashboardbase backend — if a *message* is unclear that's still worth reporting here, and we'll fix it upstream.

## License

MIT — see [LICENSE](LICENSE). Fork it, adapt it, ship it.

The MIT license covers the code in this repo — not the dashboardbase name or logo, which belong to Kompile ApS. You're free to use and adapt the server; please don't use the name or branding in a way that implies official affiliation.

The [dashboardbase skill](https://github.com/dashboardbase/skills) is licensed differently: free to install and use, but not open source.
