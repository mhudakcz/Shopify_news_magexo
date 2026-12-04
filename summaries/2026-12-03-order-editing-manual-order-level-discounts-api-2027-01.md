---
date: 2026-12-03
title: "Order editing: ruční slevy na úrovni celé objednávky v Admin API 2027-01"
title_en: "Edit manual order-level discounts during an order edit"
slug: order-editing-manual-order-level-discounts-api-2027-01
zdroj: https://shopify.dev/changelog/edit-manual-order-level-discounts-during-an-order-edit
shrnuto_dne: 2026-12-04
kategorie: [api, nova-funkce]
api_oblast: admin-api
nalehavost: nizka
customer_facing: false
ucinnost_od: 2027-01-01
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o rozšíření Admin GraphQL API pro order editing. Integrátor nepoužívá orderEdit mutace — synchronizace objednávek čte final state z webhoků/REST a slevy zrcadlí jako součást total. Žádný code-change."
dotcene_klienty: []
souvisejici: []
tldr: "V Admin API verzi 2027-01 přibývají mutace pro ruční slevy na úrovni celé objednávky při order edit: orderEditAddManualOrderDiscount, orderEditUpdateDiscount a orderEditRemoveDiscount. Fixní částka nebo procento se rozpočítají přes všechny line items. Změny discount kódů, automatických slev a shipping slev při editaci stále nejsou možné."
tagy: [admin-api, order-editing, discounts, graphql, 2027-01]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Dosud bylo při order edit možné měnit pouze slevy na úrovni jednotlivých line items. Od API verze 2027-01 přibývají tři nové mutace: `orderEditAddManualOrderDiscount` pro přidání fixní částky nebo procentuální slevy na celou objednávku (Shopify slevu rozpočítá napříč všemi položkami), `orderEditUpdateDiscount` a `orderEditRemoveDiscount` pro úpravu a odstranění ručních slev na objednávkové i line-item úrovni. Discount kódy, automatické slevy a shipping slevy se při editaci měnit stále nedají.

    Nové pole `CalculatedOrder.discountApplications` vrací přehled všech slev včetně staged edits. Na typu `CalculatedDiscountApplication` lze přes `appliedTo` rozlišit, zda je sleva na úrovni `ORDER` nebo `LINE`, a přes `discountClass` typ slevy (`ORDER`, `PRODUCT`, `SHIPPING`) — pro ruční slevy je discountClass `null`. V unii `OrderStagedChange` přibývá member `OrderStagedChangeAddManualDiscount`, který aplikace přepínající přes `__typename` musí umět zpracovat.

    Scope: aplikace potřebuje `write_order_edits`, staff uživatel pak oprávnění aplikovat slevy na objednávky. Staged change se aplikuje teprve voláním `orderEditCommit`.
  zdroje:
    - title: "Shopify: Edit manual order-level discounts during an order edit"
      url: "https://shopify.dev/changelog/edit-manual-order-level-discounts-during-an-order-edit"
    - title: "Edit existing orders with the GraphQL Admin API"
      url: "https://shopify.dev/docs/apps/build/orders-fulfillment/order-management-apps/edit-orders"
  generated_at: 2026-12-04T10:30:00Z
  model: claude-opus-4-7
---

## Co se mění

V **Admin API verzi 2027-01** přibývají tři mutace pro ruční slevy na úrovni objednávky:

- `orderEditAddManualOrderDiscount` — přidá fixní částku nebo procentuální slevu na celou objednávku, Shopify alokuje mezi line items
- `orderEditUpdateDiscount` — update ruční slevy (objednávkové i line-item)
- `orderEditRemoveDiscount` — odstranění

Nové pole `CalculatedOrder.discountApplications` vrací staged slevy. Pole `appliedTo` (`ORDER` | `LINE`) a `discountClass` (`ORDER` | `PRODUCT` | `SHIPPING`, nebo `null` pro ruční).

V unii `OrderStagedChange` přibývá member `OrderStagedChangeAddManualDiscount`.

Co se při order editu stále **nedá**: měnit discount kódy, automatické slevy a shipping slevy.

## Dopad pro nás

**Pro PM / PO:**
- Užitečné pro obchody, které často potřebují poskytovat ad-hoc slevy přes support/sales kanál (B2B, VIP vratky, kompenzace).
- Bez změny API verze (staré apps na starších verzích) neuvidí.

**Pro vývojáře:**
- Pokud máme vlastní tooling nad order edit (interní dashboard, Flow custom action, internal operations tool), rozhodnout, jestli stojí za to upgrade na 2027-01.
- Při switchi na `__typename` doplnit case pro `OrderStagedChangeAddManualDiscount`.
- Scope `write_order_edits` + staff permission „apply discounts" nutné pro end-to-end flow.

## Použití v Integrátoru

Ne. Synchronizace objednávek s externími systémy čte final state — slevy jsou součást total, nic k řešení.
