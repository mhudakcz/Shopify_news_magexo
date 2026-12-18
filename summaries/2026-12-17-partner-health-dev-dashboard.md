---
date: 2026-12-17
title: "Partner Health v Dev Dashboardu — všichni Partneři musí do ledna 2027 splnit baseline"
title_en: "Introducing Partner Health for all partners"
slug: partner-health-dev-dashboard
zdroj: https://shopify.dev/changelog/posts/introducing-partner-health-in-the-dev-dashboard
shrnuto_dne: 2026-12-18
kategorie: [partners, action-required, dev-dashboard, compliance]
api_oblast: partner-dashboard
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2027-01-early
pouzivame_v_integratoru: ne
dukaz_integratoru: "Netýká se Integrátoru přímo. Týká se Magexo jako Shopify Partnera — nutné nastavit v Partner Dashboard owner/admin účtu, který řídí Magexo Partner organizaci."
dotcene_klienty: []
souvisejici: []
tldr: "Shopify spustil Partner Health v Dev Dashboardu pro všechny Partner organizace. Status je buď 'Establishing' nebo 'Good' — pro 'Good' musí vlastník nebo admin organizace splnit 2 baseline úkoly: 'Add business details' a 'Verify your identity'. V early January 2027 začne enforcement — bez 'Good' standing nebude možné distribuovat apps, vytvářet Catalog API keys ani instalovat third-party apps na dev stores."
tagy: [partners, dev-dashboard, action-required, compliance, kyc, january-2027]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify zavádí Partner Health jako systém pro hodnocení Partner organizací v Dev Dashboardu. Každá Partner organizace dostane jeden ze dvou statusů:

    - **Establishing** — nová nebo neověřená organizace. Má omezené možnosti.
    - **Good** — ověřená organizace. Má přístup ke všem Partner funkcím.

    **Dva baseline úkoly pro Good standing:**
    1. **Add business details** — vyplnit firemní údaje (DIČ, adresa, kontakt).
    2. **Verify your identity** — KYC verifikace majitele / admina organizace.

    Oba úkoly musí splnit **owner nebo org admin** (ne běžný člen).

    **Dvě fáze rolloutu:**
    - **Nyní (prosinec 2026)** — Partner Health je viditelný v Dev Dashboardu. Statusy se zobrazují, ale zatím bez enforcementu.
    - **Early January 2027** — začíná enforcement. Bez **Good** standing:
      - **Nelze distribuovat apps** (app store submission, custom app distribution)
      - **Nelze vytvářet Catalog API keys**
      - **Nelze instalovat third-party apps na dev stores**
  zdroje:
    - title: "Shopify: Introducing Partner Health for all partners"
      url: "https://shopify.dev/changelog/posts/introducing-partner-health-in-the-dev-dashboard"
  generated_at: 2026-12-18T10:00:00Z
  model: claude-opus-4-7
---

## Co se mění

Shopify přidal do Dev Dashboardu **Partner Health** — hodnocení Partner organizace. Status buď **Establishing** (neověřeno, omezené funkce), nebo **Good** (ověřeno, plný přístup). Dva baseline úkoly posunou org na Good.

## Časová osa

| Fáze | Datum | Co se děje |
|---|---|---|
| Visibility | Prosinec 2026 (nyní) | Status Partner Health se zobrazí. Bez enforcementu. |
| Enforcement | **Early January 2027** | Bez Good standingu nelze: distribuovat apps, vytvářet Catalog API keys, instalovat third-party apps na dev stores. |

## Baseline úkoly (musí splnit owner / admin)

1. **Add business details** — firemní údaje organizace (DIČ, adresa, kontakt). V Dev Dashboard → Organization settings.
2. **Verify your identity** — KYC ověření owner / admin účtu (typicky občanka + selfie, případně další kroky).

## Co funguje dál

- Běžný development work (vytváření apps, test na dev storech, CLI commands) by neměl být Establishing statusem omezen, dokud nedojde na výše uvedené akce.
- Instalace existujících třetích aplikací na dev stores, které už byly dřív nainstalované, by neměla být postižena (text říká "installing third-party apps on dev stores" — pravděpodobně nové instalace).

## Oprava

Pro Magexo Partner organizaci:

1. **Otevřít Dev Dashboard** → Organization settings → Partner Health.
2. **Zkontrolovat aktuální status** (Establishing / Good).
3. Pokud Establishing — **dokončit "Add business details"** (firemní údaje).
4. **Dokončit "Verify your identity"** (KYC owner / org admin, Michal nebo Filip).
5. Udělat **před early January 2027**, ideálně v týdnu 22.–26. 12. 2026 nebo po Vánocích.

## Dopad pro agentury / vývojáře

**Přímý dopad na Magexo.** Pokud do early January 2027 Magexo nebude v Good standing:

- Nebude možné distribuovat nové custom apps (nové instally přes shareable link pro klienty).
- Nebude možné vytvářet Catalog API keys (pokud by někdy použili).
- Nebude možné instalovat third-party apps na dev stores (blokuje agenturní workflow — testing new apps on dev stores).

## Dopad pro obchodníky

Žádný přímý dopad. Jde o Partner (agenturní) compliance krok.

## Použití v Integrátoru

Nepoužívá přímo. Ale: Integrátor běží v rámci Partner organizace — pokud by Magexo spadl do Establishing a enforcement se rozšířil, mohlo by to dotknout **instalace nových instancí** apps, které jsou s Integrátorem spojené (např. custom sync apps distribuované přes shareable link).
