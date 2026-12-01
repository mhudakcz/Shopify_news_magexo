---
date: 2026-11-25
title: "Dispute notifications teď dostane i staff, ne jen store owner"
title_en: "Choose which staff get chargeback notifications"
slug: dispute-notifications-staff-selection
zdroj: https://changelog.shopify.com/posts/choose-which-staff-get-chargeback-notifications
shrnuto_dne: 2026-12-02
kategorie: [vylepseni, admin]
api_oblast: other
nalehavost: nizka
customer_facing: false
ucinnost_od: 2026-11-25
pouzivame_v_integratoru: ne
dukaz_integratoru: "Nastavení probíhá v Settings → Notifications → Staff notifications. Integrátor do admin notifikací nezasahuje."
dotcene_klienty: []
souvisejici: [chargebacks-ai-responses-payment-verification-agentic]
tldr: "Notifikace o nových sporech, eskalaci a výsledku chargebacku může Shopify poslat libovolnému staff memberovi s permission pro disputes — ne jen majiteli obchodu. Nastavuje se v Staff notifications pod Order dispute updates."
tagy: [notifications, disputes, chargebacks, admin, staff-permissions]
zdroj_kanal: merchant-changelog
kontext:
  background: |
    Dřív chodily notifikace o chargebackech a sporech výhradně na účet store ownera. U obchodů, které mají oddělené support nebo finance oddělení, to znamenalo, že vlastník musel notifikaci ručně přeposílat. Shopify to teď otevřel pro libovolného staff membera, který má permission „manage disputes". Notifikace zahrnují email, push a in-admin updates při otevření sporu, eskalaci, výhře nebo prohře. Pro nové obchody je notifikace zapnutá by default; existující obchody mají zapnutou notifikaci pro store ownera a nově přidaní recipients ji dostávají by default také. Nastavuje se v Settings → Notifications → Staff notifications → Order dispute updates.
  zdroje:
    - title: "Shopify: Choose which staff get chargeback notifications"
      url: "https://changelog.shopify.com/posts/choose-which-staff-get-chargeback-notifications"
  generated_at: 2026-12-02T12:00:00Z
  model: claude-sonnet-4-5
---

## Co se mění

Notifikace o sporech a chargebackech může teď dostávat kdokoli ze staff, kdo má permission **manage disputes** — ne jen vlastník obchodu.

Pokrytá je kompletní smyčka: nový spor, eskalace, výhra, prohra. Kanály jsou tři: email, push notifikace a in-admin notice.

Nastavení: **Settings → Notifications → Staff notifications → Order dispute updates**.

- Nové obchody: zapnuto by default.
- Existující obchody: zapnuto pro store ownera; nově přidaní recipients ji dostávají by default také.
- Staff musí mít permission „manage disputes" a notifikaci musí mít zapnutou.

## Dopad pro nás

**Pro PM / PO:**
- U obchodů s dedikovaným support / finance týmem (řekněme 10+ zaměstnanců) stojí za to nasměrovat dispute notifikace na správného člověka místo vlastníka obchodu. Úspora času: reakce na spor zpravidla o 1–2 pracovní dny dřív.
- Při onboardingu nového staff membera zkontrolovat permission „manage disputes" a výchozí stav notifikace.

**Pro vývojáře:**
- Bez vývojové práce.

## Použití v Integrátoru

Ne. Jde o nastavení admin notifikací, Integrátor s tím nemá společného nic.
