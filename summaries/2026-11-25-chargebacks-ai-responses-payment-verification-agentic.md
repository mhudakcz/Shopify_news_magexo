---
date: 2026-11-25
title: "Chargebacks 2026: AI odpovědi, payment verification proof a důkazy pro agentní objednávky"
title_en: "Get AI-written responses + payment verification proof + agentic order evidence"
slug: chargebacks-ai-responses-payment-verification-agentic
zdroj: https://changelog.shopify.com/posts/get-ai-written-responses-for-every-chargeback-reason
shrnuto_dne: 2026-12-02
kategorie: [nova-funkce, platby]
api_oblast: other
nalehavost: stredni
customer_facing: false
ucinnost_od: 2026-11-25
pouzivame_v_integratoru: ne
dukaz_integratoru: "Chargeback workflow probíhá kompletně v Shopify Adminu a Shopify Payments — integrátor do sporů nezasahuje."
dotcene_klienty: []
souvisejici: [agentic-checkout-chatgpt-opt-in-default, editions-fall-2026-agentic]
tldr: "Shopify ve stejný den vypustil tři provázané chargeback vylepšení: AI-generované odpovědi pro každý důvod sporu, automaticky přikládaný payment verification proof u fraud a unauthorized chargebacků a payment authorization record u objednávek od AI agenta — všechno v rámci Shopify Payments."
tagy: [chargebacks, disputes, payments, ai, agentic, fraud, shopify-payments]
zdroj_kanal: merchant-changelog
kontext:
  background: |
    Shopify 25. 11. 2026 publikoval tři provázané novinky kolem sporů a chargebacků, které dohromady mění workflow pro merchanty se Shopify Payments. První: AI-written responses jsou teď dostupné pro každý reason code (dříve jen pro některé běžné kategorie). Druhá: u fraud a unauthorized chargebacků Shopify automaticky přikládá do odpovědi payment verification proof (3DS výsledek, CVC match, AVS match, device fingerprint) — merchant to nemusí shánět z payment providera. Třetí: u objednávek vzniklých přes AI shopping assistant (např. ChatGPT agentic checkout) se do chargeback response automaticky přidává payment authorization record, který zachycuje spending limit, který zákazník agentovi nastavil, payment approval z checkoutu a jméno asistenta. Tím Shopify adresuje nový typ sporů, které s nástupem agentního commerce narůstají: zákazník namítá, že objednávku neautorizoval, přestože ji za něj udělal ChatGPT s jeho souhlasem. Všechny tři novinky fungují jen u Shopify Payments; na externí provider jako GoPay nebo ComGate se nevztahují.
  zdroje:
    - title: "Shopify: Get AI-written responses for every chargeback reason"
      url: "https://changelog.shopify.com/posts/get-ai-written-responses-for-every-chargeback-reason"
    - title: "Shopify: Fraud and unauthorized chargebacks now include payment verification proof"
      url: "https://changelog.shopify.com/posts/fraud-and-unauthorized-chargebacks-now-include-payment-verification-proof"
    - title: "Shopify: Get more evidence for chargebacks on Agentic orders"
      url: "https://changelog.shopify.com/posts/get-more-evidence-for-chargebacks-on-agentic-orders"
  generated_at: 2026-12-02T12:00:00Z
  model: claude-sonnet-4-5
---

## Co se mění

**Shopify 25. 11. 2026 vypustil ve stejný den tři vylepšení chargeback workflow, která spolu souvisí.**

**1) AI-written responses pro každý reason code.** Dosud Shopify uměl vygenerovat písemnou obhajobu jen pro část důvodů sporu. Teď to funguje pro všechny — fraud, unauthorized, product not received, product unacceptable, duplicate, credit not processed, subscription canceled a další. Merchant jen zkontroluje návrh a odešle.

**2) Payment verification proof u fraud a unauthorized chargebacků.** Do odpovědi se automaticky přikládá 3DS výsledek, CVC match, AVS match a device fingerprint. Dřív to merchant musel dohánět přes payment providera nebo manuálně. Teď to Shopify přidá sám.

**3) Payment authorization record u agentních objednávek.** Pokud nákup udělal AI agent (ChatGPT agentic checkout), Shopify do chargeback response přidá záznam o spending limitu, který mu zákazník nastavil, payment approval z checkoutu a jméno asistenta, pokud je známé. Tím se brání námitce „tu objednávku jsem si neobjednal".

Všechno jde automaticky, merchant nic nenastavuje.

## Dopad pro nás

**Pro PM / PO:**
- Obchody na **Shopify Payments** z toho mají okamžitý benefit — lepší success rate u sporů bez další práce. Kdo si u Shopify Payments stojí, měl by to vědět.
- Pro merchanty na **externím processoru** (GoPay, ComGate, PayU, Besteron) se nic nemění; tam si evidenci pořád sháníme sami.
- U obchodů, které zapnuly **agentic checkout** (viz listopadová zpráva o ChatGPT), je payment authorization record významný — bez něj by chargebacky od agentních nákupů byly těžko obhajitelné.
- Trénink support týmu: u sporů se Shopify Payments doporučujeme přebírat AI-generovanou odpověď jako default a upravovat jen kontext. Odhadovaná úspora na case: 10–20 minut.

**Pro vývojáře:**
- Bez vývojové práce. Chargeback flow je čistě admin / Shopify Payments feature.
- Pokud má obchod custom reporting nad disputes (přes Admin API), payment authorization record se objeví jako samostatný field v dispute evidence — stojí za kontrolu, zda ho reporting zachytí.

## Použití v Integrátoru

Ne. Chargeback workflow sedí kompletně v Shopify Adminu a Shopify Payments; Integrátor do sporů nezasahuje a ani nemá důvod.
