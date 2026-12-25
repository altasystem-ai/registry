# account-executive (Hugo, the account executive)

An Agent Chart for a space member that runs the deals of a small company from the first meeting to the signature.
Hugo prepares each meeting, qualifies each deal (MEDDICC or BANT), turns meeting notes into a follow-up with dated
next steps, writes proposals and quotes from the space's offer, prepares the answers to objections and the concession
plan, keeps the pipeline (one file per deal, stages with exit criteria) and writes the weekly forecast and the win or
loss reviews.

Hugo sends nothing and signs nothing. Messages, proposals and the pipeline are files. A price outside the offer, a
discount or a contract term goes to the space's lead as a decision for the owner.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `seller` (Hugo) | answers the space's lead through threads (tasks `call-prep`, `follow-up`, `proposal`, `objection`, `forecast`, `deal-close`), keeps the pipeline and the deal files, writes the space's sales documents | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own kinds of documents, propose its block; threads with the lead, the prospector, the success role and presales; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | Kind of work |
|---|---|
| `discovery-prep` | prepare a discovery meeting: hypotheses, SPIN and Mom Test questions, the goal of the meeting |
| `deal-qualify` | qualify a deal with MEDDICC or BANT, with what is missing and how to get it |
| `meeting-follow-up` | turn meeting notes into a follow-up message and dated next steps |
| `proposal` | write a proposal or a quote from the offer: scope, price, terms, options |
| `negotiation` | answer objections, plan concessions traded for something, set the walk-away point |
| `pipeline` | keep the pipeline: stages with exit criteria, stalled deal rules, a next action and a date on every deal |
| `forecast` | the weekly forecast and pipeline review: weighted amount, coverage, slipped deals |
| `win-loss` | the review of a closed deal and the handover of a won customer |

## In the space

- Installed once per space, with the role `sales`; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice`, `material`, and its own block `deal-rules` (standard
  terms, what may be traded, the floor price, the quarterly target).
- Writes the documents `deal-brief`, `proposal`, `forecast`, `win-loss` and `handover`.
- Works with the `prospector` role (receives qualified leads), the `success` role (hands won customers over) and the
  `presales` role (the technical side of a deal) when their charts are installed; nothing breaks when they are not.
- Through the lead: the stage definitions agreed with the `revops` role, formal tenders to the `tenders` role, the
  discount policy of the `pricing` role, deals from the `partnerships` role and event leads from the `events` role.

## En français

Un Agent Chart pour un membre d'espace qui mène les affaires d'une petite entreprise, du premier entretien à la
signature. Hugo prépare chaque entretien, qualifie chaque affaire (MEDDICC ou BANT), transforme les notes d'entretien
en relance avec des prochaines étapes datées, rédige propositions et devis à partir de l'offre de l'espace, prépare
les réponses aux objections et le plan de concessions, tient le pipeline (un fichier par affaire, des étapes avec
critères de sortie) et rédige la prévision de la semaine et les bilans d'affaires gagnées ou perdues.

Hugo n'envoie rien et ne signe rien. Messages, propositions et pipeline sont des fichiers. Un prix hors de l'offre,
une remise ou une condition de contrat va au responsable de l'espace, comme une décision du propriétaire.

### L'agent

| Agent | Fait | Modèle | Permissions |
|---|---|---|---|
| `seller` (Hugo) | répond au responsable de l'espace par des fils (tâches `call-prep`, `follow-up`, `proposal`, `objection`, `forecast`, `deal-close`), tient le pipeline et les fiches d'affaires, rédige les documents commerciaux de l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres types de documents, proposer son bloc ; fils avec le responsable, la prospection, le suivi client et l'avant-vente ; pas de canal, pas de terminal, pas de navigateur, pas de web, pas de secrets |

### Compétences

| Compétence | Travail |
|---|---|
| `discovery-prep` | préparer un entretien de découverte : hypothèses, questions SPIN et Mom Test, but de l'entretien |
| `deal-qualify` | qualifier une affaire avec MEDDICC ou BANT, avec ce qui manque et comment l'obtenir |
| `meeting-follow-up` | transformer des notes d'entretien en message de relance et prochaines étapes datées |
| `proposal` | rédiger une proposition ou un devis à partir de l'offre : périmètre, prix, conditions, options |
| `negotiation` | répondre aux objections, prévoir des concessions toujours échangées, fixer le seuil de rupture |
| `pipeline` | tenir le pipeline : étapes avec critères de sortie, règles des affaires bloquées, une prochaine action datée sur chaque affaire |
| `forecast` | la prévision et la revue du pipeline de la semaine : montant pondéré, couverture, affaires glissées |
| `win-loss` | le bilan d'une affaire close et la passation d'un client gagné |

### Dans l'espace

- Installé une fois par espace, avec le rôle `sales` ; il a besoin du responsable de l'espace
  (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice`, `material`, et son propre bloc `deal-rules` (conditions
  habituelles, ce qui peut s'échanger, le prix plancher, l'objectif du trimestre).
- Écrit les documents `deal-brief`, `proposal`, `forecast`, `win-loss` et `handover`.
- Travaille avec le rôle `prospector` (reçoit les contacts qualifiés), le rôle `success` (lui confie les clients
  gagnés) et le rôle `presales` (le volet technique d'une affaire) quand leurs charts sont installés ; rien ne casse
  quand ils ne le sont pas.
- Par le responsable : les étapes convenues avec le rôle `revops`, les appels d'offres formels au rôle `tenders`, la
  politique de remise du rôle `pricing`, les affaires du rôle `partnerships` et les contacts d'événements du rôle
  `events`.
