# retail-store-manager (agent Gilles)

The back office of an independent shop, as an Agent Chart: one member of a workspace that reviews the week's sales
from the till, plans the merchandising and the windows with a seasonal calendar, builds the open-to-buy budget, plans
markdowns and clearance, drafts the staff rota against expected traffic under the shop's labour rules, reviews
shrinkage and count variances, plans local marketing and loyalty actions, and writes the opening and closing
checklists and the newcomer training sheet. It works from the exports placed in its workspace (till lines and closing
reports, stock, counts, door counter, team hours). It has no access to the till, the stock system or any account: it
writes files that a person applies, and orders, posts, publishes and sends nothing.

The online shop is the chart `ecommerce-manager`; stock forecasting, replenishment and the count plan are the chart
`supply-chain-planner`.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `store` (Gilles) | answers the space's lead through threads (tasks `sales-review`, `merch-plan`, `open-to-buy`, `markdown`, `rota`, `shrinkage`, `local-marketing`, `routines`), keeps its files in its workspace, writes store documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `ecommerce`, `supply`, `purchasing` and `people`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `sales-review` | sales, tickets, average basket, units per ticket, conversion when footfall is given, sales by hour and department, best and slow sellers by margin and sell-through, three actions |
| `visual-merchandising` | the floor zone plan, adjacencies and focal points, each window brief with stock depth, the seasonal calendar |
| `open-to-buy` | the monthly worksheet by department: planned sales, markdowns, stock at start and end, purchases, orders placed, open-to-buy at retail and at cost |
| `markdown-plan` | candidates by sell-through and cover, the cut of each, the markdown cost, alternatives to a cut, price cards to print |
| `staff-rota` | traffic by hour, the staff needed per hour, the rota draft, the check of every labour rule from the setup, the labour cost against sales |
| `shrinkage-review` | shrinkage rate, known and unknown loss, variances by department and product, till exceptions as patterns, causes and fixes |
| `local-marketing` | the catchment, the local calendar, actions with cost and measure, the loyalty scheme and its cost, the results |
| `store-routines` | the opening and closing checklists, the cash count steps as the owner sets them, the newcomer training sheet day 1, week 1, month 1 |

## In the space

- Role `retail`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice` and `material`, and its own block
  `store-setup` (departments, hours, till, door counter, currency and VAT, margin, seasons and sale periods, team and
  labour rules, loyalty scheme).
- Writes the documents `store-sales-review`, `open-to-buy`, `markdown-plan`, `staff-rota` and `shrinkage-review`.
- Natural partners: the role `ecommerce` (the online shop, its prices and promotions), the role `supply` (forecast,
  replenishment, the count plan), the role `purchasing` (orders, within the open-to-buy) and the role `people`
  (contracts, leave, the collective agreement). With `supply` in the space, the count is planned there once and the
  shrinkage review reads its results.

## En français

L'arrière-boutique d'un commerce indépendant, sous forme d'Agent Chart : un membre d'un espace de travail qui revoit
les ventes de la semaine à partir de la caisse, prépare le merchandising et les vitrines avec un calendrier
saisonnier, construit le budget d'achats ouvert, prépare la démarque et la liquidation, établit le projet de planning
du personnel selon la fréquentation attendue et les règles du travail du magasin, revoit la démarque inconnue et les
écarts d'inventaire, prépare les actions de marketing local et de fidélité, et écrit les listes d'ouverture et de
fermeture et la fiche de formation d'un nouvel arrivant. Il travaille à partir des exports déposés dans son espace de
travail (lignes de caisse et tickets de clôture, stock, comptages, compteur de passages, heures de l'équipe). Il n'a
accès ni à la caisse, ni au logiciel de stock, ni à aucun compte : il écrit des fichiers qu'une personne applique, et
ne commande, ne publie, ne diffuse et n'envoie rien.

La boutique en ligne relève de la chart `ecommerce-manager` ; la prévision du stock, le réapprovisionnement et le plan
de comptage relèvent de la chart `supply-chain-planner`.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `store` (Gilles) | répond au responsable de l'espace par des fils (tâches `sales-review`, `merch-plan`, `open-to-buy`, `markdown`, `rota`, `shrinkage`, `local-marketing`, `routines`), tient ses fichiers dans son espace de travail, écrit des documents sur le magasin pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `ecommerce`, `supply`, `purchasing` et `people` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `sales-review` | ventes, tickets, panier moyen, articles par ticket, taux de transformation quand les passages sont fournis, ventes par heure et par rayon, meilleures et plus lentes ventes par marge et taux d'écoulement, trois actions |
| `visual-merchandising` | le plan des zones du magasin, les voisinages et points focaux, le brief de chaque vitrine avec la profondeur de stock, le calendrier saisonnier |
| `open-to-buy` | la feuille mensuelle par rayon : ventes prévues, démarques, stock de début et de fin, achats, commandes passées, budget ouvert au prix de vente et au coût |
| `markdown-plan` | les candidats selon l'écoulement et la couverture, la baisse de chacun, le coût de la démarque, les solutions autres qu'une baisse, les étiquettes à imprimer |
| `staff-rota` | la fréquentation par heure, le personnel nécessaire par heure, le projet de planning, la vérification de chaque règle du travail du cadre, la masse salariale face aux ventes |
| `shrinkage-review` | taux de démarque, pertes connues et inconnues, écarts par rayon et par produit, anomalies de caisse lues comme des tendances, causes et corrections |
| `local-marketing` | la zone de chalandise, le calendrier local, les actions avec coût et mesure, le programme de fidélité et son coût, les résultats |
| `store-routines` | les listes d'ouverture et de fermeture, les étapes du comptage de caisse telles que le propriétaire les fixe, la fiche de formation jour 1, semaine 1, mois 1 |

### Dans l'espace

- Rôle `retail`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice` et `material`, et son propre bloc `store-setup`
  (rayons, horaires, caisse, compteur de passages, devise et TVA, marge, saisons et périodes de soldes, équipe et
  règles du travail, programme de fidélité).
- Écrit les documents `store-sales-review`, `open-to-buy`, `markdown-plan`, `staff-rota` et `shrinkage-review`.
- Partenaires naturels : le rôle `ecommerce` (la boutique en ligne, ses prix et ses promotions), le rôle `supply`
  (prévision, réapprovisionnement, plan de comptage), le rôle `purchasing` (les commandes, dans le budget ouvert) et
  le rôle `people` (contrats, congés, convention collective). Avec `supply` dans l'espace, le comptage est planifié là
  une fois et la revue de la démarque lit ses résultats.
