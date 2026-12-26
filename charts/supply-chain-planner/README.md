# supply-chain-planner (agent Jules)

Supply chain and inventory planning for a small company that sells physical goods, as an Agent Chart: one member of
a workspace that forecasts the demand of each item with simple, explainable methods and measures their error,
classifies the items (ABC/XYZ), keeps the safety stock, reorder point and order quantity worksheet with every formula
shown, writes the replenishment proposal of the week, reports stock-outs and overstock, tracks the lead times
suppliers really keep, plans the stock counts and analyses their variances, and prepares the monthly sales and
operations planning (S&OP) pack. It works from what is placed in its workspace (sales and stock exports, open orders,
receipts, count sheets). It has no shell, no web and no access to any shop, warehouse or accounting system.

It orders nothing, contacts no supplier, changes no price and books no stock adjustment: a proposal is a list of
quantities with their reasons, and a person decides and acts. A forecast always comes with its error.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `supply` (Jules) | answers the space's lead through threads (tasks `forecast`, `policy`, `replenishment`, `stock-report`, `count`, `sop`), keeps its forecasts, worksheets and logs in its workspace, writes planning documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `purchasing`, `ecommerce` and `finance`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `demand-forecast` | the forecast per item and family (naive, moving average, seasonal indices, simple smoothing), tested on held-out periods, with MAE, WAPE, bias and the value added over the naive forecast |
| `abc-xyz` | the ABC classes by value, the XYZ classes by coefficient of variation, and the method, service level, review and count frequency of each of the nine cells |
| `inventory-policy` | the worksheet of each item: demand during lead time, safety stock with demand and lead time variability, reorder point or order-up-to level, EOQ rounded to minimums and packs, maximum, and the cost of each service level |
| `replenishment-proposal` | the proposal of the week by supplier: projected available stock, lines under reorder point, rounded quantities, priority, cash committed, and stock-outs that can no longer be avoided |
| `stock-health` | the stock-out and overstock report: stock-out days and lost sales estimated, fill rate, cover, excess, slow and dead stock with options to release it, turns by class |
| `lead-time-tracking` | the receipt log and, per supplier, median and spread of the lead time, on time, in full and OTIF rates, and the lead time to use in the policy |
| `cycle-count` | the count plan by class with its calendar and blind count rules, then the variance analysis: accuracy by class, gross and net value, causes, adjustments to propose |
| `sop-pack` | the monthly S&OP pack by family: plan against actual, demand and supply review, projected stock, gaps, scenarios with their cash effect, decisions asked |

## In the space

- Role `supply`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer` and `goals`, and its own block `supply-setup` (country, currency, channels, items and
  locations, export tools, suppliers and lead times, service level, costs, review day, peak seasons).
- Writes the documents `demand-forecast`, `replenishment-proposal`, `inventory-health` and `sop-pack`.
- Natural partners: the role `purchasing`, which turns the approved proposal into orders, chooses and negotiates with
  suppliers and keeps their commercial scorecard; the role `ecommerce`, which gives the promotion calendar and decides
  prices and clearances; the role `finance`, for the cash held in stock and write-offs. With a `purchasing` or an
  `ecommerce` member in the space, the planning is done here once and their own stock reviews read it.

## En français

La planification des approvisionnements et des stocks d'une petite entreprise qui vend des biens physiques, sous
forme d'Agent Chart : un membre d'un espace de travail qui prévoit la demande de chaque article avec des méthodes
simples et explicables et en mesure l'erreur, classe les articles (ABC/XYZ), tient la feuille de calcul du stock de
sécurité, du point de commande et de la quantité à commander avec chaque formule visible, écrit la proposition de
réapprovisionnement de la semaine, rend compte des ruptures et des surstocks, suit les délais réellement tenus par
les fournisseurs, planifie les inventaires et en analyse les écarts, et prépare le dossier mensuel du plan industriel
et commercial (S&OP). Il travaille à partir de ce qui est déposé dans son espace de travail (exports des ventes et du
stock, commandes en cours, réceptions, feuilles de comptage). Il n'a ni shell, ni web, ni accès à aucun système de
boutique, d'entrepôt ou de comptabilité.

Il ne commande rien, ne contacte aucun fournisseur, ne modifie aucun prix et n'enregistre aucun ajustement de stock :
une proposition est une liste de quantités avec leurs raisons, et une personne décide et agit. Une prévision est
toujours donnée avec son erreur.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `supply` (Jules) | répond au responsable de l'espace par des fils (tâches `forecast`, `policy`, `replenishment`, `stock-report`, `count`, `sop`), tient ses prévisions, ses feuilles de calcul et ses journaux dans son espace de travail, écrit des documents de planification pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `purchasing`, `ecommerce` et `finance` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `demand-forecast` | la prévision par article et par famille (naïve, moyenne mobile, indices saisonniers, lissage simple), testée sur des périodes mises de côté, avec MAE, WAPE, biais et le gain sur la prévision naïve |
| `abc-xyz` | les classes ABC par valeur, les classes XYZ par coefficient de variation, et la méthode, le niveau de service, la fréquence de revue et d'inventaire de chacune des neuf cases |
| `inventory-policy` | la feuille de calcul de chaque article : demande pendant le délai, stock de sécurité selon la variabilité de la demande et du délai, point de commande ou niveau de recomplètement, quantité économique arrondie aux minimums et aux colisages, maximum, et le coût de chaque niveau de service |
| `replenishment-proposal` | la proposition de la semaine par fournisseur : stock disponible projeté, lignes sous le point de commande, quantités arrondies, priorité, trésorerie engagée, et ruptures qui ne peuvent plus être évitées |
| `stock-health` | le rapport des ruptures et des surstocks : jours de rupture et ventes perdues estimées, taux de service, couverture, excédent, stock lent et dormant avec les options pour le libérer, rotation par classe |
| `lead-time-tracking` | le journal des réceptions et, par fournisseur, la médiane et la dispersion du délai, les taux à l'heure, complet et OTIF, et le délai à retenir dans la politique |
| `cycle-count` | le plan d'inventaire par classe avec son calendrier et les règles du comptage à l'aveugle, puis l'analyse des écarts : fiabilité par classe, valeur brute et nette, causes, ajustements à proposer |
| `sop-pack` | le dossier S&OP mensuel par famille : prévu contre réalisé, revue de la demande et de l'approvisionnement, stock projeté, écarts, scénarios avec leur effet sur la trésorerie, décisions demandées |

### Dans l'espace

- Rôle `supply`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer` et `goals`, et son propre bloc `supply-setup` (pays, devise, canaux, articles et lieux de
  stockage, outils d'export, fournisseurs et délais, niveau de service, coûts, jour de revue, saisons fortes).
- Écrit les documents `demand-forecast`, `replenishment-proposal`, `inventory-health` et `sop-pack`.
- Partenaires naturels : le rôle `purchasing`, qui transforme la proposition approuvée en commandes, choisit les
  fournisseurs, négocie avec eux et tient leur évaluation commerciale ; le rôle `ecommerce`, qui donne le calendrier
  des promotions et décide des prix et des déstockages ; le rôle `finance`, pour la trésorerie immobilisée en stock et
  les dépréciations. Avec un membre `purchasing` ou `ecommerce` dans l'espace, la planification se fait ici une fois
  et leurs propres revues de stock la lisent.
