---
date: 2026-12-03
title: "App security update: pauzování neaktivních custom aplikací a lednové deadliny"
title_en: "App security updates: New protections on the way"
slug: app-security-updates-pausing-inactive-apps-january-deadline
zdroj: https://shopify.dev/changelog/app-security-updates-new-protections-on-the-way
shrnuto_dne: 2026-12-04
kategorie: [bezpecnost, breaking-change, deadline]
api_oblast: admin-api
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2026-12-08
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o pravidla Shopify pro aplikace v App Store a custom apps. Projít instalace custom aplikací, které máme spravované pro jednotlivé obchody, a doplnit network access declaration a expiring tokens podle deadlinů."
dotcene_klienty: []
souvisejici:
  - 2026-11-14-bezpecnost-apps-leden-2027
  - 2026-12-01-displayname-no-longer-exposes-email-phone-without-access
tldr: "Shopify po BFCM upřesnil bezpečnostní roadmapu. Deadline pro network access declaration posunut z 1. 12. na 8. 12. 2026. Od 1. 1. 2027 budou public apps bez declaration delistovány z App Store. Neaktivní custom apps (180 dní) budou automaticky pauzovány. Expiring tokens jsou pro nové custom apps vynucené od 1. 12. 2026."
tagy: [security, oauth, tokens, network-access, ip-allowlist, app-store, deadline, custom-apps]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify po rekordním BFCM 2026 zveřejnil follow-up k listopadovému bezpečnostnímu balíčku. Tři nové věci v přípravě: (1) custom apps nepoužité déle než 180 dní budou automaticky pauzovány — merchant dostane notifikaci předem a může je jedním klikem v Dev Dashboard reaktivovat; (2) e-mailové upozornění na podezřelou aktivitu aplikace s možností merchanta potvrdit, že je to v pořádku, než Shopify podnikne další kroky; (3) partner custom apps a merchant apps budou muset explicitně zapnout přístup k chráněným customer data fieldům přes Dev Dashboard (stejně jako dnes public apps). Pokud aplikace 60 dní nepoužívá protected data, přístup se zruší a bude nutné jej obnovit.

    Nejdůležitější aktualizace deadlinů: první deadline pro `network access declaration` v `shopify.app.toml` byl POSUNUT z 1. 12. na 8. 12. 2026. Druhý deadline 1. 1. 2027 platí beze změny. Expiring offline access tokens jsou pro nové custom apps vynucené od 1. 12. 2026 (bez nich selže deployment a autentizace). K 1. 1. 2027 budou public apps bez network access declaration nebo bez migrace na expiring tokens delistované z App Store a zablokované pro nové instalace. Pro partner custom apps platí od stejného data, že bez declaration a IP allowlistu nepůjde instalovat na obchody mimo organizaci.
  zdroje:
    - title: "Shopify: App security updates — New protections on the way"
      url: "https://shopify.dev/changelog/app-security-updates-new-protections-on-the-way"
    - title: "Shopify App Security Hub"
      url: "https://shopify.dev/docs/apps/launch/app-requirements-checklist"
  generated_at: 2026-12-04T10:30:00Z
  model: claude-opus-4-7
---

## Co se mění

**Nové ochrany v přípravě:**
- **Pauzování neaktivních custom apps** — custom aplikace nepoužité 180 dní budou automaticky zapauzovány, merchant jedním klikem reaktivuje.
- **Alert na podezřelou aktivitu** — merchant dostane e-mail s žádostí o potvrzení, než Shopify zasáhne.
- **Protected customer data fields** — partner custom a merchant apps budou muset přístup zapnout přes Dev Dashboard (jako dnes public apps). Nepoužívání 60 dní = reset přístupu.

**Aktualizace deadlinů:**
- **Network access declaration**: posun z 1. 12. 2026 na **8. 12. 2026** pro public i custom apps. Bez `allowed_sources` v `shopify.app.toml` blokováno submission/deployment.
- **Expiring offline access tokens**: od **1. 12. 2026** vynucené pro nové custom apps.
- **1. 1. 2027**: public apps bez declaration nebo expiring tokens budou **delistované z App Store** a zablokované pro nové instalace.
- **1. 1. 2027**: partner custom apps bez declaration a IP allowlistu nepůjdou instalovat mimo vlastní organizaci.

## Dopad pro nás

**Pro PM / PO:**
- Dva termíny k hlídání: **8. 12. 2026** (network access) a **1. 1. 2027** (ostatní). 8. 12. je už za 4 dny.
- Pokud máme obchod se vlastní custom aplikací, ověřit, že má `allowed_sources` v `shopify.app.toml` a migrováno na expiring tokens.
- Při klientských auditech počítat s tím, že staré nepoužívané custom apps půjdou po novém roce automaticky pauznout.

**Pro vývojáře:**
- Projít všechny repo s `shopify.app.toml`, ověřit že obsahuje `[access.network]` s `allowed_sources`.
- Projít partner dashboard, ověřit IP allowlist u všech distributed apps.
- Pokud aplikace čte customer data, zapnout přístup k chráněným polím v Dev Dashboard.
- Testovat deployment před 8. 12.

## Použití v Integrátoru

Ne. Jde o pravidla pro Shopify Partner / custom apps. Při spravovaných aplikacích pro obchody projít checklist a nasadit declarations + token migraci před deadlinem.
