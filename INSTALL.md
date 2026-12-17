# Installing Koolay GrantHub in Claude — step by step

This guide installs the **`koolay-grants`** plugin (the grant-research skill plus
the `koolay-granthub` MCP server) in each place you can run Claude:

- [Before you start: get your API key](#before-you-start-get-your-api-key)
- [Claude Code (terminal / CLI)](#1-claude-code-terminal--cli)
- [Claude Desktop app](#2-claude-desktop-app)
- [Claude on the web (claude.ai)](#3-claude-on-the-web-claudeai)
- [Without the plugin (manual MCP server)](#4-without-the-plugin-manual-mcp-server)
- [Troubleshooting](#troubleshooting)

The plugin lives in this repo's marketplace: `bulentarslan/koolay-skills`.

---

## Before you start: get your API key

The plugin needs a Koolay API key so it can read **your** grant data (and only
yours). Get it once:

1. Sign in to your Koolay admin.
2. Go to **Developer → API Keys**.
3. Click **Create key**, and give it the **`grants:mcp`** scope.
4. Copy the key. It begins with `koolay_pub_`. Keep it like a password.

> You need a plan that includes the GrantHub module (for example Impact,
> Enterprise, or a GrantHub Pro plan) to create a `grants:mcp` key. No plan yet?
> See [docs/becoming-a-koolay-member.md](./docs/becoming-a-koolay-member.md).

You will paste this key once, when you enable the plugin. Claude stores it
securely and sends it only to Koolay.

---

## 1. Claude Code (terminal / CLI)

**Step 1 — Open Claude Code in a terminal.**
In your terminal, go to any project folder and run:

```
claude
```

**Step 2 — Add the Koolay marketplace.**
Inside Claude Code, type this and press Enter (it is one command):

```
/plugin marketplace add bulentarslan/koolay-skills
```

You should see it added under the **Marketplaces** list.

> Common mistake: do **not** put two commands on one line. Add the marketplace
> first, press Enter, then run the install command below on its own line.

**Step 3 — Install the plugin.**
Type this and press Enter:

```
/plugin install koolay-grants@koolay-skills
```

Claude Code shows what the plugin adds (the `grant-research` skill and the
`koolay-granthub` MCP server) and asks you to choose a scope:

- **Install for you (user scope)** — available in every project. Pick this if
  unsure.
- **Install for all collaborators on this repository (project scope)**
- **Install for you, in this repo only (local scope)**

**Step 4 — Paste your API key.**
When the plugin enables, Claude Code prompts you for the **Koolay API key**
(`api_key`). Paste the `koolay_pub_...` key from the first section. The input is
masked and the key is stored in Claude Code's secure credential store.

**Step 5 — Confirm it works.**
Type `/` and look for `/koolay-grants:grant-research` in the list. Or just ask:

> find education grants we qualify for with a deadline in the next 90 days

To change the key later, run `/config` and update the `koolay-grants` plugin's
`api_key`, or open `/plugin` → **Installed** tab → the plugin → **Configure
options**.

**Prefer the shell (no interactive session)?** These do the same thing:

```
claude plugin marketplace add bulentarslan/koolay-skills
claude plugin install koolay-grants@koolay-skills
```

Then start a session (or run `/reload-plugins`) and you will be prompted for the
key.

---

## 2. Claude Desktop app

Use the desktop app's **Code** tab (a local or SSH session).

**Step 1 — Add the marketplace.**
The desktop browser installs plugins but you add this (non-official) marketplace
once from the command line in the app's terminal/Code session, exactly as in
Claude Code above:

```
/plugin marketplace add bulentarslan/koolay-skills
```

**Step 2 — Open the plugin browser.**
Click the **+** button next to the prompt box and choose **Add plugins**.
(If the **+** menu says **Plugins** instead, choose **Plugins → Browse plugins**;
if that is missing, choose **Manage plugins**.)

**Step 3 — Select the plugin.**
Find **koolay-grants** in the list and select it.

**Step 4 — Choose a scope.**
Pick your user account, this project, or local-only (user account is the simple
choice).

**Step 5 — Paste your API key.**
When prompted for the plugin's options, paste your `koolay_pub_...` key into the
**Koolay API key** field. It is masked and stored securely.

**Step 6 — Confirm.**
Ask Claude a grant question, or look for the `grant-research` skill. To change
the key later, open the plugin in **Manage plugins** and choose **Configure
options**.

---

## 3. Claude on the web (claude.ai)

Plugins you install on your own computer do **not** appear on claude.ai. There
are two ways to get Koolay's grant tools on the web. Most people want **Option A**
(a custom connector) — it is the simplest and gives you the data tools directly.

### Option A — Add it as a custom connector (recommended)

This connects the `koolay-granthub` MCP server to claude.ai. You need a Pro, Max,
Team, or Enterprise plan to add a custom connector.

**Server URL (you will paste this):**

```
https://hfnfzuujucjxfcvirnxz.supabase.co/functions/v1/grant-mcp
```

**Steps (Pro / Max):**

1. Open **[claude.ai/settings/connectors](https://claude.ai/settings/connectors)**
   (Settings → Connectors).
2. Click **+ Add** → **Add custom connector**.
3. Paste the **Server URL** above, then click **Continue**.
4. Check the name — for example `koolay-granthub`.
5. Under **Sign-in method**, choose **API key**.
6. Paste your key (it begins with `koolay_pub_`) into the key field.
7. For **Send as**, choose **Authorization: Bearer**. Do **not** type the word
   "Bearer" yourself — Claude adds it. (If your setup expects a different header
   such as `X-API-Key`, choose **Custom header** instead.)
8. Click **Add**.

> If there is no **API key** option on your screen, choose **No sign-in** and add
> the header manually under **Request headers**:
> `Authorization` = `Bearer koolay_pub_YOUR_KEY`.

**Team / Enterprise:** the **Owner** adds the connector first, under
**Organization settings → Connectors → Add → Custom → Web**, using the same
Server URL. Members then open their own **Connectors** page and click
**Connect**. Everyone uses the same key, i.e. the same Koolay organization.

**Confirm it works.** Start a **new chat** and ask, for example, *"find grants
for us with a deadline in the next 90 days."* If the connector is active, the
search runs with fit scores.

> - **Which organization you get:** results come from the organization the key
>   belongs to. To research a specific tenant (for example BayCC), create the
>   `grants:mcp` key in that tenant's Koolay account.
> - **To change the key:** remove the connector and add it again.
> - **The server must be reachable from the internet** — a `localhost` URL will
>   not work on the web.
> - **Never paste your key into the chat itself** — only into the connector's key
>   field.

### Option B — Add the plugin to your account (keeps the skill)

If you also want the `grant-research` **skill** (not just the raw tools) in
web/cloud sessions:

1. Go to **[claude.ai/customize/plugins](https://claude.ai/customize/plugins)**
   (Settings → Customize → Plugins).
2. Add a marketplace by its source, `bulentarslan/koolay-skills`, then enable the
   **koolay-grants** plugin.
3. When the plugin asks for its configuration, paste your `koolay_pub_...` key
   into the **Koolay API key** field.
4. Start a **new session**. The `koolay-granthub` tools and the `grant-research`
   skill are now available.

> On Team and Enterprise plans, your workspace **Owner** may control which
> marketplaces and plugins members can add. If you cannot add it, ask your Owner
> to allow `bulentarslan/koolay-skills`.

---

## 4. Without the plugin (manual MCP server)

If you only want the data tools (no skill), add the server directly. You put the
key straight into the config here, so treat these files like secrets.

**Claude Desktop** — Settings → Developer → Edit Config
(`claude_desktop_config.json`):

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

Replace `koolay_pub_YOUR_KEY`, then restart Claude Desktop.

**Claude Code** — one command in your shell:

```
claude mcp add --transport http koolay-granthub \
  https://hfnfzuujucjxfcvirnxz.supabase.co/functions/v1/grant-mcp \
  --header "Authorization: Bearer koolay_pub_YOUR_KEY"
```

**Any other MCP client** — point it at the same URL over Streamable HTTP, send
the `Authorization: Bearer koolay_pub_YOUR_KEY` header, and speak standard MCP
(`initialize`, `tools/list`, `tools/call`).

Full tool reference: [docs/using-the-mcp-server.md](./docs/using-the-mcp-server.md).

---

## Troubleshooting

**"... is not a valid GitHub owner/repo shorthand."**
You ran two commands on one line. Run the marketplace-add command by itself
first, press Enter, then run the install command:

```
/plugin marketplace add bulentarslan/koolay-skills
/plugin install koolay-grants@koolay-skills
```

**The skill does not appear after installing.**
Run `/reload-plugins`. Then type `/` and look for `/koolay-grants:grant-research`.

**Tools fail with an authentication error.**
Your key is missing, wrong, or lacks the `grants:mcp` scope. Re-check the key in
Koolay admin → **Developer → API Keys**, then update it via `/config` (Claude
Code) or **Configure options** (Desktop / web).

**"No tools" or the server will not connect.**
Confirm the server URL is reachable and your plan includes GrantHub. See
[docs/using-the-mcp-server.md](./docs/using-the-mcp-server.md) for the full
checklist.

**Need the latest commands.**
Claude Code's plugin commands evolve. The authoritative references are the
official docs: Plugins overview and the Install / Manifest reference pages at
code.claude.com/docs.
