---
date: 2026-12-11
title: "Order balance write-off v GraphQL Admin a Customer API — pro ERP a B2B"
title_en: "Write off order balances with the GraphQL Admin API"
slug: write-offs-admin-customer-api
zdroj: https://shopify.dev/changelog/posts/write-offs-in-the-graphql-admin-and-customer-api
shrnuto_dne: 2026-12-14
kategorie: [b2b, api, finance, feature]
api_oblast: admin-api
nalehavost: nizka
customer_facing: false
ucinnost_od: 2027-01
pouzivame_v_integratoru: ano
dukaz_integratoru: "Integrátor reconciluje objednávky se Shopify (sales/payments). Nové write-offs se v API 2027-01 zobrazí jako regulérní položka. Ve starších API se stejné write-offs zobrazují jako 'Unknown Sale' s UNKNOWN line type — Integrátor je dnes nerozpozná. Při přechodu na API 2027-01 je potřeba doplnit mapování Write Off Sale entries do sales agreements."
dotcene_klienty: []
souvisejici: []
tldr: "V API 2027-01 přidává GraphQL Admin API mutations orderCreateWriteOff a orderReverseWriteOffs + čtecí pole, které umožní prominout část nebo celý zůstatek objednávky bez evidence platby. Customer Account API ukazuje totální write-off částku zákazníkovi. Merchanti mohou balance promíjet už dnes v adminu, takže objednávky, které vaše app čte, už write-offs mohou obsahovat. ERP/účetní apps, které sales reconcilují, by měly začít číst Write Off Sale entries — ve starších API verzích se zobrazují jako 'Unknown Sale'. Pro čtení stačí read_orders scope, pro zápis write_order_write_offs."
tagy: [admin-api, write-offs, b2b, erp, finance, api-2027-01, customer-api]
zdroj_kanal: dev-changelog
kontext:
  background: |
    GraphQL Admin API v verzi 2027-01 přidává dvě nové mutations a čtecí fields pro work s **write-offs objednávek** — prominutím části nebo celého zůstatku objednávky bez evidence platby.

    **Nové API objekty (2027-01):**
    - `orderCreateWriteOff` — vytvoří write-off na objednávce.
    - `orderReverseWriteOffs` — zruší existující write-off.
    - Nová pole pro čtení write-offs na orderech (celková částka, jednotlivé položky).

    **Customer Account API** zároveň vystavuje totální write-off částku, takže ji vidí i zákazník ve svém accountu.

    **Co merchanti mohli dělat dřív:** Shopify admin už dnes umožňuje balance promíjet manuálně. Takže objednávky, které vaše app čte **už dnes write-offs obsahovat mohou**. API jen přidává strojovou cestu.

    **Pro ERP/účetní apps:** Při reconciliaci je potřeba write-off entries evidovat ve `salesAgreements` objednávky. Ve **starších API verzích** (< 2027-01) se stejná write-off operace v salesAgreements zobrazuje jako `Unknown Sale` s `UNKNOWN` line type — app je dnes ignoruje nebo reportuje jako chybu. Po přechodu na 2027-01 je dostane jako explicitní **Write Off Sale** entry.

    **Access scopes:**
    - **Čtení write-offs** — stačí stávající `read_orders`.
    - **Vytvoření / reverze write-off** — potřebuje nový scope `write_order_write_offs`.

    **Žádná akce není vyžadovaná** (quote ze změny). Pokud ale máte ERP/účetní app nebo si účetní zůstatky reconcilujete, stojí za to Write Off entries začít rozlišovat.
  zdroje:
    - title: "Shopify: Write-offs in the GraphQL Admin and Customer API"
      url: "https://shopify.dev/changelog/posts/write-offs-in-the-graphql-admin-and-customer-api"
    - title: "Shopify docs: Write off order balances"
      url: "https://shopify.dev/docs/apps/build/orders-fulfillment/write-offs"
  generated_at: 2026-12-14T11:30:00Z
  model: claude-opus-4-7
---

## Co se mění

GraphQL Admin API 2027-01 přidává dvě mutations a nové read fields pro **write-offs objednávek** — prominutí části nebo celého zůstatku objednávky bez evidence platby:

- `orderCreateWriteOff` — vytvořit write-off.
- `orderReverseWriteOffs` — zrušit write-off.
- Nová pole pro čtení aktuálního stavu write-offs.

Customer Account API zároveň vystavuje totální write-off částku zákazníkovi.

## Access scopes

- **Čtení:** stačí dosavadní `read_orders`.
- **Zápis:** nový scope `write_order_write_offs`.

## Pro koho to dává smysl

- **B2B obchody** — promíjení zbytkových zůstatků po části úhrady (centové rozdíly, drobné reklamace bez vrácení peněz).
- **ERP / účetní integrace** — potřebují write-offs reconcilovat ve finance systému.
- **Customer Account UI** — zákazník vidí "z této objednávky prominut 42 Kč".

## Co dělat teď

**Žádná akce není povinná.** Doporučení Shopify:

- **Pokud máte ERP/účetní app** nebo si děláte vlastní reconciliaci: začněte v `salesAgreements` rozlišovat **Write Off Sale** entries. Ve starších API verzích se zobrazují jako `Unknown Sale` s `UNKNOWN` line type — dnes je app pravděpodobně ignoruje nebo reportuje jako chybu.
- **Pokud chcete v app write-offs vytvářet**, přidejte si scope `write_order_write_offs` a použijte nové mutations.

## Dopad pro nás

**Integrátor:** reconciluje objednávky, takže relevantní. Při přechodu na API 2027-01 přidat mapování Write Off Sale entries do sales agreements. Ve starších API verzích se zobrazují jako Unknown Sale — pokud máme nějaký warn/error log pro UNKNOWN line types, ten nám dnes na write-offs trefí.

**Obchodníci:** Nic hned. Merchanti mohli balance promíjet už dřív. Pokud s B2B zůstatky manuálně pracujete, nové mutations usnadní automatizaci přes agenturu.

## Použití v Integrátoru

Ano. Integrátor sales reconciluje. Při přechodu na 2027-01 doplnit mapování Write Off Sale entries do zpracování `salesAgreements`.
