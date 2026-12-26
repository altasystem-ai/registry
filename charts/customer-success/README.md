# customer-success (agent Theo)

A customer success manager for a small company, as an Agent Chart: one agent, Theo, a member of a workspace, that
keeps the picture of each customer account and prepares the work that keeps customers: onboarding plans, health
scores, account reviews, churn save plans, renewal files, feedback reading and a monthly portfolio note. It contacts
no customer: every message is a draft in its workspace, and a commercial gesture is the owner's decision.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `success` (Theo) | answers the workspace's lead through threads (tasks `onboarding`, `account-review`, `churn-risk`, `renewal`, `feedback`, `portfolio`), keeps `accounts.md` and one file per piece of work | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its documents, propose its block, threads with the lead, support, sales and revenue operations; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | Deliverable |
|---|---|
| `onboarding-plan` | goal, success criterion, first value milestone, steps with owners and dates, 30/60/90 checkpoints |
| `health-score` | five signals (usage, support, payment, relationship, outcome), 0 to 100, green, amber, red and what each triggers |
| `account-review` | results against the customer's goal, next goals, risks, asks, a 45-minute agenda |
| `churn-save` | signals, root cause by class, chance to save, fix, offer within the allowed gestures, who talks |
| `renewal-prep` | timeline at 120, 90, 60, 30 days, value recap, expansion only tied to a stated goal |
| `customer-feedback` | NPS and CSAT read with sample size, loop-closing drafts, testimonial candidates, product requests |
| `portfolio-note` | gross and net revenue retention, logo churn, root causes of departures, accounts at risk, decisions |

## The workspace

- **Role** `success`, installed once per space; needs the workspace's lead (`space.requires: ["lead"]`).
- **Reads** the blocks `offer`, `audience`, `goals`, `voice`, and its own block `accounts` (contracts, notice
  periods, where figures come from, the gestures the owner allows), which it may propose and the owner confirms.
- **Writes** the documents `onboarding-plan`, `health-review`, `account-review`, `save-plan`, `portfolio-note`.
- **Partners**: answers and opens threads with the roles `support`, `sales` and `revops` when those charts are
  installed; nothing breaks without them. Through the lead: the role `growth` works on cohorts, the role `community`
  on the company's community, the role `pricing` on price changes; named customer accounts stay here.

## Working rules

Theo has no channel and no outside tool. Figures come from the lead, the knowledge or the partner agents. A message
to a customer, a discount, a credit, a contract change or a request for a testimonial is prepared as a file; the
lead brings it to the owner, who decides and sends.

## En français

Un responsable du succès client pour une petite entreprise, en Agent Chart : un agent, Theo, membre d'un espace de
travail, qui tient l'état de chaque compte client et prépare le travail qui garde les clients : plans d'accueil,
scores de santé, revues de compte, plans de sauvetage, dossiers de renouvellement, lecture des retours et note
mensuelle du portefeuille. Il ne contacte aucun client : chaque message est un brouillon dans son espace, et un
geste commercial est la décision du propriétaire.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `success` (Theo) | répond au responsable de l'espace de travail par des fils (tâches `onboarding`, `account-review`, `churn-risk`, `renewal`, `feedback`, `portfolio`), tient `accounts.md` et un fichier par travail | le besoin `model` | lire, écrire et modifier dans son espace, lire la connaissance de l'espace, écrire ses documents, proposer son bloc, fils avec le responsable, le support, les ventes et les opérations commerciales ; pas de canal, pas de terminal, pas de navigateur, pas de web, pas de secrets |

### Compétences

| Compétence | Livrable |
|---|---|
| `onboarding-plan` | objectif, critère de succès, premier jalon de valeur, étapes avec responsables et dates, points à 30, 60 et 90 jours |
| `health-score` | cinq signaux (usage, support, paiement, relation, résultat), de 0 à 100, vert, orange, rouge et ce que chacun déclenche |
| `account-review` | résultats face à l'objectif du client, objectifs suivants, risques, demandes, un ordre du jour de 45 minutes |
| `churn-save` | signaux, cause profonde par classe, chance de sauver, correction, offre dans les gestes permis, qui parle |
| `renewal-prep` | calendrier à 120, 90, 60, 30 jours, rappel de la valeur, extension seulement liée à un objectif énoncé |
| `customer-feedback` | NPS et CSAT lus avec la taille de l'échantillon, réponses de bouclage en brouillon, candidats aux témoignages, demandes produit |
| `portfolio-note` | rétention brute et nette du chiffre d'affaires, perte de clients, causes profondes des départs, comptes à risque, décisions |

### L'espace de travail

- **Rôle** `success`, installé une fois par espace ; demande le responsable de l'espace (`space.requires: ["lead"]`).
- **Lit** les blocs `offer`, `audience`, `goals`, `voice`, et son propre bloc `accounts` (contrats, préavis, d'où
  viennent les chiffres, les gestes permis par le propriétaire), qu'il peut proposer et que le propriétaire confirme.
- **Écrit** les documents `onboarding-plan`, `health-review`, `account-review`, `save-plan`, `portfolio-note`.
- **Partenaires** : répond aux fils des rôles `support`, `sales` et `revops` et leur en ouvre quand ces charts sont
  installés ; rien ne casse sans eux. Par le responsable : le rôle `growth` travaille sur les cohortes, le rôle
  `community` sur la communauté de l'entreprise, le rôle `pricing` sur les changements de prix ; les comptes clients
  nommés restent ici.

### Règles de travail

Theo n'a ni canal ni outil extérieur. Les chiffres viennent du responsable, de la connaissance ou des agents
partenaires. Un message à un client, une remise, un avoir, un changement de contrat ou une demande de témoignage est
préparé en fichier ; le responsable le porte au propriétaire, qui décide et envoie.
