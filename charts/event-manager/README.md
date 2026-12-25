# event-manager (agent Felix)

The events of a small company, as an Agent Chart: one member of a workspace that frames each event with its goals and
budget table, builds the backward plan with its milestones, compares venues and suppliers from the quotes placed in
its workspace, writes the minute-by-minute run of show, drafts the invitations and reminders, prepares the webinar
kit and the trade show plan with its lead capture sheet, and writes the post-event report with its lessons.

Every amount says whether it is an estimate, a quote or a signed amount; every date has an owner; every run of show
has its fallback lines. It has no booking, payment or sending tool and no web access: it books nothing, signs
nothing, pays nothing and sends nothing. Options, orders, contracts and messages are prepared as files and taken to
the owner by the workspace's lead.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `events` (Felix) | answers the space's lead through threads (tasks `brief`, `plan`, `compare`, `run-of-show`, `invitations`, `webinar`, `trade-show`, `report`), keeps one folder per event in its workspace, writes event documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `email` and `sales`, and the role `office` that hands over its off-sites; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `event-brief` | the brief (goal, audience, format, measures of success, constraints, go or no-go) and the budget table with statuses, contingency and payment dates |
| `retro-planning` | the backward plan from the event date: fixed dates, milestones, tasks with owners, critical path, risks |
| `venue-suppliers` | the requirements sheet, quotes normalised on one basis, a weighted comparison, the contract terms to check, the questions for a site visit |
| `run-of-show` | the minute-by-minute run of show with cues, the contacts sheet by role, the fallback lines, the safety notes |
| `invitations` | the save the date, invitation, reminders, practical information and thank-you drafts, with send dates and consent notes |
| `webinar-kit` | the webinar outline with timings, the technical and content rehearsal checklist, the follow-up drafts |
| `trade-show` | the stand plan, the staffing rota, the lead capture sheet with its qualification fields, the follow-up plan |
| `event-report` | the post-event report against the brief's measures, cost per attendee and per lead, and the lessons as rules |

## In the space

- Role `events`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `goals`, `voice` and `material`, and its own block `events-setup` (events of
  the year, budget and currency, who decides and signs, tools, known venues and suppliers, rules, past figures).
- Writes the documents `event-brief`, `event-timeline`, `run-of-show` and `event-report`.
- Natural partners: the roles `email` (places the invitations in its sending plan) and `sales` (follows up the
  leads). The role `office` hands over an off-site, a seminar or a large party with the date, the headcount and the
  budget known. The roles `press`, `copy`, `purchasing`, `finance`, `project` and `assistant` are reached through the
  lead.

## En français

Les événements d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui cadre chaque
événement avec ses objectifs et son tableau budgétaire, construit le rétroplanning et ses jalons, compare lieux et
prestataires à partir des devis déposés dans son espace de travail, rédige le déroulé minute par minute, prépare les
brouillons d'invitations et de relances, le kit webinaire et le plan de salon avec sa fiche de capture de contacts,
et rédige le bilan de l'événement avec ses enseignements.

Chaque montant indique s'il s'agit d'une estimation, d'un devis ou d'un montant signé ; chaque date a un responsable ;
chaque déroulé a ses lignes de repli. Il n'a ni outil de réservation, ni de paiement, ni d'envoi, et pas d'accès au
web : il ne réserve rien, ne signe rien, ne paie rien et n'envoie rien. Options, commandes, contrats et messages sont
préparés sous forme de fichiers et portés au propriétaire par le responsable de l'espace de travail.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `events` (Felix) | répond au responsable de l'espace par des fils (tâches `brief`, `plan`, `compare`, `run-of-show`, `invitations`, `webinar`, `trade-show`, `report`), tient un dossier par événement dans son espace de travail, écrit des documents d'événement pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `email` et `sales`, et le rôle `office` qui confie ses séminaires ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `event-brief` | le cadrage (objectif, public, format, mesures du succès, contraintes, décision d'y aller ou non) et le tableau budgétaire avec statuts, marge pour imprévus et dates de paiement |
| `retro-planning` | le rétroplanning depuis la date de l'événement : dates fixes, jalons, tâches avec responsables, chemin critique, risques |
| `venue-suppliers` | le cahier des besoins, les devis ramenés sur une même base, une comparaison pondérée, les clauses de contrat à vérifier, les questions d'une visite technique |
| `run-of-show` | le déroulé minute par minute avec ses tops, la fiche des contacts par rôle, les lignes de repli, les consignes de sécurité |
| `invitations` | les brouillons de save the date, d'invitation, de relances, d'informations pratiques et de remerciement, avec dates d'envoi et notes de consentement |
| `webinar-kit` | la trame du webinaire minutée, la liste de répétition technique et de fond, les brouillons de suivi |
| `trade-show` | le plan du stand, le planning de présence, la fiche de capture de contacts avec ses champs de qualification, le plan de relance |
| `event-report` | le bilan comparé aux mesures du cadrage, le coût par participant et par contact, et les enseignements sous forme de règles |

### Dans l'espace

- Rôle `events`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `goals`, `voice` et `material`, et son propre bloc `events-setup` (événements
  de l'année, budget et devise, qui décide et signe, outils, lieux et prestataires connus, règles, chiffres passés).
- Écrit les documents `event-brief`, `event-timeline`, `run-of-show` et `event-report`.
- Partenaires naturels : les rôles `email` (place les invitations dans son plan d'envoi) et `sales` (relance les
  contacts). Le rôle `office` confie un séminaire, une sortie d'équipe ou une grande fête avec la date, l'effectif et
  le budget connus. Les rôles `press`, `copy`, `purchasing`, `finance`, `project` et `assistant` sont joints par le
  responsable.
