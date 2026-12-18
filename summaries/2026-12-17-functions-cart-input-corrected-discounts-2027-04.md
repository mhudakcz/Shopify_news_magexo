---
date: 2026-12-17
title: "Shopify Functions dostanou v API 2027-04 opravené hodnoty slev v cart inputu — breaking"
title_en: "Shopify Functions cart input corrects discount allocations and fixed-amount values in API 2027-04"
slug: functions-cart-input-corrected-discounts-2027-04
zdroj: https://shopify.dev/changelog/posts/functions-cart-input-corrected-discounts-2027-04
shrnuto_dne: 2026-12-18
kategorie: [api, breaking-change, action-required, functions, discounts]
api_oblast: functions
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2027-04
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor nepoužívá Shopify Functions. Breaking change se týká app repos, kde jsou napsané Functions extensions (Discount Functions, Delivery Customization Functions)."
dotcene_klienty: []
souvisejici: []
tldr: "Od API 2027-04 vrací cart input ve Shopify Functions správné hodnoty pro bundle lines, split lines a fixed-amount slevy. Dosud byly fixed-amount `DiscountApplication.value` v každé měně vydělené 100× (bug). Funkce, které čtou `CartLine.discountAllocations` nebo `DiscountApplication.value` a mají workaround (např. násobí ×100), po upgradu na 2027-04 dají špatné výsledky. Nedotýká se Cart Transform a Fulfillment Constraints functions."
tagy: [api, breaking, action-required, functions, discounts, cart-input, 2027-04]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify Functions (Discount Functions, Delivery Customization Functions) dostávají jako input strukturu `Cart` s položkami, slevami a jejich allocacemi. V dosavadních API verzích vrací tento input několik špatných hodnot:

    - `CartLine.discountAllocations` pro **bundle lines** a **split lines** dávaly nesprávně rozdělené částky.
    - `DiscountApplication.value` pro **fixed-amount slevy** se vracel vydělený 100 — v každé měně, bez ohledu na smallest unit. To znamenalo, že vývojáři museli hodnotu ×100 vracet zpátky.

    **V API 2027-04** se tato chyba opraví. Cart input bude vracet správné (nedělené) hodnoty.

    **Důsledek:** jakýkoliv workaround typu `value * 100` nebo přepočet fixed-amount sleva zpátky dá v 2027-04 **100× vyšší částku**.

    Změna se **týká pouze** Functions, které čtou:
    - `CartLine.discountAllocations`
    - `DiscountApplication.value` (fixed-amount typ)

    **Nedotýká se:**
    - Cart Transform functions
    - Fulfillment Constraints functions
    - jakýchkoliv Functions, které tyto fieldy nečtou
  zdroje:
    - title: "Shopify: Functions cart input corrects discount allocations and fixed-amount values in API version 2027-04"
      url: "https://shopify.dev/changelog/posts/functions-cart-input-corrected-discounts-2027-04"
  generated_at: 2026-12-18T10:00:00Z
  model: claude-opus-4-7
---

## Co se mění

V API verzi **2027-04** cart input ve Shopify Functions vrací správné hodnoty:

- `CartLine.discountAllocations` pro bundle lines a split lines — správné rozdělení.
- `DiscountApplication.value` pro fixed-amount slevy — nedělená částka ve smallest currency unit.

## Časová osa

| Datum | Co se stane |
|---|---|
| Nyní | 2027-04 je v RC (release candidate). Testujte na dev storu. |
| **API 2027-04** (duben 2027) | Změna se stává platnou na stable verzi. |

## Co se rozbije

Funkce, které:

1. **Čtou `DiscountApplication.value` pro fixed-amount slevy** a mají workaround typu `value * 100`. Po upgradu na 2027-04 dostanou **100× vyšší částku** (fixed sleva $5 místo správně $0.05 vrátí $500).
2. **Čtou `CartLine.discountAllocations` u bundle nebo split lines** — pokud předpokládají dosavadní (chybnou) distribuci.

## Co funguje dál

- Cart Transform functions — nedotýká se.
- Fulfillment Constraints functions — nedotýká se.
- Functions, které nečtou `discountAllocations` / `DiscountApplication.value` — nedotýká se.
- Starší API verze (do 2027-01 včetně) — stále vracejí stará (chybná) data.

## Oprava

1. **Projít funkce, které čtou cart input s discounty.** Hledat `discountAllocations`, `DiscountApplication` v extension kódu.
2. **Pokud máte workaround** (násobíte hodnotu, dělíte, nebo "fixujete" bundle/split lines) — **odstraňte ho ve stejném commitu**, kde nastavujete `api_version = "2027-04"` v `shopify.extension.toml`.
3. **Otestujte na dev storu** scénáře:
   - Bundle produkt se slevou.
   - Objednávka se split line (např. kombinace subscription + one-time).
   - Fixed-amount discount (např. $5 off).

## Dopad pro agentury / vývojáře

Pokud máte Discount Functions nebo Delivery Customization Functions na API verzi < 2027-04 a plánujete upgrade: **projděte každou funkci, která čte slevové hodnoty**. Workaround kód odstraňte v jednom kroku s API bumpem. Jinak po deploymentu dostanete špatné (přefouknuté) hodnoty slev.

## Dopad pro obchodníky

Žádný přímý dopad na stránku checkout UI. Dopad zjistíte, pokud máte nainstalovaný custom app s Functions — a ten app po upgradu vrací špatné slevové hodnoty. V praxi se to může projevit jako špatně spočítaný order total.

## Použití v Integrátoru

Nepoužívá. Integrátor nepracuje s Shopify Functions. Změna se týká app repos (apps, které mají function extensions).
