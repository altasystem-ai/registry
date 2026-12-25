# community-manager (agent Nina)

The community of users or members of a small company, as an Agent Chart: one member of a workspace that writes the
community strategy and the member journey, the code of conduct and the moderation guide with its escalation ladder,
the welcome and onboarding sequence, the programming calendar (rituals, sessions of questions and answers,
challenges), the champions programme, the monthly health report from the platform's exports, the feedback digest
for the product team, and the conflict and crisis playbook. The community may live on a forum, a Discord server, a
Slack group or meet in person as a user club.

It has no access to the platform: it works from exports, saved threads, the moderation log and the moderators' notes
placed in its workspace. It posts nothing, warns no one and bans no one: every message and every moderation step is a
draft that a moderator or the owner decides on and carries out. Publishing on the company's social media accounts is
not its work.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `community` (Nina) | answers the space's lead through threads (tasks `strategy`, `conduct`, `onboarding`, `calendar`, `champions`, `health`, `feedback`, `conflict`), keeps its files and drafts in its workspace, writes community documents for the space | the need `model`, tier `mid` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `support` and `product`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `community-strategy` | the purpose, the members aimed at, the value exchange, the member journey on the commitment curve, levels in the spirit of the Orbit model, goals and measures, the one-page charter |
| `code-of-conduct` | the code of conduct members read, the moderation guide with a four-rung escalation ladder and the acts removed at once, message templates, the appeal, the moderation log |
| `member-onboarding` | the welcome and onboarding sequence from joining to the first contribution, its messages, and its measures (activation, time to first post) |
| `programming-calendar` | the quarter's calendar of rituals, sessions of questions and answers, challenges and events, a brief per session, the review of each format |
| `champions-programme` | the criteria from evidence, the levels, what champions are given and asked, the invitation, the yearly review and how someone leaves the programme |
| `health-report` | the monthly report from exports: growth, activity, activation, retention by cohort, response time and answer rate, moderation, three actions |
| `feedback-digest` | themes counted by distinct members, quotes by role, the impact, what is already known, and the replies to close the loop |
| `conflict-crisis` | the severity grid, the first-hour steps, the case file, the drafts for moderators and members, the hand-off to the press or legal roles, the review |

## In the space

- Role `community`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `goals` and `voice`, and its own block `community-setup` (platform, purpose,
  members, moderators and their hours, existing rules, what the company can offer, country, available exports).
- Writes the documents `community-strategy`, `community-rules`, `community-calendar`, `community-health` and
  `community-feedback`.
- Natural partners: the role `support`, which answers each customer's case; the role `product`, which receives the
  feedback digest. Customer accounts belong to the role `success`, the press to the role `press`, a member paid to
  create content to the role `creators`.

## En français

La communauté d'utilisateurs ou de membres d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace
de travail qui rédige la stratégie de communauté et le parcours des membres, le code de conduite et le guide de
modération avec son échelle de sanctions, la séquence d'accueil et d'intégration, le calendrier d'animation
(rituels réguliers, sessions de questions-réponses, défis), le programme d'ambassadeurs, le bilan de santé
mensuel à partir des exports de la plateforme, la synthèse des retours pour l'équipe produit, et le guide de gestion
des conflits et des crises. La communauté peut vivre sur un forum, un serveur Discord, un groupe Slack, ou se réunir
en présentiel comme un club d'utilisateurs.

Il n'a pas accès à la plateforme : il travaille à partir des exports, des discussions enregistrées, du journal de
modération et des notes des modérateurs déposés dans son espace de travail. Il ne publie rien, n'avertit ni n'exclut
personne : chaque message et chaque mesure de modération est un brouillon qu'un modérateur ou le propriétaire décide
et applique. La publication sur les réseaux sociaux de l'entreprise ne fait pas partie de son travail.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `community` (Nina) | répond au responsable de l'espace par des fils (tâches `strategy`, `conduct`, `onboarding`, `calendar`, `champions`, `health`, `feedback`, `conflict`), tient ses fichiers et ses brouillons dans son espace de travail, écrit des documents de communauté pour l'espace | le besoin `model`, niveau `mid` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `support` et `product` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `community-strategy` | la raison d'être, les membres visés, l'échange de valeur, le parcours des membres sur la courbe d'engagement, des niveaux dans l'esprit du modèle Orbit, les objectifs et les mesures, la charte d'une page |
| `code-of-conduct` | le code de conduite lu par les membres, le guide de modération avec une échelle de sanctions à quatre échelons et les actes retirés sur-le-champ, des modèles de messages, le recours, le journal de modération |
| `member-onboarding` | la séquence d'accueil et d'intégration de l'arrivée à la première contribution, ses messages, et ses mesures (activation, délai avant le premier message) |
| `programming-calendar` | le calendrier du trimestre : rituels réguliers, sessions de questions-réponses, défis et événements, une fiche par session, le bilan de chaque format |
| `champions-programme` | les critères fondés sur des preuves, les niveaux, ce que les ambassadeurs reçoivent et ce qui leur est demandé, l'invitation, le bilan annuel et la façon de quitter le programme |
| `health-report` | le bilan mensuel à partir d'exports : croissance, activité, activation, rétention par cohorte, délai et taux de réponse, modération, trois actions |
| `feedback-digest` | les thèmes comptés en membres distincts, des citations par rôle, l'impact, ce qui est déjà connu, et les réponses pour boucler la boucle |
| `conflict-crisis` | la grille de gravité, les étapes de la première heure, le dossier du cas, les brouillons pour les modérateurs et les membres, le relais vers les rôles presse ou juridique, le retour d'expérience |

### Dans l'espace

- Rôle `community`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `goals` et `voice`, et son propre bloc `community-setup` (plateforme, raison
  d'être, membres, modérateurs et leurs horaires, règles existantes, ce que l'entreprise peut offrir, pays, exports
  disponibles).
- Écrit les documents `community-strategy`, `community-rules`, `community-calendar`, `community-health` et
  `community-feedback`.
- Partenaires naturels : le rôle `support`, qui répond à chaque demande client ; le rôle `product`, qui reçoit la
  synthèse des retours. Les comptes clients relèvent du rôle `success`, la presse du rôle `press`, un membre payé pour
  créer du contenu du rôle `creators`.
