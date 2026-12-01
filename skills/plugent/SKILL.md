---
description: How to use the Plugent MCP tools (Google Analytics 4 and Google Search Console). Use when the user asks about website traffic, users, sessions, conversions, realtime visitors, search queries, clicks, impressions, rankings, indexing or URL inspection, or mentions GA4, Google Analytics, Search Console or Plugent.
---

# Plugent

Plugent gives you **read-only** access to the user's connected business accounts —
Google Analytics 4 (GA4) and Google Search Console (GSC) — through the `plugent` MCP
server. Nothing you do through Plugent can change data in those accounts.

**Tool names:** this skill uses the server's tool names (e.g. `plugent.list_connections`).
In Claude Code they appear with the MCP namespace prefix, e.g.
`mcp__plugent__plugent_list_connections` or `mcp__plugin_plugent_plugent__…` — match on
the last part.

## Always start here

1. Call `plugent.list_connections` to see which services are connected and healthy.
2. If the service you need is missing or expired, call `plugent.connect_service` with
   `provider` (e.g. `google`). It returns the connect link **in the text of its result** —
   **show that link to the user as a clickable link**. The user opens it in a browser,
   connects or reconnects the account, and tells you when they are done. Then call
   `plugent.get_connection_status` (same `provider`) or retry the original tool.
3. Never invent account IDs, property IDs or site URLs — always list them first.

Plugent is in beta: after signing in, Google access works only once the user's access
request has been approved in the Plugent app. If connecting fails for that reason, tell
the user so instead of retrying.

## Errors

Tool errors are JSON with `code`, a `message` meant for the user (in Polish),
`retryable`, and — for invalid input — `issues` naming the fields to fix.

- `AUTH_REQUIRED`, `CONNECTION_EXPIRED`, `INSUFFICIENT_SCOPE`: the error JSON contains
  an `action_url` — show it to the user as a link, wait for them to finish, then retry.
- Invalid input: fix the fields named in `issues` and call again.
- `retryable: true`: you may retry once after a short pause.

## Google Analytics 4

1. `ga4.list_properties` — get the numeric `property_id` (ask the user which one if
   there are several).
2. `ga4.get_metadata` — check valid dimension and metric names before building an
   unusual report.
3. `ga4.run_report` — historical data (date ranges, dimensions, metrics, filters).
4. `ga4.run_realtime_report` — users active in the last ~30 minutes.

Tips: prefer small, focused reports (a few dimensions, a sensible row limit); state
the date range and property you used when presenting results.

## Google Search Console

1. `gsc.list_sites` — get the exact `site_url` (e.g. `sc-domain:example.com` or
   `https://example.com/`). Use it verbatim.
2. `gsc.query_search_analytics` — queries, pages, countries, devices; clicks,
   impressions, CTR, position.
3. `gsc.inspect_url` — index status of a single URL on a verified site.

**Data lag:** Search Console data is usually delayed by 2–3 days. If the user asks
about "today" or "yesterday", explain the lag and use the most recent available
dates instead of reporting zeros as real drops.

## Style

- Answer in the user's language.
- Summarize the numbers that matter; offer a table when there are many rows.
- Mention the property / site and date range you queried.
