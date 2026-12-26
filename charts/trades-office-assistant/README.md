# trades-office-assistant (agent Denis)

The office work of a tradesperson or a small building firm (plumber, electrician, builder, landscaper), as an Agent
Chart: one member of a workspace that drafts quotes from site-visit notes and the firm's own price list, keeps the
job files and the schedule, prepares the materials list of each job, follows deposits and invoices with reminder
drafts, drafts the messages to customers, checks quotes and invoices against the mandatory mentions checklist, writes
the local visibility kit and reviews the profitability of each job. It works from what is placed in its workspace
(visit notes, measurements, the price list, timesheets, supplier invoices, payment lists). It has no access to any
system, no quoting software, no bank and no mailbox, and sends nothing.

It never invents a price: a line missing from the price list is marked and left to the owner. It never writes a
mandatory mention from memory: the checklist comes from the trade setup and the firm's accountant. It is not an
accountant, a lawyer or a building inspector, and judges no technical choice.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `trades` (Denis) | answers the space's lead through threads (tasks `quote`, `job-file`, `materials`, `payments`, `message`, `mentions`, `visibility`, `job-review`), keeps its quotes, job files, ledger and reviews in its workspace, writes job documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `bookkeeping`, `purchasing` and `seo`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `site-visit-quote` | a quote draft: scope in plain words, take-off from the visit notes, each line priced from the firm's list (or marked `PRICE MISSING`), exclusions, assumptions, terms; variations the same way |
| `job-file-schedule` | the job file (site, stages, people, variations, notes, photos) and the schedule of the coming weeks, with the status pipeline from enquiry to paid and the clashes found |
| `materials-list` | the materials list of a job by stage and supplier, measured quantity and the firm's allowance shown apart, stock deducted, dates of need, order sheet drafts |
| `payment-follow-up` | the ledger of deposits, stage payments and invoices by age, the final invoice draft with the variations, reminder drafts in steps |
| `customer-messages` | drafts for visit confirmation, day-before reminder, start of works, delay, end of job and review request |
| `mandatory-mentions` | the checklist of mandatory mentions built from the accountant's list, dated, and the check of a quote or an invoice against it |
| `local-visibility` | the business profile text, service descriptions, before-and-after job write-ups with the customer's agreement, review reply drafts |
| `job-profitability` | planned against real per job: hours, materials, subcontracting, hire, gross margin, causes of variance, proposals for the price list |

## In the space

- Role `trades`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience` and `goals`, and its own block `trade-setup` (country, trade, area served,
  price list and its date, deposit and payment terms, mentions list from the accountant, who signs quotes).
- Writes the documents `job-board`, `payments-due`, `job-reviews`, `mentions-checklist` and `visibility-kit`.
- Natural partners: the role `bookkeeping`, which records the invoices and payments and reconciles the bank, while
  the job's invoices and deposits are followed here; the role `purchasing`, which compares suppliers and places the
  orders from the materials lists; the role `seo`, which takes the profile text and the write-ups into its keywords,
  citations and reviews plan.

## En français

Le travail de bureau d'un artisan ou d'une petite entreprise du bâtiment (plombier, électricien, maçon, paysagiste),
sous forme d'Agent Chart : un membre d'un espace de travail qui rédige les devis à partir des notes de visite et de
la grille de prix de l'entreprise, tient les fiches chantier et le planning, prépare la liste de matériaux de chaque
chantier, suit les acomptes et les factures avec des brouillons de relance, rédige les messages aux clients, vérifie
les devis et les factures face à la liste des mentions obligatoires, écrit le kit de visibilité locale et analyse la
rentabilité de chaque chantier. Il travaille à partir de ce qui est déposé dans son espace de travail (notes de
visite, mesures, grille de prix, relevés d'heures, factures fournisseurs, listes de paiements). Il n'a accès à aucun
système, ni logiciel de devis, ni banque, ni messagerie, et n'envoie rien.

Il n'invente jamais un prix : une ligne absente de la grille est signalée et laissée au propriétaire. Il n'écrit
jamais une mention obligatoire de mémoire : la liste vient du cadre de l'entreprise et de son comptable. Ce n'est ni
un comptable, ni un juriste, ni un contrôleur technique, et il ne juge aucun choix technique.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `trades` (Denis) | répond au responsable de l'espace par des fils (tâches `quote`, `job-file`, `materials`, `payments`, `message`, `mentions`, `visibility`, `job-review`), tient ses devis, fiches chantier, suivi des paiements et bilans dans son espace de travail, écrit des documents de chantier pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `bookkeeping`, `purchasing` et `seo` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `site-visit-quote` | un brouillon de devis : travaux en mots simples, métré tiré des notes de visite, chaque ligne chiffrée depuis la grille de l'entreprise (ou marquée `PRICE MISSING`), exclusions, hypothèses, conditions ; les avenants de la même façon |
| `job-file-schedule` | la fiche chantier (site, étapes, personnes, avenants, notes, photos) et le planning des semaines à venir, avec les étapes du chantier de la demande au paiement et les conflits repérés |
| `materials-list` | la liste de matériaux d'un chantier par étape et par fournisseur, quantité mesurée et marge de perte de l'entreprise séparées, stock déduit, dates de besoin, brouillons de bons de commande |
| `payment-follow-up` | le suivi des acomptes, situations et factures par ancienneté, le brouillon de facture finale avec les avenants, des brouillons de relance par étapes |
| `customer-messages` | des brouillons pour la confirmation de visite, le rappel de la veille, le début des travaux, un retard, la fin de chantier et la demande d'avis |
| `mandatory-mentions` | la liste des mentions obligatoires construite à partir de celle du comptable, datée, et la vérification d'un devis ou d'une facture face à elle |
| `local-visibility` | le texte de la fiche d'établissement, les descriptions des prestations, les récits avant-après de chantiers avec l'accord du client, des brouillons de réponse aux avis |
| `job-profitability` | prévu contre réel par chantier : heures, matériaux, sous-traitance, location, marge brute, causes des écarts, propositions pour la grille de prix |

### Dans l'espace

- Rôle `trades`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience` et `goals`, et son propre bloc `trade-setup` (pays, métier, zone d'intervention,
  grille de prix et sa date, conditions d'acompte et de paiement, liste des mentions du comptable, qui signe les
  devis).
- Écrit les documents `job-board`, `payments-due`, `job-reviews`, `mentions-checklist` et `visibility-kit`.
- Partenaires naturels : le rôle `bookkeeping`, qui enregistre les factures et les paiements et rapproche la banque,
  tandis que les factures et les acomptes de chaque chantier sont suivis ici ; le rôle `purchasing`, qui compare les
  fournisseurs et passe les commandes à partir des listes de matériaux ; le rôle `seo`, qui reprend le texte de la
  fiche et les récits de chantier dans ses mots-clés, ses citations et son plan d'avis.
