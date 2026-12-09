---
date: 2026-12-04
title: "Catalog API vrací odhady dopravy a termíny doručení"
title_en: "Catalog API returns shipping prices and delivery dates"
slug: catalog-api-shipping-prices-delivery-dates
zdroj: https://shopify.dev/changelog/posts/catalog-api-returns-shipping-prices-and-delivery
shrnuto_dne: 2026-12-09
kategorie: [catalog-api, nova-funkce]
api_oblast: catalog-api
nalehavost: nizka
customer_facing: true
ucinnost_od: 2026-12-04
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o rozšíření Catalog API endpointů search_catalog / lookup_catalog / get_product o fulfillment field. Integrátor Catalog API nepoužívá, čte produkty a objednávky přes Admin API. Žádný dopad."
dotcene_klienty: []
souvisejici: []
tldr: "Endpointy search_catalog, lookup_catalog a get_product nově vrací pro každou physical variantu field fulfillment se dvěma shipping options (nejlevnější a nejrychlejší) v minor units. Termíny doručení se zobrazí jen s postal code a při zapnutých predicted delivery dates. Ceny jsou estimates, chybějící field znamená neznámou cenu — ne dopravu zdarma."
tagy: [catalog-api, shipping, delivery-dates, estimates, discovery]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Catalog API (čtecí vrstva pro discovery, marketplaces a embedded commerce) rozšiřuje endpointy `search_catalog`, `lookup_catalog` a `get_product` o nové pole `fulfillment` pro každou fyzickou produktovou variantu.

    Obsah `fulfillment`:
    - **Až dvě shipping options** — nejlevnější a nejrychlejší — s cenou v **minor units** (haléře, centy).
    - **Termíny doručení** se objeví pouze pokud:
      - request obsahuje postal code (ZIP),
      - obchod má v Shopify zapnuté **predicted delivery dates**.

    **Důležité caveat:** ceny jsou **estimates**, ne finální hodnoty pro checkout. Chybějící `fulfillment` field znamená **neznámou cenu dopravy**, ne „zdarma". Pro finální cenu vždy použít checkout.

    Pro koho to je užitečné: marketplaces / aggregators / Shopify Collective katalog, kde chcete u produktu rovnou ukázat „od X Kč doručení" nebo „doručení do úterý". Bez tohoto fieldu bylo potřeba volat shipping rates endpoint odděleně.
  zdroje:
    - title: "Shopify: Catalog API returns shipping prices and delivery dates"
      url: "https://shopify.dev/changelog/posts/catalog-api-returns-shipping-prices-and-delivery"
  generated_at: 2026-12-09T10:15:00Z
  model: claude-opus-4-7
---

## Co se mění

Endpointy **Catalog API** `search_catalog`, `lookup_catalog` a `get_product` nově vrací pro každou fyzickou variantu produktu field `fulfillment`.

## Co obsahuje fulfillment

- Až **2 shipping options** — nejlevnější a nejrychlejší
- Ceny v **minor units** (haléře / centy)
- **Termíny doručení** — jen pokud:
  - request obsahuje `postal_code`
  - obchod má zapnuté **predicted delivery dates** v nastavení

## Caveats

- Ceny jsou **estimates**, nejsou závazné pro checkout
- Chybějící `fulfillment` field = **neznámá cena**, NE „zdarma"
- Pro finální cenu vždy použít **checkout**

## Dopad pro nás

**Pro majitele obchodů:**
- Užitečné pro marketplace / discovery integrace (Shopify Collective, external aggregators, embedded commerce widgety).
- U produktových kartiček v externích kanálech lze ukázat „od 89 Kč doručení" nebo „u vás ve čtvrtek" bez samostatného volání shipping rates.

**Pro vývojáře:**
- Při konzumaci Catalog API v external storefrontu nebo marketplace feedu doplnit čtení `fulfillment` fieldu.
- Postal code předávat z uživatele (profil, nedávná adresa).

## Použití v Integrátoru

Ne. Integrátor čte produkty a objednávky přes Admin API, ne Catalog API.
