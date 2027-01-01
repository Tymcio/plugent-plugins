# Plugent for Claude Code

Plugent connects Claude Code to the accounts your business runs on:

- **Analytics and ads:** Google Analytics 4, Google Search Console, Google Ads, Google Merchant Center, Meta Ads,
  Umami, Facebook, Instagram, LinkedIn, X
- **Shops and sales:** WooCommerce, WordPress, Allegro, Shopify, PrestaShop, Erli
- **Operations and finance:** BaseLinker, Apilo, InPost, KSeF (Polish e-invoices)
- **Work and IT:** GitHub, Notion, Microsoft 365, Google Calendar, Google Play, Resend, AgentiSend, Home Assistant,
  AfterMarket.pl

Reading works once you connect an account. X is paid per operation from your Plugent balance.
Every change (a price, a budget, a post, an e-mail) is off until you enable it in the Plugent app,
and risky ones need your approval by default.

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

Plugin dodaje do Claude Code serwer MCP Plugent i umiejętność, która uczy agenta z niego korzystać.
Dostępne usługi:

- **Analityka i reklamy:** Google Analytics 4, Search Console, Google Ads, Merchant Center, Meta Ads, Umami,
  Facebook, Instagram, LinkedIn, X
- **Sklepy i sprzedaż:** WooCommerce, WordPress, Allegro, Shopify, PrestaShop, Erli
- **Operacje i finanse:** BaseLinker, Apilo, InPost, KSeF
- **Praca i IT:** GitHub, Notion, Microsoft 365, Kalendarz Google, Google Play, Resend, AgentiSend, Home Assistant,
  AfterMarket.pl

Odczyt działa od razu po podłączeniu konta. Za każdą operację w X płacisz z salda Plugent.
Każda zmiana (cena, budżet, post, e-mail) jest wyłączona, dopóki jej nie włączysz w aplikacji Plugent,
a ryzykowne domyślnie wymagają Twojej zgody.

Instalacja: dwie komendy powyżej, potem `/mcp` → `plugent` → logowanie kontem Plugent.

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
