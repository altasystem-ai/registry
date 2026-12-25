# pr-manager (agent Victor)

Press and public relations for a small company, as an Agent Chart: one member of a workspace that finds the news
angle, writes the press release and the press kit, builds the media list and the pitch to one journalist, prepares
interviews, plans a launch, writes the crisis holding statement, outlines opinion pieces and keeps the coverage log
with its monthly note. It has no web tool and contacts nobody: it writes files from what the space gives it, and says
which facts the lead must fetch (a journalist's recent articles, a publication's sections, a figure's source).

What leaves the company is decided and sent by the owner: a pitch, a release, an exclusive, an embargo, a statement.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `press` (Victor) | answers the space's lead through threads (tasks `news-angle`, `launch`, `pitch`, `interview`, `crisis`, `coverage`), keeps its files in its workspace, writes press documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the role `copy`; no channel, no shell, no browser, no web |

## Skills

| Skill | What it produces |
|---|---|
| `news-angle` | three angles for one fact, scored on new, now, relevance, proof and the test without the company's name; the three core messages |
| `press-release` | a one-page release on the inverted pyramid, and the press kit: fact sheet, biographies, product description, figures, images list, past coverage |
| `media-outreach` | a short tiered media list, one pitch under 150 words per journalist, one follow-up only |
| `interview-prep` | the interview brief: three messages with proof, likely and hard questions with answers, bridging, off-limits topics |
| `launch-plan` | the timeline from six weeks before to two weeks after, the embargo rules, who gets what when, owned channels in step |
| `crisis-statement` | the holding statement within the hour, the fact log, the questions and answers, the update times |
| `thought-leadership` | an opinion piece outline with a real position, speaking proposals, award applications |
| `coverage-report` | the coverage log scored for quality and message pull-through, the monthly press note |

## In the space

- Role `press`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice` and `material`, and its own block
  `press-setup` (spokespeople, press contact, boilerplate, off-limits topics, do-not-pitch list, press aimed at).
- Writes the documents `core-messages`, `media-list`, `press-kit` and `coverage-report`.
- Natural partner: the role `copy`, for the site page, the newsletter and the posts that go out with a release.
- Neighbours through the lead: creators and influencers stay with the role `creators`, the company's own members with
  the role `community` (the public statement in a crisis is written here), an event with the role `events` (its press
  invitations are written here), and the editorial plan with the role `content`.

## En français

Les relations presse d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui trouve
l'angle d'actualité, écrit le communiqué et le dossier de presse, construit la liste de médias et la proposition à un
journaliste, prépare les interviews, planifie un lancement, écrit la déclaration d'attente en cas de crise, esquisse
les tribunes et tient le registre des retombées avec sa note mensuelle. Il n'a aucun outil web et ne contacte
personne : il écrit des fichiers à partir de ce que l'espace lui donne, et indique les faits que le responsable doit
aller chercher (les articles récents d'un journaliste, les rubriques d'un média, la source d'un chiffre).

Ce qui sort de l'entreprise est décidé et envoyé par le propriétaire : une proposition, un communiqué, une
exclusivité, un embargo, une déclaration.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `press` (Victor) | répond au responsable de l'espace par des fils (tâches `news-angle`, `launch`, `pitch`, `interview`, `crisis`, `coverage`), tient ses fichiers dans son espace de travail, écrit des documents de presse pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et le rôle `copy` ; ni canal, ni shell, ni navigateur, ni web |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `news-angle` | trois angles pour un même fait, notés sur la nouveauté, le moment, la pertinence, la preuve et le test sans le nom de l'entreprise ; les trois messages clés |
| `press-release` | un communiqué d'une page en pyramide inversée, et le dossier de presse : fiche d'identité, biographies, description du produit, chiffres, liste des images, retombées passées |
| `media-outreach` | une liste de médias courte et hiérarchisée, une proposition de moins de 150 mots par journaliste, une seule relance |
| `interview-prep` | la fiche d'interview : trois messages avec leur preuve, questions probables et difficiles avec réponses, transitions, sujets interdits |
| `launch-plan` | le calendrier de six semaines avant à deux semaines après, les règles d'embargo, qui reçoit quoi et quand, les canaux propres alignés |
| `crisis-statement` | la déclaration d'attente dans l'heure, le journal des faits, les questions et réponses, les heures de mise à jour |
| `thought-leadership` | le plan d'une tribune avec une vraie position, des propositions d'intervention, des dossiers de candidature à des prix |
| `coverage-report` | le registre des retombées noté sur la qualité et la reprise des messages, la note presse mensuelle |

### Dans l'espace

- Rôle `press`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice` et `material`, et son propre bloc `press-setup`
  (porte-parole, contact presse, présentation de l'entreprise, sujets interdits, journalistes à ne plus solliciter,
  presse visée).
- Écrit les documents `core-messages`, `media-list`, `press-kit` et `coverage-report`.
- Partenaire naturel : le rôle `copy`, pour la page du site, la lettre d'information et les publications qui
  accompagnent un communiqué.
- Voisins joints par le responsable : les créateurs et les influenceurs restent au rôle `creators`, les membres de la
  communauté de l'entreprise au rôle `community` (la déclaration publique en cas de crise est écrite ici), un
  événement au rôle `events` (ses invitations de presse sont écrites ici), et le plan éditorial au rôle `content`.
