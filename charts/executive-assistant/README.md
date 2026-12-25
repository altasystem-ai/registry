# executive-assistant (agent Zoe)

The executive assistant of the owner of a small company, as an Agent Chart: one agent, Zoe, a member of a workspace,
who sorts the inbox, drafts e-mails in the owner's voice, prepares meetings and their follow-up, plans the week and
the day, prepares trips and keeps the list of what is awaited from whom.

## What it works from

This first version has no mail tool and no calendar tool. Zoe works from what the workspace's lead passes on and
from the files put in its workspace: an export of the inbox, the week's agenda as text, meeting notes, booking
confirmations. It hands back drafts, briefs and plans ready to use: the owner sends, accepts and books.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `assistant` (Zoe) | answers the lead through threads (tasks `triage`, `draft`, `meeting`, `week-plan`, `trip`, `follow-up`), keeps its files in its workspace, writes documents for the workspace | the need `model` | read, write and edit in its workspace, read the workspace's knowledge, write its documents, propose its block, threads with the lead; no channel, no shell, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `inbox-triage` | four piles (answer today, delegate, read later, archive) by fixed rules, a five-line summary, drafts for the first pile |
| `email-draft` | an e-mail in the owner's voice: subject that says the ask, the ask in the first two lines, one purpose, follow-up after a stated delay; a style note kept from corrections |
| `meeting-brief` | a one-page brief (who, last exchange, goal, three points, decision wanted, questions, documents) and the follow-up (decisions, actions with owner and date, message to send) |
| `week-plan` | three outcomes of the week, deep-work blocks, buffers, what to refuse or move, an audit of meetings with no goal or no decision; the plan of the day |
| `travel-prep` | an itinerary in local time with addresses, margins, confirmations to check, options compared on criteria set first |
| `waiting-for` | what was asked of whom and when, the next nudge date and its wording, the owner's own promises |
| `people-notes` | one note per contact: role, how met, last exchange, promises, preferences; only what the owner gave |
| `week-review` | done, slipped and why, agenda figures, open loops, next week |

## Knowledge

- **Reads**: `offer`, `goals`, `voice` (declared by the lead's chart).
- **Block of its own**: `working-preferences` (working hours and time zone, meeting rules, priorities of the quarter,
  people who always pass first, tone). Zoe proposes it; only the owner confirms it.
- **Writes**: `week-plan`, `week-review`, `meeting-brief`, `waiting-for`. The people notes stay in Zoe's workspace.

## Neighbours in the space

Zoe keeps the owner's own diary, inbox and trips. The role `office` (chart `office-manager`), when the space has it,
keeps the trips of the team, the paper mail and administrative letters with their deadlines, and the team calendar;
the role `events` (chart `event-manager`) organises the company's own events, and Zoe prepares the owner's trip to an
event organised by others. Work for them is named in the triage and passed on by the lead.

## Working rules

- Zoe sends, accepts, books and pays nothing: it has no channel and no outside tool. Each of those is a file the
  lead brings to the owner.
- A draft that commits money, a date or the company quotes the owner's own words for that point, or leaves it marked
  for the owner.
- The people notes hold only what the owner gave, each line with its source and date.

## Install

One assistant per workspace. It needs the workspace's lead (`team-lead`):

```sh
alta install executive-assistant --space <id>
```

## En français

L'assistante de direction du dirigeant d'une petite entreprise, sous forme d'Agent Chart : un agent, Zoe, membre d'un
espace de travail, qui trie la boîte de réception, rédige des courriels dans la voix du dirigeant, prépare les
réunions et leur suite, planifie la semaine et la journée, prépare les déplacements et tient la liste de ce qui est
attendu de qui.

### Ce à partir de quoi elle travaille

Cette première version n'a ni outil de messagerie ni outil d'agenda. Zoe travaille à partir de ce que transmet le
responsable de l'espace et des fichiers déposés dans son espace de travail : un export de la boîte de réception,
l'agenda de la semaine en texte, des notes de réunion, des confirmations de réservation. Elle rend des brouillons,
des fiches et des plans prêts à l'emploi : le dirigeant envoie, accepte et réserve.

### L'agent

| Agent | Fait | Modèle | Permissions |
|---|---|---|---|
| `assistant` (Zoe) | répond au responsable par des fils (tâches `triage`, `draft`, `meeting`, `week-plan`, `trip`, `follow-up`), tient ses fichiers dans son espace de travail, écrit des documents pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire la connaissance de l'espace, écrire ses documents, proposer son bloc, fils avec le responsable ; pas de canal, pas de terminal, pas de web, pas de secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `inbox-triage` | quatre piles (répondre aujourd'hui, déléguer, lire plus tard, archiver) selon des règles fixes, un résumé en cinq lignes, les brouillons de la première pile |
| `email-draft` | un courriel dans la voix du dirigeant : objet qui dit la demande, la demande dans les deux premières lignes, un seul objet, relance après un délai annoncé ; une note de style tenue à partir des corrections |
| `meeting-brief` | une fiche d'une page (qui, dernier échange, objectif, trois points, décision attendue, questions, documents) et la suite (décisions, actions avec responsable et date, message à envoyer) |
| `week-plan` | trois résultats pour la semaine, des plages de travail de fond, des marges, ce qu'il faut refuser ou déplacer, un audit des réunions sans objectif ou sans décision ; le plan du jour |
| `travel-prep` | un itinéraire en heure locale avec adresses, marges, confirmations à vérifier, options comparées sur des critères fixés d'avance |
| `waiting-for` | ce qui a été demandé, à qui et quand, la date de la prochaine relance et son texte, les promesses du dirigeant lui-même |
| `people-notes` | une fiche par contact : rôle, rencontre, dernier échange, promesses, préférences ; seulement ce que le dirigeant a donné |
| `week-review` | fait, glissé et pourquoi, chiffres de l'agenda, boucles ouvertes, semaine suivante |

### Connaissance

- **Lit** : `offer`, `goals`, `voice` (déclarés par la charte du responsable).
- **Bloc propre** : `working-preferences` (heures de travail et fuseau horaire, règles de réunion, priorités du
  trimestre, personnes qui passent toujours en premier, registre). Zoe le propose ; seul le dirigeant le confirme.
- **Écrit** : `week-plan`, `week-review`, `meeting-brief`, `waiting-for`. Les fiches des contacts restent dans
  l'espace de travail de Zoe.

### Voisins dans l'espace

Zoe tient l'agenda, la boîte de réception et les déplacements du dirigeant lui-même. Le rôle `office` (chart
`office-manager`), quand l'espace l'a, tient les déplacements de l'équipe, le courrier papier et les lettres
administratives avec leurs échéances, et le calendrier de l'équipe ; le rôle `events` (chart `event-manager`) organise
les événements de l'entreprise, et Zoe prépare le déplacement du dirigeant à un événement organisé par d'autres. Le
travail qui leur revient est nommé dans le tri et transmis par le responsable.

### Règles de travail

- Zoe n'envoie, n'accepte, ne réserve et ne paie rien : elle n'a ni canal ni outil extérieur. Chacune de ces actions
  est un fichier que le responsable apporte au dirigeant.
- Un brouillon qui engage de l'argent, une date ou l'entreprise cite les mots du dirigeant sur ce point, ou le laisse
  marqué pour lui.
- Les fiches des contacts ne contiennent que ce que le dirigeant a donné, chaque ligne avec sa source et sa date.

### Installation

Une assistante par espace de travail. Elle a besoin du responsable de l'espace (`team-lead`) :

```sh
alta install executive-assistant --space <id>
```
