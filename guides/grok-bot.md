# Plugent + Grok Bot (xAI)

Adres serwera MCP / MCP server URL: `https://app.plugent.eu/mcp`

## PL

> **Niezweryfikowane:** nie testowaliśmy jeszcze Grok Bota. Plugent powinien działać z każdym klientem obsługującym zdalne serwery MCP (HTTP): wystarczy adres URL i nagłówek `Authorization`. Problem? Napisz na kontakt@plugent.eu.

> **Beta:** po zalogowaniu do Plugent dostęp do Google wymaga zaakceptowania prośby o dostęp — wyślesz ją w aplikacji (https://app.plugent.eu).

1. W dashboardzie Plugent → „Agenci” → „Tokeny osobiste” utwórz token (`plg_pat_…`).
2. Dodaj serwer MCP: nazwa `plugent`, URL `https://app.plugent.eu/mcp`, nagłówek `Authorization: Bearer <TOKEN>`.
3. W miejsce `<TOKEN>` wklej swój token.

Jeśli klient obsługuje logowanie OAuth dla zdalnych serwerów MCP, możesz podać sam URL (bez nagłówka) i zalogować się kontem Plugent.

Na start zapytaj: „jakie konta mam podłączone w Plugent?”.

## EN

> **Unverified:** we have not tested Grok Bot yet. Plugent should work with any client that supports remote MCP servers (HTTP): all it needs is the URL and an `Authorization` header. Problems? Email kontakt@plugent.eu.

> **Beta:** after signing in to Plugent, Google access requires an approved access request — you send it in the app (https://app.plugent.eu).

1. In the Plugent dashboard → „Agenci” → „Tokeny osobiste”, create a token (`plg_pat_…`).
2. Add an MCP server: name `plugent`, URL `https://app.plugent.eu/mcp`, header `Authorization: Bearer <TOKEN>`.
3. Replace `<TOKEN>` with your token.

If the client supports OAuth for remote MCP servers, you can give just the URL (no header) and sign in with your Plugent account.

To start, ask: “which accounts do I have connected in Plugent?”.
