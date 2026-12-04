---
date: 2026-12-02
title: "Storefront API: cart delivery groups umí pickup, i vícero groups najednou"
title_en: "Storefront API cart delivery groups now include pickup"
slug: storefront-cart-delivery-groups-include-pickup
zdroj: https://shopify.dev/changelog/cart-delivery-groups-can-include-a-pickup-group
shrnuto_dne: 2026-12-04
kategorie: [api, breaking-change]
api_oblast: storefront-api
nalehavost: stredni
customer_facing: true
ucinnost_od: 2026-12-07
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o rozšíření Storefront API pro custom storefronts a Hydrogen. Integrátor jako backend-to-backend most Storefront API nepoužívá."
dotcene_klienty: []
souvisejici:
  - 2026-12-01-dhl-chronopost-pickup-points-de-fr
tldr: "Od 7. 12. 2026 vrací cart.deliveryGroups ve Storefront API i pickup groups a víc než jednu group na košík — reflektuje split cart pro ship+pickup v jedné objednávce. Platí napříč všemi verzemi Storefront API. Rollout postupný do poloviny prosince. Headless storefronts a aplikace čtoucí deliveryGroups musí projít testem."
tagy: [storefront-api, cart, delivery-groups, pickup, hydrogen, split-cart]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Od 7. 12. 2026 (postupný rollout do poloviny prosince) začne `cart.deliveryGroups` ve Storefront API vracet i pickup groups a vícero groups najednou na jeden košík. Dosud vracel jen shipping groups — split cart (část ship, část pickup) se projevil až v checkoutu a při návratu do košíku zákazník nevěděl, co má v posledním stavu vybráno.

    Změna je konzistentní napříč všemi verzemi Storefront API, ne pouze 2027-01.

    Aplikace a storefronts, které čtou `cart.deliveryGroups`, používají mutaci `cartSelectedDeliveryOptionsUpdate`, discount Functions s delivery options targetem, nebo Cart/Checkout Validation Functions čtoucí deliveryGroups, musí projít test s košíkem, který obsahuje shipping i pickup položky. Headless storefronts čtoucí jen `cart.lines` bez deliveryGroups to nezasáhne.

    Riziko bez update: zákazník vrácený z checkoutu vidí pickup lokace rendrované jako shipping options, selhané address mutations, nebo ztracené delivery výběry.
  zdroje:
    - title: "Shopify: Cart delivery groups can include a pickup group"
      url: "https://shopify.dev/changelog/cart-delivery-groups-can-include-a-pickup-group"
    - title: "Support shipping and pickup delivery groups in a cart"
      url: "https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/cart/support-shipping-and-pickup-delivery-groups"
  generated_at: 2026-12-04T10:30:00Z
  model: claude-opus-4-7
---

## Co se mění

Od **7. 12. 2026** (postupný rollout do poloviny prosince) `cart.deliveryGroups` ve Storefront API vrací:

- **Více než jednu delivery group** na jeden košík
- **Pickup group** — vedle shipping group

Platí **napříč všemi verzemi Storefront API**, ne jen 2027-01.

Ovlivňuje aplikace, které:
- Čtou `cart.deliveryGroups` ze Storefront API
- Volají `cartSelectedDeliveryOptionsUpdate`
- Používají discount Function s delivery options targetem
- Používají Cart/Checkout Validation Function čtoucí `deliveryGroups`

Storefronts čtoucí jen `cart.lines` **nejsou dotčené**.

## Dopad pro nás

**Pro vývojáře (headless / custom storefront):**
- Testovat košík, který obsahuje **shipping i pickup položky** současně, na obchodě, který obě metody nabízí.
- Projít kód, který předpokládal single shipping group — upravit na iteraci přes array s rozlišením `type`.
- Riziko bez update: pickup lokace rendrované jako shipping options, selhané address mutations, ztracené výběry.

**Pro PM / PO:**
- Pokud obchod jede na default Liquid themu a checkoutu, změna není potřeba — Shopify ji handleuje nativně.
- Pro obchody s Hydrogen storefrontem nebo custom checkoutem naplánovat test před mid-December rolloutem.

## Použití v Integrátoru

Ne. Integrátor je backend-to-backend most, Storefront API nepoužívá.
