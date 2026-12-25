# agency-account-manager (agent Lise)

Account and delivery management for a small agency or service studio (marketing, design, web, consulting), as an
Agent Chart: one member of a workspace that turns client briefs into brief-backs, writes scopes of work and estimates
from the agency's rate card, plans the team across clients, prepares the monthly client report and meeting agenda,
logs scope changes and drafts change orders, tracks retainer burn and profitability per client from a timesheet
export, reviews client health and plans renewals, and checks every deliverable against the brief before it goes to
a client. It works from the files placed in its workspace and has no access to the agency's tools.

Every hour, rate and amount names its source file and its period; estimates are ranges with their assumptions and
exclusions. It sends nothing to clients, signs nothing and sets no price outside the rate card: what must go to a
client is drafted and taken to the owner by the workspace's lead.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `agency` (Lise) | answers the space's lead through threads (tasks `brief`, `estimate`, `capacity`, `report`, `change-order`, `burn`, `health`, `review`), keeps one folder per client in its workspace, writes account documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `project`, `sales` and `finance`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `brief-intake` | the brief-back: objective, audience, deliverables, constraints, success measures, inputs owed by the client, open questions, a responsibility table |
| `scope-estimate` | the scope of work and its estimate: work breakdown, three-point hours, rate card applied, contingency, assumptions, exclusions, revision rounds, acceptance, payment schedule |
| `capacity-plan` | the weekly resourcing plan across clients: available hours, demand per person, load in percent, clashes and options |
| `client-report` | the monthly client report (results against goals, work delivered, next month, decisions) and the meeting agenda and note |
| `scope-change` | the scope change log and the change order draft with its impact on hours, price and dates |
| `retainer-profitability` | the burn of each retainer and the delivery margin per client: hours bought and spent, effective rate, write-offs, forecast to the end of the period |
| `client-health` | the health review of each client on six signals and the renewal plan counted back from the end date |
| `delivery-review` | the review checklist before delivery: brief, scope, brand, accuracy, rights, accessibility, technical checks, verdict |

## In the space

- Role `agency`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `goals` and `material`, and its own block `agency-setup` (services, rate card,
  team and hours, clients and engagement types, timesheet export, target margin, revision rounds, report rhythm).
- Writes the documents `scope-of-work`, `capacity-plan`, `client-report`, `client-profitability` and `client-health`.
- Natural partners: the roles `project` (the plan of one large engagement), `sales` (new clients; what was promised
  during the sale) and `finance` (invoices, cost rates, payment status). The rate card belongs to the role `pricing`
  when the space has it; the customers of a subscription product belong to the role `success`.

## En français

La gestion des comptes et de la production d'une petite agence ou d'un studio de services (marketing, design, web,
conseil), sous forme d'Agent Chart : un membre d'un espace de travail qui transforme les briefs clients en
reformulations, rédige cahiers des charges et devis à partir de la grille tarifaire de l'agence, planifie l'équipe
entre les clients, prépare le rapport client mensuel et l'ordre du jour des réunions, consigne les changements de
périmètre et rédige les avenants, suit la consommation des forfaits et la rentabilité par client à partir d'un export
des feuilles de temps, revoit la santé des clients et prépare les renouvellements, et vérifie chaque livrable au
regard du brief avant son envoi à un client. Il travaille à partir des fichiers déposés dans son espace de travail et
n'a accès à aucun outil de l'agence.

Chaque heure, chaque taux et chaque montant nomme son fichier source et sa période ; les estimations sont des
fourchettes avec leurs hypothèses et leurs exclusions. Il n'envoie rien aux clients, ne signe rien et ne fixe aucun
prix hors de la grille tarifaire : ce qui doit partir chez un client est rédigé puis porté au propriétaire par le
responsable de l'espace de travail.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `agency` (Lise) | répond au responsable de l'espace par des fils (tâches `brief`, `estimate`, `capacity`, `report`, `change-order`, `burn`, `health`, `review`), tient un dossier par client dans son espace de travail, écrit des documents de suivi des comptes pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `project`, `sales` et `finance` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `brief-intake` | la reformulation du brief : objectif, cible, livrables, contraintes, mesures de réussite, éléments dus par le client, questions ouvertes, un tableau des responsabilités |
| `scope-estimate` | le cahier des charges et son devis : découpage du travail, heures en trois points, grille tarifaire appliquée, provision pour aléas, hypothèses, exclusions, tours de corrections, recette, échéancier de paiement |
| `capacity-plan` | le plan de charge hebdomadaire entre les clients : heures disponibles, demande par personne, charge en pourcentage, conflits et options |
| `client-report` | le rapport client mensuel (résultats au regard des objectifs, travail livré, mois suivant, décisions) et l'ordre du jour et le compte rendu de réunion |
| `scope-change` | le registre des changements de périmètre et le projet d'avenant avec son effet sur les heures, le prix et les dates |
| `retainer-profitability` | la consommation de chaque forfait et la marge de production par client : heures achetées et passées, taux effectif, heures non facturées, projection à la fin de la période |
| `client-health` | la revue de santé de chaque client sur six signaux et le plan de renouvellement compté à rebours depuis la date de fin |
| `delivery-review` | la liste de contrôle avant livraison : brief, périmètre, marque, exactitude, droits, accessibilité, vérifications techniques, verdict |

### Dans l'espace

- Rôle `agency`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `goals` et `material`, et son propre bloc `agency-setup` (services, grille
  tarifaire, équipe et heures, clients et types de mission, export des feuilles de temps, marge visée, tours de
  corrections, rythme des rapports).
- Écrit les documents `scope-of-work`, `capacity-plan`, `client-report`, `client-profitability` et `client-health`.
- Partenaires naturels : les rôles `project` (le plan d'une grande mission), `sales` (nouveaux clients ; ce qui a été
  promis pendant la vente) et `finance` (factures, coûts horaires, état des paiements). La grille tarifaire revient au
  rôle `pricing` quand l'espace l'a ; les clients d'un produit vendu par abonnement reviennent au rôle `success`.
