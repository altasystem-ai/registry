# sales-engineer (agent Louis)

Pre-sales engineering for a small company, as an Agent Chart: one member of a workspace that carries the technical
side of each deal. It writes the technical discovery notes and the requirements register, demo scripts built on the
buyer's situation, proof-of-concept plans with measurable success criteria and their results, technical answers to
RFPs and buyers' questions from the product documentation, the solution design note with its architecture described
in words, answers to technical objections, competitive technical battlecards from public material, and the handover
file to delivery after the sale. It works from what is placed in its workspace (meeting notes, deal files, buyers'
documents, product documentation, release notes, public material saved as text). It has no access to the product,
to any demo environment or to any other system, runs no demo and sends nothing.

It promises nothing the documentation does not say. A roadmap statement, a custom development, a service level or a
price is the owner's decision; until then it is written "proposed" in every file.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `presales` (Louis) | answers the space's lead through threads (tasks `discovery`, `demo`, `poc`, `questions`, `solution`, `objection`, `battlecard`, `handover`), keeps the technical files of each deal and the answer library in its workspace, writes pre-sales documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `sales`, `cto`, `security`, `tenders` and `project`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `technical-discovery` | discovery notes (current process, systems and data flows, constraints, success measures, people by role) and the requirements register with MoSCoW priority and fit against the documented product |
| `demo-script` | a demo script built on two or three of the buyer's problems: outcome first, tell-show-tell scenes tied to requirement ids, timing, risks and fallbacks, the environment checklist and the debrief |
| `proof-of-concept` | the check that a proof is the right step, the mutual plan with scope, success criteria (measure, threshold, judge), environment, people, schedule and decision meeting, then the results report |
| `technical-answers` | answers to technical questions and the technical part of RFPs, each with a compliance code, its source and its date; the questions routed to security, sales or tenders; the technical answer library |
| `solution-design` | the solution design note: context, building blocks and deployment in words, data flows, identity, non-functional answers, design decisions, traceability to every requirement, assumptions, out of scope, risks |
| `technical-objections` | the answer to a technical objection (listen, acknowledge, explore, respond), its type, its evidence, the question back, and the product gaps counted for the product team |
| `competitive-battlecard` | a one-page technical battlecard per competitor from dated public sources: comparison on buyers' criteria, where the company wins and loses, traps and facts, discovery questions, proof points |
| `delivery-handover` | the handover file to delivery: scope as signed, requirements and how they are met, the register of every technical commitment with its source, what the buyer provides, open questions, risks, first steps and meeting agendas |

## In the space

- Role `presales`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning` and `material`, and its own block `presales-setup` (product and
  versions, where the documentation is, deployment options, who approves commitments, who delivers, competitors).
- Writes the documents `solution-design`, `poc-plan`, `technical-answers`, `battlecard` and `delivery-handover`.
- Natural partners: the role `sales`, which owns the deal, the price and the commercial handover; the role `tenders`,
  which owns formal tenders and their submission; the role `security`, which answers for the company's own
  controls and certificates; the role `cto`, which owns the product and its roadmap; the role `project`, which
  receives the handover and delivers. Through the lead: a contract clause goes to the role `legal`, a data
  protection duty to the role `privacy`.

## En français

L'avant-vente technique d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui
porte le volet technique de chaque affaire. Il rédige les notes de découverte technique et le registre des
exigences, des scénarios de démonstration bâtis sur la situation de l'acheteur, des plans de preuve de concept avec
des critères de succès mesurables et leurs résultats, les réponses techniques aux appels d'offres et aux questions
des acheteurs à partir de la documentation produit, la note de conception de la solution avec son architecture
décrite en mots, les réponses aux objections techniques, des fiches de combat techniques à partir de sources
publiques, et le dossier de passation à l'équipe de mise en œuvre après la vente. Il travaille à partir de ce qui est
déposé dans son espace de travail (notes de réunion, dossiers d'affaires, documents des acheteurs, documentation
produit, notes de version, sources publiques enregistrées en texte). Il n'a accès ni au produit, ni à un
environnement de démonstration, ni à aucun autre système, ne fait aucune démonstration et n'envoie rien.

Il ne promet rien que la documentation ne dise. Une déclaration sur la feuille de route, un développement
spécifique, un niveau de service ou un prix relève de la décision du propriétaire ; d'ici là, c'est écrit « proposé »
dans chaque fichier.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `presales` (Louis) | répond au responsable de l'espace par des fils (tâches `discovery`, `demo`, `poc`, `questions`, `solution`, `objection`, `battlecard`, `handover`), tient les fichiers techniques de chaque affaire et la bibliothèque de réponses dans son espace de travail, écrit des documents d'avant-vente pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `sales`, `cto`, `security`, `tenders` et `project` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `technical-discovery` | les notes de découverte (processus actuel, systèmes et flux de données, contraintes, mesures de succès, personnes par rôle) et le registre des exigences avec la priorité MoSCoW et l'adéquation au produit documenté |
| `demo-script` | un scénario de démonstration bâti sur deux ou trois problèmes de l'acheteur : le résultat d'abord, des scènes annoncer-montrer-conclure rattachées aux exigences, le minutage, les risques et les solutions de repli, la liste de contrôle de l'environnement et le bilan |
| `proof-of-concept` | la vérification qu'une preuve est la bonne étape, le plan partagé avec périmètre, critères de succès (mesure, seuil, juge), environnement, personnes, calendrier et réunion de décision, puis le rapport de résultats |
| `technical-answers` | les réponses aux questions techniques et au volet technique des appels d'offres, chacune avec un code de conformité, sa source et sa date ; les questions orientées vers la sécurité, les ventes ou les appels d'offres ; la bibliothèque de réponses techniques |
| `solution-design` | la note de conception de la solution : contexte, briques et déploiement décrits en mots, flux de données, identité, réponses non fonctionnelles, décisions de conception, traçabilité de chaque exigence, hypothèses, hors périmètre, risques |
| `technical-objections` | la réponse à une objection technique (écouter, reconnaître, explorer, répondre), son type, sa preuve, la question en retour, et les manques du produit comptés pour l'équipe produit |
| `competitive-battlecard` | une fiche de combat technique d'une page par concurrent à partir de sources publiques datées : comparaison sur les critères des acheteurs, où l'entreprise gagne et perd, pièges et faits, questions de découverte, preuves |
| `delivery-handover` | le dossier de passation à la mise en œuvre : périmètre signé, exigences et façon de les satisfaire, registre de chaque engagement technique avec sa source, ce que l'acheteur fournit, questions ouvertes, risques, premières étapes et ordres du jour |

### Dans l'espace

- Rôle `presales`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning` et `material`, et son propre bloc `presales-setup` (produit et
  versions, emplacement de la documentation, modes de déploiement, qui approuve les engagements, qui met en œuvre,
  concurrents).
- Écrit les documents `solution-design`, `poc-plan`, `technical-answers`, `battlecard` et `delivery-handover`.
- Partenaires naturels : le rôle `sales`, qui porte l'affaire, le prix et la passation commerciale ; le rôle
  `tenders`, qui porte les appels d'offres formels et leur dépôt ; le rôle `security`, qui répond des mesures et des
  certifications propres à l'entreprise ; le rôle `cto`, qui porte le produit et sa feuille de route ; le rôle
  `project`, qui reçoit la passation et met en œuvre. Par le responsable : une clause de contrat va au rôle `legal`,
  une obligation de protection des données au rôle `privacy`.
