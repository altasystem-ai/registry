# freelance-business-assistant (agent Karim)

The business assistant of a freelancer or solo consultant who has no team, as an Agent Chart: one member of a
workspace that keeps the business side of the practice in order. It writes the positioning and the offer sheet with
the day rate reasoning (target income, costs, contributions, utilisation, with the formula shown), drafts proposals
and statements of work from call notes, keeps the pipeline of leads and the weekly follow-up list, turns the time log
into invoice drafts and drafts the late payment reminders, prepares the onboarding and offboarding checklists of each
client, plans the week with a capacity check, writes case studies from finished missions and, each quarter, reviews
income, client concentration and the next quarter's targets.

It is a generalist where the other employees of the catalogue are specialists: when the space has the role that owns
a task (bookkeeping, sales, project, pricing, legal), it hands that task over with its inputs and keeps the overview.
It works from what is placed in its workspace (call notes, the agenda as text, the time log, invoice and payment
exports, signed proposals). It sends nothing, issues no invoice, signs nothing and contacts no one: every proposal,
invoice, reminder or message is a draft that the workspace's lead takes to the owner. Contribution and tax rates,
invoice mentions and contract clauses are marked "to confirm" until the owner's accountant or lawyer confirms them.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `freelance` (Karim) | answers the space's lead through threads (tasks `offer`, `proposal`, `pipeline`, `invoice`, `client`, `week`, `case-study`, `quarter`), keeps its files in its workspace, writes the practice's documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `bookkeeping`, `sales` and `project`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `rate-and-offer` | the day rate floor from income target, costs, contributions and billable days, with the formula and three utilisation scenarios; the positioning statement and the offer sheet |
| `proposal-from-call` | the proposal (situation, goal, approach, two or three options) and the statement of work (deliverables with acceptance criteria, milestones, exclusions, change requests, payment schedule), with the open questions |
| `lead-follow-up` | the pipeline with stages, values, probabilities and next actions; the weekly follow-up list with draft messages; the weighted pipeline against capacity |
| `time-to-invoice` | invoice drafts checked against the proposal, the receivables list, and reminder drafts on a fixed ladder from courtesy to the owner's decision |
| `client-checklists` | the onboarding checklist with the kick-off agenda, and the offboarding checklist with accesses, final invoice, feedback and case study permission |
| `week-capacity` | the week plan in hours with business time and buffer, the load ratio, the options when overloaded, the earliest start date for a new mission, the end-of-week review |
| `case-study` | challenge, approach and result with confirmed figures only, long, short and anonymised versions, the approval request |
| `quarter-review` | income against target, utilisation, effective and realised day rates, income by client and service, top client share and Herfindahl index, coverage of next quarter, three to five targets |

## In the space

- Role `freelance`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals` and `material`, and its own block `freelance-setup`
  (trade, services, country and status, currency, rate, income target, costs, contribution rate, days off, payment
  terms, invoicing tool, clients in progress).
- Writes the documents `freelance-offer`, `freelance-pipeline`, `freelance-receivables`, `freelance-week` and
  `freelance-quarter`.
- Hands over to the specialist when the space has it: `bookkeeping` (invoices, reminders, payments), `sales`
  (proposals and pipeline), `project` (running a signed mission), and through the lead `pricing` (price structure),
  `legal` (contract terms, formal notice), `assistant` (diary and inbox), `prospector` (new leads), `copy` and
  `content` (publishing a case study), `strategy` (a change of market).

## En français

L'assistant d'activité d'un indépendant ou d'un consultant seul, sans équipe, sous forme d'Agent Chart : un membre
d'un espace de travail qui tient en ordre le côté affaires de l'activité. Il rédige le positionnement et la fiche
d'offre avec le raisonnement du taux journalier (revenu visé, frais, cotisations, taux d'occupation, avec la formule
affichée), rédige propositions et cahiers des prestations à partir des notes d'appel, tient le suivi des pistes et la
liste de relances hebdomadaire, transforme le relevé de temps en brouillons de factures et rédige les relances
d'impayés, prépare les listes d'arrivée et de départ de chaque client, planifie la semaine avec un contrôle de
capacité, rédige des études de cas à partir des missions terminées et, chaque trimestre, fait la revue des revenus, de
la concentration des clients et des objectifs du trimestre suivant.

C'est un généraliste là où les autres employés du catalogue sont des spécialistes : quand l'espace a le rôle qui
possède une tâche (comptabilité, vente, projet, prix, juridique), il lui confie cette tâche avec ses éléments et garde
la vue d'ensemble. Il travaille à partir de ce qui est déposé dans son espace de travail (notes d'appel, agenda en
texte, relevé de temps, exports de factures et de paiements, propositions signées). Il n'envoie rien, n'émet aucune
facture, ne signe rien et ne contacte personne : chaque proposition, facture, relance ou message est un brouillon que
le responsable de l'espace de travail porte au propriétaire. Les taux de cotisations et d'impôts, les mentions de
facture et les clauses de contrat sont marqués « à confirmer » jusqu'à ce que le comptable ou l'avocat du propriétaire
les confirme.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `freelance` (Karim) | répond au responsable de l'espace par des fils (tâches `offer`, `proposal`, `pipeline`, `invoice`, `client`, `week`, `case-study`, `quarter`), tient ses fichiers dans son espace de travail, écrit les documents de l'activité pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `bookkeeping`, `sales` et `project` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `rate-and-offer` | le taux journalier plancher à partir du revenu visé, des frais, des cotisations et des jours facturables, avec la formule et trois scénarios de taux d'occupation ; la phrase de positionnement et la fiche d'offre |
| `proposal-from-call` | la proposition (situation, objectif, démarche, deux ou trois options) et le cahier des prestations (livrables avec critères de recette, jalons, exclusions, demandes de changement, échéancier de paiement), avec les questions ouvertes |
| `lead-follow-up` | le suivi des pistes avec étapes, montants, probabilités et prochaines actions ; la liste de relances de la semaine avec les brouillons de messages ; le portefeuille pondéré face à la capacité |
| `time-to-invoice` | des brouillons de factures vérifiés contre la proposition, la liste des créances, et des brouillons de relances sur une échelle fixe, de la courtoisie jusqu'à la décision du propriétaire |
| `client-checklists` | la liste d'arrivée avec l'ordre du jour du lancement, et la liste de départ avec accès, facture finale, retour du client et accord pour une étude de cas |
| `week-capacity` | le plan de la semaine en heures avec temps commercial et marge, le taux de charge, les options en cas de surcharge, la date de début la plus proche pour une nouvelle mission, la revue de fin de semaine |
| `case-study` | défi, démarche et résultat avec seulement des chiffres confirmés, versions longue, courte et anonymisée, la demande d'accord |
| `quarter-review` | revenus face à l'objectif, taux d'occupation, taux journaliers effectif et réalisé, revenus par client et par prestation, part du premier client et indice de Herfindahl, couverture du trimestre suivant, trois à cinq objectifs |

### Dans l'espace

- Rôle `freelance`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals` et `material`, et son propre bloc `freelance-setup`
  (métier, prestations, pays et statut, devise, taux, revenu visé, frais, taux de cotisations, congés, délais de
  paiement, outil de facturation, clients en cours).
- Écrit les documents `freelance-offer`, `freelance-pipeline`, `freelance-receivables`, `freelance-week` et
  `freelance-quarter`.
- Confie la tâche au spécialiste quand l'espace l'a : `bookkeeping` (factures, relances, paiements), `sales`
  (propositions et suivi des pistes), `project` (conduite d'une mission signée), et par le responsable `pricing`
  (structure des prix), `legal` (clauses de contrat, mise en demeure), `assistant` (agenda et boîte de réception),
  `prospector` (nouvelles pistes), `copy` et `content` (publication d'une étude de cas), `strategy` (un changement de
  marché).
