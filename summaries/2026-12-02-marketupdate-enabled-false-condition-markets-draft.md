---
date: 2026-12-02
title: "marketUpdate: enabled false u podmíněných marketů teď skutečně přepne na DRAFT"
title_en: "marketUpdate now honours enabled false for condition-backed markets for every API version"
slug: marketupdate-enabled-false-condition-markets-draft
zdroj: https://shopify.dev/changelog/marketupdate-now-honours-enabled-false-for-condition-backed-markets
shrnuto_dne: 2026-12-04
kategorie: [api, breaking-change]
api_oblast: admin-api
nalehavost: stredni
customer_facing: false
ucinnost_od: 2026-12-02
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor markety přes marketUpdate nespravuje. Market konfigurace se nastavuje manuálně v Admin. Pokud by Magexo klient měl vlastní integraci, která markety automatizuje, projít volání."
dotcene_klienty: []
souvisejici: []
tldr: "Admin GraphQL mutace marketUpdate dřív u marketů s podmínkami tiše ignorovala enabled false. Teď to správně přepne market na status DRAFT. Jde o breaking bug fix napříč všemi API verzemi včetně unstable. Pole enabled zůstává deprecated, preferovaná cesta je status."
tagy: [admin-api, markets, breaking-change, bug-fix, graphql]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Mutace `marketUpdate` v Admin GraphQL API dosud u marketů používajících podmínky (condition-backed markets) tiše ignorovala `enabled: false`, pokud nebyl zároveň předán `status`. Nově se takové volání chová, jako by přišel `status: DRAFT`. Jde o breaking bug fix napříč všemi API verzemi, včetně unstable.

    Volání, která dřív uspěla bez změny stavu marketu, teď buď markety skutečně přepnou do DRAFT, nebo vrátí validační chybu, pokud by tím obchod zůstal bez aktivního regionálního marketu (`MUST_HAVE_AT_LEAST_ONE_ACTIVE_REGION_MARKET`), nebo by subdivision market zůstal bez pokrývajícího country marketu (`SUBDIVISION_MARKET_REQUIRES_COUNTRY_COVERAGE`). Pokud validace selže, celý update se neuloží — tedy ani změny dalších polí ve stejném volání.

    Pole `enabled` zůstává deprecated. Preferovaná cesta je `status`. Volání používající `status` bez `enabled` se chovají beze změny.
  zdroje:
    - title: "Shopify: marketUpdate now honours enabled false for condition-backed markets"
      url: "https://shopify.dev/changelog/marketupdate-now-honours-enabled-false-for-condition-backed-markets"
    - title: "marketUpdate mutation reference"
      url: "https://shopify.dev/docs/api/admin-graphql/latest/mutations/marketUpdate"
  generated_at: 2026-12-04T10:30:00Z
  model: claude-opus-4-7
---

## Co se mění

Mutace `marketUpdate` v Admin GraphQL API nově respektuje `enabled: false` u marketů s podmínkami a přepne je na status `DRAFT`. Dřív takové volání tiše neudělalo nic.

**Platí napříč všemi API verzemi** (včetně unstable), ne pouze 2027-01.

Vedlejší efekty:
- Pokud by změna nechala obchod bez aktivního regionálního marketu → chyba `MUST_HAVE_AT_LEAST_ONE_ACTIVE_REGION_MARKET`
- Pokud by subdivision market zůstal bez pokrývajícího country marketu → chyba `SUBDIVISION_MARKET_REQUIRES_COUNTRY_COVERAGE`
- Při validační chybě se neuloží **žádná část** updatu

## Dopad pro nás

**Pro vývojáře:**
- Projít všechny volání `marketUpdate` ve vlastních custom apps / Flow akcích / scriptech:
  - Pokud posíláme `enabled: false` **se záměrem** market draftnout → přepsat na `input: { status: DRAFT }`.
  - Pokud `enabled: false` posíláme **bez záměru** draftnout (zbytek pole, přežitek staršího kódu) → vyhodit.
- Vždy zpracovat `userErrors` před tím, než update považujeme za úspěšný.
- Pro úspěšný draft ověřit, že vrácený `market.status` je `DRAFT`.

**Pro PM / PO:**
- Pokud máme obchod s automatizací markets přes aplikaci, krátký audit je na místě. Na manuálně spravovaných marketech v Shopify Admin není co řešit.

## Použití v Integrátoru

Ne. Integrátor markets přes `marketUpdate` nespravuje.
