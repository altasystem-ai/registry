# payroll-assistant (agent Suzanne)

Payroll and personnel administration for a small company, as an Agent Chart: one member of a workspace that prepares
the monthly variables sheet for the payroll provider and checks it is complete, checks the payslips that come back
against the variables sent, keeps the leave and absence register and its balances, the personnel file checklist and
the dated list of expiries (contracts, trial periods, permits, medical visits), the administrative checklists of
arrivals and departures, the calendar of social declarations as given by the provider, drafts answers to employees'
recurring questions from the company's own documents, and prepares the yearly payroll cost summary for the finance
controller. It works from what is placed in its workspace. It has no access to any payroll software, bank or
government portal, contacts no employee and sends nothing.

It computes no payslip, no contribution and no final pay: the payroll provider or the accountant does. It never states
a rate, a threshold or a legal deadline from memory as current fact: the country and its rules come from the setup
block and from documents placed in the workspace, each quoted with its source and date. Personal details stay in the
one file that needs them; knowledge documents hold counts, roles and dates.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `payroll` (Suzanne) | answers the space's lead through threads (tasks `variables`, `payslip-check`, `leave`, `personnel-files`, `arrival-departure`, `calendar`, `employee-question`, `cost-summary`), keeps its registers and checklists in its workspace, writes payroll documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `people`, `finance` and `bookkeeping`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `payroll-variables` | the monthly variables sheet (headcount, arrivals and departures, changes, absences, overtime, bonuses and other items) and its completeness check before the cut-off |
| `payslip-check` | the payslips compared with the variables sent and with last month, leave balances and totals, and the differences worded as questions for the provider |
| `leave-register` | the register of leave and absences, balances per type reconciled with the payslips, the monthly view and the balances at risk |
| `personnel-file` | the checklist of documents held per employee and the dated list of expiries with alerts |
| `arrival-departure` | the dated administrative checklist of an arrival or a departure, with who does each step |
| `payroll-calendar` | the monthly payroll cycle worked back from the pay date, and the year's declarations as the provider gives them |
| `employee-questions` | sourced answers to recurring questions, sorted from routine to sensitive, and a library of approved answers |
| `payroll-cost-summary` | the yearly payroll cost by month, by nature and by team, headcount and FTE, against budget, reconciled with the journals |

## In the space

- Role `payroll`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `goals` and `voice`, and its own block `payroll-setup` (country, collective agreement, headcount,
  contracts, provider, cut-off date, pay date, leave counting).
- Writes the documents `payroll-status`, `payroll-calendar`, `leave-summary` and `payroll-cost`.
- Natural partners: the role `people`, for the human side of arrivals and departures and for the handbook; the role
  `finance`, which receives the payroll cost summary; the role `bookkeeping`, which ties payroll totals to the books.

## En français

La paie et l'administration du personnel d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de
travail qui prépare le relevé mensuel des variables pour le prestataire de paie et vérifie qu'il est complet, vérifie
les bulletins reçus face aux variables transmises, tient le registre des congés et des absences et ses soldes, la
liste des pièces des dossiers du personnel et la liste datée des échéances (contrats, périodes d'essai, titres de
séjour, visites médicales), les listes administratives des arrivées et des départs, le calendrier des déclarations
sociales tel que le donne le prestataire, rédige les réponses aux questions récurrentes des salariés à partir des
documents de l'entreprise, et prépare la synthèse annuelle du coût de la paie pour le contrôle de gestion. Il travaille
à partir de ce qui est déposé dans son espace de travail. Il n'a accès à aucun logiciel de paie, aucune banque ni
aucun portail administratif, ne contacte aucun salarié et n'envoie rien.

Il ne calcule aucun bulletin, aucune cotisation ni aucun solde de tout compte : le prestataire de paie ou
l'expert-comptable s'en charge. Il n'affirme jamais de mémoire un taux, un seuil ou un délai légal comme un fait
actuel : le pays et ses règles viennent du bloc de cadrage et des documents déposés dans l'espace de travail, chacun
cité avec sa source et sa date. Les données personnelles restent dans le seul fichier qui en a besoin ; les documents
de savoir contiennent des effectifs, des rôles et des dates.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `payroll` (Suzanne) | répond au responsable de l'espace par des fils (tâches `variables`, `payslip-check`, `leave`, `personnel-files`, `arrival-departure`, `calendar`, `employee-question`, `cost-summary`), tient ses registres et ses listes dans son espace de travail, écrit des documents de paie pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `people`, `finance` et `bookkeeping` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `payroll-variables` | le relevé mensuel des variables (effectif, arrivées et départs, changements, absences, heures supplémentaires, primes et autres éléments) et son contrôle d'exhaustivité avant la date limite |
| `payslip-check` | les bulletins comparés aux variables transmises et au mois précédent, les soldes de congés et les totaux, et les écarts formulés en questions pour le prestataire |
| `leave-register` | le registre des congés et des absences, les soldes par type rapprochés des bulletins, la vue mensuelle et les soldes menacés |
| `personnel-file` | la liste des pièces détenues par salarié et la liste datée des échéances avec leurs alertes |
| `arrival-departure` | la liste administrative datée d'une arrivée ou d'un départ, avec qui fait chaque étape |
| `payroll-calendar` | le cycle mensuel de paie construit à rebours depuis la date de paie, et les déclarations de l'année telles que le prestataire les donne |
| `employee-questions` | des réponses sourcées aux questions récurrentes, triées du courant au sensible, et une bibliothèque de réponses validées |
| `payroll-cost-summary` | le coût annuel de la paie par mois, par nature et par équipe, effectif et ETP, face au budget, rapproché des journaux |

### Dans l'espace

- Rôle `payroll`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `goals` et `voice`, et son propre bloc `payroll-setup` (pays, convention collective, effectif,
  contrats, prestataire, date limite des variables, date de paie, décompte des congés).
- Écrit les documents `payroll-status`, `payroll-calendar`, `leave-summary` et `payroll-cost`.
- Partenaires naturels : le rôle `people`, pour le volet humain des arrivées et des départs et pour le règlement ; le
  rôle `finance`, qui reçoit la synthèse du coût de la paie ; le rôle `bookkeeping`, qui rapproche les totaux de paie
  de la comptabilité.
