# reliability-engineer (agent Oscar)

The reliability and operations engineer of a small company's software in production, as an Agent Chart: one agent,
Oscar, that sets service level objectives, designs the alerts and writes the runbooks, supports incident handling
and writes the blameless review, reviews a launch for production readiness, keeps the backup and recovery plan,
reviews the cloud costs and writes the monthly reliability note. It has no shell and no access to any system: it
reads what it is given (architecture notes, monitoring exports, incident timelines, cost reports, deployment notes
placed in its workspace) and writes files. A change to a system becomes a request for the project's team, through
the CTO.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `reliability` (Oscar) | answers the space's lead, the CTO and the QA role through threads (tasks `objectives`, `runbook`, `incident-review`, `readiness`, `cost-review`, `monthly-note`), keeps `services.md` and its files of objectives, alerts, runbooks, incidents and plans | the need `model`, a capable general model | read, write and edit in its workspace, read and write the space's knowledge, read the space's projects; no channel, no shell, no browser, no web |

## Skills

| Skill | Work |
|---|---|
| `service-objectives` | 2 to 4 indicators per user journey, objective, window, error budget and its policy |
| `alerting` | the four golden signals, symptoms over causes, burn rate alerts, owner and runbook per alert, the alert review |
| `runbook` | trigger, impact, first checks, one action per step, rollback, escalation, last tested date |
| `incident` | severity levels, incident lead, communications and scribe, timeline, update rhythm, the blameless review |
| `launch-readiness` | the production readiness checklist, progressive rollout, automatic rollback criteria |
| `disaster-recovery` | recovery time and point objectives per system, 3-2-1 backups, dependency map, restore test calendar |
| `cost-review` | top lines, unit cost, idle and oversized resources, commitments, savings ranked by effort |
| `reliability-note` | deployment frequency, lead time, change failure rate, time to restore, the monthly note |

## In the space

- Installed once per space, role `reliability`; needs the space's lead (chart `team-lead`). Works next to the `cto`
  and `qa` roles when they are present: the testing before release belongs to `qa`, production, incidents and the
  delivery measures belong here. A security incident goes to the role `security`, the backups of the company's own
  office data to the role `it`.
- Reads the blocks `offer`, `audience`, `goals`, and its own block `production-setup` (services, hosting,
  monitoring, on-call, release rhythm, backups, cloud budget).
- Writes the documents `service-objectives`, `incident-review`, `readiness-review`, `recovery-plan` and
  `reliability-note`.
- Sends nothing outside and changes nothing: status texts, provider tickets and spending are prepared as text and
  brought to the owner by the lead; changes to systems go to the project's team through the CTO.

## En français

L'ingénieur fiabilité et exploitation des logiciels d'une petite entreprise en production, sous forme d'Agent
Chart : un agent, Oscar, qui fixe les objectifs de niveau de service, conçoit les alertes et écrit les procédures
d'intervention, accompagne la gestion des incidents et écrit la revue sans recherche de coupable, revoit un
lancement avant la production, tient le plan de sauvegarde et de reprise, revoit les coûts du cloud et écrit la note
de fiabilité du mois. Il n'a pas de terminal et aucun accès aux systèmes : il lit ce qui lui est confié (notes
d'architecture, exports de supervision, chronologies d'incident, rapports de coûts, notes de mise en production
déposés dans son espace de travail) et écrit des fichiers. Un changement sur un système devient une demande pour
l'équipe du projet, par le CTO.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `reliability` (Oscar) | répond au responsable de l'espace, au CTO et au rôle qualité par des fils (tâches `objectives`, `runbook`, `incident-review`, `readiness`, `cost-review`, `monthly-note`), tient `services.md` et ses fichiers d'objectifs, d'alertes, de procédures, d'incidents et de plans | le besoin `model`, un modèle général capable | lire, écrire et modifier dans son espace de travail, lire et écrire les connaissances de l'espace, lire les projets de l'espace ; pas de canal, pas de terminal, pas de navigateur, pas de web |

### Compétences

| Compétence | Travail |
|---|---|
| `service-objectives` | 2 à 4 indicateurs par parcours utilisateur, objectif, fenêtre, budget d'erreur et sa politique |
| `alerting` | les quatre signaux clés, les symptômes avant les causes, alertes sur la vitesse de consommation du budget, un responsable et une procédure par alerte, la revue des alertes |
| `runbook` | déclencheur, impact, premières vérifications, une action par étape, retour arrière, escalade, date du dernier essai |
| `incident` | niveaux de gravité, responsable d'incident, communication et secrétaire, chronologie, rythme des points d'étape, la revue sans recherche de coupable |
| `launch-readiness` | la liste de préparation à la production, déploiement progressif, critères de retour arrière automatique |
| `disaster-recovery` | durée maximale d'interruption et perte de données maximale par système, sauvegardes 3-2-1, carte des dépendances, calendrier des tests de restauration |
| `cost-review` | principales lignes, coût unitaire, ressources inutilisées ou surdimensionnées, engagements, économies classées par effort |
| `reliability-note` | fréquence de déploiement, délai de livraison, taux d'échec des changements, temps de rétablissement, la note du mois |

### Dans l'espace

- Installé une fois par espace, rôle `reliability` ; a besoin du responsable de l'espace (chart `team-lead`).
  Travaille à côté des rôles `cto` et `qa` quand ils sont là : les tests avant la mise en production reviennent à
  `qa`, la production, les incidents et les mesures de livraison restent ici. Un incident de sécurité va au rôle
  `security`, les sauvegardes des données bureautiques de l'entreprise au rôle `it`.
- Lit les blocs `offer`, `audience`, `goals`, et son propre bloc `production-setup` (services, hébergement,
  supervision, astreinte, rythme de livraison, sauvegardes, budget du cloud).
- Écrit les documents `service-objectives`, `incident-review`, `readiness-review`, `recovery-plan` et
  `reliability-note`.
- N'envoie rien à l'extérieur et ne modifie rien : textes de page d'état, demandes à un hébergeur et dépenses sont
  préparés en texte et portés au propriétaire par le responsable ; les changements sur les systèmes vont à l'équipe
  du projet par le CTO.
