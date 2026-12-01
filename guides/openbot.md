# Plugent + OpenBot (openbot.run)

Adres serwera MCP / MCP server URL: `https://app.plugent.eu/mcp`

## PL

> **Niezweryfikowane:** nie testowaliśmy jeszcze OpenBota. Plugent powinien działać z każdym klientem obsługującym zdalne serwery MCP (HTTP): wystarczy adres URL i nagłówek `Authorization`. Problem? Napisz na kontakt@plugent.eu.

> **Beta:** po zalogowaniu do Plugent dostęp do Google wymaga zaakceptowania prośby o dostęp — wyślesz ją w aplikacji (https://app.plugent.eu).

1. W dashboardzie Plugent → „Agenci” → „Tokeny osobiste” utwórz token (`plg_pat_…`).
2. Dodaj zdalny serwer MCP (HTTP): nazwa `plugent`, adres `https://app.plugent.eu/mcp`, nagłówek `Authorization: Bearer <TOKEN>`.
3. W miejsce `<TOKEN>` wklej swój token. Zacznij nową rozmowę, aby agent zobaczył narzędzia Plugent.

Jeśli klient obsługuje logowanie OAuth dla zdalnych serwerów MCP, możesz podać sam adres (bez nagłówka) i zalogować się kontem Plugent.

Na start zapytaj: „jakie konta mam podłączone w Plugent?”.

## EN

> **Unverified:** we have not tested OpenBot yet. Plugent should work with any client that supports remote MCP servers (HTTP): all it needs is the URL and an `Authorization` header. Problems? Email kontakt@plugent.eu.

> **Beta:** after signing in to Plugent, Google access requires an approved access request — you send it in the app (https://app.plugent.eu).

1. In the Plugent dashboard → „Agenci” → „Tokeny osobiste”, create a token (`plg_pat_…`).
2. Add a remote MCP server (HTTP): name `plugent`, URL `https://app.plugent.eu/mcp`, header `Authorization: Bearer <TOKEN>`.
3. Replace `<TOKEN>` with your token. Start a new conversation so the agent sees the Plugent tools.

If the client supports OAuth for remote MCP servers, you can give just the URL (no header) and sign in with your Plugent account.

To start, ask: “which accounts do I have connected in Plugent?”.
