---
date: 2026-12-15
title: "Shopify ID už od 18. 1. nebudou v chronologickém pořadí — breaking pro sync integrace"
title_en: "Shopify IDs are opaque strings and will no longer imply order"
slug: shopify-ids-no-longer-imply-order
zdroj: https://shopify.dev/changelog/posts/shopify-ids-are-opaque-strings-and-will-no-longer-imply-order
shrnuto_dne: 2026-12-16
kategorie: [api, breaking-change, action-required, sync, integrations]
api_oblast: admin-api
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2027-01-18
pouzivame_v_integratoru: ano
dukaz_integratoru: "Integrátor synchronizuje objednávky/zákazníky/produkty mezi Shopify a backend systémy. Pokud někde sync spoléhá na vyšší ID = novější záznam (od_id / since_id, max(id) jako checkpoint), od 18. 1. 2027 to přestane fungovat. Je potřeba projít sync workery a přepnout checkpoint na created_at nebo updated_at."
dotcene_klienty: []
souvisejici: []
tldr: "Od 18. 1. 2027 Shopify změní generování ID — vyšší ID už neznamená novější záznam. V API verzi 2027-04 REST Admin a JSON webhooky budou vracet ID jako string (ne integer). GraphQL connections budou defaultně řazené CREATED_AT. Sync pomocí since_id je deprecated — používejte filtr created_at / updated_at. Všechna stávající ID zůstávají platná. Dopad: cokoliv co dnes používá 'max(id) jako checkpoint' pro inkrementální sync nebo ID comparison jako řazení, rozbije se."
tagy: [api, breaking, action-required, ids, sync, admin-api, webhooks, since-id]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify ID (order id, product id, customer id atd.) historicky byla rostoucí celá čísla — vyšší ID vždy znamenalo novější záznam. Mnoho integrací a sync pipelines to vyžívalo:

    - "Inkrementální sync: ulož si max(id), příští fetch jen `since_id=<max>`."
    - "Seřaď zprávy podle ID a dostaneš je chronologicky."

    Od **18. 1. 2027** Shopify změní způsob generování ID. **Vyšší ID už nebude znamenat novější záznam.** Existující ID zůstávají stejná a platná, ale nová ID nebudou mít chronologickou ordinalitu.

    **Dvě fáze změny:**

    1. **18. 1. 2027** — nová ID se začnou generovat jiným způsobem. Pořadí už negarantováno. REST + webhook zatím pořád vrací integer, ale nespoléhejte na něj pro řazení.
    2. **API 2027-04** — REST Admin API a JSON webhooky začnou vracet ID jako **string**. GraphQL connections (např. `orders`, `products`) budou defaultně řazené podle `CREATED_AT` (ne podle ID). REST parametr `since_id` je deprecated — nahradit `created_at_min` / `updated_at_min`.

    **Co se nemění:**
    - Existující ID zůstávají platná, netreba je migrovat.
    - GraphQL IDs (gid://) už jsou string a chronologické pořadí nikdy negarantovaly.
  zdroje:
    - title: "Shopify: Shopify IDs are opaque strings and will no longer imply order"
      url: "https://shopify.dev/changelog/posts/shopify-ids-are-opaque-strings-and-will-no-longer-imply-order"
  generated_at: 2026-12-16T10:00:00Z
  model: claude-opus-4-7
---

## Co se mění

**Shopify ID přestanou být chronologické.** Vyšší ID už neznamená novější záznam. V API 2027-04 navíc REST a webhooky vrátí ID jako string místo integer.

## Časová osa

| Datum | Co se stane |
|---|---|
| **18. 1. 2027** | Nová ID se generují jiným způsobem — vyšší ID ≠ novější. Pořadí už negarantováno. |
| **API 2027-04** | REST Admin + JSON webhooky vrací ID jako **string**. GraphQL connections řazené CREATED_AT (default). `since_id` deprecated. |

## Co se rozbije

- **Inkrementální sync založený na `since_id` / max(id):** stávající záznamy přijdou pořád v pořádku, ale nové záznamy se mohou objevit v libovolném pořadí ID. Checkpoint `max(id)` tedy **vynechá některé nové záznamy**.
- **Řazení záznamů podle ID:** nebudou chronologické.
- **Očekávání integer typu v REST/webhook JSON (2027-04+):** parsování, DB sloupce, deserializace — `id: 1234567890` → `id: "1234567890"`.

## Co funguje dál

- Všechna existující ID zůstávají platná. Netreba je migrovat ani přegenerovat.
- Lookup podle ID funguje bez problému.
- Starší API verze zatím vrací integer. Pouze 2027-04+ string.
- GraphQL `gid://` byla vždy string a vždy opaque — netreba nic měnit.

## Oprava

1. **Projít sync workery** — všude, kde se používá `since_id` nebo `max(id)` jako checkpoint:
   - REST: nahradit `since_id=X` za `created_at_min=TIMESTAMP` nebo `updated_at_min=TIMESTAMP`.
   - GraphQL: řadit explicitně podle `CREATED_AT` nebo `UPDATED_AT` a používat cursor pagination.
2. **DB schéma + deserializace** — pokud ID ukládáte jako `INT`/`BIGINT`, migrace na `VARCHAR`/`TEXT` před upgradem na 2027-04. Pro stávající ID bude string obsahovat jen číslice — ale nová ID můžou mít jiný formát.
3. **Nespoléhat na ID pro řazení.** Řadit podle `created_at` / `updated_at`.

## Dopad pro agentury / vývojáře

Pokud máte vlastní integraci, ETL pipeline, data warehouse nebo third-party sync — **projděte, kde používáte ID pro řazení nebo jako sync checkpoint**. Nejrizikovější jsou cron joby typu "vezmi všechny objednávky s id > last_id", protože nové objednávky s nižšími ID se objeví a worker je přeskočí.

## Dopad pro obchodníky

Žádný přímý dopad. Jde o backend změnu, UI admin to nepocítí. Ale pokud máte integrace vlastního IT nebo third-party apps co to dělají nevhodně, může to způsobit "ztracené" objednávky v synced systémech.

## Použití v Integrátoru

Ano — Integrátor synchronizuje objednávky / zákazníky / produkty mezi Shopify a backend systémy. Projít worker kód, kde se používá `since_id` pattern nebo `max(id)` checkpoint. Přepnout na `updated_at` / `created_at` checkpoint. Taky zkontrolovat DB schéma, jestli ID sloupce zvládnou string (pokud plánujeme upgrade na 2027-04).
