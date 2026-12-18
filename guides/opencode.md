# Plugent + OpenCode

Adres serwera MCP / MCP server URL: `https://app.plugent.eu/mcp`

Format konfiguracji wg dokumentacji OpenCode / config shape per the OpenCode docs:
https://opencode.ai/docs/mcp-servers/ (serwery pod `mcp.servers`).

## PL

### Jedną komendą

```bash
opencode mcp add plugent --global --url https://app.plugent.eu/mcp
```

Potem w OpenCode wpisz `/mcps`, wybierz Plugent i zaloguj się. Nie działa (np. starsza wersja)? Zrób to ręcznie:

### Wariant A — logowanie OAuth

OpenCode domyślnie używa OAuth dla zdalnych serwerów MCP — konfiguracja bez `oauth: false` i `headers`:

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

### Wariant B — token osobisty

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

Na start zapytaj: „jakie konta mam podłączone w Plugent?”.

## EN

### One command

Run the command above, then type `/mcps` in OpenCode, select Plugent and sign in. Not working (e.g. an older version)? Set it up by hand:

### Option A — OAuth sign-in

OpenCode uses OAuth for remote MCP servers by default: use the Option A JSON above (no `oauth: false`, no `headers`). If the sign-in does not open by itself, run `opencode mcp auth plugent`.

### Option B — personal token

1. In the Plugent dashboard → „Agenci” → „Tokeny osobiste”, create a token (`plg_pat_…`).
2. Store it in the `PLUGENT_TOKEN` environment variable.
3. Add the Option B JSON above to your OpenCode config (`opencode.json`). Older OpenCode versions: drop the `servers` key (put `plugent` directly under `mcp`).

To start, ask: “which accounts do I have connected in Plugent?”.
