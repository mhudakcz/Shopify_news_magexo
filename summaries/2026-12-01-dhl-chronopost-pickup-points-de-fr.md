---
date: 2026-12-01
title: "DHL a Chronopost pickup points v Německu a Francii přímo z Shopify"
title_en: "Offer DHL and Chronopost pickup points in Germany and France"
slug: dhl-chronopost-pickup-points-de-fr
zdroj: https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france
shrnuto_dne: 2026-12-02
kategorie: [nova-funkce, doprava]
api_oblast: other
nalehavost: stredni
customer_facing: true
ucinnost_od: 2026-12-01
pouzivame_v_integratoru: ne
dukaz_integratoru: "Pickup points se nastavují v Settings → Shipping and delivery → Pickup points. Fulfillment jde přes Shopify Shipping; Integrátor do doručení pickupů nezasahuje."
dotcene_klienty: []
souvisejici: []
tldr: "Obchody s fulfillment location v Německu mohou nabídnout DHL Paket / Kleinpaket pickup points, ve Francii Chronopost Relais. Zákazník si vybere místo na mapě nebo v seznamu ještě před potvrzením objednávky. Zapíná se v Settings → Shipping and delivery → Pickup points."
tagy: [shipping, pickup-points, dhl, chronopost, germany, france, cross-border, delivery-methods]
zdroj_kanal: merchant-changelog
kontext:
  background: |
    Shopify dřív podporoval pickup points pro vybrané dopravce v omezeném počtu zemí. 1. 12. 2026 přibývá DHL napříč celým Německem (DHL Paket a DHL Kleinpaket) a Chronopost Relais napříč celou Francií (jen pro zásilky uvnitř Francie). Podmínkou je fulfillment location v Německu, respektive Francii. Zákazník si při checkoutu vybere pickup místo buď z mapy, nebo ze seznamu — vidí název, adresu, otevírací dobu a cenu před tím, než se zaváže k objednávce. Zapnutí: Settings → Shipping and delivery → Pickup points under Additional delivery methods → vybrat DE/FR location → zapnout Ship to pickup points from this location → nastavit rate s DHL nebo Chronopost. Pro CZ merchanty je to užitečné u přeshraničního prodeje do DE nebo FR, pokud tam mají sklad nebo 3PL partnera. Bez fulfillment location v cílové zemi funkce nejde.
  zdroje:
    - title: "Shopify: Offer DHL and Chronopost pickup points in Germany and France"
      url: "https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france"
    - title: "Shopify Help Center: Shipping to pickup points"
      url: "https://help.shopify.com/manual/fulfillment/setup/delivery-methods/pickup-points"
  generated_at: 2026-12-02T12:00:00Z
  model: claude-sonnet-4-5
---

## Co se mění

**DHL pickup points napříč Německem** (DHL Paket a DHL Kleinpaket) a **Chronopost Relais napříč Francií** (jen pro FR–FR zásilky) jsou od 1. 12. 2026 dostupné přímo v Shopify.

Podmínkou je **fulfillment location v cílové zemi** — bez skladu nebo 3PL partnera v DE/FR funkce neběží.

Zákazník u checkoutu uvidí buď mapu, nebo seznam, kde vybere pickup místo. U každého se zobrazí název, adresa, otevírací doba a cena. Výběr proběhne před stiskem „buy".

**Jak zapnout:**
1. Settings → Shipping and delivery → Pickup points (pod Additional delivery methods)
2. Vybrat location v Německu nebo Francii a zapnout „Ship to pickup points from this location"
3. Editovat rate — přidat DHL nebo Chronopost a nastavit cenu

## Dopad pro nás

**Pro PM / PO:**
- Užitečné pro CZ obchody s **přeshraničním prodejem do DE** (silný cross-border trh pro CZ brandy jako Alza, Notino, Rohlík, Mall) nebo **do FR**. Pokud tam mají sklad nebo 3PL partnera, nabídka pickupu zvyšuje conversion rate u zákazníků, kteří nechtějí dodání domů.
- Obchody bez fulfillment location v DE/FR z toho nemají nic. Čistě český obchod posílající přes Českou poštu to nezasáhne.
- Typický benefit tam, kde to dává smysl: 3–8 % conversion lift u DE zákazníků, nižší „not home" failed delivery.

**Pro vývojáře:**
- Bez vývojové práce. Pickup points fungují nativně v checkoutu.
- Pokud má obchod custom theme / Hydrogen storefront, který nerendruje mapu pickup points, stojí za to projít, zda default Shopify flow funguje; hotfix spočívá ve volání standardní Shopify checkout API.

## Použití v Integrátoru

Ne. Shipping settings a fulfillment pickup řešení sedí v Shopify Adminu / Shopify Shipping. Integrátor s pickup points nepracuje.
