---
date: 2026-12-04
title: "Customer Accounts: redirect na profilový formulář při prvním přihlášení"
title_en: "First sign-in form redirect and return_to parameter for customer accounts"
slug: customer-accounts-first-sign-in-form-redirect
zdroj: https://shopify.dev/changelog/posts/first-sign-in-form-redirect-and-return_to-parameter-for-customer-accounts
shrnuto_dne: 2026-12-09
kategorie: [customer-accounts, nova-funkce]
api_oblast: customer-accounts-api
nalehavost: nizka
customer_facing: true
ucinnost_od: 2026-11-11
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o customer accounts UX v Shopify storefront při prvním sign-inu. Integrátor neběží v storefront flow, jen synchronizuje objednávky a produkty mezi obchodem a externími systémy. Žádný dopad."
dotcene_klienty: []
souvisejici: []
tldr: "Při prvním přihlášení zákazníka může obchod přesměrovat uživatele na volitelný profilový formulář. Shopify přidává parametr return_to. Vlastní formuláře musí po odeslání nebo přeskočení přesměrovat na return_to a odpovědi uložit k přihlášenému zákazníkovi. Odkaz platí hodinu od prvního přihlášení. Při sign-in přes checkout se netriggeruje. Většina apps nic řešit nemusí."
tagy: [customer-accounts, storefront-ux, sign-in, profile-form]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Customer Accounts v Shopify dostává volitelný krok po prvním sign-inu: obchod může zákazníka přesměrovat na profilový formulář (např. doplnění preferencí, souhlas s marketing opt-in, výběr zájmových kategorií). Technický mechanismus:

    - Shopify při prvním sign-inu zákazníka přidá do URL parametr `return_to`.
    - Custom formulář (vlastní stránka v obchodě nebo partnerské app) musí po odeslání nebo přeskočení **přesměrovat na hodnotu `return_to`**.
    - Odpovědi musí **uložit k přihlášenému zákazníkovi** (přes Customer Accounts API, customer metafields, nebo partnerský systém).
    - Link platí **1 hodinu** od prvního přihlášení — po vypršení už redirect neproběhne.
    - **Netriggeruje se** při sign-inu přes checkout flow.

    Feature je **effective od 11. 11. 2026**, oznámení v changelogu 4. 12. 2026. Většina apps a obchodů se standardními Shopify customer accounts nic měnit nemusí — Shopify templaty tohle mají hotové. Řešit jen pokud máte vlastní profilovou stránku nebo vlastní login flow.
  zdroje:
    - title: "Shopify: First sign-in form redirect and return_to parameter for customer accounts"
      url: "https://shopify.dev/changelog/posts/first-sign-in-form-redirect-and-return_to-parameter-for-customer-accounts"
  generated_at: 2026-12-09T10:15:00Z
  model: claude-opus-4-7
---

## Co se mění

Při **prvním přihlášení** zákazníka může obchod zobrazit volitelný **profilový formulář** (preferences, marketing opt-in, zájmy).

## Jak to funguje

1. Shopify po prvním sign-inu přidá do URL parametr `return_to`.
2. Vlastní profilový formulář musí:
   - po submit nebo skip **přesměrovat na `return_to`**,
   - **uložit odpovědi** k přihlášenému zákazníkovi (API / metafields / partnerský systém).
3. Odkaz platí **1 hodinu** od prvního přihlášení.
4. **Netriggeruje se** při sign-inu přes checkout.

## Dopad pro nás

**Pro majitele obchodů:**
- Příležitost pro one-time dotazník (preferované kategorie, marketing opt-in, zákaznický segment) — data se dají použít v Flow pro segmentované kampaně, email marketingu, personalizovaný homepage.
- Standardní Shopify customer accounts templaty tohle mají out-of-the-box; řešit jen při vlastní profilové stránce.

**Pro vývojáře:**
- Pokud máte vlastní profilovou stránku v customer accounts, přidat podporu `return_to` + logiku save-and-redirect.
- Effective **od 11. 11. 2026**, tedy už aktivní.

## Použití v Integrátoru

Ne. Integrátor neběží v storefront flow.
