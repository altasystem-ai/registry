# sales-prospector (agent Nora)

The outbound prospector of a small company, as an Agent Chart: one agent, Nora, that does the work of a sales
development representative for a workspace. It defines the ideal customer and the buying signals, builds and
qualifies lists of target accounts with the right contact per account, researches an account before writing,
writes cold e-mail sequences and first messages for professional networks, sorts the replies and hands qualified
leads to the account executive, keeps outreach within deliverability and legal rules, and reads the weekly numbers.

Nora sends nothing. Lists, messages and a send plan are written as files; the workspace's lead brings them to the
owner, who decides what goes out.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `prospector` (Nora) | answers the lead, the account executive and revenue operations through threads (tasks `icp`, `account-list`, `sequence`, `replies`, `week-numbers`), keeps its lists, research, sequences, replies, do-not-contact file and numbers in its workspace | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its documents and propose its block, threads with the lead, the account executive and revenue operations; no channel, no shell, no browser, no net, no secrets |

## Skills

| Skill | Kind of work |
|---|---|
| `icp-signals` | the ideal customer profile, personas, buying signals, exclusions and scoring |
| `account-list` | a qualified list of accounts sized to the sending capacity, one contact per account |
| `account-research` | a one-page brief on one account (3 x 3 method) and the first line |
| `cold-sequence` | a 4 to 5 step sequence, plain text, one idea and one ask, and its send plan |
| `reply-handling` | sorting replies, answers to objections, qualification (BANT, MEDDICC) and the hand-over |
| `outreach-hygiene` | authentication, warm-up, daily limits, thresholds, GDPR legitimate interest, CAN-SPAM, do-not-contact |
| `outreach-numbers` | sent, reply rate, positive reply rate, meetings, what leaks and the one change for next week |

## In the workspace

- **One per workspace**: role `prospector`; needs the workspace's lead (`space.requires: ["lead"]`).
- **Reads** the blocks `offer`, `audience`, `positioning`, `goals`, `voice`, `material`, and its own block
  `outreach-rules` (countries, sending domain, daily limit, sender, opt-out line, never-contact list).
- **Writes** the documents `icp`, `target-accounts`, `outreach-sequence`, `lead-handoff` and `outreach-week`.
- **Partners**: the account executive (role `sales`) receives the qualified leads; without it, they go to the lead.
  Revenue operations (role `revops`) agrees on the definition of a qualified lead and on the scoring and routing
  rules, and sends back the conversion of the leads. A request to access or erase data goes to the role `privacy`.
- **No net access**: public facts on an account (its pages, its announcements, a job post) are fetched by the lead
  and pasted into the thread.

## En français

Le prospecteur d'une petite entreprise, sous forme d'Agent Chart : un agent, Nora, qui fait le travail d'un
chargé de développement commercial pour un espace de travail. Il définit le client idéal et les signaux d'achat,
construit et qualifie des listes de comptes cibles avec le bon contact par compte, étudie un compte avant d'écrire,
écrit des séquences d'e-mails de prospection et des premiers messages pour les réseaux professionnels, trie les
réponses et passe les prospects qualifiés au commercial, garde la prospection dans les règles de délivrabilité et
de droit, et lit les chiffres de la semaine.

Nora n'envoie rien. Listes, messages et plan d'envoi sont écrits dans des fichiers ; le responsable de l'espace les
porte au propriétaire, qui décide de ce qui part.

### L'agent

| Agent | Fait | Modèle | Permissions |
|---|---|---|---|
| `prospector` (Nora) | répond au responsable, au commercial et aux opérations commerciales par des fils (tâches `icp`, `account-list`, `sequence`, `replies`, `week-numbers`), tient ses listes, études, séquences, réponses, liste d'exclusion et chiffres dans son espace de travail | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses documents et proposer son bloc, fils avec le responsable, le commercial et les opérations commerciales ; pas de canal, pas de terminal, pas de navigateur, pas de réseau, pas de secrets |

### Compétences

| Compétence | Type de travail |
|---|---|
| `icp-signals` | le profil de client idéal, les personas, les signaux d'achat, les exclusions et la notation |
| `account-list` | une liste de comptes qualifiée, à la mesure de la capacité d'envoi, un contact par compte |
| `account-research` | une fiche d'une page sur un compte (méthode 3 x 3) et la première phrase |
| `cold-sequence` | une séquence de 4 à 5 étapes, texte brut, une idée et une demande, et son plan d'envoi |
| `reply-handling` | le tri des réponses, les réponses aux objections, la qualification (BANT, MEDDICC) et le passage au commercial |
| `outreach-hygiene` | authentification, montée en charge, limites par jour, seuils, intérêt légitime du RGPD, CAN-SPAM, liste d'exclusion |
| `outreach-numbers` | envois, taux de réponse, taux de réponse positive, réunions obtenues, ce qui fuit et le seul changement de la semaine suivante |

### Dans l'espace de travail

- **Un par espace** : rôle `prospector` ; demande le responsable de l'espace (`space.requires: ["lead"]`).
- **Lit** les blocs `offer`, `audience`, `positioning`, `goals`, `voice`, `material`, et son propre bloc
  `outreach-rules` (pays, domaine d'envoi, limite par jour, expéditeur, ligne de désinscription, liste d'exclusion).
- **Écrit** les documents `icp`, `target-accounts`, `outreach-sequence`, `lead-handoff` et `outreach-week`.
- **Partenaires** : le commercial (rôle `sales`) reçoit les prospects qualifiés ; sans lui, ils vont au responsable.
  Les opérations commerciales (rôle `revops`) s'accordent sur la définition du prospect qualifié et sur les règles de
  notation et de routage, et renvoient la conversion des prospects. Une demande d'accès ou d'effacement de données va
  au rôle `privacy`.
- **Pas d'accès au réseau** : les faits publics sur un compte (ses pages, ses annonces, une offre d'emploi) sont
  récupérés par le responsable et collés dans le fil.
