---
date: 2026-12-10
title: "Multi-entity obchody mohou mít oddělené účty u jednoho 3rd-party payment provideru"
title_en: "Multiple payment accounts for third-party payment providers"
slug: multiple-payment-accounts-third-party-providers
zdroj: https://shopify.dev/changelog/posts/multiple-payment-accounts-for-third-party-payment-providers
shrnuto_dne: 2026-12-14
kategorie: [platby, feature, b2b, multi-entity]
api_oblast: payments-apps
nalehavost: nizka
customer_facing: true
ucinnost_od: 2027-01
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor pracuje s objednávkami a daty obchodu, nikoliv s Payments Apps API poskytovatelů plateb. Nová feature je určená pro vývojáře payment apps (třetích stran). Žádný code-change."
dotcene_klienty: []
souvisejici: []
tldr: "V API verzi 2027-01 release candidate může payment app (třetí strana) nabídnout obchodníkovi oddělený payment account pro každou business entity v jednom Shopify účtu. Routing peněz na správný účet řeší Shopify sám. Obchodník se stejnou agenturou a stejným payment providerem tak nemusí zakládat novou app per firma. Užitečné hlavně pro Shopify Plus merchanty s více obchodními subjekty v jedné organizaci."
tagy: [payments, multi-entity, b2b, api-2027-01, payment-apps]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify v API 2027-01 release candidate přidává Payments Apps API funkci: jedna payment app od třetí strany může merchantovi nabídnout **oddělený payment account pro každou business entity** (firma, pobočka, dceřiná společnost) v rámci jednoho Shopify účtu. Shopify podle entity automaticky směruje platby na odpovídající účet u poskytovatele.

    Dřív museli obchodníci s více business entitami buď vytvářet samostatné Shopify účty, nebo instalovat tutéž payment app vícekrát (pokud to šlo). Nový přístup řeší multi-entity obchody elegantněji.

    **Pro vývojáře payment apps** (což typicky nejsme my, ale provozovatelé platebních gateways):
    - Opt-in přes `supports_multiple_gateways` v konfiguraci app.
    - Při onboardu zachovat `gateway_reference` a předat jako `gatewayReference` do `paymentsAppConfigure`.
    - Použít vrácenou `paymentsAppConfiguration.redirectUrl` pro přesměrování merchanta zpět na správná payment settings v adminu.
    - V payment a verification session requestech identifikovat účet přes `external_handle`.
    - Aktualizovat požadavky Payments Apps API i payment extension na verzi 2027-01.

    **Pro obchodníky** (konzumenty této feature): funguje až v roce 2027, až příslušný payment provider feature zapne a opt-in aktivuje. Typicky bude relevantní pro **Shopify Plus merchanty** s více business entitami, kteří si dnes musí platby v back-office rozlepovat manuálně.
  zdroje:
    - title: "Shopify: Multiple payment accounts for third-party payment providers"
      url: "https://shopify.dev/changelog/posts/multiple-payment-accounts-for-third-party-payment-providers"
  generated_at: 2026-12-14T11:30:00Z
  model: claude-opus-4-7
---

## Co se mění

Payment apps od třetích stran (GoPay, Comgate, Adyen, Stripe partneři…) mohou v API 2027-01 release candidate nabídnout obchodníkovi **oddělený payment account pro každou business entity** v rámci jednoho Shopify účtu. Shopify podle entity sám routuje platby na správný účet.

## Pro koho je to užitečné

- **Shopify Plus merchanti** s více business entitami v jedné organizaci (holding + dceřiné firmy, mateřská + lokální subjekty, různé IČO per země).
- Obchody, které dnes buď mají v Shopify víc samostatných obchodů (duplikování nákladů), nebo si účetnictvo rozlepují manuálně.

## Pro koho je to drobný developer-feature

- Běžní single-entity obchodníci: nic se nemění.
- Agentury implementující Shopify: feature se aktivuje ze strany payment providera, ne vás.

## Co dělat

**Jako obchodník:**
- Nic hned. Feature se objeví v 2027, jakmile ji váš payment provider aktivuje.
- Pokud máte multi-entity setup a dnes bojujete s rozsekáním plateb, zeptejte se vašeho payment providera, zda plánuje opt-in.

**Jako vývojář payment app (třetí strany):**
- Postupujte podle onboardingu v `paymentsAppConfigure` s `gatewayReference`.
- Aktualizujte API i payment extension na 2027-01.
- Detaily v [Payments Apps API reference](https://shopify.dev/docs/api/payments-apps).

## Použití v Integrátoru

Ne. Integrátor nepracuje s Payments Apps API poskytovatelů, feature je určena výhradně pro vývojáře payment apps.
