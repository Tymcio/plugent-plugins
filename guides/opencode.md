# Plugent + OpenCode

Adres serwera MCP / MCP server URL: `https://app.plugent.eu/mcp`

Format konfiguracji wg dokumentacji OpenCode / config shape per the OpenCode docs:
https://opencode.ai/docs/mcp-servers/ (serwery pod `mcp.servers`).

## PL

> **Beta:** po zalogowaniu do Plugent dostęp do Google wymaga zaakceptowania prośby o dostęp — wyślesz ją w aplikacji (https://app.plugent.eu).

### Wariant A — token osobisty

1. W dashboardzie Plugent → „Agenci” → „Tokeny osobiste” utwórz token (`plg_pat_…`).
2. Zapisz token w zmiennej środowiskowej `PLUGENT_TOKEN`.
3. Dodaj do konfiguracji OpenCode (`opencode.json`):

```json
{
  "mcp": {
    "servers": {
      "plugent": {
        "type": "remote",
        "url": "https://app.plugent.eu/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {env:PLUGENT_TOKEN}"
        }
      }
    }
  }
}
```

Starsze wersje OpenCode: bez klucza `servers` (serwer `plugent` bezpośrednio pod `mcp`).

### Wariant B — logowanie OAuth

OpenCode domyślnie używa OAuth dla zdalnych serwerów MCP — pomiń `oauth: false` i `headers`:

```json
{
  "mcp": {
    "servers": {
      "plugent": {
        "type": "remote",
        "url": "https://app.plugent.eu/mcp"
      }
    }
  }
}
```

Jeśli logowanie nie otworzy się samo, uruchom:

```bash
opencode mcp auth plugent
```

Na start zapytaj: „jakie konta mam podłączone w Plugent?”.

## EN

> **Beta:** after signing in to Plugent, Google access requires an approved access request — you send it in the app (https://app.plugent.eu).

### Option A — personal token

1. In the Plugent dashboard → „Agenci” → „Tokeny osobiste”, create a token (`plg_pat_…`).
2. Store it in the `PLUGENT_TOKEN` environment variable.
3. Add the Option A JSON above to your OpenCode config (`opencode.json`). Older OpenCode versions: drop the `servers` key (put `plugent` directly under `mcp`).

### Option B — OAuth sign-in

OpenCode uses OAuth for remote MCP servers by default: use the Option B JSON above (no `oauth: false`, no `headers`). If the sign-in does not open by itself, run `opencode mcp auth plugent`.

To start, ask: “which accounts do I have connected in Plugent?”.
