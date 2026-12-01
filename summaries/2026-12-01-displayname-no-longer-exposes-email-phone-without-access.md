---
date: 2026-12-01
title: "displayName už nevrací e-mail ani telefon bez odpovídajícího přístupu — všechny verze Admin API"
title_en: "displayName no longer exposes unapproved email or phone"
slug: displayname-no-longer-exposes-email-phone-without-access
zdroj: https://shopify.dev/changelog/displayname-no-longer-exposes-unapproved-email-or-phone
shrnuto_dne: 2026-12-02
kategorie: [action-required, api]
api_oblast: admin
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2026-12-01
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor používá přímo Customer fields (firstName, lastName, email, phone) s odpovídajícími scopes, ne fallback přes displayName."
dotcene_klienty: []
souvisejici: [security-deadlines-nov-dec-2026-update, network-access-declarations-required-online-store-apps]
tldr: "Field Customer.displayName na všech verzích GraphQL Admin API už nenabízí fallback na e-mail nebo telefon zákazníka, pokud aplikace nemá scope na daný typ údaje. Místo něj vrací placeholder tří teček. Týká se i Customer Account API a souvisejících merge polí. Aplikace, které stavěly na displayName jako zdroj kontaktu, musí explicitně požádat o Protected Customer Data access."
tagy: [admin-api, breaking-change, customer, displayname, protected-customer-data, scopes, action-required, graphql]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Pole Customer.displayName je convenience field, který se generuje z dostupných údajů: první a poslední jméno, pokud chybí, tak e-mail, pokud chybí, tak telefon. Dřív Shopify požadoval jen read_customers scope k tomu, aby aplikace viděla displayName, i když se z něj fakticky dal přečíst e-mail nebo telefon zákazníka, aniž by měla aplikace scope na tyto konkrétní protected údaje. To byla tichá díra v Protected Customer Data (PCD) modelu. 1. 12. 2026 Shopify tu díru zavřel. Teď displayName kontroluje access ke hodnotě, kterou vrací: pokud je to jméno, stačí customer_names scope (jako dřív). Pokud by to byl e-mail, aplikace musí mít customer_email access. Pokud telefon, musí mít customer_phone access. Jinak se vrátí placeholder „•••" (tři znaky plný kruh, UTF-8 U+2022). Změna platí na všech verzích API — žádný transition period. Dotýká se taky customerMergePreview a Customer.mergeable merge error messages, které následují stejné pravidlo. Aplikace, které stavěly na displayName jako jediný zdroj kontaktu zákazníka, musí explicitně požádat o PCD access na e-mail/phone u Shopify, jinak uvidí „•••" u části zákazníků (typicky ti bez jména v adrese). Pro integrátora Magexo platí: pracujeme s Customer fields přímo (firstName, lastName, email, phone) se správnými scopes, ne přes displayName fallback, takže dopad pro naše obchody nulový.
  zdroje:
    - title: "Shopify Changelog: displayName no longer exposes unapproved email or phone"
      url: "https://shopify.dev/changelog/displayname-no-longer-exposes-unapproved-email-or-phone"
    - title: "Shopify docs: Protected Customer Data access"
      url: "https://shopify.dev/docs/apps/launch/protected-customer-data"
  generated_at: 2026-12-02T12:00:00Z
  model: claude-sonnet-4-5
---

## Co se mění

**Breaking change napříč všemi verzemi GraphQL Admin API i Customer Account API, bez transition period.**

Pole `Customer.displayName` dřív fungovalo jako chytrý fallback: jméno → e-mail → telefon. Stačil customer_names scope a aplikace z toho mohla efektivně číst e-mail nebo telefon zákazníka, i kdyby neměla přístup k těmto protected údajům.

Od 1. 12. 2026 `displayName` kontroluje access ke konkrétní vracené hodnotě:

- Zákazník má jméno → vrátí se jméno (customer_names stačí, jako dřív).
- Jinak by to byl e-mail → aplikace potřebuje **customer_email** access. Jinak vrátí `•••`.
- Jinak by to byl telefon → aplikace potřebuje **customer_phone** access. Jinak vrátí `•••`.
- Zákazník nemá nic → `•••`.

Stejné pravidlo platí pro merge error messages v `customerMergePreview` a `Customer.mergeable`.

## Dopad pro nás

**Pro PM / PO:**
- Pokud používáme aplikaci třetí strany, která se spoléhá na `displayName` jako kontakt zákazníka (CRM import, support widget, SMS kampaně), může od 1. 12. začít místo e-mailu/telefonu ukazovat `•••` u části customerů. Stojí za to projít integrace, co se tahají přes Admin API, a ověřit u vendorů.
- Pro obchody, které si posílají data o zákaznících do vlastního warehouse / BI přes Admin API, platí totéž — custom exporty, které čtou `displayName`, mohou najednou vrátit placeholder pro bezjmenné zákazníky.

**Pro vývojáře:**
- Pokud píšeme/udržujeme aplikaci, která čte `displayName`, musíme explicitně žádat o Protected Customer Data access na `customer_email` a `customer_phone`. Žádost se podává přes Partner Dashboard a schvaluje ji Shopify.
- Doporučení: přestat používat `displayName` jako zdroj kontaktu úplně a dotazovat se přímo na `email` a `phone` pole s odpovídajícími scopes. `displayName` je convenience field pro UI, ne pro integrace.
- Change platí **na všech API verzích najednou** — ne jen na unstable / 2027-01.

## Použití v Integrátoru

Ne. Integrátor čte Customer fields přímo (`firstName`, `lastName`, `email`, `phone`) s odpovídajícími scopes, ne přes `displayName` fallback. Dopad pro naše obchody je nulový.
