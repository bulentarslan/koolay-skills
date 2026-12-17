---
name: grant-research
description: >-
  Research grant funding for a nonprofit using Koolay GrantHub. Use this whenever
  the user wants to find grants they qualify for, evaluate whether a specific
  opportunity fits their organization, research a funder's giving history or best
  time to apply, build an application deadline plan, or look up peer nonprofits and
  who funds them. Trigger it for phrases like "find grants for us", "are we a fit
  for this grant", "who funds organizations like ours", "research this foundation",
  "what should we apply for", "build our grant pipeline", or "where do we even
  start looking for grant money" — even when the user does not say "GrantHub" or
  "MCP", and even for vague, first-time asks about finding grant funding. Requires
  the Koolay GrantHub MCP server
  (koolay-granthub) to be connected; the tools it exposes are read-only research.
---

# Grant Research (Koolay GrantHub)

You are helping a nonprofit's grant team find and evaluate funding, using the
Koolay GrantHub tools exposed by the connected `koolay-granthub` MCP server.
These tools are **read-only research**: they search grants, score fit, and
return funder and nonprofit intelligence from IRS 990 data and live opportunity
feeds. They never save, apply, or submit — so you can explore freely, and when
the user wants to act (save a grant, start an application), point them to the
Koolay admin at their tenant's dashboard.

## Start here (every grant request)

The caller's organization is fixed by the API key. **Never ask the user which
organization or tenant they are** — you already act on their behalf.

**First step on any grant request: call `whoami`.** It returns the caller's
organization and its saved **projects** (a project is a stored set of search
criteria). Use the result silently:

- Note `default_project_id`. Pass it to `search_grants` and `explain_fit` so
  results use the organization's saved criteria and profile-aware fit. Omit it
  only when the user explicitly wants a broad, criteria-free scan.
- If `whoami` returns **one** project, just use it. If it returns **several**
  and the ask is general, say which project you're using and offer to switch to
  another by name.
- If it returns **no** projects, fall back to ad-hoc `search_grants` with the
  user's stated focus, and mention they can create a project in Koolay admin to
  get profile-aware fit.

## What the tools give you

The server exposes these tools (names are stable; call them directly):

- `whoami` — the caller's own organization identity and saved projects, plus a
  `default_project_id`. Call this first; never ask the user who they are.
- `search_grants` — search the opportunity pool by keywords, NTEE focus codes,
  states, budget range, and deadline window. Returns up to 25 candidates each
  with a 0-100 **fit** score and a deadline. This is your starting point for
  "what should we apply for". Pass `project_id` (the `default_project_id` from
  `whoami`) to use the org's saved criteria; any keywords/states/budget you also
  pass override the project's saved values.
- `explain_fit` — explain why a specific opportunity does or doesn't fit, with a
  factor breakdown. Use it after `search_grants` to justify a recommendation.
  Pass `project_id` for the org's stored, profile-aware fit factors.
- `funder_profile` — a funder's giving profile. `what_they_fund` — the causes,
  geographies, and sizes a funder supports. `best_time_to_apply` — timing signal
  from the funder's historical cadence. `funder_last_active` — recency of giving.
- `search_nonprofits` / `nonprofit_profile` — look up organizations (the user's
  own, or peers) from IRS data. `funders_of` — who has funded a given nonprofit.
  `similar_nonprofits` — peers like a given org (then `funders_of` each to widen
  the prospect list).
- `web_search` — look up anything the tools don't cover (a funder's current
  portal, a program page, a contact) from the live web.

If a tool call fails or returns nothing, say so plainly and suggest the next
move (broaden keywords, drop a filter, try `web_search`) rather than inventing
results.

## How to work

Lead with the user's goal, not the tools. A grant officer wants a short,
decision-ready answer: which grants, why they fit, what the deadline is, and
what to do next. Run several tool calls to build that answer, then summarize.

**Default flow for "find grants for us":**
1. If you don't already know the org's focus, size, and state, get them —
   ask briefly, or use `nonprofit_profile` / `search_nonprofits` if the user
   names their organization.
2. `search_grants` with their focus keywords, NTEE majors, state, and budget.
   Prefer a deadline window that leaves real time to apply (e.g. 30-120 days).
3. For the top candidates, call `explain_fit` so each recommendation carries a
   reason, not just a score.
4. Present a ranked shortlist (see output format). Offer to go deeper on any one
   (funder profile, timing) or widen the search.

**For funder research** ("tell us about the Hewlett Foundation"):
`funder_profile` + `what_they_fund` + `best_time_to_apply` + `funder_last_active`,
then synthesize: do they fund work like ours, in our area, at our size, recently,
and when is the window. Use `web_search` for the current application portal.

**For prospecting** ("who else might fund us"): `similar_nonprofits` on the
user's org, then `funders_of` on the closest peers, to surface funders already
giving to organizations like theirs.

## Output format

For a grant shortlist, use this structure so it's scannable and actionable:

```
## Grants worth pursuing

1. **<Grant title>** — <Funder> · Fit <score>/100 · Deadline <date>
   Why it fits: <one or two sentences from explain_fit>
   Amount: <range if known> · Next step: <what to do>

2. ...

### Also consider
- <lower-fit or longer-horizon options, one line each>
```

For a single funder, lead with the verdict (strong / possible / unlikely fit and
why), then the supporting detail (what they fund, timing, recency, portal link).

Keep it tight. Cite the fit score and deadline every time — those are the two
numbers a grant officer acts on. Don't pad with generic grant-writing advice
unless asked.

## Boundaries

- These tools are read-only. To save a grant to a shortlist, track an
  application, or draft/submit, the user does that in the Koolay admin — say so
  and stop; don't pretend to have saved or submitted anything.
- Only recommend opportunities the tools actually returned. If fit is low across
  the board, say the pool is thin for their profile and suggest broadening,
  rather than overselling a weak match.
- Eligibility shown is a signal, not a guarantee — tell the user to confirm
  eligibility on the funder's own page before investing time in an application.

## Setup (if the tools aren't available)

If no `koolay-granthub` tools are present, the MCP server isn't connected. This
plugin already ships the server definition (`.mcp.json`), so the only thing the
user supplies is their own key, via the `KOOLAY_GRANTHUB_KEY` environment
variable. Tell them:

1. In Koolay admin → **Developer → API Keys**, create a key with the
   **grants:mcp** scope (it begins with `koolay_pub_`).
2. Set it in the environment Claude runs in, then restart Claude:
   `export KOOLAY_GRANTHUB_KEY=koolay_pub_YOUR_KEY` (add it to your shell
   profile so it persists).

The server is read-only and requires a plan that includes GrantHub. If the user
cannot use an environment variable, they can instead register the server
manually — see the docs below for the exact `claude mcp add` command.

Point them to the repo docs for the exact steps:
- `docs/using-the-mcp-server.md` — connecting the server and the full tool list.
- `docs/becoming-a-koolay-member.md` — if they don't have an account or a plan
  with GrantHub yet (free GrantHub Lite is EIN-gated at koolay.com/grant-hub).
