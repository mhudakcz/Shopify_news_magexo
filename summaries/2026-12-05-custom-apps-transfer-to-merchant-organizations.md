---
date: 2026-12-05
title: "Custom apps lze převést z partnerské organizace na organizaci obchodu"
title_en: "Transfer custom apps to merchant organizations"
slug: custom-apps-transfer-to-merchant-organizations
zdroj: https://shopify.dev/changelog/posts/transfer-custom-apps-to-merchant-organizations
shrnuto_dne: 2026-12-09
kategorie: [dev-dashboard, partners, nova-funkce]
api_oblast: dev-dashboard
nalehavost: nizka
customer_facing: false
ucinnost_od: 2026-12-05
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o převod custom apps z partner organizace do merchant organizace v Shopify Dev Dashboard. Integrátor není custom app Shopify platformy, běží jako externí serverová služba s klasickým Admin API tokenem. Žádný dopad."
dotcene_klienty: []
souvisejici: []
tldr: "Custom app lze nově převést z partnerské organizace, která ji postavila, přímo na obchodníkovu merchant organizaci. Zachová se client ID, secret, tokens, scopes, webhooks i data — není potřeba re-install. Majitel merchant organizace musí převod přijmout do 7 dní. Po přijetí partner org ztratí přístup a app se odinstaluje ze všech obchodů mimo merchant org."
tagy: [custom-apps, partners, dev-dashboard, ownership-transfer]
zdroj_kanal: dev-changelog
kontext:
  background: |
    V Shopify Dev Dashboard přibývá možnost přenést custom app z Partner organizace, která ji postavila, na merchant organizaci, kde je app nainstalovaná. Po úspěšném převodu:

    - app zachová **client ID, client secret, access tokens, scopes, webhooks i data** — není potřeba re-install, obchod běží dál beze změny,
    - partner organizace ztrácí přístup k app (nemůže ji dál spravovat ani zobrazit v Dashboard),
    - app se **automaticky odinstaluje** ze všech obchodů mimo merchant organizaci.

    Majitel merchant organizace musí převod **přijmout do 7 dní**, jinak výzva propadne. V dialogu převodu Shopify zobrazí seznam obchodů, které by převodem mohly ztratit specifické scopes kvůli plán limitům (např. `read_customer_name`, `read_customer_email`, `read_customer_address`, `read_customer_phone`). Pokud by takový případ nastal, bývá nutný upgrade plánu.

    **Pro české agentury:** užitečné při ukončení spolupráce (předání vlastnictví custom app klientovi), fúzi klienta s jinou organizací, nebo když obchod chce mít vlastní správu nad svou custom app bez agentury.
  zdroje:
    - title: "Shopify: Transfer custom apps to merchant organizations"
      url: "https://shopify.dev/changelog/posts/transfer-custom-apps-to-merchant-organizations"
  generated_at: 2026-12-09T10:15:00Z
  model: claude-opus-4-7
---

## Co se mění

V **Shopify Dev Dashboard** lze převést custom app z partnerské organizace, která ji vyvinula, na merchant organizaci, kde je nainstalovaná.

## Co se zachová / změní

**Zachová se:**
- client ID, client secret
- access tokens, scopes, webhooks
- data a konfigurace
- bez re-installu, obchod běží dál

**Změní se:**
- partner org ztrácí přístup k app
- app se automaticky odinstaluje ze všech obchodů **mimo** cílovou merchant org

## Lhůta

Majitel merchant organizace musí převod **přijmout do 7 dní**, jinak výzva propadne.

## Pozor na scopes

V dialogu převodu Shopify zobrazí obchody, které by mohly ztratit scopes typu `read_customer_name/email/address/phone` kvůli plánu. V takovém případě je obvykle nutný upgrade plánu před převodem.

## Dopad pro nás

**Pro agentury:**
- Čistý způsob, jak předat vlastnictví custom app klientovi — např. při ukončení spolupráce, fúzi, nebo když obchod chce mít správu sám.
- Dřív to vyžadovalo vytvořit novou app na straně obchodu a migrovat data; teď stačí transfer.

**Pro majitele obchodů:**
- Získání plné kontroly nad custom app bez technického re-installu.

## Použití v Integrátoru

Ne. Integrátor není custom app Shopify platformy — běží jako externí serverová služba s Admin API tokenem.
