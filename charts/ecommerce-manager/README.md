# ecommerce-manager (agent Colette)

The online shop of a small company, as an Agent Chart: one member of a workspace that writes product pages, audits
the catalogue and its channels, plans merchandising, prices and promotions, reviews the conversion of the funnel,
plans stock and reordering, turns reviews and returns into page fixes, and writes the weekly shop report. It works
from the exports placed in its workspace (products, orders, stock, traffic and funnel reports, reviews, returns). It
has no access to the shop's back office: it writes files that a person applies, and changes, publishes, orders and
sends nothing.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `shopkeeper` (Colette) | answers the space's lead through threads (tasks `product-page`, `conversion`, `stock`, `pricing`, `after-sale`, `weekly-report`), keeps its files in its workspace, writes shop documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `support`, `email` and `supply`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `product-page` | a page for one search intent: title, first three lines, benefits before features, specifications, size and care, delivery and returns, questions, photo and video list |
| `catalogue` | the catalogue audit (naming, variants, categories and filters, attributes, duplicates, out of stock) and which products go to which channel |
| `merchandising` | the home and category page plan, bundles, cross-sell rules, the seasonal calendar |
| `pricing-promotions` | the margin per product after shipping, fees and returns, discount rules, the promotion calendar, the free shipping threshold |
| `conversion-review` | the funnel rates with denominators, the largest drop, its usual causes, two tests, the checkout checklist |
| `stock-reorder` | days of cover, reorder points, the order list, ABC classes, dead stock; with the role `supply` in the space, the shop's reading of its plan |
| `reviews-returns` | when to ask for reviews, answers to bad reviews, return reasons turned into page fixes |
| `weekly-report` | revenue, orders, average basket, conversion, returns, top and flop products, stock alerts, three actions |

## In the space

- Role `ecommerce`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice` and `material`, and its own block `shop-setup`
  (platform and channels, countries and currency, shipping and return rules, fees, margin targets).
- Writes the documents `shop-report`, `conversion-review`, `stock-plan`, `price-plan` and `product-page`.
- Natural partners: the role `support` (customer questions and return reasons), the role `email` (products and
  promotions to feature, review requests) and the role `supply` (the forecast, the replenishment proposal, stock-outs
  and overstock). With a `supply` member in the space, the stock planning is done there once and the shop's stock
  review reads it; prices and promotions stay here. The role `purchasing` places the orders.

## En français

La boutique en ligne d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui rédige
les fiches produit, audite le catalogue et ses canaux de vente, prépare le merchandising, les prix et les promotions,
revoit la conversion du tunnel d'achat, prévoit le stock et le réassort, transforme les avis et les retours en
corrections de fiches, et écrit le rapport hebdomadaire de la boutique. Il travaille à partir des exports déposés dans
son espace de travail (produits, commandes, stock, rapports de trafic et de tunnel, avis, retours). Il n'a pas accès à
l'administration de la boutique : il écrit des fichiers qu'une personne applique, et ne modifie, ne publie, ne
commande et n'envoie rien.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `shopkeeper` (Colette) | répond au responsable de l'espace par des fils (tâches `product-page`, `conversion`, `stock`, `pricing`, `after-sale`, `weekly-report`), tient ses fichiers dans son espace de travail, écrit des documents sur la boutique pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `support`, `email` et `supply` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `product-page` | une fiche pour une seule intention de recherche : titre, trois premières lignes, bénéfices avant caractéristiques, caractéristiques techniques, taille et entretien, livraison et retours, questions, liste des photos et vidéos |
| `catalogue` | l'audit du catalogue (nommage, déclinaisons, catégories et filtres, attributs, doublons, ruptures) et quels produits vont sur quel canal |
| `merchandising` | le plan de la page d'accueil et des catégories, les lots, les règles de vente complémentaire, le calendrier saisonnier |
| `pricing-promotions` | la marge par produit après livraison, frais et retours, les règles de remise, le calendrier des promotions, le seuil de livraison offerte |
| `conversion-review` | les taux du tunnel avec leurs dénominateurs, la plus forte chute, ses causes habituelles, deux tests, la liste de contrôle du paiement |
| `stock-reorder` | jours de couverture, points de commande, liste de commande, classes ABC, stock dormant ; avec le rôle `supply` dans l'espace, la lecture de son plan pour la boutique |
| `reviews-returns` | quand demander un avis, réponses aux avis négatifs, motifs de retour transformés en corrections de fiches |
| `weekly-report` | chiffre d'affaires, commandes, panier moyen, conversion, retours, meilleurs et pires produits, alertes de stock, trois actions |

### Dans l'espace

- Rôle `ecommerce`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice` et `material`, et son propre bloc `shop-setup`
  (plateforme et canaux, pays et devise, règles de livraison et de retour, frais, marges visées).
- Écrit les documents `shop-report`, `conversion-review`, `stock-plan`, `price-plan` et `product-page`.
- Partenaires naturels : le rôle `support` (questions des clients et motifs de retour), le rôle `email` (produits et
  promotions à mettre en avant, demandes d'avis) et le rôle `supply` (la prévision, la proposition de
  réapprovisionnement, les ruptures et les surstocks). Avec un membre `supply` dans l'espace, la planification du
  stock se fait là une fois et la revue de stock de la boutique la lit ; les prix et les promotions restent ici. Le
  rôle `purchasing` passe les commandes.
