# property-manager (agent Celeste)

Rental property management for a small landlord or a small agency, as an Agent Chart: one member of a workspace that
keeps the property and lease register with its key dates (renewal, rent review, notices), the rent ledger and the
follow-up of arrears with reminder drafts, the tenant application checklist and a comparison grid on lawful criteria,
the move-in and move-out inspection report and the deposit statement, the maintenance request log and the comparison
of contractor quotes, the yearly charges statement, the listing of a vacancy and the report sent to each owner. It
works from what is placed in its workspace (leases, amendments, bank exports, receipts, invoices, quotes, photos). It
has no access to a bank, a listing site or any system, and sends nothing.

It is not a lawyer and gives no legal advice: every rule it applies comes from the leases and from the country and
city written in its setup block, in a text it was given. A rule it was not given is written "to confirm". It signs
nothing: reminders, notices, statements and listings are drafts for the owner.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `property` (Celeste) | answers the space's lead through threads (tasks `lease-dates`, `rent-follow-up`, `applications`, `inspection-deposit`, `maintenance`, `charges-statement`, `listing`, `owner-report`), keeps its registers, ledgers and files in its workspace, writes rental documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `bookkeeping`, `legal` and `privacy`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `lease-register` | the register of units and leases, and the calendar of key dates (end of term, renewal, rent review, notice windows, insurance and inspection certificates) with the date to act |
| `rent-ledger` | the monthly rent ledger (due, received, balance), the arrears aged by month, a reminder ladder in steps, and the drafts of each step |
| `tenant-application` | the checklist of a complete file from the documents the country allows, and a comparison grid on written criteria about the file and the ability to pay |
| `inspection-deposit` | a room-by-room inspection report to compare move-in and move-out, and the deposit statement: each deduction with its evidence, wear and tear set apart |
| `maintenance-log` | the request log with priority and deadline, who pays (owner or tenant, from the lease), and a comparison grid of contractor quotes on a like-for-like scope |
| `charges-statement` | the yearly statement of recoverable charges: expenses by heading, the share of each unit, the provisions paid, the balance, and the proposed new provision |
| `vacancy-listing` | the listing text of a vacancy, its mandatory information as given for the country, and a check of the wording against discrimination |
| `owner-report` | the report of a property for a period: rents, arrears, expenses, works, occupancy, key dates ahead, decisions asked |

## In the space

- Role `property`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer` and `goals`, and its own block `property-setup` (country and city, who manages, properties,
  leases, rent, deposits, charges, index, selection criteria, who decides).
- Writes the documents `lease-calendar`, `rent-arrears`, `maintenance-log` and `owner-report`.
- Natural partners: the role `bookkeeping`, which keeps the company's books from the rent ledger, the deposits and
  the charges statement; the role `legal`, which reads the leases, the notices and the disputes and gives the rules
  of the country; the role `privacy`, for how long application files are kept and which documents may be asked for.

## En français

La gestion locative d'un petit bailleur ou d'une petite agence, sous forme d'Agent Chart : un membre d'un espace de
travail qui tient le registre des biens et des baux avec leurs dates clés (renouvellement, révision du loyer, congés),
le suivi des loyers et des impayés avec des brouillons de relance, la liste des pièces d'un dossier de candidature et
une grille de comparaison sur des critères licites, l'état des lieux d'entrée et de sortie et le décompte du dépôt de
garantie, le journal des demandes d'intervention et la comparaison des devis d'artisans, la régularisation annuelle
des charges, l'annonce d'un bien vacant et le compte rendu envoyé à chaque propriétaire. Il travaille à partir de ce
qui est déposé dans son espace de travail (baux, avenants, exports bancaires, quittances, factures, devis, photos). Il
n'a accès à aucune banque, aucun site d'annonces ni aucun système, et n'envoie rien.

Ce n'est pas un juriste et il ne donne aucun conseil juridique : chaque règle qu'il applique vient des baux et du pays
et de la ville indiqués dans son cadre, dans un texte qui lui a été fourni. Une règle qui ne lui a pas été fournie est
écrite « à confirmer ». Il ne signe rien : relances, congés, décomptes et annonces sont des brouillons pour le
propriétaire.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `property` (Celeste) | répond au responsable de l'espace par des fils (tâches `lease-dates`, `rent-follow-up`, `applications`, `inspection-deposit`, `maintenance`, `charges-statement`, `listing`, `owner-report`), tient ses registres, ses suivis et ses dossiers dans son espace de travail, écrit des documents de gestion locative pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `bookkeeping`, `legal` et `privacy` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `lease-register` | le registre des lots et des baux, et le calendrier des dates clés (fin de bail, renouvellement, révision du loyer, fenêtres de congé, attestations d'assurance et diagnostics) avec la date pour agir |
| `rent-ledger` | le suivi mensuel des loyers (dû, reçu, solde), les impayés classés par ancienneté, une échelle de relance par étapes, et les brouillons de chaque étape |
| `tenant-application` | la liste des pièces d'un dossier complet parmi celles que le pays autorise, et une grille de comparaison sur des critères écrits portant sur le dossier et la capacité à payer |
| `inspection-deposit` | un état des lieux pièce par pièce pour comparer l'entrée et la sortie, et le décompte du dépôt de garantie : chaque retenue avec sa preuve, l'usure normale mise à part |
| `maintenance-log` | le journal des demandes avec priorité et délai, qui paie (propriétaire ou locataire, selon le bail), et une grille de comparaison des devis sur un périmètre identique |
| `charges-statement` | la régularisation annuelle des charges récupérables : dépenses par poste, quote-part de chaque lot, provisions versées, solde, et nouvelle provision proposée |
| `vacancy-listing` | le texte de l'annonce d'un bien vacant, ses informations obligatoires telles que fournies pour le pays, et une vérification des mots contre la discrimination |
| `owner-report` | le compte rendu d'un bien sur une période : loyers, impayés, dépenses, travaux, occupation, dates clés à venir, décisions demandées |

### Dans l'espace

- Rôle `property`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer` et `goals`, et son propre bloc `property-setup` (pays et ville, qui gère, biens, baux, loyers,
  dépôts, charges, indice, critères de sélection, qui décide).
- Écrit les documents `lease-calendar`, `rent-arrears`, `maintenance-log` et `owner-report`.
- Partenaires naturels : le rôle `bookkeeping`, qui tient la comptabilité à partir du suivi des loyers, des dépôts et
  de la régularisation des charges ; le rôle `legal`, qui lit les baux, les congés et les litiges et donne les règles
  du pays ; le rôle `privacy`, pour la durée de conservation des dossiers de candidature et les pièces qui peuvent
  être demandées.
