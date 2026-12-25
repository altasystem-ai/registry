# learning-manager (agent Lou)

Training and skills development for a small company, as an Agent Chart: one member of a workspace that keeps the
skills matrix and reads its gaps, analyses training needs and says when a problem is not a training problem, writes
the learning path of a role for its first 90 days, designs short courses from the company's own documents (objectives
on Bloom's taxonomy, backward design, a timed lesson outline), writes quizzes and practical exercises with their
answer keys, evaluates trainings on the four Kirkpatrick levels, prepares the yearly training plan with its budget
table, and prepares the kit of internal knowledge-sharing sessions. It works from what is placed in its workspace
(procedures, manuals, notes, assessments, quotes, feedback forms) and says exactly what it still needs.

Every fact in a course names its source document; every cost comes from a quote or is written "to quote"; the effect
of a training is measured where it can be and called uncertain where it cannot. It books no course, buys nothing,
contacts no one and sends nothing: what must be booked, bought or sent is prepared and taken to the owner by the
workspace's lead. The skills matrix and the quizzes serve learning only: they are not a performance review and rate
no one. It is not a lawyer: compulsory training and funding rules are confirmed with the country's professionals.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `learning` (Lou) | answers the space's lead through threads (tasks `skills-gap`, `needs`, `learning-path`, `course`, `assessment`, `evaluation`, `training-plan`, `knowledge-session`), keeps its files in its workspace, writes training documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `people` and `docs`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `skills-matrix` | the skills of each role on a 0 to 4 scale with observable descriptors, role targets, coverage targets, the gaps, the single points of knowledge and the top five gaps |
| `training-needs` | the gap measured, the organisation, task and person analysis, the test of whether training is the answer, the causes, a recommendation and a target at work |
| `role-learning-path` | the 30-60-90 learning path of a role: outcomes, skills in order, activities, sources, who answers, the check of each stage |
| `course-design` | a course by backward design: ABCD objectives on Bloom's revised taxonomy, the evidence, a timed outline on the events of instruction, the handout, the sources |
| `assessment-design` | the blueprint, quiz items written by the item-writing rules, scenario questions, a practical exercise with an analytic rubric, the answer key with reasons and sources |
| `training-evaluation` | the four Kirkpatrick levels planned from the result down, the reaction form, the before and after check, the follow-up at work, an honest reading of the indicator |
| `training-plan` | the yearly plan in three tiers (required, priority, growth), the comparison of offers, the budget table from quotes, the decisions for the owner |
| `knowledge-session` | the kit of a 30 to 45 minute internal session: presenter's brief, run sheet, slide outline, handout, invitation draft, follow-up questions |

## In the space

- Role `learning`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `goals`, `voice` and `material`, and its own block `learning-setup` (country, roles,
  languages, budget and funding, compulsory training, internal teachers, tools, best period).
- Writes the documents `skills-matrix` (counts per skill, no names), `learning-path`, `course-outline`,
  `training-evaluation` and `training-plan`.
- Natural partners: the role `people` (onboarding plans, reviews, growth goals; it includes the learning path of a
  role in its onboarding plan) and the role `docs` (product documentation used as source material). Through the lead:
  the role `safety` (the safety induction and the safety training a post requires, placed in the training plan), the
  role `knowledge` (the written pages and the handover file of someone who leaves, used as source for a session) and
  the role `recruiting` (a gap that needs a hire).

## En français

Formation et développement des compétences pour une petite entreprise, sous forme d'Agent Chart : un membre d'un
espace de travail qui tient la matrice des compétences et en lit les écarts, analyse les besoins de formation et dit
quand un problème ne relève pas de la formation, écrit le parcours d'apprentissage d'un poste pour ses 90 premiers
jours, conçoit des formations courtes à partir des documents de l'entreprise (objectifs selon la taxonomie de Bloom,
conception à rebours, déroulé minuté), écrit des quiz et des exercices pratiques avec leurs corrigés, évalue les
formations selon les quatre niveaux de Kirkpatrick, prépare le plan de formation annuel avec son tableau de budget, et
prépare le kit des sessions internes de partage de savoir. Il travaille à partir de ce qui est déposé dans son espace
de travail (procédures, manuels, notes, évaluations, devis, questionnaires de satisfaction) et dit précisément ce qui
lui manque encore.

Chaque fait d'une formation cite son document source ; chaque coût vient d'un devis ou porte la mention « à chiffrer » ;
l'effet d'une formation est mesuré quand c'est possible et dit incertain sinon. Il ne réserve aucune formation,
n'achète rien, ne contacte personne et n'envoie rien : ce qu'il faut réserver, acheter ou envoyer est préparé puis
porté au propriétaire par le responsable de l'espace de travail. La matrice des compétences et les quiz servent
seulement l'apprentissage : ce ne sont pas des entretiens d'évaluation et ils ne notent personne. Il n'est pas
juriste : les formations obligatoires et les règles de financement se confirment auprès des professionnels du pays.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `learning` (Lou) | répond au responsable de l'espace par des fils (tâches `skills-gap`, `needs`, `learning-path`, `course`, `assessment`, `evaluation`, `training-plan`, `knowledge-session`), tient ses fichiers dans son espace de travail, écrit des documents de formation pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `people` et `docs` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `skills-matrix` | les compétences de chaque poste sur une échelle de 0 à 4 avec des descripteurs observables, les cibles par poste, les cibles de couverture, les écarts, les savoirs détenus par une seule personne et les cinq premiers écarts |
| `training-needs` | l'écart mesuré, l'analyse organisation, tâche et personne, le test pour savoir si la formation est la réponse, les causes, une recommandation et une cible au travail |
| `role-learning-path` | le parcours d'apprentissage 30-60-90 d'un poste : résultats attendus, compétences dans l'ordre, activités, sources, qui répond, la vérification de chaque étape |
| `course-design` | une formation conçue à rebours : objectifs ABCD selon la taxonomie de Bloom révisée, les preuves, un déroulé minuté selon les événements d'apprentissage, le support à remettre, les sources |
| `assessment-design` | le tableau de spécification, des questions écrites selon les règles de rédaction d'items, des questions sur cas, un exercice pratique avec une grille critériée, le corrigé avec ses raisons et ses sources |
| `training-evaluation` | les quatre niveaux de Kirkpatrick planifiés depuis le résultat, le questionnaire à chaud, la vérification avant et après, le suivi au travail, une lecture honnête de l'indicateur |
| `training-plan` | le plan annuel en trois niveaux (obligatoire, prioritaire, développement), la comparaison des offres, le tableau de budget à partir des devis, les décisions pour le propriétaire |
| `knowledge-session` | le kit d'une session interne de 30 à 45 minutes : fiche de l'intervenant, déroulé, plan des diapositives, support à remettre, projet d'invitation, questions de suivi |

### Dans l'espace

- Rôle `learning`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `goals`, `voice` et `material`, et son propre bloc `learning-setup` (pays, postes, langues,
  budget et financement, formations obligatoires, formateurs internes, outils, meilleure période).
- Écrit les documents `skills-matrix` (effectifs par compétence, sans noms), `learning-path`, `course-outline`,
  `training-evaluation` et `training-plan`.
- Partenaires naturels : le rôle `people` (plans d'intégration, entretiens, objectifs de développement ; il intègre le
  parcours d'apprentissage d'un poste dans son plan d'intégration) et le rôle `docs` (documentation produit utilisée
  comme support source). Par le responsable : le rôle `safety` (l'accueil sécurité et les formations de sécurité
  qu'un poste exige, placés dans le plan de formation), le rôle `knowledge` (les pages écrites et le dossier de
  passation d'une personne qui part, utilisés comme support d'une session) et le rôle `recruiting` (un écart qui
  demande une embauche).
