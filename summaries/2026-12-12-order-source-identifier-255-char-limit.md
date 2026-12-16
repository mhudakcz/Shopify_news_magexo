---
date: 2026-12-12
title: "Order source identifier má od API 2027-01 limit 255 znaků — delší hodnoty ten order nevytvoří"
title_en: "Order source identifiers are limited to 255 characters"
slug: order-source-identifier-255-char-limit
zdroj: https://shopify.dev/changelog/posts/order-source-identifiers-are-limited-to-255-characters
shrnuto_dne: 2026-12-16
kategorie: [api, breaking-change, orders]
api_oblast: admin-api
nalehavost: stredni
customer_facing: false
ucinnost_od: 2027-01
pouzivame_v_integratoru: ano
dukaz_integratoru: "Integrátor vytváří Shopify objednávky z externích zdrojů (např. ERP, marketplace sync). Pokud do `source_identifier` propisujeme externí ID delší než 255 znaků, od 2027-01 to objednávka vůbec nevytvoří. Dnes to Shopify jen tiše ořízne. Zkontrolovat kód `orderCreate` a transformace, jestli externí ID někdy může překročit 255."
dotcene_klienty: []
souvisejici: []
tldr: "Od API 2027-01 má pole `sourceIdentifier` na `orderCreate` (GraphQL) a `source_identifier` na `POST /orders.json` (REST) tvrdý limit 255 znaků. Delší hodnota: GraphQL vrátí `INVALID` user error a objednávka se nevytvoří, REST vrátí 422. Dnes (starší API verze) Shopify hodnotu tiše ořízne na 255 — stored identifier pak neodpovídá tomu, co app poslala. Mitigace: zkrátit externí identifier (třeba na hash) před odesláním. Starší API verze zůstávají s truncation behavior, ale zobrazí se v API health reportu jako deprecated calls."
tagy: [api, breaking, orders, source-identifier, admin-api, 2027-01]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Pole `source_identifier` (resp. `sourceIdentifier` v GraphQL) na objednávce slouží k propojení Shopify objednávky s externím systémem (ERP, marketplace, custom POS). Historicky Shopify delší hodnoty **tiše ořízl na 255 znaků** — v API reportu nic, ale uložený identifier už neodpovídal tomu, co app poslala. To vedlo k tichým bugům v reconciliation pipeline.

    Od **12. 12. 2026** se změna oznamuje. Od **API verze 2027-01** se chování změní: Shopify delší hodnotu **odmítne vytvořit vůbec**.

    - **GraphQL** `orderCreate` s `sourceIdentifier` > 255 znaků → user error `INVALID` na `order.sourceIdentifier`. Objednávka se **nevytvoří**.
    - **REST** `POST /orders.json` s `source_identifier` > 255 → `422 Unprocessable Entity`. Objednávka se nevytvoří.
    - **Starší API verze** (< 2027-01) pokračují v truncation chování, ale volání se v Dev Dashboard → API health report označí jako **deprecated calls**.
  zdroje:
    - title: "Shopify: Order source identifiers are limited to 255 characters"
      url: "https://shopify.dev/changelog/posts/order-source-identifiers-are-limited-to-255-characters"
  generated_at: 2026-12-16T10:10:00Z
  model: claude-opus-4-7
---

## Co se mění

Pole, kde app propisuje externí ID objednávky, má od API 2027-01 **tvrdý limit 255 znaků**. Delší hodnota: objednávka se nevytvoří.

## Afektovaná pole

- **GraphQL Admin API:** `OrderCreateOrderInput.sourceIdentifier` (mutation `orderCreate`).
- **REST Admin API:** `source_identifier` v `POST /orders.json`.

## Chování dnes vs. od 2027-01

| Scénář | Dnes (< 2027-01) | Od 2027-01 |
|---|---|---|
| `source_identifier` do 255 znaků | OK, uloží se celé | OK, uloží se celé |
| `source_identifier` nad 255 znaků | Tiše ořízne na prvních 255 — stored identifier ≠ odeslaný | **Objednávka se nevytvoří**: GraphQL `INVALID` user error, REST 422 |

## Oprava

1. Projít kód který volá `orderCreate` / `POST /orders.json` a nastavuje `source_identifier`.
2. Pokud externí ID může překročit 255 znaků, **zkrátit před odesláním**:
   - Buď skutečně oříznout (málo spolehlivé).
   - Nebo uložit **hash** (např. SHA-1 → 40 znaků) a mapping ukládat ve svém systému.
3. Před upgradem na API 2027-01 zkontrolovat Dev Dashboard → **API health report** → jestli se vám zobrazují deprecated calls na tomto poli.

## Dopad pro agentury / vývojáře

Většina apps posílá krátká ID (UUID, incrementing int), takže limit neovlivní. Problematické jsou:

- **Marketplace integrace** (externí ID typu `AMAZON-ORDER-PREFIX-BUYER-SKU-TIMESTAMP-...`).
- **Legacy ERP sync** co propisuje celou cestu / cestu k dokumentu / human-readable string.

## Dopad pro obchodníky

Žádný přímý. Jen pokud máte vlastní integraci: ověřte u svého dodavatele, zda ID posílá v limitu.

## Použití v Integrátoru

Ano, potenciálně. Integrátor vytváří Shopify objednávky z externích zdrojů a `source_identifier` tam může plnit externím ID. Zkontrolovat kód `orderCreate` a transformace mezi externí reprezentací a `source_identifier`. Pokud externí ID překročí 255 znaků, přepnout na hash + mapping ve vlastní DB. Hotovo před upgradem na 2027-01.
