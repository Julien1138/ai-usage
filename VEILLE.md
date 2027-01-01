# Veille : accès à l'usage des abonnements IA

Suivi daté des moyens de consulter l'usage d'un abonnement (pas de la
facturation API) chez Anthropic, OpenAI et Mistral. Ajouter une nouvelle
section datée à chaque vérification plutôt que de réécrire les précédentes.

Statut des sources : **officiel** (doc ou code du fournisseur),
**secondaire** (blog, guide tiers, issue GitHub).

## 2026-10-14

Contexte : on m'a signalé « Oauth for claude doesn't exist anymore. Use the
api ». Recherches web uniquement, rien testé.

### Synthèse

| Fournisseur | Endpoint web public pour l'usage d'abonnement | Voie programmatique la plus officielle | Accessible directement depuis le téléphone |
| ----------- | --------------------------------------------- | --------------------------------------- | ------------------------------------------ |
| Anthropic   | Non                                           | JSON de la status line Claude Code      | Non (relais via ordinateur)                |
| OpenAI      | Non                                           | `codex app-server` → `account/rateLimits/read` | Non (relais via ordinateur)         |
| Mistral     | Non (Le Chat sans compteur)                   | Admin API `/usage` (montant consommé)   | Oui, mais clé admin                        |

### Anthropic (Claude Pro/Max)

- **Restriction des tokens OAuth** (secondaire) :
  - 2026-01-09 : blocage serveur des tokens d'abonnement hors Claude Code
    (« This credential is only authorized for use with Claude Code »).
  - 2026-02-19 : les CGU Claude Code interdisent l'usage des tokens OAuth
    Free/Pro/Max dans un autre produit.
  - ~2026-02-20 : tokens `claude setup-token` (`sk-ant-oat01-`) rejetés selon
    l'issue #28091 (« OAuth authentication is currently not supported »).
  - 2026-04-04 : extension annoncée à tous les outils tiers.
  - Méthode actuelle de l'app (sonde `/v1/messages` + `anthropic-beta:
    oauth-2025-04-20`) concernée. État technique à vérifier avec un vrai
    token.
- **Interfaces humaines** (officiel) : claude.ai Settings → Usage ;
  `/usage`, `/status` dans Claude Code.
- **Status line Claude Code** (secondaire, ajout attribué à la v2.1.80) :
  `rate_limits.five_hour` et `rate_limits.seven_day`, chacun avec
  `used_percentage` (0-100) et `resets_at` (epoch). Présent seulement pour
  Pro/Max et après la première réponse de la session. Absences signalées
  (#40094, #45133). Limites hebdomadaires par modèle non exposées.
- **Admin API** (officiel) : `/v1/organizations/usage_report/messages`,
  `/v1/organizations/cost_report`, clé `sk-ant-admin`. Organisations API
  uniquement, ne couvre pas les abonnements.
- Les en-têtes `anthropic-ratelimit-*` obtenus avec une clé API
  reflètent les limites API, pas l'abonnement.

### OpenAI (ChatGPT Plus/Pro, Codex)

- **Interfaces humaines** (officiel) : chatgpt.com/codex/settings/usage ;
  `/status` dans Codex.
- **`codex app-server`** (secondaire ; commit upstream #5302) : méthode
  JSON-RPC `account/rateLimits/read` après `initialize`. Réponse
  `rateLimits.primary` (5 h) et `rateLimits.secondary` (hebdo), avec
  `usedPercent` et `resetsAt`. Utilise la connexion ChatGPT locale. Durée
  de la fenêtre primaire à lire dans la réponse (sources divergentes).
- **Admin API** (officiel) : `/v1/organization/costs`, clé admin
  (Owners). Facturation API uniquement.
- Pro : pas de limite 5 h selon certaines sources, limite hebdomadaire
  maintenue.

### Mistral (Le Chat, Vibe)

- **Le Chat Pro** (secondaire) : « illimité » sous fair-use non publié
  (~6× Free). Aucun compteur d'usage trouvé.
- **Admin API** (officiel) :
  `GET https://console.mistral.ai/api/admin/usage`, en-tête `x-api-key`
  (clé admin créée dans le Backoffice). Consommation mensuelle par
  catégorie, dont `vibe_usage`. `/spend-limit` pour le plafond mensuel.
- **API d'inférence** (officiel/secondaire) : en-têtes de rate limit
  (`X-RateLimit-Remaining` selon la doc, `ratelimitbysize-*` selon un
  guide tiers). Limites API, pas l'abonnement.
- Aucune commande `vibe` affichant le budget restant trouvée.

### Sources

- [GIGAZINE – Anthropic bans third-party subscription authentication](https://gigazine.net/gsc_news/en/20260220-anthropic-third-party-block/)
- [GitHub #28091 – OAuth tokens disabled for third-party apps](https://github.com/anthropics/claude-code/issues/28091)
- [WinBuzzer – Anthropic Bans Claude Subscription OAuth](https://winbuzzer.com/2026/02/19/anthropic-bans-claude-subscription-oauth-in-third-party-apps-xcxwbn/)
- [Decode the Future – Anthropic Blocks Third-Party Tools](https://decodethefuture.org/en/anthropic-blocks-third-party-tools/)
- [Use Claude Code with your Pro or Max plan](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan)
- [wmedia.es – Usage limit in status line](https://wmedia.es/en/tips/claude-code-usage-limit-status-line)
- [GitHub #40094](https://github.com/anthropics/claude-code/issues/40094) · [GitHub #45133](https://github.com/anthropics/claude-code/issues/45133)
- [Per-model weekly limits request](https://claudeissues.com/issue/73770-statusline-expose-per-model-weekly-rate-limits-opus-sonnet-fable-to-the-status-l)
- [Anthropic Usage and Cost API](https://platform.claude.com/docs/en/build-with-claude/usage-cost-api)
- [Ian Paterson – Tracking Claude/Codex/Gemini quotas](https://ianlpaterson.com/blog/tracking-claude-codex-gemini-quotas-from-one-script/)
- [Codex commit #5302 – read rate limits API](https://forge.lthn.ai/core/core-agent-ide/commit/5c680c6587e5a2c3e65b8b7b45c9df52c69bc8a6)
- [OpenAI Help – Managing usage in Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)
- [Harness – OpenAI cost integration](https://developer.harness.io/cloud-cost-management/integrations/ai-providers/openai.md)
- [Mistral Admin API – Usage metrics](https://docs.mistral.ai/admin/admin-api/usage-metrics)
- [Mistral – Usage and limits](https://docs.mistral.ai/admin/billing-usage/usage-limits)
- [ailimit.watch – Le Chat limits](https://ailimit.watch/tools/mistral/)

## 2027-01-01

Vérification par recherches web uniquement, rien testé avec un vrai compte.
`docs.mistral.ai` et `developers.openai.com` n'étaient pas joignables depuis
l'environnement de la veille (hôtes hors de la liste réseau autorisée) : les
points Mistral et OpenAI reposent donc sur des résultats de recherche, pas sur
une lecture directe des pages officielles.

**Changements depuis le 2026-10-14**

- **Status line Claude Code : passage de secondaire à officiel.** La page
  officielle de la doc (code.claude.com/docs/en/statusline) documente
  désormais `rate_limits.five_hour` et `rate_limits.seven_day`
  (`used_percentage` 0-100, `resets_at` en epoch secondes). Présence :
  abonnés Pro, Max et Ultra, après la première réponse API de la session ;
  chaque fenêtre peut être absente et disparaît une fois `resets_at` passé.
- **Nouveau : `rate_limits.spend_limit`** (derrière une « Claude apps
  gateway » avec plafond de dépense) : `used_percentage`, `resets_at`, et
  `used_usd`, `limit_usd`, `period` (optionnels). Hors abonnement grand public.
- **Page officielle « Legal and compliance » de Claude Code** : confirme par
  écrit que l'OAuth est réservé aux abonnés pour un usage ordinaire de Claude
  Code et des applications natives Anthropic, et que les tiers ne peuvent pas
  router des requêtes via des identifiants Free/Pro/Max/Ultra. Le statut des
  restrictions précédemment signalées passe donc de secondaire à officiel
  (principe ; dates précises toujours secondaires).
- Aucun changement constaté côté OpenAI et Mistral sur les points suivis.

### Synthèse

| Fournisseur | Endpoint web public pour l'usage d'abonnement | Voie programmatique la plus officielle | Accessible directement depuis le téléphone |
| ----------- | --------------------------------------------- | --------------------------------------- | ------------------------------------------ |
| Anthropic   | Non                                           | JSON de la status line Claude Code (désormais documenté) | Non (relais via ordinateur)  |
| OpenAI      | Non                                           | `codex app-server` → `account/rateLimits/read` (non vérifié dans la doc officielle) | Non (relais via ordinateur) |
| Mistral     | Non (Le Chat/Vibe sans compteur trouvé)       | Admin API `/usage` (montant consommé)   | Oui, mais clé admin                        |

### Anthropic (Claude Pro/Max)

- **Politique OAuth** (officiel pour le principe) : la page Legal and
  compliance de Claude Code réserve l'OAuth aux abonnés et interdit aux
  développeurs tiers de proposer la connexion Claude.ai ou de router des
  requêtes via des identifiants d'abonnement ; l'application de ces règles
  peut se faire sans préavis. Les dates d'application (2026-01-09,
  2026-02-19, ~2026-02-20, 2026-04-04) restent **secondaires**. Les jetons
  `claude setup-token` (`sk-ant-oat01-`) rejetés hors Claude Code : rapporté
  par l'issue #28091 (secondaire). Non retesté ; l'état technique de la sonde
  `/v1/messages` avec `anthropic-beta: oauth-2025-04-20` reste à vérifier avec
  un vrai token.
- **Status line Claude Code** (officiel) : voir ci-dessus. L'attribution du
  champ à la v2.1.80 reste secondaire (issue de doc). Un rapport isolé
  (secondaire) signale une absence sur la v2.1.96 ; limites hebdomadaires par
  modèle non exposées (non trouvé dans la doc).
- **Interfaces humaines** (officiel) : claude.ai Settings → Usage ; `/usage`,
  `/status` (non revérifié cette fois).
- **Admin API** (officiel, non revérifié) : usage/cost report, organisations
  API uniquement, ne couvre pas les abonnements.

### OpenAI (ChatGPT Plus/Pro, Codex)

- **`codex app-server` → `account/rateLimits/read`** (secondaire) : confirmé
  par la PR upstream #5302 (octobre 2025) et des projets tiers ; réponse
  `rateLimits.primary` (5 h) et `rateLimits.secondary` (hebdo) avec
  `usedPercent` et `resetsAt`. Une source indique un délai d'environ 500 ms
  nécessaire après le handshake. Je n'ai **pas** pu lire la doc officielle
  (developers.openai.com inaccessible) ; schéma décrit comme instable.
- **Interfaces humaines, Admin API, limite Pro** : non revérifiés cette fois.

### Mistral (Le Chat / Vibe)

- **Naming** (secondaire) : des sources rapportent que Le Chat a été renommé
  « Vibe » en mai 2026. Non vérifié sur un site officiel.
- **Le Chat Pro** (officiel via centre d'aide, relayé par recherche) : limites
  exprimées en multiples du Free (messages jusqu'à 6×, recherches web 5×,
  images 40×), « indicatives », fair use ; aucune valeur absolue ni compteur
  trouvé. Poursuite possible en pay-as-you-go aux tarifs API selon des
  sources tierces.
- **Admin API** (officiel, via résultats de recherche, page non lue) :
  `GET /v1/admin/usage` (mois/année, catégories dont `vibe_usage`),
  `/v1/admin/spend-limit`, `/v1/admin/rate-limit`, et des endpoints
  d'analytics (`/v1/admin/analytics/lechat/...`, `vibe/...`). Point à
  vérifier : la base d'URL diffère selon les pages (`api.mistral.ai/v1/admin`
  vs `console.mistral.ai/api/admin`), et une source indique un accès réservé
  aux offres Enterprise.
- Aucune commande `vibe` affichant le budget restant trouvée.

### Sources

- [Claude Code – Customize your status line](https://code.claude.com/docs/en/statusline) (officiel)
- [Claude Code – Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) (officiel)
- [GitHub #28091 – OAuth tokens disabled for third-party apps](https://github.com/anthropics/claude-code/issues/28091)
- [GitHub #45133](https://github.com/anthropics/claude-code/issues/45133)
- [Doc issue – status line missing rate_limits](https://claudeissues.com/issue/36383-docs-status-line-docs-missing-rate-limits-field-for-claude-ai-usage-windows)
- [The Register – Anthropic clarifie l'interdiction](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)
- [WinBuzzer – Anthropic Bans Claude Subscription OAuth](https://winbuzzer.com/2026/02/19/anthropic-bans-claude-subscription-oauth-in-third-party-apps-xcxwbn/)
- [Codex PR #5302 – read rate limits API](https://github.com/openai/codex/pull/5302)
- [burnrate – provider Codex](https://docs.rs/crate/burnrate/0.1.1/source/src/providers/codex.rs)
- [Ian Paterson – Tracking Claude/Codex/Gemini quotas](https://ianlpaterson.com/blog/tracking-claude-codex-gemini-quotas-from-one-script/)
- [Mistral – Usage metrics (Admin API)](https://docs.mistral.ai/admin/admin-api/usage-metrics) (non lu : hôte inaccessible)
- [Mistral – Usage and limits](https://docs.mistral.ai/admin/billing-usage/usage-limits) (non lu)
- [Mistral help – Limitations of Le Chat Pro](https://help.mistral.ai/en/articles/268866-are-there-limitations-using-le-chat-pro)
- [The Decoder – Mistral rebrands Le Chat as Vibe](https://the-decoder.com/mistral-rebrands-lechat-as-vibe-betting-its-chatbots-future-is-as-a-full-blown-work-agent/)
