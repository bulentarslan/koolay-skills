# Becoming a Koolay member

The `koolay-grants` skill and the `koolay-granthub` MCP server work against **your
Koolay account's grant data**. To use them you need a Koolay account and a plan
that includes the GrantHub module. This page explains the options, from a free
starting point to full AI-assisted grant research.

> New to Koolay? [Koolay](https://koolay.com) is an operating system for
> nonprofits — websites, donations, events, CRM, and a grant-funding toolkit
> built on **15.9 million real IRS grant payments**. The grant side is what this
> repo is about.

---

## Which tier do I need?

| Tier | Cost | GrantHub access | MCP (`grants:mcp`) key | Best for |
| --- | --- | --- | --- | --- |
| **GrantHub Lite** | Free | Grant discovery and basic research in the Koolay UI | Not included | Small nonprofits (under ~$1M revenue) exploring what they qualify for |
| **Paid plans with GrantHub** (e.g. Impact, Enterprise, GrantHub Pro) | See [koolay.com/#pricing](https://koolay.com/#pricing) | Full GrantHub, including the AI grant assistant | Yes — create a `grants:mcp` key | Teams that want AI-driven research, fit scoring, drafting, and the MCP server |

The MCP server and this skill require a **`grants:mcp`** API key, which is
available on plans that include the full GrantHub module. GrantHub Lite is a
great way to try the data first inside Koolay's own UI, then upgrade when you
want to drive it from Claude.

---

## Option 1 — Start free with GrantHub Lite

GrantHub Lite is a free grant-discovery tier for smaller nonprofits. It's gated
by your IRS identity, so it's for real registered organizations.

1. Go to [koolay.com/grant-hub](https://koolay.com/grant-hub).
2. Start the free sign-up with your organization's **EIN** (your IRS Employer
   Identification Number). Koolay verifies you against public IRS records.
3. Explore the grant tools in the Koolay UI: search open opportunities, see fit
   against your profile, and draft a funder letter.

GrantHub Lite does its work inside Koolay's web UI. To drive the same data from
an AI client via the MCP server, move to a plan that includes a `grants:mcp`
key (Option 2).

---

## Option 2 — A plan that includes the full GrantHub module

Plans such as Impact and Enterprise (and the GrantHub Pro plans) include the
full GrantHub module: the AI grant assistant, advanced research, and the ability
to issue a **`grants:mcp`** API key for the MCP server.

1. Compare plans at [koolay.com/#pricing](https://koolay.com/#pricing).
2. Sign up, or upgrade from Lite, inside the Koolay admin.
3. Once on a qualifying plan, create your MCP key: **Developer → API Keys →**
   new key with the **`grants:mcp`** scope.
4. Follow [Using the Koolay GrantHub MCP server](./using-the-mcp-server.md) to
   connect it to Claude.

For enterprise needs or questions, [contact Koolay](https://koolay.com/contact).

---

## Not registered as a nonprofit yet?

GrantHub access is tied to a verifiable organization (an EIN or a fiscal
sponsor's). The first two chapters of
[The Nonprofit Grant Playbook](../grant-playbook.md) — "Are You Grant-Ready?"
and the readiness checklist — walk through exactly what funders expect before
they'll consider you, including 501(c)(3) status and an EIN. Start there.

---

## Summary

1. **Free:** verify your EIN at [koolay.com/grant-hub](https://koolay.com/grant-hub)
   and use GrantHub Lite in the Koolay UI.
2. **AI + MCP:** move to a plan with the full GrantHub module, create a
   `grants:mcp` key, and connect the MCP server.
3. **Automate it in Claude:** install the `koolay-grants` skill from this repo
   (see the [README](../README.md)).

- Pricing and features: [koolay.com/#pricing](https://koolay.com/#pricing)
- Questions / enterprise: [koolay.com/contact](https://koolay.com/contact)
