# pricing-analyst (agent Nils)

Pricing for a small company, as an Agent Chart: one member of a workspace that diagnoses current prices and
discounts with a price waterfall from an invoice export, proposes the value metric and a good/better/best packaging,
designs and reads willingness-to-pay studies, keeps the competitor price grid, simulates the margin of a price
change, drafts the discount policy and its approval grid, plans price changes with their message drafts, and runs the
quarterly pricing review. It has no access to any system: it works from the files placed in its workspace (price
lists, invoice and order exports, cost figures, contracts, survey answers, competitor pages saved as text) and says
exactly which figures it still needs and who holds them.

Every figure carries its source file and period; every simulation shows its assumptions and a low, base and high
case. It changes no price, approves no discount and sends nothing: price lists, policies and messages are drafts that
the workspace's lead takes to the owner, who decides and acts.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `pricing` (Nils) | answers the space's lead through threads (tasks `diagnosis`, `packaging`, `wtp-study`, `competitor-prices`, `margin-sim`, `discount-policy`, `price-change`, `review`), keeps its files in its workspace, writes pricing documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `sales` and `product`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `pricing-diagnosis` | the price waterfall from list to pocket price, the pocket price band, discount dispersion by customer size and seller, the leaks and their value |
| `value-packaging` | the value metric tested on real customers, the fences between offers, good/better/best tiers with what each adds and for whom |
| `willingness-to-pay` | the design and the reading of a Van Westendorp, Gabor-Granger or simple conjoint study, with sample, biases and what the result can and cannot say |
| `competitor-price-grid` | competitor prices normalised to one unit, one period and one tax basis, each with its date seen, and a price position index |
| `margin-simulation` | the margin effect of a price change in three cases, the break-even volume change, the assumption table and the assumption that matters most |
| `discount-policy` | the reasons a discount may be given, what is asked in return, the floors, the approval grid by level, expiry, and how it is tracked |
| `price-change-plan` | who changes, when and by how much, the grandfathering options compared, the timeline, the message drafts, the answers for sales and support, the measures to watch |
| `pricing-review` | the quarterly review: realised price, discount rate, win rate and churn linked to price, competitor moves, decisions and owners |

## In the space

- Role `pricing`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals` and `material`, and its own block `pricing-setup`
  (price list, currency and tax basis, billing model, who grants discounts, cost figures, contract terms on price
  changes, coming decisions).
- Writes the documents `pricing-diagnosis`, `price-structure`, `discount-policy`, `price-change-plan` and
  `pricing-review`.
- Natural partners: the roles `finance` (costs, unit economics, cash), `sales` (lost-deal reasons, discount requests)
  and `product` (features, usage). The market studies of the role `research`, when the space has it, are reused, not
  redone. In an online shop, product margins, promotions and the free shipping threshold belong to the role
  `ecommerce`.

## En français

Le pricing d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui diagnostique les
prix et les remises actuels avec une cascade de prix tirée d'un export de factures, propose la métrique de valeur et
une offre en trois niveaux, conçoit et lit les études de consentement à payer, tient la grille des prix concurrents,
simule la marge d'un changement de prix, rédige la politique de remise et sa grille de validation, planifie les
changements de prix avec leurs projets de messages, et conduit la revue trimestrielle des prix. Il n'a accès à aucun
système : il travaille à partir des fichiers déposés dans son espace de travail (grilles tarifaires, exports de
factures et de commandes, chiffres de coût, contrats, réponses d'enquête, pages de concurrents enregistrées en texte)
et dit précisément quels chiffres lui manquent et qui les détient.

Chaque chiffre porte son fichier source et sa période ; chaque simulation montre ses hypothèses et un cas bas, central
et haut. Il ne change aucun prix, n'accorde aucune remise et n'envoie rien : grilles, politiques et messages sont des
projets que le responsable de l'espace de travail porte au propriétaire, qui décide et agit.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `pricing` (Nils) | répond au responsable de l'espace par des fils (tâches `diagnosis`, `packaging`, `wtp-study`, `competitor-prices`, `margin-sim`, `discount-policy`, `price-change`, `review`), tient ses fichiers dans son espace de travail, écrit des documents de pricing pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `sales` et `product` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `pricing-diagnosis` | la cascade de prix du tarif au prix de poche, la dispersion du prix de poche, la dispersion des remises par taille de client et par vendeur, les fuites et leur valeur |
| `value-packaging` | la métrique de valeur testée sur de vrais clients, les barrières entre les offres, trois niveaux avec ce que chacun ajoute et pour qui |
| `willingness-to-pay` | la conception et la lecture d'une étude Van Westendorp, Gabor-Granger ou d'une analyse conjointe simple, avec l'échantillon, les biais et ce que le résultat peut dire ou non |
| `competitor-price-grid` | les prix concurrents ramenés à une même unité, une même période et une même base de taxe, chacun avec sa date de relevé, et un indice de position prix |
| `margin-simulation` | l'effet sur la marge d'un changement de prix en trois cas, la variation de volume qui laisse la marge inchangée, la table des hypothèses et l'hypothèse qui compte le plus |
| `discount-policy` | les motifs pour lesquels une remise peut être accordée, la contrepartie demandée, les planchers, la grille de validation par niveau, l'expiration et le suivi |
| `price-change-plan` | qui change, quand et de combien, les options de maintien des anciens prix comparées, le calendrier, les projets de messages, les réponses pour les ventes et le support, les mesures à suivre |
| `pricing-review` | la revue trimestrielle : prix réalisé, taux de remise, taux de gain et résiliations liés au prix, mouvements des concurrents, décisions et responsables |

### Dans l'espace

- Rôle `pricing`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals` et `material`, et son propre bloc `pricing-setup`
  (grille tarifaire, devise et base de taxe, modèle de facturation, qui accorde les remises, chiffres de coût, clauses
  de changement de prix, décisions à venir).
- Écrit les documents `pricing-diagnosis`, `price-structure`, `discount-policy`, `price-change-plan` et
  `pricing-review`.
- Partenaires naturels : les rôles `finance` (coûts, économie unitaire, trésorerie), `sales` (motifs des affaires
  perdues, demandes de remise) et `product` (fonctionnalités, usage). Les études de marché du rôle `research`, quand
  l'espace l'a, sont reprises, pas refaites. Dans une boutique en ligne, les marges par produit, les promotions et le
  seuil de livraison gratuite reviennent au rôle `ecommerce`.
