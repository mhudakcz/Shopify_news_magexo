---
date: 2026-12-15
title: "Order edit umí měnit doručovací adresu a přepočítat daně — nová mutation v API 2027-01"
title_en: "Change an order's shipping address during an order edit and get recalculated taxes"
slug: order-edit-update-shipping-address
zdroj: https://shopify.dev/changelog/posts/change-an-order-s-shipping-address-during-an-order-edit-and-get-recalculated-taxes
shrnuto_dne: 2026-12-16
kategorie: [api, new, order-edit, taxes]
api_oblast: admin-api
nalehavost: nizka
customer_facing: true
ucinnost_od: 2027-01
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor neupravuje objednávky retroaktivně skrz order edit. Jde o nový nástroj pro CS týmy obchodníka nebo pro apps, co dělají post-purchase změny. Pokud bychom chtěli změnu doručovací adresy s přepočtem daní propisovat do externího systému, přidáme hook — ale dnes to není use-case."
dotcene_klienty: []
souvisejici: []
tldr: "Od API 2027-01 nová mutation `orderEditUpdateShippingAddress` umožní uvnitř session order editu (mezi `orderEditBegin` a `orderEditCommit`) změnit doručovací adresu a vrátit `CalculatedOrder` s přepočtenou daní pro novou adresu. CS tým tak uvidí dopad změny před uložením. Vyžaduje scope `write_order_edits`. Funguje jen pro nesplněné (unfulfilled) objednávky a nelze kombinovat s jinými staged změnami ve stejné session."
tagy: [api, new, order-edit, shipping-address, taxes, admin-api]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Order edit doposud neuměl změnit shipping address uvnitř session. Změna adresy šla jen samostatně skrz `orderUpdate` mutation, ale bez přepočtu daní pro novou lokaci a bez možnosti merchantovi ukázat dopad na balanc objednávky před potvrzením.

    Nová mutation `orderEditUpdateShippingAddress` to řeší:

    - Spustí se mezi `orderEditBegin` a `orderEditCommit`.
    - Vrátí `CalculatedOrder` s přepočtenou daní, totalem a balancem.
    - CS tým / obchodník uvidí nový tax rate a rozdíl v částce dřív než klikne na commit.

    **Omezení:**
    - Jen **unfulfilled** objednávky.
    - Nemůže se kombinovat s ostatními staged změnami (nelze v jedné session měnit adresu + přidávat položky).
    - Vyžaduje scope `write_order_edits`.
  zdroje:
    - title: "Shopify: Change an order's shipping address during an order edit and get recalculated taxes"
      url: "https://shopify.dev/changelog/posts/change-an-order-s-shipping-address-during-an-order-edit-and-get-recalculated-taxes"
  generated_at: 2026-12-16T10:05:00Z
  model: claude-opus-4-7
---

## Co je nového

Nová GraphQL Admin API mutation `orderEditUpdateShippingAddress` (od API 2027-01) mění shipping address objednávky **uvnitř session order editu** a vrací přepočet daní pro novou adresu.

## Workflow

1. `orderEditBegin(id: <orderId>)` → vrátí `CalculatedOrder`.
2. `orderEditUpdateShippingAddress(calculatedOrderId, address)` → vrátí nový `CalculatedOrder` s přepočtenou daní.
3. CS tým vidí: nová shipping address, nová tax, nový total, delta na balancu.
4. `orderEditCommit` → uloží změnu.

## Kde to pomůže

- CS tým dostane volání: "Vy mi posíláte do Brna, můžete to přesměrovat do Prahy?" — teď lze adresu změnit a rovnou vidět, jestli se změní DPH (např. u přeshraniční zásilky) **ještě před potvrzením**.
- U adres s odlišným tax rate (EU multi-rate, US state tax) se vyhne překvapení.

## Omezení

- Jen **unfulfilled** objednávky. Pokud je zásilka už u dopravce, mutation selže.
- Nelze kombinovat s jinými staged změnami v jedné session (např. "přidám položku a zároveň změním adresu" — rozdělit do dvou samostatných sessions).
- Vyžaduje scope `write_order_edits`.

## Dopad pro obchodníky

Pozitivní, jakmile to Shopify vypne do Admin UI (zatím jen API). Agentury a vývojáři vlastních admin extensionů ale mohou funkci přidat už teď na 2027-01.

## Použití v Integrátoru

Ne, Integrátor neupravuje objednávky skrze order edit. Pokud by vznikl business case propisovat změnu doručovací adresy + přepočet DPH do externího systému, přidáme webhook subscription na `orders/edited`. Dnes to není potřeba.
