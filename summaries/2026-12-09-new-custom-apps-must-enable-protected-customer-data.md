---
date: 2026-12-09
title: "Nové custom apps musí explicitně požádat o přístup k chráněným customer datům"
title_en: "New custom apps must enable access to protected customer data"
slug: new-custom-apps-must-enable-protected-customer-data
zdroj: https://shopify.dev/changelog/posts/new-custom-apps-must-enable-access-to-protected-customer-data
shrnuto_dne: 2026-12-14
kategorie: [bezpecnost, custom-apps, action-required, api]
api_oblast: admin-api
nalehavost: stredni
customer_facing: false
ucinnost_od: 2026-12-10
pouzivame_v_integratoru: ne
dukaz_integratoru: "Integrátor je serverová služba s per-store Admin API tokenem, jehož access scopes se nastavují v Shopify admin merchanta. Pokud bude Integrátor nasazen jako nová custom app po 10. 12. 2026, bude potřeba v Dev Dashboard explicitně požádat o Protected customer data access (Level 1/2). Existující instance nejsou dotčené."
dotcene_klienty: []
souvisejici: [service-account-tokens-no-longer-return-client-secret]
tldr: "Od 10. 12. 2026 musí všechny nové custom apps (partner custom distribution i apps v Dev Dashboard pro vlastní organizaci) explicitně v Dev Dashboard aktivovat Protected customer data access, než mohou číst zákaznická data. Level 1 = přístup k objektům zákazníci/objednávky, Level 2 = přístup ke konkrétním polím (jméno, email, telefon, adresa). Bez aktivace vrátí API access denied error. Custom apps vytvořené před 10. 12. 2026 nejsou dotčené, jejich access zůstává. Public apps funguje jako dřív."
tagy: [custom-apps, protected-customer-data, security, action-required, api-scopes]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify ode dne **10. 12. 2026** mění, jak custom apps dostávají přístup k Protected customer data (chráněná zákaznická data — objekty customer, order a jejich osobní pole).

    **Co byla dosavadní praxe:** Partner custom apps i apps stavěné v Dev Dashboard pro vlastní organizaci dostávaly Protected customer data access automaticky. Vývojář se o to nestaral.

    **Co je nové:** Nové custom apps vytvořené **po 10. 12. 2026** musí ve dvou úrovních explicitně zažádat:
    - **Level 1** — přístup k objektům zákazníků a objednávek (jejich existenci, strukturu, metafieldy, atd.).
    - **Level 2** — přístup ke konkrétním polím: jméno, email, telefon, adresa. App musí mít **nejdřív Level 1** a pak Level 2.

    Request access se dělá v Dev Dashboard → vaše app → **Settings → Access requests → Protected customer data access → Manage**. Vyberete, co app potřebuje, a kliknete "Request access". Shopify povolí **okamžitě, bez review**. Pokud má app přístup už automaticky, stránka ukáže "Included by default".

    **Kdo je dotčen:**
    - Nové custom apps vytvořené **od 10. 12. 2026 dál**:
      - Partner custom apps s custom distribution.
      - Apps stavěné v Dev Dashboard pro vlastní organizaci.
    - Custom apps vytvořené **před 10. 12. 2026**: nedotčené, stávající přístup zůstává.
    - **Public apps**: funguje jako dřív — žádost + submit for review.

    **Praktický dopad:** Když agentura postaví novou custom app pro merchanta po 10. 12. a app z API zavolá customer/order read, dostane "access denied". Vývojář musí jít do Dev Dashboard a kliknout Request access. Shopify to povolí okamžitě.

    **Doporučení Shopify:** Enablovat jen ty levely a pole, které app opravdu potřebuje — minimizovat dopad kompromitovaných tokenů.

    Platí pro **všechny API verze**.
  zdroje:
    - title: "Shopify: New custom apps must enable access to protected customer data"
      url: "https://shopify.dev/changelog/posts/new-custom-apps-must-enable-access-to-protected-customer-data"
    - title: "Shopify docs: Request access for a custom app"
      url: "https://shopify.dev/docs/apps/launch/protected-customer-data"
  generated_at: 2026-12-14T11:30:00Z
  model: claude-opus-4-7
---

## Co se mění

Nové custom apps (partner custom distribution i apps v Dev Dashboard pro vlastní organizaci), vytvořené **od 10. 12. 2026**, musí v Dev Dashboard **explicitně zažádat** o přístup k Protected customer data. Přístup se dělí na dva levely:

- **Level 1** — přístup k objektům customer a order.
- **Level 2** — přístup ke konkrétním polím: jméno, email, telefon, adresa (Level 1 je prerekvizita).

## Co funguje dál

- **Custom apps vytvořené před 10. 12. 2026** — nedotčené, stávající přístup zachován.
- **Public apps** — proces beze změny (request + submit for review).
- **Platí pro všechny API verze** — není to jen pro 2027-01.

## Co se stane bez enablovaného access

API vrátí **access denied error** na jakýkoliv read request na customer/order data.

## Jak povolit access

Postup pro vývojáře custom app:

1. Dev Dashboard → vyberte app.
2. **Settings → Access requests**.
3. V sekci **Protected customer data access** klik **Manage**.
4. Vyberte potřebné levely/pole.
5. **Request access** — Shopify povolí **okamžitě, bez review**.

Pokud app už přístup měla (vytvořená před 10. 12.), stránka ukáže **"Included by default"**.

**Doporučení:** Povolte jen levely a pole, které app opravdu potřebuje. Minimalizuje to dopad, pokud by se token app kompromitoval.

## Dopad pro nás

**Agentury:**
- Při zakládání nové custom app pro merchanta po 10. 12. musíte v Dev Dashboard enablovat Protected customer data access, jinak API vrátí access denied.
- Je to jednoklik v Dev Dashboard bez review — minimální overhead.

**Obchodníci:**
- Žádný přímý dopad. Pokud ale u nové integrace uvidíte "app nemůže číst zákazníky", kontaktujte agenturu — pravděpodobně zapomněli request access.

## Použití v Integrátoru

Pokud bude Integrátor po 10. 12. 2026 nasazen jako nová custom app pro merchanta, bude potřeba při setupu v Dev Dashboard explicitně zažádat o Protected customer data access. Existující instance nejsou dotčené. Souvisí s [Service account tokeny breaking change z 8. 12.](service-account-tokens-no-longer-return-client-secret.md).
