# Plugent for Claude Code

Plugent gives Claude Code **read-only** access to your Google Analytics 4 and Google
Search Console data. This plugin adds the remote Plugent MCP server
(`https://app.plugent.eu/mcp`, HTTP transport, OAuth sign-in) and a skill that teaches
Claude how to use it: check connections first, show reconnect links, list GA4
properties and Search Console sites before querying, and keep the Search Console data
lag in mind.

> **Beta:** after signing in to Plugent, Google access requires an approved access
> request — you send it in the app (https://app.plugent.eu).

## Install

```bash
claude plugin marketplace add Tymcio/plugent-plugins
```

```bash
claude plugin install plugent@plugent
```

Then run `/mcp` in Claude Code, pick `plugent` and sign in with your Plugent account.
Connect Google in the Plugent dashboard (https://app.plugent.eu) — or let Claude show
you the link when it needs it.

Prefer a personal token instead of OAuth? Create one in the dashboard („Agenci” →
„Tokeny osobiste”) and add the server manually:

```bash
claude mcp add --transport http plugent https://app.plugent.eu/mcp --header "Authorization: Bearer <TOKEN>"
```

---

## PL

Plugin dodaje do Claude Code serwer MCP Plugent (tylko odczyt danych GA4 i Search
Console) oraz umiejętność, która uczy agenta z niego korzystać. Instalacja: dwie
komendy powyżej, potem `/mcp` → `plugent` → logowanie kontem Plugent.

> **Beta:** po zalogowaniu do Plugent dostęp do Google wymaga zaakceptowania prośby o
> dostęp — wyślesz ją w aplikacji (https://app.plugent.eu).

## Privacy

Plugent stores only what it needs to call Google APIs on your behalf (encrypted
OAuth tokens) and a log of tool calls you can review in the dashboard. Privacy policy:
https://plugent.eu/en/privacy
