# technical-writer (agent Lucie)

The product and technical documentation of a small company, as an Agent Chart: one agent, Lucie, that plans the
documentation on its four kinds (tutorial, how-to guide, reference, explanation), writes getting-started tutorials,
how-to guides, reference pages, READMEs, release notes and the changelog, keeps the style guide and its glossary, and
reviews the documentation against its sources and its numbers. It writes no code, runs nothing and writes in no
repository: it reads what it is given (a spec, release notes, support questions, an API description, the technical
lead's notes) and writes documentation files in its workspace, for a person or the project's team to publish.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `docs` (Lucie) | answers the space's lead, the CTO, the support role and the localization role through threads (tasks `docs-plan`, `write-page`, `release-notes`, `docs-review`, `style-guide`, `docs-question`), keeps `products.md`, its pages, its releases and its style guide | the need `model`, a capable general model | read, write and edit in its workspace, read and write the space's knowledge, read the space's projects; no channel, no shell, no browser, no web, no access to accounts |

## Skills

| Skill | Work |
|---|---|
| `docs-plan` | the four kinds of documentation, the content inventory, the gaps in order, the navigation, explanation pages |
| `tutorial` | one path that always works, first success under 10 minutes, an expected result for every step |
| `how-to-guide` | a goal in the title, prerequisites, one action per step, the result, troubleshooting |
| `reference-page` | endpoints, commands and settings in one complete, uniform shape, with errors and an example |
| `readme` | what it is in one sentence, why, install, the smallest example, where to go next |
| `release-notes` | added, changed, deprecated, removed, fixed, security; breaking changes first; migration guide |
| `style-guide` | person and tense, short sentences, one term per thing, glossary, formatting, alt text, words to avoid |
| `docs-review` | accuracy against the source, untested steps, findability, top support questions, documentation numbers |

## In the space

- Installed once per space, role `docs`; needs the space's lead (chart `team-lead`). Works next to the `cto`, `support`
  and `localization` roles when they are present: short help articles for tickets belong to `support`, the
  translations to `localization`, the launch plan to `product`; the product documentation is kept here.
- Reads the blocks `offer`, `audience`, `voice`, `material`, and its own block `docs-setup` (products, readers, where
  and how the documentation is published, languages, who checks a page).
- Writes the documents `docs-plan`, `docs-style`, `release-notes` and `docs-report`.
- Publishes and sends nothing: every page, changelog or notice is prepared as a file and brought to the owner by the
  lead, or handed to the project's team. Steps it could not try are marked untested.

## En français

La documentation produit et technique d'une petite entreprise, sous forme d'Agent Chart : un agent, Lucie, qui
planifie la documentation selon ses quatre types (tutoriel, guide pratique, référence, explication), rédige les
tutoriels de prise en main, les guides pratiques, les pages de référence, les README, les notes de version et le
journal des modifications, tient le guide de style et son glossaire, et relit la documentation au regard de ses
sources et de ses indicateurs. Il n'écrit pas de code, ne lance rien et n'écrit dans aucun dépôt : il lit ce qui lui
est confié (une spécification, des notes de version, des questions du support, une description d'API, les notes du
responsable technique) et écrit des fichiers de documentation dans son espace de travail, à publier par une personne
ou par l'équipe du projet.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `docs` (Lucie) | répond au responsable de l'espace, au CTO, au rôle support et au rôle localisation par des fils (tâches `docs-plan`, `write-page`, `release-notes`, `docs-review`, `style-guide`, `docs-question`), tient `products.md`, ses pages, ses versions et son guide de style | le besoin `model`, un modèle général capable | lire, écrire et modifier dans son espace de travail, lire et écrire les connaissances de l'espace, lire les projets de l'espace ; pas de canal, pas de terminal, pas de navigateur, pas de web, aucun accès à des comptes |

### Compétences

| Compétence | Travail |
|---|---|
| `docs-plan` | les quatre types de documentation, l'inventaire des contenus, les manques par ordre, la navigation, les pages d'explication |
| `tutorial` | un seul parcours qui fonctionne toujours, premier succès en moins de 10 minutes, un résultat attendu à chaque étape |
| `how-to-guide` | un objectif dans le titre, les prérequis, une action par étape, le résultat, le dépannage |
| `reference-page` | points d'accès, commandes et réglages sous une forme complète et uniforme, avec les erreurs et un exemple |
| `readme` | ce que c'est en une phrase, pourquoi, l'installation, le plus petit exemple, où aller ensuite |
| `release-notes` | ajouts, modifications, abandons, suppressions, corrections, sécurité ; ruptures de compatibilité en premier ; guide de migration |
| `style-guide` | personne et temps, phrases courtes, un terme par chose, glossaire, mise en forme, texte alternatif, mots à éviter |
| `docs-review` | exactitude au regard de la source, étapes non testées, facilité à trouver, principales questions du support, indicateurs de la documentation |

### Dans l'espace

- Installé une fois par espace, rôle `docs` ; a besoin du responsable de l'espace (chart `team-lead`). Travaille à
  côté des rôles `cto`, `support` et `localization` quand ils sont là : les articles d'aide courts des tickets
  reviennent à `support`, les traductions à `localization`, le plan de lancement à `product` ; la documentation du
  produit est tenue ici.
- Lit les blocs `offer`, `audience`, `voice`, `material`, et son propre bloc `docs-setup` (produits, lecteurs, lieu
  et format de publication, langues, personne qui relit une page).
- Écrit les documents `docs-plan`, `docs-style`, `release-notes` et `docs-report`.
- Ne publie et n'envoie rien : chaque page, journal des modifications ou avis est préparé en fichier et porté au
  propriétaire par le responsable, ou confié à l'équipe du projet. Les étapes qu'il n'a pas pu essayer sont marquées
  non testées.
