# customer-support (agent Lina)

The support agent of a small company, as an Agent Chart: one agent, Lina, member of a space, that sorts incoming
customer requests, drafts replies in the company's voice from its written support policy, keeps the help centre and
the saved replies, writes reproducible bug and incident reports, prepares refund and complaint decisions, and writes
the weekly support review. It sends nothing itself: requests reach it through the space's lead, and every reply goes
back to the lead.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `support` (Lina) | answers the space's lead through threads (tasks `triage`, `reply`, `help-article`, `escalation`, `review`), keeps a queue of open cases, writes help articles, saved replies, bug reports and weekly reviews as documents of the space | the need `model` | read, write and edit in its workspace, read and write the space's knowledge, propose the chart's block, threads with the lead and the roles `success` and `product`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | For |
|---|---|
| `request-triage` | category, impact and urgency, priority P1 to P4, who acts, first answer due |
| `reply-draft` | acknowledge, answer, next step, from the policy and the help centre only |
| `help-article` | one question per article, steps, when it does not apply, from solved cases |
| `saved-reply` | reusable replies with fields and the cases where they must not be used |
| `bug-escalation` | severity S1 to S4, steps to reproduce, affected customers, holding reply |
| `refund-complaint` | the policy check, the HEARD steps, an owner decision for anything outside the policy |
| `support-review` | volumes, response and resolution times, top reasons for contact, satisfaction, actions |

## The space

- Installed once per space; it holds the role `support` and needs the space's lead (`space.requires: ["lead"]`).
- It reads the space's blocks `offer`, `audience`, `voice`, `material`, `goals`, and its own block `policy`: support
  hours, response targets, refund and return rules, what support may offer alone, what is never promised.
- It writes documents of kinds `support-review`, `help-article`, `saved-reply` and `bug-report`.
- It works with the roles `success` and `product` when those charts are in the space; without them, through the lead.
- Through the lead: data requests go to the role `privacy`, complaints that need an analysis to the role `quality`;
  the roles `ecommerce`, `community` and `docs` exchange with it the questions customers ask.

## What it never does alone

It has no channel and no outside tool. A reply, a refund, a gesture, an exception to the policy, a public answer:
it prepares them, and they go out only when the owner says yes, through the lead.

## En français

L'agent de support d'une petite entreprise, sous forme d'Agent Chart : un agent, Lina, membre d'un espace, qui trie
les demandes des clients, rédige les réponses dans la voix de l'entreprise à partir de sa politique de support
écrite, tient le centre d'aide et les réponses types, écrit des rapports de bogue et d'incident reproductibles,
prépare les décisions de remboursement et de réclamation, et écrit la revue hebdomadaire du support. Il n'envoie rien
lui-même : les demandes lui arrivent par le responsable de l'espace, et chaque réponse revient au responsable.

### L'agent

| Agent | Fait | Modèle | Permissions |
|---|---|---|---|
| `support` (Lina) | répond au responsable de l'espace par des fils (tâches `triage`, `reply`, `help-article`, `escalation`, `review`), tient une file des cas ouverts, écrit les articles d'aide, les réponses types, les rapports de bogue et les revues de la semaine comme documents de l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire et écrire le savoir de l'espace, proposer le bloc du chart, fils avec le responsable et les rôles `success` et `product` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Pour |
|---|---|
| `request-triage` | catégorie, impact et urgence, priorité P1 à P4, qui agit, première réponse due |
| `reply-draft` | accuser réception, répondre, étape suivante, à partir de la politique et du centre d'aide seulement |
| `help-article` | une question par article, les étapes, quand cela ne s'applique pas, à partir des cas résolus |
| `saved-reply` | des réponses réutilisables avec leurs champs et les cas où ne pas les utiliser |
| `bug-escalation` | gravité S1 à S4, étapes pour reproduire, clients touchés, réponse d'attente |
| `refund-complaint` | la vérification de la politique, les étapes HEARD, une décision du propriétaire pour tout ce qui en sort |
| `support-review` | volumes, délais de réponse et de résolution, principaux motifs de contact, satisfaction, actions |

### L'espace

- Installé une fois par espace ; il tient le rôle `support` et demande le responsable de l'espace
  (`space.requires: ["lead"]`).
- Il lit les blocs de l'espace `offer`, `audience`, `voice`, `material`, `goals`, et son propre bloc `policy` : heures
  du support, délais visés, règles de remboursement et de retour, ce que le support peut proposer seul, ce qui n'est
  jamais promis.
- Il écrit des documents des types `support-review`, `help-article`, `saved-reply` et `bug-report`.
- Il travaille avec les rôles `success` et `product` quand ces charts sont dans l'espace ; sans eux, par le
  responsable.
- Par le responsable : les demandes sur les données vont au rôle `privacy`, les réclamations à analyser au rôle
  `quality` ; les rôles `ecommerce`, `community` et `docs` échangent avec lui les questions que posent les clients.

### Ce qu'il ne fait jamais seul

Il n'a ni canal ni outil extérieur. Une réponse, un remboursement, un geste, une exception à la politique, une réponse
publique : il les prépare, et ils ne partent que lorsque le propriétaire dit oui, par le responsable.
