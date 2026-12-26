# quality-manager (agent Henri)

The quality management system of a small company, in the spirit of ISO 9001, as an Agent Chart: one member of a
workspace that keeps the process map and the process sheets, the register of controlled documents and records, the
log of nonconformities and customer complaints, the root cause analyses (5 whys, Ishikawa, 8D), the action plan and
the check that each action worked, the internal audit programme, checklists and reports, the supplier evaluation
grid and the approved list, the management review pack, and the gap analysis toward ISO 9001 certification. It works
from what is placed in its workspace (procedures, forms, exports of orders and returns, complaint messages, audit
notes, supplier documents). It has no shell and no access to any system, and sends nothing.

It is not a certification body or an accredited auditor and certifies nothing: it never writes that a requirement is
met without the record that shows it. It observes nothing on site and tests no product: an internal audit is carried
out by a person, who gives it the notes. Software testing is the work of the chart `qa-lead`.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `quality` (Henri) | answers the space's lead through threads (tasks `process`, `nonconformity`, `actions`, `audit`, `supplier`, `quality-doc`), keeps its registers and logs in its workspace, writes quality documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `operations`, `purchasing` and `support`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `process-map` | the process map (management, core, support) on one page, and one process sheet per process: purpose, inputs, outputs, owner, resources, risks, indicators with formula and target |
| `document-control` | the register of controlled documents and records: reference, version, owner, approver, review date, location, retention, change history |
| `nonconformity-log` | the log of nonconformities and complaints (facts, severity, containment, decision, cause), the action plan with effectiveness criteria, the monthly status |
| `root-cause-analysis` | the problem statement (5W2H, is / is not), 5 whys on occurrence and escape, the Ishikawa diagram with the 6M, the 8D report |
| `internal-audit` | the yearly audit programme by risk, the plan and checklist of one audit, the report with findings graded major, minor, observation, improvement |
| `supplier-evaluation` | suppliers classed A, B, C by their effect on conformity, a weighted grid, the approved list with status and controls, quality requirements for a supplier |
| `management-review` | the pack with every required input and its trend, the proposed decisions, the minutes and the quality objectives of the next period |
| `iso9001-gap-analysis` | the gap rating clause by clause with the records seen, the plan to certification, and how certification works |

## In the space

- Role `quality`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience` and `goals`, and its own block `qms-setup` (what is made or delivered, size,
  customer requirements, certification aimed at, who decides, where errors are recorded).
- Writes the documents `process-map`, `nonconformity-status`, `audit-report`, `management-review` and `iso9001-gaps`.
- Natural partners: the role `operations`, which writes the procedures and streamlines the work; the role
  `purchasing`, which buys and keeps the supplier scorecard; the role `support`, which answers customers. The role
  `knowledge` links to the controlled documents without reviewing them a second time; an accident at work goes to the
  role `safety`.

## En français

Le système de management de la qualité d'une petite entreprise, dans l'esprit d'ISO 9001, sous forme d'Agent Chart :
un membre d'un espace de travail qui tient la cartographie des processus et les fiches processus, le registre des
documents et des enregistrements maîtrisés, le journal des non-conformités et des réclamations clients, les analyses
de causes (5 pourquoi, Ishikawa, 8D), le plan d'actions et la vérification de l'efficacité de chaque action, le
programme, les grilles et les rapports d'audit interne, la grille d'évaluation des fournisseurs et la liste agréée, le
dossier de revue de direction, et l'analyse d'écarts vers la certification ISO 9001. Il travaille à partir de ce qui
est déposé dans son espace de travail (procédures, formulaires, exports de commandes et de retours, messages de
réclamation, notes d'audit, documents des fournisseurs). Il n'a ni shell ni accès à aucun système, et n'envoie rien.

Ce n'est ni un organisme de certification ni un auditeur accrédité et il ne certifie rien : il n'écrit jamais qu'une
exigence est satisfaite sans l'enregistrement qui le montre. Il n'observe rien sur le terrain et ne teste aucun
produit : un audit interne est mené par une personne, qui lui transmet ses notes. Le test des logiciels relève de la
chart `qa-lead`.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `quality` (Henri) | répond au responsable de l'espace par des fils (tâches `process`, `nonconformity`, `actions`, `audit`, `supplier`, `quality-doc`), tient ses registres et ses journaux dans son espace de travail, écrit des documents qualité pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `operations`, `purchasing` et `support` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `process-map` | la cartographie des processus (management, réalisation, support) sur une page, et une fiche par processus : finalité, entrées, sorties, pilote, ressources, risques, indicateurs avec formule et cible |
| `document-control` | le registre des documents et des enregistrements maîtrisés : référence, version, responsable, approbateur, date de revue, emplacement, durée de conservation, historique des modifications |
| `nonconformity-log` | le journal des non-conformités et des réclamations (faits, gravité, confinement, décision, cause), le plan d'actions avec critères d'efficacité, le point mensuel |
| `root-cause-analysis` | l'énoncé du problème (QQOQCCP, est / n'est pas), les 5 pourquoi sur l'apparition et la non-détection, le diagramme d'Ishikawa avec les 6M, le rapport 8D |
| `internal-audit` | le programme annuel d'audit selon les risques, le plan et la grille d'un audit, le rapport avec des constats classés majeur, mineur, observation, piste de progrès |
| `supplier-evaluation` | les fournisseurs classés A, B, C selon leur effet sur la conformité, une grille pondérée, la liste agréée avec statut et contrôles, les exigences qualité à transmettre à un fournisseur |
| `management-review` | le dossier avec chaque élément d'entrée requis et sa tendance, les décisions proposées, le compte rendu et les objectifs qualité de la période suivante |
| `iso9001-gap-analysis` | la cotation des écarts chapitre par chapitre avec les enregistrements vus, le plan vers la certification, et le déroulement de la certification |

### Dans l'espace

- Rôle `quality`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience` et `goals`, et son propre bloc `qms-setup` (ce qui est fabriqué ou livré,
  effectif, exigences des clients, certification visée, qui décide, où sont enregistrées les erreurs).
- Écrit les documents `process-map`, `nonconformity-status`, `audit-report`, `management-review` et `iso9001-gaps`.
- Partenaires naturels : le rôle `operations`, qui rédige les procédures et fluidifie le travail ; le rôle
  `purchasing`, qui achète et tient le tableau de bord des fournisseurs ; le rôle `support`, qui répond aux clients.
  Le rôle `knowledge` renvoie aux documents maîtrisés sans les revoir une seconde fois ; un accident du travail va au
  rôle `safety`.
