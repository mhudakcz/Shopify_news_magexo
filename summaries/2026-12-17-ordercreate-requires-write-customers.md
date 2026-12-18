---
date: 2026-12-17
title: "orderCreate a REST POST /orders vyžadují write_customers pro update stávajícího zákazníka — breaking"
title_en: "orderCreate and REST POST /orders require write_customers to update an existing customer"
slug: ordercreate-requires-write-customers
zdroj: https://shopify.dev/changelog/posts/ordercreate-requires-write_customers-to-update-an-existing-customer-with-customer-toupsert
shrnuto_dne: 2026-12-18
kategorie: [api, breaking-change, orders, customers, scopes]
api_oblast: admin-api
nalehavost: stredni
customer_facing: false
ucinnost_od: 2027-01
pouzivame_v_integratoru: ano
dukaz_integratoru: "Integrátor vytváří objednávky a pracuje se zákazníky přes Admin API. Pokud některá sync pipeline volá orderCreate / POST /orders a očekává, že vytvoří NEBO updatne stávajícího zákazníka, potřebuje mít write_customers scope. Bez něj update selže."
dotcene_klienty: []
souvisejici: []
tldr: "Mutace `orderCreate` v GraphQL Admin API a REST POST `/orders` nově vyžadují scope `write_customers`, pokud mají vytvořit objednávku pro **existujícího** zákazníka a přitom zároveň aktualizovat jeho data (např. novou adresu, telefon). Bez tohoto scopu update zákazníka selže. Vytvoření objednávky pro nového zákazníka funguje dál se `write_orders`."
tagy: [api, breaking, orders, customers, scopes, admin-api, ordercreate]
zdroj_kanal: dev-changelog
kontext:
  background: |
    GraphQL mutace `orderCreate` (a její REST ekvivalent `POST /admin/api/<version>/orders.json`) umožňují předat zákaznická data buď pro **nového** zákazníka, nebo pro **existujícího** (který se dohledá podle emailu / ID). Pokud jsou předána data pro existujícího a liší se od dosavadních, mutace je **upsertuje** — update data zákazníka.

    **Dosud:** samotný `write_orders` stačil.

    **Nově:** pokud orderCreate zahrnuje update existujícího customera (customerToUpsert pattern), vyžaduje se **`write_customers` scope**.

    **Co se nemění:**
    - Vytvoření objednávky pro **nového** zákazníka — stačí `write_orders`.
    - Vytvoření objednávky pro existujícího zákazníka **bez změny jeho dat** — stačí `write_orders`.

    **Rozbije se:**
    - Scénář: order sync importuje objednávku, zákazník existuje, ale má novou adresu / nový telefon. Pokud app má jen `write_orders`, mutace vyhodí scope error nebo selže.
  zdroje:
    - title: "Shopify: orderCreate and REST POST /orders require write_customers to update an existing customer"
      url: "https://shopify.dev/changelog/posts/ordercreate-requires-write_customers-to-update-an-existing-customer-with-customer-toupsert"
  generated_at: 2026-12-18T10:00:00Z
  model: claude-opus-4-7
---

## Co se mění

`orderCreate` a `POST /orders` budou **vyžadovat `write_customers` scope**, pokud mají při vytvoření objednávky zároveň aktualizovat data existujícího zákazníka (upsert pattern). Bez něj update selže.

## Scope matrix

| Scénář | Dosud | Nově |
|---|---|---|
| Vytvořit objednávku pro **nového** zákazníka | `write_orders` | `write_orders` |
| Vytvořit objednávku pro **existujícího** zákazníka **beze změny dat** | `write_orders` | `write_orders` |
| Vytvořit objednávku pro **existujícího** zákazníka a **update jeho dat** | `write_orders` | **`write_orders` + `write_customers`** |

## Co se rozbije

- **Order sync workflows**, které importují objednávky do Shopify a očekávají, že při existujícím zákazníkovi provedou upsert (např. aktualizace shipping adresy, telefonu, firmy).
- **Admin automation apps** bez `write_customers`, které vytvářejí nebo opravují objednávky.

## Co funguje dál

- Starší API verze — zatím bez změny. Breaking platí od verze uvedené v release notes (očekávaně 2027-01 nebo 2027-04).
- Objednávky pro nové zákazníky — stačí `write_orders`.
- Oddělené customer update přes `customerUpdate` mutaci — nemění se.

## Oprava

1. **Projít apps / sync pipelines**, které volají `orderCreate` nebo `POST /orders`.
2. **Zkontrolovat scope config** (`access_scopes` v `shopify.app.toml` nebo v CLI output `app info`).
3. **Pokud orderCreate kdy aktualizuje existujícího zákazníka** → přidat `write_customers`.
4. **Reinstall app** na storech (scope change vyžaduje re-authorizaci).
5. Pokud by scope `write_customers` nebylo žádoucí → změnit flow:
   - Dohledat zákazníka přes `customers.json` lookup, update zvlášť přes `customerUpdate` (ten zůstává `write_customers`), pak orderCreate bez změny customer dat.

## Dopad pro agentury / vývojáře

Dotýká se každé app, která **sync nebo import orderů** s customer upsertem. Zkontrolovat scope config a reinstally. Pokud app používá jen `orderCreate` pro nové zákazníky nebo pro orders bez customer data, nic měnit netřeba.

## Dopad pro obchodníky

Žádný přímý dopad. Jde o backend scope change.

## Použití v Integrátoru

Potenciálně ano. Integrátor synchronizuje objednávky mezi Shopify a backend systémy. Pokud některá direction (např. ERP → Shopify order push) používá orderCreate s customer dat — a zákazník na Shopify straně už existuje — upsert spadne pod `write_customers`. Projít tuto větev kódu a přidat scope, pokud chybí.
