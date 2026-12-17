# Using the Koolay GrantHub MCP server

This guide explains how to connect and use the **`koolay-granthub` MCP server**:
Koolay's authorized, read-only gateway that lets an AI client (Claude Desktop,
Claude Code, or any MCP-capable client) research grant funding on your behalf.

There are two ways to work with Koolay's grant data from an AI client:

1. **The MCP server on its own** — connect it to your client and ask questions
   directly. The tools do the work; you phrase the questions.
2. **The MCP server + the `koolay-grants` skill** — install this repo's plugin
   so Claude also knows *how* to run a full grant-research workflow (shortlists,
   funder fit, prospecting) without you having to name individual tools.

The skill is optional. The MCP server is what actually reaches your data, so set
it up first.

---

## What the server can and cannot do

The server exposes **read-only research tools**. It searches grants, scores fit,
and returns funder and nonprofit intelligence drawn from IRS 990 data and live
opportunity feeds. It **never** saves, applies, submits, or changes anything in
your account. Saving a grant, tracking an application, or drafting and
submitting all happen in the Koolay admin UI — the AI can prepare you for those
steps but cannot perform them through this server.

Every request is scoped to **your organization only**, enforced by your API key.
One customer's key can never read another customer's data.

### Tools

| Tool | What it answers |
| --- | --- |
| `whoami` | "Who am I?" — the caller's own organization and its saved projects (search-criteria sets), with a `default_project_id`. Called first; the organization is fixed by your API key, so the client never asks which org you are. |
| `search_grants` | "What should we apply for?" — searches the opportunity pool by keywords, focus area, state, budget, and deadline window; returns candidates with a 0–100 fit score and a deadline. Pass `project_id` (from `whoami`) to use your saved criteria and profile-aware fit. |
| `explain_fit` | "Why does this grant fit (or not)?" — a factor-by-factor breakdown for one opportunity. Pass `project_id` for your stored, profile-aware fit factors. |
| `funder_profile` | A funder's giving profile. |
| `what_they_fund` | The causes, geographies, and grant sizes a funder supports. |
| `best_time_to_apply` | Timing signal from a funder's historical giving cadence. |
| `funder_last_active` | How recently a funder has made grants. |
| `search_nonprofits` / `nonprofit_profile` | Look up organizations (yours or peers) from IRS data. |
| `funders_of` | Who has funded a given nonprofit. |
| `similar_nonprofits` | Peer organizations like a given one. |
| `web_search` | Look up anything the dataset doesn't cover (a funder's portal, a program page, a contact) from the live web. |

---

## Prerequisite: an API key with the `grants:mcp` scope

The server authenticates you with a long-lived Koolay API key. You create it
once in the admin UI:

1. Sign in to your Koolay admin.
2. Go to **Developer → API Keys**.
3. Create a new key and grant it the **`grants:mcp`** scope.
4. Copy the key — it begins with `koolay_pub_`. Store it like a password.

Creating a `grants:mcp` key requires a plan that includes the GrantHub module
(for example Impact, Enterprise, or a GrantHub Pro plan). If you don't have a
Koolay account yet, see
[Becoming a Koolay member](./becoming-a-koolay-member.md).

---

## Connect the server

The server endpoint is:

```
https://hfnfzuujucjxfcvirnxz.supabase.co/functions/v1/grant-mcp
```

Authenticate with your key as a Bearer token.

### Recommended: install the plugin

If you install the `koolay-grants` plugin from this repo's marketplace, the
server definition ships with it — you do **not** edit any JSON or set any
environment variable:

```
/plugin marketplace add bulentarslan/koolay-skills
/plugin install koolay-grants@koolay-skills
```

When you enable the plugin, Claude Code prompts you for your **Koolay API key**
(the `api_key` setting). Paste the key you created (it begins with
`koolay_pub_`). It is stored securely in Claude Code's credential store — not in
a plain settings file — and sent only to the `koolay-granthub` MCP server as the
`Authorization` header. The server connects automatically and the
`grant-research` skill becomes available.

To change the key later, run `/config` and update the `koolay-grants` plugin's
`api_key`. The sections below are for connecting the server **without** the
plugin.

### Claude Desktop

Edit `claude_desktop_config.json` (Settings → Developer → Edit Config) and add:

```json
{
  "mcpServers": {
    "koolay-granthub": {
      "url": "https://hfnfzuujucjxfcvirnxz.supabase.co/functions/v1/grant-mcp",
      "headers": { "Authorization": "Bearer koolay_pub_YOUR_KEY" }
    }
  }
}
```

Replace `koolay_pub_YOUR_KEY` with the key you created, then **restart Claude
Desktop**. You should see `koolay-granthub` listed as a connected tool source.

### Claude Code

```
claude mcp add --transport http koolay-granthub \
  https://hfnfzuujucjxfcvirnxz.supabase.co/functions/v1/grant-mcp \
  --header "Authorization: Bearer koolay_pub_YOUR_KEY"
```

### Claude on the web (claude.ai) — custom connector

On a Pro, Max, Team, or Enterprise plan you can add the server as a custom
connector:

1. Open **Settings → Connectors** ([claude.ai/settings/connectors](https://claude.ai/settings/connectors)).
2. **+ Add → Add custom connector**, paste the server URL above, **Continue**.
3. **Sign-in method → API key**, paste your `koolay_pub_...` key, and set
   **Send as** to **Authorization: Bearer** (Claude adds the word "Bearer").
4. **Add**, then start a new chat.

Team/Enterprise: the Owner adds it under **Organization settings → Connectors**
first; members then click **Connect**. Full step-by-step for every surface is in
[INSTALL.md](../INSTALL.md).

### Any other MCP client

Point the client at the same URL over **Streamable HTTP**, send the
`Authorization: Bearer koolay_pub_YOUR_KEY` header, and speak standard MCP
JSON-RPC (`initialize`, `tools/list`, `tools/call`). The server advertises
itself as `koolay-granthub`.

---

## Using it

Once connected, ask your AI client grant questions in plain language. Examples:

- "Find education grants we qualify for with a deadline in the next 90 days."
- "Is the Hewlett Foundation a fit for us, and when should we apply?"
- "Who funds food banks in Texas? Build me a prospect list."
- "Explain why grant X does or doesn't match our organization."

The client will call the tools above, combine the results, and give you a
decision-ready answer. With the `koolay-grants` skill installed, Claude runs a
fuller workflow automatically (ranked shortlist with fit scores and deadlines,
funder-fit verdicts, peer-based prospecting). Without the skill, you get the
same tools but may need to be more explicit about what you want.

---

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| Client shows no `koolay-granthub` tools | Server not connected — recheck the URL and restart the client. |
| `401 Unauthorized` | Key missing, mistyped, inactive, or revoked. Recreate it in Developer → API Keys. |
| `403 Forbidden` | The key lacks the `grants:mcp` scope, or your plan no longer includes GrantHub. Add the scope, or check your plan. |
| Searches return nothing | The pool is thin for that profile — broaden keywords, drop a filter, or widen the deadline window. |

---

## See also

- [Becoming a Koolay member](./becoming-a-koolay-member.md) — how to get an
  account and a plan that includes GrantHub.
- [The Nonprofit Grant Playbook](../grant-playbook.md) — the strategy behind the
  data these tools expose.
- Repo [README](../README.md) — installing the `koolay-grants` skill.
