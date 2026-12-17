# Koolay Skills

Official Claude skills from [Koolay](https://koolay.com), the operating system
for nonprofits. Install them as a Claude Code plugin marketplace, and connect
Koolay's grant data to any AI client through an authorized MCP server.

Everything here is built on Koolay's analysis of **15.9 million real IRS grant
payments** across **183.6K funders** and **89K open opportunities**.

## Contents

- [The Nonprofit Grant Playbook](#the-nonprofit-grant-playbook) — the full book,
  free to read
- [`koolay-grants` skill](#koolay-grants--grant-research) — turn Claude into a
  grant-research analyst
- [Docs](#docs) — using the MCP server, and becoming a member
- [Install](#install) — Claude Code, Desktop, and web ([full guide](./INSTALL.md))

---

## The Nonprofit Grant Playbook

**[Read the full playbook → `grant-playbook.md`](./grant-playbook.md)**

A data-driven guide to winning grants, drawn from 15.9M real grant payments
reported in IRS 990 and 990-PF filings. It covers the grant landscape by the
numbers, grant readiness, where the money actually is, how to find the right
funders, writing applications that win, building a pipeline, the data advantage,
and a 30/60/90-day plan — with six data charts and four ready-to-use templates.

The canonical web version lives at
[koolay.com/grant-playbook](https://koolay.com/grant-playbook); the full text is
reproduced in this repo so it's discoverable and linkable. The skill and MCP
server below are how you put the playbook to work automatically.

---

## `koolay-grants` — Grant research

Turns Claude into a grant-research analyst for your nonprofit: find grants you
qualify for, evaluate whether a specific opportunity fits, research funders'
giving history and best time to apply, and build a prospect list of funders who
back organizations like yours.

**Prerequisite — an API key.** The skill drives the read-only tools exposed by
Koolay's `koolay-granthub` MCP server. In Koolay admin → **Developer → API
Keys**, create a key with the **`grants:mcp`** scope (requires a plan that
includes GrantHub). You paste it once when you enable the plugin.

**Install it** in Claude Code, Claude Desktop, or Claude on the web — full
step-by-step for each is in **[INSTALL.md](./INSTALL.md)**. The short version for
Claude Code:

```
/plugin marketplace add bulentarslan/koolay-skills
/plugin install koolay-grants@koolay-skills
```

(Two separate commands — add the marketplace first, then install.) When the
plugin enables, Claude prompts you for your `koolay_pub_...` key and stores it
securely.

Then ask Claude things like *"find education grants we qualify for with a
deadline in the next 90 days"* or *"is the Hewlett Foundation a fit for us, and
when should we apply?"*

Full tool reference and the manual (no-plugin) setup:
**[docs/using-the-mcp-server.md](./docs/using-the-mcp-server.md)**.

---

## Docs

- **[Using the Koolay GrantHub MCP server](./docs/using-the-mcp-server.md)** —
  connect the `koolay-granthub` server to Claude Desktop, Claude Code, or any
  MCP client, with or without the skill; full tool reference and
  troubleshooting.
- **[Becoming a Koolay member](./docs/becoming-a-koolay-member.md)** — how to
  get an account, from free GrantHub Lite (EIN-gated) to a plan with the full
  GrantHub module and a `grants:mcp` key.

### Not a Koolay customer yet?

You can still get value from this repo today:

- **Read the [Grant Playbook](./grant-playbook.md)** — it's the full strategy,
  free, no account needed.
- **Try it free** — GrantHub Lite is free for smaller nonprofits; verify your
  EIN at [koolay.com/grant-hub](https://koolay.com/grant-hub). See
  [Becoming a Koolay member](./docs/becoming-a-koolay-member.md).
- **Then automate it** — once you have a plan with a `grants:mcp` key, install
  the skill and let Claude run the research for you.

---

## Install

Step-by-step for **Claude Code, Claude Desktop, and Claude on the web** is in
**[INSTALL.md](./INSTALL.md)**. Quick version for Claude Code (two separate
commands):

```
/plugin marketplace add bulentarslan/koolay-skills
/plugin install koolay-grants@koolay-skills
```

## License

This repo's plugin code is released under the [MIT License](./LICENSE.md). Using
the `koolay-granthub` MCP server requires a Koolay account and a valid
`grants:mcp` API key. The Nonprofit Grant Playbook is © Koolay and free to read
and share with attribution.

© 2026 Koolay Inc.
