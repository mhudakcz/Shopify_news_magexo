---
date: 2026-11-30
title: "Shopify Payments teď jde zapnout vedle třetí strany jako GoPay nebo ComGate"
title_en: "Add Shopify Payments alongside your third-party payment provider"
slug: shopify-payments-alongside-third-party-provider
zdroj: https://changelog.shopify.com/posts/add-shopify-payments-alongside-your-third-party-payment-provider
shrnuto_dne: 2026-12-02
kategorie: [nova-prilezitost, platby]
api_oblast: other
nalehavost: vysoka
customer_facing: true
ucinnost_od: 2026-11-30
pouzivame_v_integratoru: ne
dukaz_integratoru: "Nastavení v Settings → Payments; Integrátor do payment gateway konfigurace nezasahuje."
dotcene_klienty: []
souvisejici: [agentic-checkout-chatgpt-opt-in-default, chargebacks-ai-responses-payment-verification-agentic]
tldr: "Shopify umožnil mít Shopify Payments zapnuté SOUČASNĚ s externím payment providerem. Third-party zůstává primární pro karty, Shopify Payments doplňuje Shop Pay, digital wallets, local payment methods a automatické retry neúspěšných karetních transakcí. Pro CZ obchody se GoPayem nebo ComGatem je to velká věc — Shop Pay bez nutnosti přechodu."
tagy: [shopify-payments, shop-pay, third-party-providers, gopay, comgate, payment-methods, conversion]
zdroj_kanal: merchant-changelog
kontext:
  background: |
    Dřív si obchod musel vybrat: buď Shopify Payments (s benefity jako Shop Pay, nižší fees, Shop app selling), nebo direct third-party payment provider (GoPay, ComGate, PayU, Besteron, Stripe přímo…). Nešlo mít obojí. To bránilo části českých obchodů, které z různých důvodů používají české/CEE gateway, vyzkoušet Shop Pay nebo vstoupit do Shop app. 30. 11. 2026 Shopify otevřel možnost mít obojí: third-party processor zůstává primární pro credit/debit karty, Shopify Payments se přidá vedle a aktivuje čtyři přidané schopnosti — Shop Pay, local payment methods (Apple Pay, Google Pay, SEPA, iDEAL atd.), automatický retry neúspěšných karetních transakcí přes Shopify Payments v pozadí a selling přes Shop app. Dostupné pro eligible obchody s aktivním direct third-party providerem v zemích, kde Shopify Payments funguje. Nastavení probíhá v Settings → Payments: submit údaje pro verification Shopify Payments a aktivuj je, aniž bys deaktivoval existující third-party providera. Pro CZ je to mimořádně relevantní — velká část e-shopů jede na GoPay/ComGate a dosud neměla přístup k Shop Pay, který roste jako vyhledávaná metoda hlavně u Gen-Z.
  zdroje:
    - title: "Shopify: Add Shopify Payments alongside your third-party payment provider"
      url: "https://changelog.shopify.com/posts/add-shopify-payments-alongside-your-third-party-payment-provider"
    - title: "Shopify Help Center: Using Shopify Payments with a third-party provider"
      url: "https://help.shopify.com/manual/payments/shopify-payments/using-shopify-payments-with-a-third-party-provider"
  generated_at: 2026-12-02T12:00:00Z
  model: claude-sonnet-4-5
---

## Co se mění

**Konec rozhodování „buď Shopify Payments, nebo externí gateway".** Od 30. 11. 2026 jde mít obojí paralelně v jednom obchodě.

Third-party provider (GoPay, ComGate, PayU, Besteron, Stripe přímo) zůstává **primární pro credit/debit karty**. Shopify Payments se přidá vedle a aktivuje čtyři přidané schopnosti:

1. **Shop Pay** — rychlý checkout pro zákazníky, co mají účet v Shopify ekosystému.
2. **Local payment methods a digital wallets** — Apple Pay, Google Pay, Klarna, Afterpay, SEPA atd., které third-party provider nemusí nabízet.
3. **Automatický retry neúspěšných karet** — když transakce padne u third-party, Shopify Payments ji zkusí znovu v pozadí.
4. **Selling v Shop app** — se Shop Pay se obchod dostane do Shop app a je discoverable pro její uživatele.

**Jak na to:** Settings → Payments → submit údaje pro verification Shopify Payments → aktivuj je. Checkout se během nasazování nerozbije, existující third-party provider zůstává zapnutý.

Platí pro eligible obchody v zemích, kde Shopify Payments funguje (CZ je mezi nimi).

## Dopad pro nás

**Pro PM / PO:**
- **Velká příležitost pro CZ obchody s GoPayem / ComGatem / PayU.** Dosud neměly přístup k Shop Pay, teď ho mohou zapnout bez změny primárního processoru a bez narušení checkout flow.
- Typický benefit: Shop Pay zvedá conversion rate v průměru o 5–10 % u existujících návštěvníků se Shop účtem (vlastní data Shopify, ne nezávislé).
- Shop app selling = další discovery kanál. Pro brandy, které cílí na mladší publikum, je to levný marketing.
- Diskuzi s obchodem bych vedl takto: „Zůstanete na GoPayi pro karty. Nechte si k tomu zapnout Shopify Payments, abyste nabídli Shop Pay a případně Google/Apple Pay. Riziko = mírné zvýšení složitosti reconciliace."

**Pro vývojáře:**
- Bez vývojové práce. Aktivace je self-service v Adminu.
- U obchodů s custom finanční reconcilací (dvoje payouts, dvoje fees) stojí za to projít, jak se tam promítnou payouts ze Shopify Payments vedle GoPay/ComGate payouts.

## Použití v Integrátoru

Ne. Payment gateway konfigurace sedí v Shopify Adminu, Integrátor s tím společného nic nemá.
