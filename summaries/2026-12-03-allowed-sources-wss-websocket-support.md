---
date: 2026-12-03
title: "Network access: allowed_sources umí secure WebSocket (wss://)"
title_en: "allowed_sources now supports secure WebSocket connections"
slug: allowed-sources-wss-websocket-support
zdroj: https://shopify.dev/changelog/allowed_sources-now-accepts-wss-origins-for-websockets
shrnuto_dne: 2026-12-04
kategorie: [api, nova-funkce]
api_oblast: apps
nalehavost: nizka
customer_facing: false
ucinnost_od: 2026-12-03
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o deklaraci network access v app configu u Shopify Partner / custom apps, které komunikují z Shopify storefront/admin na externí servery. Integrátor jako backend-to-backend most WebSocket nepoužívá."
dotcene_klienty: []
souvisejici:
  - 2026-12-03-app-security-updates-pausing-inactive-apps-january-deadline
tldr: "V shopify.app.toml se v allowed_sources vedle HTTPS URL dají teď uvádět i secure WebSocket adresy (wss://). Stejná pravidla pro wildcardy subdomén a limit 30 záznamů. Nešifrované ws:// nejsou podporované."
tagy: [network-access, allowed-sources, websocket, wss, shopify-app-toml, apps]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Součást balíčku kolem `network access declaration`, který musí každá Shopify aplikace mít v `shopify.app.toml` do 8. 12. 2026 (nový deadline). Do teď šlo v `allowed_sources` uvést jenom HTTPS servery. Nově jdou přidat i secure WebSocket endpointy (`wss://`). Platí pro ně stejná pravidla: wildcardy subdomén, limit 30 záznamů celkem. Nešifrované `ws://` Shopify stále nepřijme.

    Pokud aplikace nepoužívá WebSockets ze storefrontu (live chat, real-time notifikace, collaborative editing), není třeba nic dělat. Pokud ano, přidat samostatný wss:// záznam pro každý server — i kdyby stejný host už byl uvedený s HTTPS — a re-deploy nové verze appky.
  zdroje:
    - title: "Shopify: allowed_sources now supports secure WebSocket connections"
      url: "https://shopify.dev/changelog/allowed_sources-now-accepts-wss-origins-for-websockets"
    - title: "Declare your app's network access"
      url: "https://shopify.dev/docs/apps/build/security/declare-network-access"
  generated_at: 2026-12-04T10:30:00Z
  model: claude-opus-4-7
---

## Co se mění

V `shopify.app.toml` v sekci `allowed_sources` jdou teď vedle `https://` endpointů uvádět i `wss://` (secure WebSocket) servery.

Stejná pravidla jako pro HTTPS:
- wildcardy subdomén
- celkový limit 30 záznamů
- `ws://` (nešifrované) stále nepodporované

Pokud stejný host už je v seznamu jako HTTPS a potřebuješ i WebSocket, musíš přidat **samostatný wss:// záznam**.

## Dopad pro nás

**Pro vývojáře:**
- Relevantní u aplikací s real-time funkcemi (live chat widget, notifikace, collaborative features).
- Standardní Shopify embedded admin apps s GraphQL/REST na tomhle nic nemají.
- Pokud WebSocket používáme, přidat do `shopify.app.toml` a deploynout před **8. 12. 2026** (aktuální network access deadline).

## Použití v Integrátoru

Ne. Integrátor je backend-to-backend most, WebSocket mezi Shopify a cílovým systémem nepoužívá.
