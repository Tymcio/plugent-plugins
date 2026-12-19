# Plugent for Claude Code

Plugent connects Claude Code to your Google Analytics 4, Google Search Console, Google Ads,
Google Merchant Center, WooCommerce and WordPress accounts. Analytics, Search Console and
Merchant Center are read-only. Changes in Google Ads, WooCommerce and WordPress are off until
you enable them in the Plugent app, and risky ones need your approval by default.

This plugin adds the remote Plugent MCP server
(`https://app.plugent.eu/mcp`, HTTP transport, OAuth sign-in) and a skill that teaches
Claude how to use it: check connections first, show reconnect links, list accounts
before querying, and wait for your approval before a risky change.

## Install

```bash
claude plugin marketplace add Tymcio/plugent-plugins
```

```bash
claude plugin install plugent@plugent
```

Then run `/mcp` in Claude Code, pick `plugent` and sign in with your Plugent account.
Connect your accounts in the Plugent dashboard (https://app.plugent.eu) — or let Claude show
you the link when it needs it.

Prefer a personal token instead of OAuth? Create one in the dashboard („Agenci” →
„Tokeny osobiste”) and add the server manually:

```bash
claude mcp add --transport http plugent https://app.plugent.eu/mcp --header "Authorization: Bearer <TOKEN>"
```

---

## PL

Plugin dodaje do Claude Code serwer MCP Plugent (Google Analytics 4, Search Console, Google
Ads, Merchant Center, WooCommerce i WordPress) oraz umiejętność, która uczy agenta z niego
korzystać. Analytics, Search Console i Merchant Center są tylko do odczytu. Zmiany w Google
Ads, WooCommerce i WordPress są wyłączone, dopóki ich nie włączysz w aplikacji Plugent, a
ryzykowne domyślnie wymagają Twojej zgody. Instalacja: dwie
komendy powyżej, potem `/mcp` → `plugent` → logowanie kontem Plugent.

## Privacy

Plugent stores what it needs to call the connected services on your behalf (encrypted
tokens and access keys) and a log of tool calls you can review in the dashboard. Privacy policy:
https://plugent.eu/en/privacy

## Report a bug or request a connector / Zgłoś błąd lub pomysł

Email [hello@plugent.eu](mailto:hello@plugent.eu) (Polish or English) or
[open an issue](https://github.com/Tymcio/plugent-plugins/issues/new/choose). Issues are public:
don't paste keys, tokens or customer data. Report security problems by email only.

Napisz na hello@plugent.eu albo
[dodaj zgłoszenie](https://github.com/Tymcio/plugent-plugins/issues/new/choose). Zgłoszenia są
publiczne: nie wklejaj kluczy, tokenów ani danych klientów. Luki w zabezpieczeniach zgłaszaj tylko mailem.

## License

The plugin and the guides in this repository are under the [MIT License](LICENSE). It does not cover
the Plugent service itself or the Plugent name and logo.
