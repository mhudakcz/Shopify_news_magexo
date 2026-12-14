---
date: 2026-12-11
title: "Public apps bez IP allowlistu budou odinstalovány — merchanti dostanou notifikaci 15. 12."
title_en: "Public apps without an IP allowlist will be uninstalled"
slug: public-apps-ip-allowlist-uninstall-deadline
zdroj: https://shopify.dev/changelog/posts/public-apps-without-an-ip-allowlist-will-be-uninstalled
shrnuto_dne: 2026-12-14
kategorie: [platform, breaking-change, action-required, security, apps]
api_oblast: app-store
nalehavost: vysoka
customer_facing: true
ucinnost_od: 2026-12-15
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor je vlastní serverová služba, nikoliv public app v Shopify App Store. Pravidlo IP allowlistu se vztahuje jen na public apps v Shopify App Store."
dotcene_klienty: []
souvisejici: []
tldr: "Public apps, které nevynucují IP allowlist, budou od 15. 12. 2026 postupně odinstalovány ze všech obchodů. Merchanti dostanou v adminu notifikaci, že app bude z jejich obchodu odebrána do 30 dnů. K 15. 1. 2027 Shopify odvolá API přístup takovým apps a odstraní je ze všech obchodů i z App Store natrvalo. Pokud jste poskytovatel public app, zapněte vynucování IP allowlistu do 14. 12. 23:59 ET. Pokud vy jako obchodník v adminu uvidíte upozornění 'tato aplikace bude za 30 dnů odstraněna', zkontaktujte poskytovatele."
tagy: [app-store, ip-allowlist, breaking, action-required, security, public-apps]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify od 20. 11. 2026 delistoval ze Shopify App Store všechny public apps, které nevynucují IP allowlist, a zablokoval jim nové instalace. Teď přichází druhá fáze: od **15. 12. 2026** se začnou odinstalovávat i z obchodů, kde jsou nasazené.

    **Časová osa:**
    - **14. 12. 2026, 23:59 ET** — poslední termín pro poskytovatele, aby zapnuli vynucování IP allowlistu bez notifikace merchantům.
    - **15. 12. 2026** — Shopify pošle merchantům notifikaci do adminu: "tato aplikace bude z vašeho obchodu odstraněna za 30 dnů".
    - **15. 1. 2027** — Shopify odvolá API přístup, odinstaluje app ze všech obchodů, kde je nasazená, a natrvalo ji odstraní ze Shopify App Store.
    - Mezi **15. 12. 2026 a 14. 1. 2027, 23:59 ET** může poskytovatel ještě zapnout vynucování — pak app zůstane nainstalovaná a Shopify odstraní notifikaci z adminu merchantů. Některé obchody ale mezitím app už mohly odinstalovat kvůli notifikaci.

    **Jak IP allowlist vypadá:**
    - Pokud app komunikuje se Shopify ze statických IP adres, poskytovatel přidá IP nebo CIDR rozsahy.
    - Pokud má dynamické egress IP (cloud hosting), povolí ASN hostingu + seznam zemí, ze kterých app běží.

    Konfigurace se dělá v Dev Dashboard → Apps → filtr "Alerts: IP allowlist required".
  zdroje:
    - title: "Shopify: Public apps without an IP allowlist will be uninstalled"
      url: "https://shopify.dev/changelog/posts/public-apps-without-an-ip-allowlist-will-be-uninstalled"
  generated_at: 2026-12-14T11:30:00Z
  model: claude-opus-4-7
---

## Co se mění

Public apps v Shopify App Store, které **nevynucují IP allowlist**, budou od **15. 12. 2026** postupně odinstalovány ze všech obchodů, kde jsou nasazené. Finální deadline je **15. 1. 2027**, kdy Shopify natrvalo odvolá jejich API přístup.

## Kdy co nastává

| Datum | Co se stane |
|---|---|
| **14. 12. 2026, 23:59 ET** | Poslední termín pro poskytovatele apps — zapnout enforcement bez notifikace obchodníkům. |
| **15. 12. 2026** | Merchanti dostanou notifikaci v adminu: "app bude odstraněna za 30 dní". |
| **15. 1. 2027** | Shopify odvolá API přístup takových apps, odinstaluje je ze všech obchodů a odstraní z App Store. |
| 15. 12. – 14. 1. | Poskytovatel může ještě zapnout enforcement a app zůstane nainstalovaná. Notifikace zmizí. Některé obchody ji ale mezitím mohou už odinstalovat. |

## Co funguje dál

- Private apps, custom apps a apps běžící ve vaší vlastní organizaci — pravidlo se jich netýká.
- Public apps, které IP allowlist **vynucují**, jsou v pořádku a zůstanou.

## Dopad pro obchodníky

Pokud v Shopify adminu uvidíte u některé nainstalované app notifikaci typu "tato aplikace bude z vašeho obchodu za 30 dnů odstraněna":

1. **Nezoufejte hned** — poskytovatel má ještě až do 14. 1. 2027 zapnout enforcement a app zůstane.
2. **Kontaktujte poskytovatele** — informujte ho, že vám v adminu přistála notifikace, zeptejte se, zda plánují enforcement zapnout.
3. **Mějte plán B** — pokud poskytovatel nereaguje do konce prosince, hledejte náhradu. 15. 1. 2027 to Shopify utne.

## Dopad pro agentury

Pokud provozujete nějaké public apps na Shopify App Store:

1. V Dev Dashboard → Apps → filtr **"Alerts: IP allowlist required"** si zobrazte dotčené apps.
2. Pro každou nakonfigurujte povolené IP (statické) nebo ASN hostingu + seznam zemí (dynamické).
3. Zapněte enforcement **do 14. 12. 23:59 ET** — jinak vaši merchanti dostanou notifikaci a někteří preventivně odinstalují.

## Použití v Integrátoru

Ne. Integrátor je vlastní serverová služba, nikoliv public app na Shopify App Store. Pravidlo se jej netýká.
