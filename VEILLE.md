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

## 2026-12-01

### Changements depuis le 2026-10-14

- **Anthropic – status line** (officiel) : la doc officielle de la status
  line décrit désormais, en plus de `rate_limits.five_hour` et
  `rate_limits.seven_day`, un objet `rate_limits.spend_limit`
  (`used_percentage`, `resets_at`, puis `used_usd`, `limit_usd`, `period`),
  réservé aux utilisateurs derrière une « Claude apps gateway » (v2.1.251+,
  champs en dollars v2.1.284+). Les plans cités sont maintenant Pro, Max et
  **Ultra**. Chaque fenêtre peut être absente indépendamment.
- **Anthropic – `claude setup-token`** (officiel) : la doc d'authentification
  le documente explicitement (token d'un an, variable
  `CLAUDE_CODE_OAUTH_TOKEN`, plan Pro/Max/Ultra/Team/Enterprise requis,
  ne permet ni Remote Control ni connecteurs claude.ai). Aucune mention de
  rejet. L'issue #28091 de février n'a pas pu être revérifiée.
- **Anthropic – politique OAuth** (officiel) : la page « Legal and
  compliance » indique que l'OAuth est destiné aux acheteurs d'abonnements
  pour un usage ordinaire de Claude Code et des applications Anthropic
  natives ; les développeurs de produits (Agent SDK compris) doivent
  utiliser une clé API ; Anthropic n'autorise pas à router des requêtes via
  les identifiants Free/Pro/Max/Ultra pour le compte d'utilisateurs. Cela
  confirme la restriction déjà notée ; l'ensemble des dates de la section
  précédente n'a pas été revérifié (sources secondaires).
- **Anthropic – absence de `rate_limits`** (secondaire, non vérifié) : une
  issue signalerait la disparition du champ en v2.1.138 (#60612). La page
  n'a pas pu être ouverte (domaine non autorisé) ; seul un extrait de
  recherche en fait état.
- **OpenAI** : aucun changement constaté. La PR #5302 est confirmée
  fusionnée le 2025-10-20 (officiel, GitHub). Le README `app-server` du dépôt
  `openai/codex` ne documente toujours pas `account/rateLimits/read` ; le
  schéma est annoncé instable (secondaire).
- **Mistral** (secondaire) : des extraits de recherche de la doc mentionnent
  des endpoints d'analytique `/analytics/lechat` et `/analytics/vibe` dans
  l'Admin API, et indiquent que l'Admin API est réservée aux offres
  Enterprise. Non vérifié : `docs.mistral.ai` n'était pas joignable depuis
  cet environnement.

### Synthèse

| Fournisseur | Endpoint web public pour l'usage d'abonnement | Voie programmatique la plus officielle | Accessible directement depuis le téléphone |
| ----------- | --------------------------------------------- | --------------------------------------- | ------------------------------------------ |
| Anthropic   | Non                                           | JSON de la status line Claude Code (`rate_limits`) | Non (relais via ordinateur)       |
| OpenAI      | Non                                           | `codex app-server` → `account/rateLimits/read` (non documenté officiellement) | Non (relais via ordinateur) |
| Mistral     | Non (Le Chat sans compteur)                   | Admin API (usage, analytique Le Chat/Vibe à confirmer) | Oui, mais clé admin, offre Enterprise ? |

### Anthropic (Claude Pro/Max)

- **Status line** (officiel) : `rate_limits.five_hour` et
  `rate_limits.seven_day` avec `used_percentage` (0-100) et `resets_at`
  (epoch en secondes). Présents pour Pro, Max, Ultra (ou derrière une
  gateway avec limite de dépense), seulement après la première réponse de
  la session ; chaque fenêtre peut manquer. Pas de limites par modèle.
- **`claude setup-token`** (officiel) : token d'un an pour CI/scripts,
  inférence seulement. Son usage pour interroger l'usage d'abonnement
  depuis une application tierce n'est pas vérifié et semble contraire à la
  politique ci-dessus.
- **Interfaces humaines** (officiel) : claude.ai Settings → Usage ;
  `/usage`, `/status`. Non revérifié ce mois-ci.
- **Admin API** (officiel, non revérifié) : organisations API uniquement.

### OpenAI (ChatGPT Plus/Pro, Codex)

- **`codex app-server`** (officiel pour l'existence de la PR #5302,
  secondaire pour le format) : `account/rateLimits/read` appelle le backend
  Codex ; champs `primary`/`secondary`, `usedPercent`, `resetsAt` rapportés
  par des sources tierces (burnrate, CodexBar), non confirmés par la doc.
- Interfaces humaines et Admin API `/v1/organization/costs` : non
  revérifiées.

### Mistral (Le Chat, Vibe)

- **Admin API** : l'endpoint `GET /api/admin/usage` de la section précédente
  n'a pas pu être revérifié. Des extraits évoquent `/analytics/lechat` et
  `/analytics/vibe`, ainsi que des quotas Vibe distincts des limites d'API
  (help.mistral.ai, non ouvert). Aucun compteur d'usage Le Chat
  grand public trouvé.

### Limites de cette vérification

`docs.mistral.ai`, `help.mistral.ai` et `claudeissues.com` n'étaient pas
résolus depuis l'environnement ; les points Mistral et l'issue #60612 reposent
sur des extraits de recherche.

### Sources

- [Claude Code – Status line](https://code.claude.com/docs/en/statusline) (officiel)
- [Claude Code – Authentication](https://code.claude.com/docs/en/authentication) (officiel)
- [Claude Code – Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) (officiel)
- [GitHub openai/codex PR #5302](https://github.com/openai/codex/pull/5302) (officiel)
- [README codex app-server](https://raw.githubusercontent.com/openai/codex/main/codex-rs/app-server/README.md) (officiel)
- [Issue #60612 – rate_limits absent en v2.1.138](https://claudeissues.com/issue/60612-statusline-hook-payload-no-longer-includes-rate-limits-field-v2-1-138) (secondaire, non ouvert)
- [The Register – Anthropic clarifies third-party ban](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access) (secondaire)
- [Mistral – Usage metrics](https://docs.mistral.ai/admin/admin-api/usage-metrics) (officiel, non ouvert)
- [Mistral help – article 698531](https://help.mistral.ai/en/articles/698531) (officiel, non ouvert)
