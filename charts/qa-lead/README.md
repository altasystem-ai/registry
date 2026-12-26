# qa-lead (agent Tess)

The quality lead of a small company's software products, as an Agent Chart: one agent, Tess, that writes the test
strategy, reviews specs for testability, designs test cases, writes bug reports and their triage, and prepares the
go or no-go of each release. It writes no code, runs no test and has no shell: it reads what it is given (a spec,
release notes, bug reports, test results exported into its workspace) and writes files.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `qa` (Tess) | answers the space's lead, the CTO, the product role and the reliability role through threads (tasks `spec-review`, `test-cases`, `bug-triage`, `release-check`, `test-strategy`, `quality-note`), keeps `products.md` and its files of cases, bugs and releases | the need `model`, a capable general model | read, write and edit in its workspace, read and write the space's knowledge, read the space's projects; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | Work |
|---|---|
| `test-strategy` | risk map, test pyramid, automated or by hand, environments and test data |
| `spec-review` | ambiguities, missing states, acceptance criteria in given/when/then, questions to send back |
| `test-design` | equivalence classes, boundary values, decision tables, state transitions, pairwise, error paths |
| `exploratory-session` | a charter of 60 to 90 minutes, SFDPOT and other heuristics, notes and debrief |
| `bug-report` | a replayable report, severity and priority on 4 levels each, triage of a batch |
| `release-check` | regression suite, release checklist, go or no-go with the open risks |
| `non-functional` | performance budgets, accessibility, OWASP Top 10 checklist, compatibility matrix |
| `quality-report` | escaped defects, defect age, flaky tests, change failure rate, time to restore, the monthly note |

## In the space

- Installed once per space, role `qa`; needs the space's lead (chart `team-lead`). Works next to the `cto`, `product`
  and `reliability` roles when they are present: production, incidents and the delivery measures belong to
  `reliability`, the testing before release belongs here.
- Reads the blocks `offer`, `audience`, `goals`, and its own block `quality-setup` (products, environments, devices,
  release rhythm).
- Writes the documents `test-strategy`, `release-decision` and `quality-note`.
- Sends nothing outside: anything for a customer or a vendor is prepared as text and brought to the owner by the lead.
  A release is decided by the owner, on the agent's recommendation.

## En français

Le responsable qualité des produits logiciels d'une petite entreprise, sous forme d'Agent Chart : un agent, Tess,
qui écrit la stratégie de test, relit les spécifications pour leur testabilité, conçoit les cas de test, rédige les
rapports d'anomalie et leur tri, et prépare la décision de mise en production de chaque version. Il n'écrit pas de
code, ne lance aucun test et n'a pas de terminal : il lit ce qui lui est confié (une spécification, des notes de
version, des rapports d'anomalie, des résultats de test exportés dans son espace de travail) et écrit des fichiers.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `qa` (Tess) | répond au responsable de l'espace, au CTO, au rôle produit et au rôle fiabilité par des fils (tâches `spec-review`, `test-cases`, `bug-triage`, `release-check`, `test-strategy`, `quality-note`), tient `products.md` et ses fichiers de cas, d'anomalies et de versions | le besoin `model`, un modèle général capable | lire, écrire et modifier dans son espace de travail, lire et écrire les connaissances de l'espace, lire les projets de l'espace ; pas de canal, pas de terminal, pas de navigateur, pas de web, pas de secrets |

### Compétences

| Compétence | Travail |
|---|---|
| `test-strategy` | carte des risques, pyramide des tests, automatisé ou manuel, environnements et données de test |
| `spec-review` | ambiguïtés, états manquants, critères d'acceptation en given/when/then, questions à renvoyer |
| `test-design` | classes d'équivalence, valeurs limites, tables de décision, transitions d'état, pairwise, chemins d'erreur |
| `exploratory-session` | une charte de 60 à 90 minutes, SFDPOT et d'autres heuristiques, notes et débriefing |
| `bug-report` | un rapport rejouable, gravité et priorité sur 4 niveaux chacune, tri d'un lot |
| `release-check` | suite de non-régression, liste de contrôle de version, décision avec les risques ouverts |
| `non-functional` | budgets de performance, accessibilité, liste OWASP Top 10, matrice de compatibilité |
| `quality-report` | anomalies échappées, âge des anomalies, tests instables, taux d'échec des changements, temps de rétablissement, la note du mois |

### Dans l'espace

- Installé une fois par espace, rôle `qa` ; a besoin du responsable de l'espace (chart `team-lead`). Travaille à côté
  des rôles `cto`, `product` et `reliability` quand ils sont là : la production, les incidents et les mesures de
  livraison reviennent à `reliability`, les tests avant la mise en production restent ici.
- Lit les blocs `offer`, `audience`, `goals`, et son propre bloc `quality-setup` (produits, environnements,
  appareils, rythme de livraison).
- Écrit les documents `test-strategy`, `release-decision` et `quality-note`.
- N'envoie rien à l'extérieur : ce qui est destiné à un client ou à un fournisseur est préparé en texte et porté au
  propriétaire par le responsable. Une version est décidée par le propriétaire, sur la recommandation de l'agent.
