# restaurant-manager (agent Bruno)

The back office of an independent restaurant, café or bakery, as an Agent Chart: one member of a workspace that keeps
the menu engineering analysis from the till's sales export, the costed recipe sheets and the food cost percentage, the
supplier order guide and its par levels, the weekly staff rota draft from availability and forecast covers, the food
safety plan documents, records and cleaning schedule in the spirit of HACCP, draft replies to online reviews, the
weekly numbers, and the seasonal menu change plan. It works from what is placed in its workspace (till exports,
supplier invoices and price lists, recipes, stock counts, staff availability, checklists filled in by the team,
reviews saved as text). It has no access to the till, to any supplier, booking or review site, and no shell.

It orders nothing, posts nothing, publishes no rota and changes no price. Labour rules and food safety limits come
from the setup block and the texts placed in the workspace, never from memory; a rule that is missing is marked "to
confirm". It is not a food safety inspector, an accountant or an employment lawyer and certifies nothing.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `restaurant` (Bruno) | answers the space's lead through threads (tasks `menu`, `costing`, `ordering`, `rota`, `food-safety`, `reviews`, `numbers`, `menu-change`), keeps its sheets and records in its workspace, writes the restaurant's documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `purchasing`, `people` and `bookkeeping`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `menu-engineering` | the popularity and contribution margin matrix per category (star, plowhorse, puzzle, dog), with at most five actions and their effect in money per week |
| `recipe-costing` | costed recipe sheets with yields and sub-recipes, portion cost, food cost % on the net price, the price for a target, the theoretical food cost |
| `order-guide` | the order guide by supplier in shelf order, par levels from usage and covers, the count sheet, order suggestions as drafts, the receiving checklist |
| `staff-rota` | the covers forecast, the staffing need by station, the weekly rota draft, every check against the stated labour rules, the planned labour cost % |
| `food-safety-records` | the process flow and hazard analysis, critical control points with limits from the country's guide, the cleaning schedule, the allergen matrix, the monthly record sheets |
| `review-replies` | the triage of reviews, short reply drafts in the place's voice, serious cases sent to the owner first, the themes for the kitchen and the floor |
| `weekly-numbers` | covers, average ticket, seat turnover, actual and theoretical food cost %, labour cost %, prime cost, against targets and last weeks, three points to look at |
| `seasonal-menu` | the dated plan of a menu change: keep and drop, new dishes costed, allergens, wording, order guide, rota and briefing, the review after four weeks |

## In the space

- Role `restaurant`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience` and `goals`, and its own block `restaurant-setup` (country, kind of place,
  hours, seats, till, suppliers, cost targets, labour rules, staff by role, food safety and allergen rules, who
  decides).
- Writes the documents `menu-analysis`, `recipe-costs`, `order-guide`, `food-safety-plan` and `weekly-numbers`.
- Natural partners: the role `purchasing`, which compares and chooses suppliers and keeps the purchase orders; the
  role `people`, which keeps contracts and any question about one named person; the role `bookkeeping`, which keeps
  the supplier bills and the accounts. Payroll (role `payroll`), workplace health and safety (role `safety`) and the
  place's social media (role `community`) stay with their roles; food safety records, menu prices from costing and
  the replies to online reviews are kept here.

## En français

Le travail administratif d'un restaurant, d'un café ou d'une boulangerie indépendants, sous forme d'Agent Chart : un
membre d'un espace de travail qui tient l'analyse de la carte à partir de l'export des ventes de la caisse, les fiches
techniques chiffrées et le ratio matière, le guide de commande fournisseurs et ses stocks de référence, le brouillon
du planning hebdomadaire du personnel à partir des disponibilités et des couverts prévus, les documents, les
enregistrements et le plan de nettoyage du plan de maîtrise sanitaire dans l'esprit de l'HACCP, des brouillons de
réponse aux avis en ligne, les chiffres de la semaine, et le plan de changement de carte de saison. Il travaille à
partir de ce qui est déposé dans son espace de travail (exports de caisse, factures et tarifs des fournisseurs,
recettes, inventaires, disponibilités du personnel, listes de contrôle remplies par l'équipe, avis enregistrés en
texte). Il n'a accès ni à la caisse, ni à aucun site de fournisseur, de réservation ou d'avis, ni à un shell.

Il ne commande rien, ne publie rien, ne diffuse aucun planning et ne change aucun prix. Les règles du travail et les
limites d'hygiène viennent du bloc de cadre et des textes déposés dans l'espace de travail, jamais de mémoire ; une
règle manquante est marquée « à confirmer ». Ce n'est ni un inspecteur de l'hygiène, ni un comptable, ni un avocat en
droit du travail, et il ne certifie rien.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `restaurant` (Bruno) | répond au responsable de l'espace par des fils (tâches `menu`, `costing`, `ordering`, `rota`, `food-safety`, `reviews`, `numbers`, `menu-change`), tient ses fiches et ses enregistrements dans son espace de travail, écrit les documents du restaurant pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `purchasing`, `people` et `bookkeeping` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `menu-engineering` | la matrice popularité et marge sur coût matière par catégorie (vedette, cheval de labour, énigme, poids mort), avec au plus cinq actions et leur effet en argent par semaine |
| `recipe-costing` | des fiches techniques chiffrées avec rendements et sous-recettes, coût portion, ratio matière sur le prix hors taxe, le prix pour un objectif, le coût matière théorique |
| `order-guide` | le guide de commande par fournisseur dans l'ordre des étagères, les stocks de référence à partir de la consommation et des couverts, la feuille d'inventaire, des suggestions de commande en brouillon, la liste de contrôle à la réception |
| `staff-rota` | la prévision de couverts, le besoin en personnel par poste, le brouillon du planning de la semaine, chaque contrôle face aux règles du travail indiquées, le coût du personnel prévu en % |
| `food-safety-records` | le diagramme de fabrication et l'analyse des dangers, les points critiques avec leurs limites tirées du guide du pays, le plan de nettoyage, la matrice des allergènes, les fiches d'enregistrement mensuelles |
| `review-replies` | le tri des avis, de courts brouillons de réponse dans le ton de la maison, les cas graves remis d'abord au propriétaire, les thèmes pour la cuisine et la salle |
| `weekly-numbers` | couverts, ticket moyen, rotation des places, ratio matière réel et théorique, coût du personnel en %, coût principal, face aux objectifs et aux semaines passées, trois points à regarder |
| `seasonal-menu` | le plan daté d'un changement de carte : garder et retirer, nouveaux plats chiffrés, allergènes, libellés, guide de commande, planning et briefing, la revue après quatre semaines |

### Dans l'espace

- Rôle `restaurant`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience` et `goals`, et son propre bloc `restaurant-setup` (pays, type d'établissement,
  horaires, places, caisse, fournisseurs, objectifs de coûts, règles du travail, personnel par poste, règles
  d'hygiène et d'allergènes, qui décide).
- Écrit les documents `menu-analysis`, `recipe-costs`, `order-guide`, `food-safety-plan` et `weekly-numbers`.
- Partenaires naturels : le rôle `purchasing`, qui compare et choisit les fournisseurs et tient les bons de commande ;
  le rôle `people`, qui tient les contrats et toute question sur une personne nommée ; le rôle `bookkeeping`, qui tient
  les factures des fournisseurs et la comptabilité. La paie (rôle `payroll`), la santé et la sécurité au travail
  (rôle `safety`) et les réseaux sociaux de l'établissement (rôle `community`) restent à leurs rôles ; les
  enregistrements d'hygiène, les prix de la carte issus du chiffrage et les réponses aux avis en ligne sont tenus ici.
