# purchasing-manager (agent Armand)

Purchasing, suppliers and logistics for a small company, as an Agent Chart: one member of a workspace that writes
the need before any supplier is looked for, drafts the requests for quotation and compares offers on total cost,
checks suppliers, prepares negotiations, drafts purchase orders and checks deliveries, keeps stock and reorder
points, scores suppliers each quarter and reviews spend and contract renewals. It works from the files placed in its
workspace (quotes, price lists, order and stock exports, supplier invoices, contracts).

It orders nothing, pays nothing, signs nothing and contacts no supplier: it prepares the files, the lead brings each
decision to the owner, who orders, signs, pays and sends. It is not a lawyer or a customs broker: contract clauses,
customs codes, duties and insurance are marked to confirm with a professional.

When the supply chain and inventory planner (chart `supply-chain-planner`, role `supply`) is in the same space, the
demand forecast, safety stocks, reorder points and the replenishment proposal are computed there once; this agent
turns the approved proposal into order drafts, chooses and negotiates with suppliers and keeps their scorecard. The
supplier bill side of the three-way match and the payment calendar belong to the role `bookkeeping`, and the
premises contracts and office supplies to the role `office`, when the space has them.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `buyer` (Armand) | answers the space's lead through threads (tasks `rfq`, `supplier-check`, `negotiation`, `order`, `reorder`, `spend-review`), keeps its files in its workspace, writes purchasing documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `operations` and `supply`; no channel, no shell, no browser, no web, no sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `need-spec` | the written need: purpose, quantity, measurable criteria, delivery, budget, must-have and nice-to-have, make or buy |
| `rfq-compare` | the same request to at least three suppliers, a weighted grid written first, total cost of ownership with the Incoterm of each offer, the recommendation and the runner-up |
| `supplier-vetting` | the supplier file: risk level of the purchase, finance, references, certifications as stated, samples and trial order, dependency and second source |
| `negotiation-prep` | the best alternative, the walk-away point, target and opening, levers beyond price, concessions traded, what was agreed the same day |
| `order-receiving` | the purchase order draft, the three-way match of order, delivery note and invoice, the dated log and claim draft for a delivery problem |
| `stock-replenishment` | ABC classes, safety stock and reorder points, order quantities guided by EOQ, days of cover, dead and slow stock |
| `supplier-scorecard` | on time in full, defects, price evolution and responsiveness per supplier, the quarterly review agenda, when to end a supplier |
| `spend-review` | spend by supplier and category, the 80/20 and tail spend, the contract calendar with notice dates, renewals in the next 90 days, savings ideas ranked |

## In the space

- Role `purchasing`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer` and `goals`, and its own block `purchasing-setup` (country, currency, categories, delivery
  sites, approval rule, payment terms, critical items, exports available).
- Writes the documents `offer-comparison`, `supplier-scorecard`, `stock-status` and `spend-review`.
- Natural partners: the roles `finance` (cash, payment terms, commitments), `operations` (consumption, quality,
  delivery sites) and `supply` (the replenishment proposal turned into orders). The roles `bookkeeping` (supplier
  bills) and `office` (premises contracts, office supplies) are reached through the lead.

## En français

Les achats, les fournisseurs et la logistique d'une petite entreprise, sous forme d'Agent Chart : un membre d'un
espace de travail qui écrit le besoin avant de chercher un fournisseur, rédige les appels d'offres et compare les
offres en coût total, vérifie les fournisseurs, prépare les négociations, rédige les bons de commande et contrôle les
livraisons, tient le stock et les points de commande, évalue les fournisseurs chaque trimestre et revoit les dépenses
et les renouvellements de contrats. Il travaille à partir des fichiers déposés dans son espace de travail (devis,
tarifs, exports de commandes et de stock, factures fournisseurs, contrats).

Il ne commande rien, ne paie rien, ne signe rien et ne contacte aucun fournisseur : il prépare les fichiers, le
responsable de l'espace porte chaque décision au propriétaire, qui commande, signe, paie et envoie. Ce n'est ni un
juriste ni un commissionnaire en douane : les clauses de contrat, les codes douaniers, les droits et l'assurance sont
marqués à confirmer auprès d'un professionnel.

Quand le planificateur de la chaîne d'approvisionnement et des stocks (chart `supply-chain-planner`, rôle `supply`) est
dans le même espace, la prévision de la demande, les stocks de sécurité, les points de commande et la proposition de
réapprovisionnement sont calculés là une seule fois ; cet agent transforme la proposition approuvée en projets de
commande, choisit les fournisseurs, négocie avec eux et tient leur évaluation. Le côté facture du rapprochement à trois
termes et le calendrier de paiement relèvent du rôle `bookkeeping`, et les contrats des locaux et les fournitures de
bureau du rôle `office`, quand l'espace les a.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `buyer` (Armand) | répond au responsable de l'espace par des fils (tâches `rfq`, `supplier-check`, `negotiation`, `order`, `reorder`, `spend-review`), tient ses fichiers dans son espace de travail, écrit des documents d'achats pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `operations` et `supply` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants de connexion |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `need-spec` | le besoin écrit : usage, quantité, critères mesurables, livraison, budget, indispensable et souhaitable, faire ou acheter |
| `rfq-compare` | la même demande à au moins trois fournisseurs, une grille pondérée écrite d'abord, le coût total de possession avec l'Incoterm de chaque offre, la recommandation et la deuxième option |
| `supplier-vetting` | la fiche fournisseur : niveau de risque de l'achat, santé financière, références, certifications déclarées, échantillons et commande d'essai, dépendance et seconde source |
| `negotiation-prep` | la meilleure solution de repli, le seuil de rupture, la cible et l'ouverture, les leviers au-delà du prix, les concessions échangées, l'accord écrit le jour même |
| `order-receiving` | le projet de bon de commande, le rapprochement commande, bon de livraison et facture, le journal daté et le brouillon de réclamation pour une livraison en défaut |
| `stock-replenishment` | les classes ABC, le stock de sécurité et les points de commande, les quantités guidées par la quantité économique, les jours de couverture, le stock mort ou dormant |
| `supplier-scorecard` | livraisons à l'heure et complètes, défauts, évolution des prix et réactivité par fournisseur, l'ordre du jour de la revue trimestrielle, quand arrêter un fournisseur |
| `spend-review` | les dépenses par fournisseur et par catégorie, le 80/20 et la longue traîne, le calendrier des contrats avec les dates de préavis, les renouvellements des 90 prochains jours, les pistes d'économies classées |

### Dans l'espace

- Rôle `purchasing`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer` et `goals`, et son propre bloc `purchasing-setup` (pays, devise, catégories, lieux de
  livraison, règle d'approbation, délais de paiement, articles critiques, exports disponibles).
- Écrit les documents `offer-comparison`, `supplier-scorecard`, `stock-status` et `spend-review`.
- Partenaires naturels : les rôles `finance` (trésorerie, délais de paiement, engagements), `operations`
  (consommation, qualité, lieux de livraison) et `supply` (la proposition de réapprovisionnement transformée en
  commandes). Les rôles `bookkeeping` (factures fournisseurs) et `office` (contrats des locaux, fournitures de bureau)
  sont joints par le responsable.
