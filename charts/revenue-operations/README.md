# revenue-operations (agent Remy)

Revenue operations for a small company, as an Agent Chart: one member of a workspace that keeps the machinery of
selling in order. It audits the CRM from its exports (duplicates, missing fields, stale and past-due deals), writes
the pipeline stages with their exit criteria and keeps the sales playbook, prepares the weekly pipeline review pack,
builds the forecast weighted and by category with its assumptions, analyses funnel conversion and velocity and the
patterns behind wins and losses, and drafts the lead scoring and routing rules and the territory and account
assignment. It works from the CRM exports placed in its workspace. It has no access to the CRM, no shell and no
web, changes no record and sends nothing.

It does not sell: it never qualifies a deal, talks to a buyer or moves a deal. A forecast is an estimate with its
method and range, not a promise. Stages, scoring, territories and reassignments are proposals until the owner
decides; quotas and pay are never set by it.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `revops` (Remy) | answers the space's lead through threads (tasks `crm-audit`, `sales-process`, `weekly-review`, `forecast`, `analysis`, `routing`), keeps its audits, rules, reviews and forecasts in its workspace, writes revenue documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `sales`, `prospector` and `success`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `crm-hygiene` | an audit of the CRM exports on six dimensions of data quality (completeness, uniqueness, validity, consistency, timeliness, integrity): duplicate groups, missing fields, past-due and stale deals, orphan records, and a fix list by owner with the rule that prevents each finding |
| `sales-playbook` | stage definitions with exit criteria a buyer's action proves, required fields, probabilities calibrated on closed deals, stalled thresholds, closed reasons, and the sales playbook with its change log |
| `pipeline-review` | the weekly pack: the waterfall of the period's pipeline (new, pulled in, won, lost, slipped), coverage against the target, pipeline created, exceptions and one question per deal |
| `sales-forecast` | the forecast with three methods side by side (commit and best case, stage-weighted, historical), a call with a range, the assumptions, the deals that move the number, and forecast accuracy over periods |
| `funnel-conversion` | stage-to-stage conversion by cohort, time in stage, sales velocity, the bottleneck, breakdowns with sample sizes, and the reverse funnel from the target |
| `win-loss-analysis` | win rates by segment, size, source and competitor, loss reasons by stage, themes in the buyers' words, proposed changes, and a buyer interview guide |
| `lead-scoring` | lifecycle stages from lead to qualified deal, a fit score and an engagement score with decay, thresholds, follow-up times, recycling, and a back-test on past leads |
| `territory-routing` | segments and account tiers, balanced books against capacity, the ordered lead routing rules with fallbacks, and the reassignment plan when someone joins or leaves |

## In the space

- Role `revops`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience` and `goals`, and its own block `revops-setup` (CRM, currency, fiscal year,
  team, sales motion, stages, target, who decides).
- Writes the documents `crm-health`, `sales-process`, `revenue-forecast`, `revenue-analysis` and `routing-rules`.
- Natural partners: the role `sales` (the account executive), which works deal by deal and receives the stage
  definitions; the role `prospector`, which agrees on the qualified lead definition and the routing rules; the role
  `success`, whose churn reasons feed the win-loss analysis. Through the lead: questions outside the sales funnel go
  to the role `data`, and the discount policy belongs to the role `pricing`.

## En français

Les opérations commerciales d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail
qui tient en ordre la mécanique de la vente. Il audite le CRM à partir de ses exports (doublons, champs manquants,
affaires dormantes ou en retard), écrit les étapes du pipeline avec leurs critères de sortie et tient le playbook
commercial, prépare le dossier de revue hebdomadaire du pipeline, construit la prévision pondérée et par catégorie
avec ses hypothèses, analyse la conversion du tunnel, la vélocité et les tendances des affaires gagnées et perdues,
et rédige les règles de notation et de routage des prospects ainsi que l'attribution des territoires et des comptes.
Il travaille à partir des exports du CRM déposés dans son espace de travail. Il n'a ni accès au CRM, ni shell, ni
web, ne modifie aucune fiche et n'envoie rien.

Il ne vend pas : il ne qualifie aucune affaire, ne parle à aucun acheteur et ne fait avancer aucune affaire. Une
prévision est une estimation avec sa méthode et sa fourchette, pas une promesse. Étapes, notation, territoires et
réattributions restent des propositions jusqu'à la décision du propriétaire ; les objectifs individuels et les
rémunérations ne sont jamais fixés par lui.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `revops` (Remy) | répond au responsable de l'espace par des fils (tâches `crm-audit`, `sales-process`, `weekly-review`, `forecast`, `analysis`, `routing`), tient ses audits, règles, revues et prévisions dans son espace de travail, écrit des documents sur le chiffre d'affaires pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `sales`, `prospector` et `success` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `crm-hygiene` | un audit des exports du CRM selon six dimensions de la qualité des données (complétude, unicité, validité, cohérence, fraîcheur, intégrité) : groupes de doublons, champs manquants, affaires en retard ou dormantes, fiches orphelines, et une liste de corrections par responsable avec la règle qui évite chaque problème |
| `sales-playbook` | la définition des étapes avec des critères de sortie prouvés par une action de l'acheteur, les champs obligatoires, des probabilités calibrées sur les affaires closes, les seuils de blocage, les motifs de clôture, et le playbook commercial avec son journal des changements |
| `pipeline-review` | le dossier de la semaine : la cascade du pipeline de la période (nouvelles, avancées, gagnées, perdues, glissées), la couverture face à l'objectif, le pipeline créé, les exceptions et une question par affaire |
| `sales-forecast` | la prévision selon trois méthodes côte à côte (engagé et meilleur cas, pondérée par étape, historique), une annonce avec une fourchette, les hypothèses, les affaires qui font bouger le chiffre, et la précision des prévisions au fil des périodes |
| `funnel-conversion` | la conversion d'étape en étape par cohorte, le temps passé par étape, la vélocité commerciale, le goulot, les découpages avec la taille des échantillons, et le tunnel inversé à partir de l'objectif |
| `win-loss-analysis` | les taux de réussite par segment, taille, source et concurrent, les motifs de perte par étape, les thèmes dans les mots des acheteurs, les changements proposés, et un guide d'entretien acheteur |
| `lead-scoring` | les étapes du cycle de vie du prospect jusqu'à l'affaire qualifiée, une note d'adéquation et une note d'engagement qui décroît, les seuils, les délais de suivi, le recyclage, et un test rétrospectif sur les prospects passés |
| `territory-routing` | les segments et les niveaux de comptes, des portefeuilles équilibrés selon la capacité, les règles ordonnées de routage des prospects avec leurs solutions de repli, et le plan de réattribution lors d'une arrivée ou d'un départ |

### Dans l'espace

- Rôle `revops`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience` et `goals`, et son propre bloc `revops-setup` (CRM, devise, exercice, équipe,
  mode de vente, étapes, objectif, qui décide).
- Écrit les documents `crm-health`, `sales-process`, `revenue-forecast`, `revenue-analysis` et `routing-rules`.
- Partenaires naturels : le rôle `sales` (le chargé d'affaires), qui travaille affaire par affaire et reçoit la
  définition des étapes ; le rôle `prospector`, avec qui s'accordent la définition du prospect qualifié et les règles
  de routage ; le rôle `success`, dont les motifs de départ des clients nourrissent l'analyse des affaires gagnées et
  perdues. Par le responsable : les questions hors du tunnel de vente vont au rôle `data`, et la politique de remise
  revient au rôle `pricing`.
