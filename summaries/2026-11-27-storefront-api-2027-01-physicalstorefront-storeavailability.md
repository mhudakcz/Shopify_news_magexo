---
date: 2026-11-27
title: "Storefront API 2027-01: nový argument physicalStorefront u storeAvailability"
title_en: "Storefront API 2027-01: ask storeAvailability for physical storefronts with physicalStorefront: true"
slug: storefront-api-2027-01-physicalstorefront-storeavailability
zdroj: https://shopify.dev/changelog/storefront-api-2027-01-ask-storeavailability-for-physical-storefronts-with-physicalstorefront-true
shrnuto_dne: 2026-12-02
kategorie: [nova-funkce, api]
api_oblast: storefront
nalehavost: nizka
customer_facing: false
ucinnost_od: 2027-01
pouzivame_v_integratoru: ne
dukaz_integratoru: "Storefront API customizace řeší frontend (Hydrogen, theme); Integrátor s locations storefrontu nepracuje."
dotcene_klienty: []
souvisejici: [editions-fall-2026-agentic]
tldr: "Od Storefront API 2027-01 lze u ProductVariant.storeAvailability nově filtrovat lokace přes physicalStorefront: true — vrátí i fyzické prodejny, které nenabízí pickup. Nová boolean pole pickUpEnabled a physicalStorefront na StoreAvailability řeknou, o jaký typ lokace jde."
tagy: [storefront-api, api-2027-01, locations, pickup, physical-storefront, hydrogen]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Dosud Storefront API vracelo v ProductVariant.storeAvailability pouze lokace, které mají zapnutý local pickup. Obchody s fyzickou prodejnou, kam ale zákazník pickup nedělá (jen walk-in), se do výpisu nedostaly. Od verze 2027-01 přibývají dva nepovinné boolean argumenty: pickUpEnabled (default true) a physicalStorefront (default false). Jejich kombinace je logické „or" — lokace se vrátí, pokud splňuje jakýkoliv zapnutý filtr. Response StoreAvailability má teď dvě nová pole pickUpEnabled a physicalStorefront, aby se dalo odlišit, o jaký typ lokace jde. Varianta se vrátí jen tehdy, pokud je na lokaci skladem nebo může být prodána bez skladu. Change nevyžaduje update stávajících queries — default chování zůstává stejné jako dřív. Hodí se pro frontend, který ukazuje zákazníkovi, kde si produkt může koupit osobně (store locator), bez ohledu na to, zda se dá vyzvednout. Nasazuje se v API verzi 2027-01, která je plánovaná na začátek ledna 2027.
  zdroje:
    - title: "Shopify Changelog: Storefront API 2027-01 physicalStorefront argument"
      url: "https://shopify.dev/changelog/storefront-api-2027-01-ask-storeavailability-for-physical-storefronts-with-physicalstorefront-true"
  generated_at: 2026-12-02T12:00:00Z
  model: claude-sonnet-4-5
---

## Co se mění

**Storefront API 2027-01** přidává u `ProductVariant.storeAvailability` dva nepovinné argumenty a dvě odpovídající pole.

**Argumenty:**
- `pickUpEnabled: Boolean` (default **true**) — lokace s local pickupem (stávající chování)
- `physicalStorefront: Boolean` (default **false**) — fyzické prodejny i bez pickupu

Kombinují se přes „or" — vrátí se lokace, která splní jakýkoli zapnutý filtr.

**Nová pole na `StoreAvailability`:**
- `pickUpEnabled: Boolean`
- `physicalStorefront: Boolean`

Response tak říká, jakého typu je každá vrácená lokace.

Varianta se u lokace zobrazí, jen pokud je skladem nebo ji lze prodat bez skladu. Default chování stávajících queries se nemění — breaking change to není.

## Dopad pro nás

**Pro PM / PO:**
- Hodí se u obchodů, které mají fyzickou prodejnu / showroom a chtějí v e-shopu ukázat „Kde si produkt můžete prohlédnout". Dosud to řešili vlastní metafield na location.
- U obchodů čistě online nebo bez fyzických prodejen novinka nemá dopad.

**Pro vývojáře:**
- Nasazuje se v API verzi 2027-01 (leden 2027). Před tím je v unstable.
- Pokud píšeme store locator v Hydrogenu nebo custom theme, můžeme místo konstrukce dvou dotazů (všechny lokace + filtr) poslat jeden dotaz s `physicalStorefront: true, pickUpEnabled: false`.
- Breaking change to není — stávající queries fungují identicky.

## Použití v Integrátoru

Ne. Jde o storefront API customizaci pro frontend (theme, Hydrogen). Integrátor s locations storefrontu nepracuje.
