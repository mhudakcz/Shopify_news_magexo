---
date: 2026-12-08
title: "Service account tokeny už nevrací client secret — breaking pro CI/CD a agenty"
title_en: "Service account tokens can no longer read an app's client secret"
slug: service-account-tokens-no-longer-return-client-secret
zdroj: https://shopify.dev/changelog/posts/service-account-tokens-no-longer-receive-app-client-secrets
shrnuto_dne: 2026-12-09
kategorie: [cli, breaking-change, action-required, security]
api_oblast: shopify-cli
nalehavost: vysoka
customer_facing: false
ucinnost_od: 2026-12-08
pouzivame_v_integratoru: ne
dukaz_integratoru: "Jde o Shopify CLI service-account autentizaci pro app deploy/dev workflow. Integrátor ke Shopify CLI nepoužívá service account tokeny — běží jako serverová služba s Admin API tokenem pro konkrétní obchod. Žádný code-change."
dotcene_klienty: []
souvisejici: []
tldr: "Od 8. 12. 2026 service account tokeny s restricted app access už nedostanou app client secret ani credentials refresh token. CLI příkazy jako app execute, app bulk, app dev, app graphiql a webhook trigger bez --client-secret selžou. Oprava: upgrade na Shopify CLI 5.1 (nebo 4.9.6 na 4.x), pro webhook trigger předat --client-secret, lokálně shopify auth login, od CLI 5.2 použít proměnnou SHOPIFY_CLI_APP_CLIENT_SECRET. Developer accounty přihlášené klasicky nejsou dotčené."
tagy: [shopify-cli, service-account, breaking, security, action-required]
zdroj_kanal: dev-changelog
kontext:
  background: |
    Shopify ze dne 8. 12. 2026 omezuje, co service account token s restricted app access dokáže. Tyto tokeny (`SHOPIFY_SERVICE_ACCOUNT_TOKEN`, dřívější `SHOPIFY_APP_AUTOMATION_TOKEN`) používají agentury a CI pipelines pro bezobslužné spouštění Shopify CLI příkazů.

    Od tohoto data token **nedostane** app client secret ani credentials refresh token, a Shopify odmítne pokusy o změnu credentials nebo public key vedené přes tyto tokeny. V praxi selžou příkazy `shopify app execute`, `shopify app bulk execute/status/cancel`, `app webhook trigger` bez explicitního `--client-secret`, `app dev` pro apps s web procesem a `app graphiql`.

    Nadále fungují: `app deploy`, `app release`, `app versions list`. Signed-in developer accounty (lokálně přihlášený vývojář přes `shopify auth login`) nejsou dotčené.

    **Oprava:**
    - Upgrade na Shopify CLI **5.1** (nebo **4.9.6** v řadě 4.x).
    - Pro webhook trigger předat `--client-secret` jako argument.
    - Pro lokální dev použít `shopify auth login` místo service account tokenu.
    - Od CLI **5.2** lze client secret předat přes env proměnnou `SHOPIFY_CLI_APP_CLIENT_SECRET`.
  zdroje:
    - title: "Shopify: Service account tokens can no longer read an app's client secret"
      url: "https://shopify.dev/changelog/posts/service-account-tokens-no-longer-receive-app-client-secrets"
  generated_at: 2026-12-09T10:15:00Z
  model: claude-opus-4-7
---

## Co se mění

Od **8. 12. 2026** service account tokeny se Shopify App restrictions už **nedostanou**:
- app client secret
- credentials refresh token

Pokusy o změnu credentials nebo public key přes tyto tokeny Shopify odmítne.

## Co selže

- `shopify app execute`
- `shopify app bulk execute` / `status` / `cancel`
- `app webhook trigger` **bez** `--client-secret`
- `app dev` (pro apps s web procesem)
- `app graphiql`

## Co funguje dál

- `app deploy`
- `app release`
- `app versions list`
- Lokální vývoj přes `shopify auth login` (developer account).

## Oprava

1. **Upgrade Shopify CLI** na 5.1 (`npm install -g @shopify/cli@5.1`) nebo 4.9.6 v řadě 4.x.
2. Pro **webhook trigger** vždy předávat `--client-secret <...>`.
3. Pro lokální dev přepnout na signed-in developer flow (`shopify auth login`).
4. Od **CLI 5.2** je dostupná env proměnná `SHOPIFY_CLI_APP_CLIENT_SECRET` — doporučený způsob pro CI.

## Dopad pro nás

**Pro agentury s CI/CD:**
- Pipelines, které volají `app execute/bulk/dev/graphiql` přes service account token, **okamžitě selžou**. Nutný upgrade CLI a předání client secretu jinou cestou.
- Pipeline pro `app deploy` / `app release` funguje dál beze změny.

**Pro majitele obchodů:**
- Nic na straně storu. Breaking je pouze dev tooling.

## Použití v Integrátoru

Ne. Integrátor nepoužívá Shopify CLI, běží jako samostatná serverová služba s Admin API tokenem pro konkrétní obchod.
