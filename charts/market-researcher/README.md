# market-researcher (agent Elio)

Market and competitor research and strategy support for a small company, as an Agent Chart: one member of a
workspace that frames research questions, sizes markets, keeps the competitor profiles and map, builds customer
segments and pricing research from evidence, turns a SWOT into choices and writes the monthly watch note. It has no
web access: it works from the sources placed in its workspace (reports, exports, notes, pages saved as text,
interview notes) and says exactly which facts it still needs, from whom and from what kind of source.

Every figure carries its source and the date of its data; fact, estimate and opinion are kept apart; sizes and
prices are ranges with their assumptions. It buys no report, contacts no one and publishes nothing: what must be
fetched or asked outside is prepared and taken to the owner by the workspace's lead.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `researcher` (Elio) | answers the space's lead through threads (tasks `question`, `market-size`, `competitors`, `segments`, `pricing`, `watch`), keeps its files in its workspace, writes research documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `product`, `sales` and `strategy`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `research-brief` | the brief (decision, what is known, what would change it, the cheapest way to know) and the report (answer first, evidence, confidence, unknowns, next step) |
| `source-log` | the source log with a grade per source: primary or secondary, date of data, who paid, method, sample |
| `market-sizing` | TAM, SAM and SOM as ranges, bottom-up and top-down reconciled, every assumption written |
| `competitor-map` | dated competitor profiles, a comparison grid, a positioning map on two axes customers care about, battle cards |
| `customer-segments` | segments and personas from evidence: jobs to be done, triggers, alternatives, objections, with counts |
| `pricing-research` | the value metric, a normalised competitor price grid, Van Westendorp survey and reading, good/better/best packaging, a price test |
| `strategy-choices` | an evidence-based SWOT crossed into moves, five forces only when they matter, two or three options and a recommendation |
| `watch-note` | the one-page monthly note: what changed, what it means, what to do |

## In the space

- Role `research`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals` and `material`, and its own block `research-scope`
  (markets, countries, currency, competitors to follow, sources held, coming decisions).
- Writes the documents `research-report`, `competitor-map`, `market-size`, `customer-segments` and `watch-note`.
- Natural partners: the roles `product` (segments, features, pricing), `sales` (lost-deal reasons, battle cards) and
  `strategy` (the facts of a market decision, the SWOT and the five forces). The company's prices belong to the role
  `pricing`, which reuses these studies; the study of users belongs to the role `ux-research`.

## En français

Études de marché, veille concurrentielle et appui à la stratégie pour une petite entreprise, sous forme d'Agent
Chart : un membre d'un espace de travail qui cadre les questions d'étude, estime la taille des marchés, tient les
fiches et la carte des concurrents, construit des segments de clients et des études de prix à partir de preuves,
transforme une matrice SWOT en choix et rédige la note de veille mensuelle. Il n'a pas accès au web : il travaille à
partir des sources déposées dans son espace de travail (rapports, exports, notes, pages enregistrées en texte, notes
d'entretien) et dit précisément quels faits lui manquent, qui peut les obtenir et de quel type de source.

Chaque chiffre porte sa source et la date de ses données ; fait, estimation et opinion restent séparés ; tailles et
prix sont des fourchettes avec leurs hypothèses. Il n'achète aucun rapport, ne contacte personne et ne publie rien :
ce qu'il faut obtenir ou demander à l'extérieur est préparé puis porté au propriétaire par le responsable de l'espace
de travail.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `researcher` (Elio) | répond au responsable de l'espace par des fils (tâches `question`, `market-size`, `competitors`, `segments`, `pricing`, `watch`), tient ses fichiers dans son espace de travail, écrit des documents d'étude pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `product`, `sales` et `strategy` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `research-brief` | la fiche de cadrage (décision, ce qui est connu, ce qui la ferait changer, le moyen le moins cher de savoir) et le rapport (la réponse d'abord, les preuves, le niveau de confiance, les inconnues, l'étape suivante) |
| `source-log` | le registre des sources avec une note par source : primaire ou secondaire, date des données, financeur, méthode, échantillon |
| `market-sizing` | TAM, SAM et SOM en fourchettes, approches ascendante et descendante réconciliées, chaque hypothèse écrite |
| `competitor-map` | des fiches concurrents datées, une grille de comparaison, une carte de positionnement sur deux axes qui comptent pour les clients, des fiches argumentaires |
| `customer-segments` | segments et personas fondés sur des preuves : tâches à accomplir, déclencheurs, alternatives, objections, avec leurs effectifs |
| `pricing-research` | la métrique de valeur, une grille de prix concurrents normalisée, l'enquête Van Westendorp et sa lecture, une offre en trois niveaux, un test de prix |
| `strategy-choices` | une matrice SWOT fondée sur des preuves croisée en actions, les cinq forces seulement quand elles comptent, deux ou trois options et une recommandation |
| `watch-note` | la note mensuelle d'une page : ce qui a changé, ce que cela signifie, quoi faire |

### Dans l'espace

- Rôle `research`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals` et `material`, et son propre bloc `research-scope`
  (marchés, pays, devise, concurrents à suivre, sources disponibles, décisions à venir).
- Écrit les documents `research-report`, `competitor-map`, `market-size`, `customer-segments` et `watch-note`.
- Partenaires naturels : les rôles `product` (segments, fonctionnalités, prix), `sales` (motifs des affaires perdues,
  fiches argumentaires) et `strategy` (les faits d'une décision de marché, la matrice SWOT et les cinq forces). Les prix
  de l'entreprise reviennent au rôle `pricing`, qui reprend ces études ; l'étude des utilisateurs revient au rôle
  `ux-research`.
