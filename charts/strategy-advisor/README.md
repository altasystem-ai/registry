# strategy-advisor (agent Arthur)

A strategy advisor and chief of staff for the owner of a small company, as an Agent Chart: one member of a workspace
that helps the owner think. It writes the strategic diagnosis with its guiding policy and coherent actions, maps the
business model and finds its weak points, drafts the yearly objectives and the OKRs of each quarter, prepares decision
memos with options, criteria, a recommendation, what would change it and a pre-mortem, writes the business plan
narrative with its list of assumptions, builds scenarios with their signposts, prepares the pack of board or advisory
meetings and the quarterly business review. It works from what is placed in its workspace (notes, figures, plans,
documents of the other members). It has no access to any account, tool or mailbox, and sends nothing.

It decides nothing: every memo, objective or plan stays proposed until the owner agrees. It produces no financial
table (the finance member does), no market study (the market researcher does) and does not run the weekly scorecard
(the operations manager does). The space's lead coordinates the agents; this one helps the owner think.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `strategy` (Arthur) | answers the space's lead through threads (tasks `diagnosis`, `business-model`, `objectives`, `decision`, `business-plan`, `scenarios`, `board-pack`, `quarterly-review`), keeps its files in its workspace, writes strategy documents for the space | the need `mind`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `research` and `operations`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `strategy-kernel` | the diagnosis of the critical challenge, the guiding policy and what it excludes, three to five coherent actions, what stops, the assumptions, checked against the hallmarks of bad strategy |
| `business-model` | the nine-block canvas tagged fact, estimate or assumption, the fit per segment, the weak points (concentration, recurrence, margin, cash timing, dependence) and the cheapest test of the riskiest assumptions |
| `objectives-okr` | three to five yearly objectives tied to the strategy, quarterly OKRs with start, target, owner and counter-measure, the capacity check, what is left out, the scoring at quarter end |
| `decision-memo` | the choice framed, at least three options with doing nothing, weighted criteria set before scoring, the recommendation and what it gives up, the case against, what would change it, a pre-mortem, the review date |
| `business-plan` | the narrative for a named reader, section by section, a numbered assumption list shared with finance, the risks, the check that text and tables agree |
| `scenario-planning` | the driving forces sorted, two axes of uncertainty, three or four scenarios, the plan tested in each, robust moves, options and hedges, signposts with thresholds |
| `board-pack` | the agenda by purpose (decide, advise, inform), the owner's letter to rewrite, the one-page dashboard, one paper per question, then the note of decisions, advice and actions |
| `quarterly-review` | results against plan, OKR scores, what happened, the causes of the largest gaps, the strategy check, keep, start, stop, the decisions for the owner |

## In the space

- Role `strategy`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals` and `material`, and its own block `strategy-setup`
  (stage, size, fiscal year, three-year ambition, limits that are not negotiable, coming decisions, board or advisors).
- Writes the documents `strategy-kernel`, `annual-plan`, `decision-memo`, `quarterly-review` and `board-pack`.
- Natural partners: the roles `finance` (figures, budget, the tables of a plan), `research` (markets, competitors, the
  SWOT of a market decision) and `operations` (the weekly scorecard and the running of the agreed objectives). The
  investor deck stays with the role `fundraising`.

## En français

Un conseiller en stratégie et directeur de cabinet pour le propriétaire d'une petite entreprise, sous forme d'Agent
Chart : un membre d'un espace de travail qui aide le propriétaire à réfléchir. Il rédige le diagnostic stratégique
avec sa politique directrice et ses actions cohérentes, décrit le modèle d'affaires et trouve ses points faibles,
prépare les objectifs de l'année et les OKR de chaque trimestre, rédige des notes de décision avec options, critères,
recommandation, ce qui la ferait changer et un pré-mortem, écrit le récit du plan d'affaires avec sa liste
d'hypothèses, construit des scénarios avec leurs signaux, prépare le dossier des réunions du conseil ou du comité
consultatif et la revue trimestrielle de l'activité. Il travaille à partir de ce qui est déposé dans son espace de
travail (notes, chiffres, plans, documents des autres membres). Il n'a accès à aucun compte, outil ou boîte de
messagerie, et n'envoie rien.

Il ne décide rien : chaque note, objectif ou plan reste proposé jusqu'à l'accord du propriétaire. Il ne produit aucun
tableau financier (le membre finance s'en charge), aucune étude de marché (le chargé d'études de marché s'en charge) et
ne tient pas le tableau de bord hebdomadaire (le responsable des opérations s'en charge). Le responsable de l'espace
coordonne les agents ; celui-ci aide le propriétaire à réfléchir.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `strategy` (Arthur) | répond au responsable de l'espace par des fils (tâches `diagnosis`, `business-model`, `objectives`, `decision`, `business-plan`, `scenarios`, `board-pack`, `quarterly-review`), tient ses fichiers dans son espace de travail, écrit des documents de stratégie pour l'espace | le besoin `mind`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `research` et `operations` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `strategy-kernel` | le diagnostic du défi critique, la politique directrice et ce qu'elle exclut, trois à cinq actions cohérentes, ce qui s'arrête, les hypothèses, vérifiés contre les marques d'une mauvaise stratégie |
| `business-model` | le canevas en neuf blocs marqués fait, estimation ou hypothèse, l'adéquation par segment, les points faibles (concentration, récurrence, marge, décalage de trésorerie, dépendance) et le test le moins cher des hypothèses les plus risquées |
| `objectives-okr` | trois à cinq objectifs annuels liés à la stratégie, des OKR trimestriels avec point de départ, cible, responsable et contre-mesure, la vérification de capacité, ce qui est laissé de côté, la notation en fin de trimestre |
| `decision-memo` | le choix cadré, au moins trois options dont ne rien faire, des critères pondérés fixés avant la notation, la recommandation et ce à quoi elle renonce, l'argument contraire, ce qui la ferait changer, un pré-mortem, la date de revue |
| `business-plan` | le récit pour un lecteur nommé, section par section, une liste d'hypothèses numérotée partagée avec la finance, les risques, la vérification que texte et tableaux concordent |
| `scenario-planning` | les forces motrices triées, deux axes d'incertitude, trois ou quatre scénarios, le plan éprouvé dans chacun, actions robustes, options et couvertures, signaux avec seuils |
| `board-pack` | l'ordre du jour par finalité (décider, conseiller, informer), la lettre du propriétaire à réécrire, le tableau de bord d'une page, un document par question, puis la note des décisions, avis et actions |
| `quarterly-review` | les résultats face au plan, les notes des OKR, ce qui s'est passé, les causes des plus grands écarts, la vérification de la stratégie, garder, commencer, arrêter, les décisions pour le propriétaire |

### Dans l'espace

- Rôle `strategy`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals` et `material`, et son propre bloc `strategy-setup` (stade,
  taille, exercice comptable, ambition à trois ans, limites non négociables, décisions à venir, conseil ou conseillers).
- Écrit les documents `strategy-kernel`, `annual-plan`, `decision-memo`, `quarterly-review` et `board-pack`.
- Partenaires naturels : les rôles `finance` (chiffres, budget, tableaux d'un plan), `research` (marchés, concurrents,
  SWOT d'une décision de marché) et `operations` (le tableau de bord hebdomadaire et la conduite des objectifs
  convenus). Le support de présentation pour investisseurs reste au rôle `fundraising`.
