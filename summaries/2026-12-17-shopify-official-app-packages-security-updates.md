---
date: 2026-12-17
title: "Bezpečnostní updaty oficiálních Shopify app packages (3 Critical GHSA) — upgradovat teď"
title_en: "Important security updates released for Shopify's official app packages"
slug: shopify-official-app-packages-security-updates
zdroj: https://shopify.dev/changelog/posts/important-security-updates-released-for-shopify-s-official-app-packages
shrnuto_dne: 2026-12-18
kategorie: [security, app-packages, action-required]
api_oblast: app-packages
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2026-12-17
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor používá vlastní REST/GraphQL volání, ne oficiální @shopify/shopify-api balíček. Dotýká se app repos (mx-packeta-app, home-credit-app, mxsearch, dspot-custom-invoices-admin, brugglifting), které mohou používat @shopify/shopify-app-remix / @shopify/shopify-api."
dotcene_klienty: []
souvisejici: []
tldr: "Shopify vydal bezpečnostní patche pro všechny oficiální app packages (JS, Ruby, PHP, Python). V Ruby jsou 3 Critical GHSA (shopify-api-ruby). Patch verze: @shopify/shopify-api 15.1.5, @shopify/shopify-app-remix 6.0.9, shopify_api 16.4.2, shopify_app 23.0.6 a další. V app repos upgradovat co nejdříve přes dependabot / npm / bundle update."
tagy: [security, action-required, shopify-api, shopify-app-remix, ghsa, cve]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify vydal bezpečnostní updaty pro všechny oficiální app packages ve 4 jazycích (JavaScript / TypeScript, Ruby, PHP, Python). Každý update má přiřazenou GitHub Security Advisory (GHSA).

    **Patch verze:**

    JavaScript / TypeScript:
    - `@shopify/shopify-api` → **15.1.5**
    - `@shopify/shopify-app-remix` → **6.0.9**
    - `@shopify/shopify-app-react-router` → **4.0.7**
    - `@shopify/shopify-app-express` → **8.0.9**
    - `@shopify/shopify-app-session-storage-redis` → **9.0.0**

    Ruby:
    - `shopify_api` → **16.4.2**
    - `shopify_app` → **23.0.6**

    PHP:
    - `shopify/shopify-app-php` → **1.2.0**

    Python:
    - `shopify-app-python` → **1.2.0**

    **Kritické advisory (severity Critical) v shopify-api-ruby:**
    - `GHSA-m9v2-9883-93p8`
    - `GHSA-mr49-h799-r76x`
    - `GHSA-3p73-mfph-53hq`

    Ostatní advisory jsou Medium. Oficiální doporučení: **"Upgrade to the patched versions as soon as possible."**
  zdroje:
    - title: "Shopify: Important security updates released for Shopify's official app packages"
      url: "https://shopify.dev/changelog/posts/important-security-updates-released-for-shopify-s-official-app-packages"
  generated_at: 2026-12-18T10:00:00Z
  model: claude-opus-4-7
---

## Co se mění

Shopify vydal **patche pro všechny oficiální app packages** v JS/TS, Ruby, PHP a Python. V Ruby jsou **3 Critical GHSA**. V JS jsou Medium. Oficiální doporučení: upgradovat co nejdříve.

## Patch verze

| Jazyk | Balíček | Patch verze |
|---|---|---|
| JS | `@shopify/shopify-api` | 15.1.5 |
| JS | `@shopify/shopify-app-remix` | 6.0.9 |
| JS | `@shopify/shopify-app-react-router` | 4.0.7 |
| JS | `@shopify/shopify-app-express` | 8.0.9 |
| JS | `@shopify/shopify-app-session-storage-redis` | 9.0.0 |
| Ruby | `shopify_api` | 16.4.2 |
| Ruby | `shopify_app` | 23.0.6 |
| PHP | `shopify/shopify-app-php` | 1.2.0 |
| Python | `shopify-app-python` | 1.2.0 |

## Kritické GHSA (Ruby)

- `GHSA-m9v2-9883-93p8` — Critical
- `GHSA-mr49-h799-r76x` — Critical
- `GHSA-3p73-mfph-53hq` — Critical

## Co funguje dál

Všechno — jde o patch update, API se nemění. Jen bezpečnostní opravy.

## Oprava

1. **Projít app repos** (mx-packeta-app, home-credit-app, mxsearch, dspot-custom-invoices-admin, brugglifting) — každý repo, který má v `package.json` některý z `@shopify/*` balíčků.
2. **Upgrade přes npm / pnpm**:
   ```bash
   npm update @shopify/shopify-api @shopify/shopify-app-remix @shopify/shopify-app-react-router @shopify/shopify-app-express
   ```
3. Zkontrolovat v dependabot alertech / GitHub Security tab, jestli jsou alerty aktivní.
4. Spustit test suite, projít staging deploy.

## Dopad pro agentury / vývojáře

**Přímý dopad na app repos** s oficiálními Shopify packages. Magexo nemá Ruby apps (jen JS/Node), takže nejkritičtější GHSA nás nedotýká. Ale Medium severity v JS je taky potřeba zapatchovat.

## Dopad pro obchodníky

Žádný přímý dopad. Jde o backend security — merchant admin a storefront se nezmění. Dopad by byl nepřímý, pokud by někdo useknul starší verzi balíčku s exploitem.

## Použití v Integrátoru

Nepoužívá. Integrátor nemá dependency na `@shopify/shopify-api` ani `@shopify/shopify-app-remix` — používá vlastní HTTP klienta pro Admin API volání.
