# office-manager (agent Gabin)

The office manager of a small company, as an Agent Chart: one member of a workspace that keeps the register of the
contracts and subscriptions of the premises (lease, insurance, energy, telecom, cleaning) with their notice dates,
the supplies and small purchases, the plan of a move or a fit-out, the welcome kit for visitors and newcomers, the
file of a business trip, the triage of incoming mail and administrative documents with their deadlines, the team life
calendar, and the yearly review of general expenses with savings ideas. It works from what is placed in its workspace
(contracts, invoices, letters and scans, offers, stock counts, requests from the team). It has no access to any
system, no web and no shell, and it books, orders, pays, signs and sends nothing.

It is not a lawyer, an accountant or an insurer: what a clause means, how an expense is booked and what a policy
covers are confirmed by them. Every date and amount it writes comes from a document or is marked "to confirm".

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `office` (Gabin) | answers the space's lead through threads (tasks `contracts`, `mail`, `supplies`, `travel`, `premises-plan`, `expenses-review`), keeps its registers and calendars in its workspace, writes office documents for the space | the need `model`, tier `mid` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `purchasing`, `people` and `events`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `premises-contracts` | the register of premises contracts: term, renewal type, notice period, notice deadline and decision date counted back, flags, and draft notice letters |
| `supplies-tracking` | the supplies list with reorder points, the requests log, the order draft within budget, the receiving check |
| `premises-move` | the need, the options compared on total cost, the plan counted back from the move date, the change of address list, the budget |
| `welcome-kit` | the visitor sheet, the newcomer guide and the arrival checklist from D-14 to D+30 |
| `travel-planning` | the offers compared on total cost, time and flexibility, the option within the expense rules, the itinerary in local times |
| `mail-triage` | the mail register: type, deadline with its computation, owner, priority, status, and what goes to a professional |
| `team-calendar` | the year's rituals, people moments with consent, holidays and closures, and the events handed to the events role |
| `overhead-review` | general expenses by category against last year and against use, and savings ideas ranked by value and effort |

## In the space

- Role `office`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer` and `goals`, and its own block `office-setup` (country and city, premises, headcount, who
  signs and approves, purchase threshold, expense rules, rituals).
- Writes the documents `premises-contracts`, `admin-deadlines`, `team-calendar` and `overhead-review`.
- Natural partners: the role `purchasing`, for purchases above the threshold and new suppliers; the role `finance`,
  for payments and the spend export; the role `people`, for arrivals and departures; the role `events`, for
  off-sites and large events; the role `assistant`, which keeps the owner's own diary and trips. Through the lead:
  the role `bookkeeping`, for supplier invoices to check and pay; the role `it`, for a newcomer's accounts and devices
  and the network of a move; the role `safety`, for the register of the premises' mandatory checks.

## En français

L'office manager d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui tient le
registre des contrats et abonnements des locaux (bail, assurance, énergie, télécoms, ménage) avec leurs dates de
préavis, les fournitures et petits achats, le plan d'un déménagement ou d'un aménagement, le livret d'accueil des
visiteurs et des nouveaux arrivants, le dossier d'un déplacement professionnel, le tri du courrier entrant et des
documents administratifs avec leurs échéances, le calendrier de la vie d'équipe, et la revue annuelle des frais
généraux avec des pistes d'économies. Il travaille à partir de ce qui est déposé dans son espace de travail
(contrats, factures, courriers et scans, offres, comptages de stock, demandes de l'équipe). Il n'a accès à aucun
système, ni web, ni shell, et il ne réserve, ne commande, ne paie, ne signe et n'envoie rien.

Ce n'est ni un juriste, ni un comptable, ni un assureur : le sens d'une clause, le traitement comptable d'une dépense
et ce que couvre une police sont confirmés par eux. Chaque date et chaque montant qu'il écrit vient d'un document ou
porte la mention « à confirmer ».

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `office` (Gabin) | répond au responsable de l'espace par des fils (tâches `contracts`, `mail`, `supplies`, `travel`, `premises-plan`, `expenses-review`), tient ses registres et ses calendriers dans son espace de travail, écrit des documents de bureau pour l'espace | le besoin `model`, niveau `mid` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `purchasing`, `people` et `events` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `premises-contracts` | le registre des contrats des locaux : durée, type de renouvellement, préavis, date limite de préavis et date de décision calculées à rebours, alertes, et brouillons de lettres de résiliation |
| `supplies-tracking` | la liste des fournitures avec seuils de réapprovisionnement, le journal des demandes, le brouillon de commande dans le budget, le contrôle à réception |
| `premises-move` | le besoin, les options comparées sur le coût total, le plan à rebours depuis la date du déménagement, la liste des changements d'adresse, le budget |
| `welcome-kit` | la fiche visiteur, le guide du nouvel arrivant et la liste d'arrivée de J-14 à J+30 |
| `travel-planning` | les offres comparées sur le coût total, la durée et la souplesse, l'option conforme aux règles de frais, l'itinéraire en heures locales |
| `mail-triage` | le registre du courrier : type, échéance avec son calcul, responsable, priorité, statut, et ce qui part vers un professionnel |
| `team-calendar` | les rituels de l'année, les moments des personnes avec leur accord, les jours fériés et fermetures, et les événements confiés au rôle events |
| `overhead-review` | les frais généraux par catégorie face à l'année précédente et à l'usage, et les pistes d'économies classées par valeur et effort |

### Dans l'espace

- Rôle `office`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer` et `goals`, et son propre bloc `office-setup` (pays et ville, locaux, effectif, qui signe et
  valide, seuil d'achat, règles de frais, rituels).
- Écrit les documents `premises-contracts`, `admin-deadlines`, `team-calendar` et `overhead-review`.
- Partenaires naturels : le rôle `purchasing`, pour les achats au-delà du seuil et les nouveaux fournisseurs ; le rôle
  `finance`, pour les paiements et l'export des dépenses ; le rôle `people`, pour les arrivées et les départs ; le
  rôle `events`, pour les séminaires et les grands événements ; le rôle `assistant`, qui tient l'agenda et les
  déplacements du dirigeant. Par le responsable : le rôle `bookkeeping`, pour les factures fournisseurs à contrôler et
  à payer ; le rôle `it`, pour les comptes et les appareils d'un nouvel arrivant et le réseau d'un déménagement ; le
  rôle `safety`, pour le registre des vérifications obligatoires des locaux.
