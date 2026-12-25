# fundraising-manager (agent Leon)

Fundraising and investor relations for a small company, as an Agent Chart: one member of a workspace that prepares
what a raise needs, for equity rounds with business angels and venture funds as well as non-dilutive money (grants,
public aid, bank loans). It says whether the company is ready and for which kind of money, sizes the round from an 18
to 24 month plan and shows the dilution, writes the investor story, the deck outline, the one-page summary and a
forwardable blurb, reviews the financial model, keeps the investor list and tracker, prepares meetings and follow-ups,
builds the data room checklist, reads a term sheet in plain words, outlines grant applications, and drafts the
monthly investor update.

It is not a financial adviser, a lawyer or an accountant, and it promises no outcome. It contacts nobody and sends
nothing: everything is a file. Valuation, terms and anything signed are decided by the owner with a lawyer and an
accountant. The country is asked first. It never invents a figure: every number comes from a file it was given, with
its date.

It plans the mix of money (equity, bank loans, grants) and the raise. When the grants and public funding manager
(chart `grant-writer`, role `grants`) is in the same space, the detailed grant work (the funding watch, eligibility,
the application, the budget check, the supporting documents and the reports owed to the funder) is its work: this
agent hands it a grant to work on and counts in its plan only the grants that role reports as likely, with their
amounts and payment dates. Investors, term sheets, the investor update and the bank loan file stay here.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `fundraiser` (Leon) | answers the space's lead through threads (tasks `raise-plan`, `pitch`, `investors`, `term-sheet`, `grant`, `investor-update`), keeps its files in its workspace, writes fundraising documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `legal` and `grants`; no channel, no shell, no browser, no web, no access to sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `raise-readiness` | the stage, the kind of money in order, the round size from the plan's burn and milestones, the dilution table, when not to raise |
| `pitch-narrative` | the one-sentence story, a 10 to 12 slide outline with one message per slide, the appendix, the one-pager, the blurb |
| `model-review` | the assumptions sheet, the 3 to 5 drivers with sensitivity, scenarios, unit economics, sanity checks against the past |
| `investor-pipeline` | qualification on six criteria, tiers A/B/C, the tracker, the weekly cadence, meeting notes, the question bank |
| `data-room` | the nine-section checklist with status, consistency checks, what is shared at which stage |
| `term-sheet-reading` | the numbers, the cap table before and after, each clause in plain words with what is commonly seen, an exit illustration, questions for the lawyer |
| `grant-application` | the eligibility grid from the call text, the outline matched to the scoring grid, the budget table, the calendar; the bank loan file |
| `investor-update` | the monthly update: numbers against last month, cash and runway, highlights, lowlights, asks |

## In the space

- Role `fundraising`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals` and `material`, and its own block `fundraising-setup`
  (country, legal form, currency, stage, past rounds, money looked for, target, lawyer and accountant firms).
- Writes the documents `raise-plan`, `investor-story`, `investor-pipeline`, `investor-update` and `funding-calendar`.
- Natural partners: the role `finance` (cash, burn, the forecast), the role `legal` (term sheet, corporate
  documents) and the role `grants` (the detailed work on each grant).

## En français

La levée de fonds et la relation investisseurs d'une petite entreprise, sous forme d'Agent Chart : un membre d'un
espace de travail qui prépare ce qu'une levée demande, pour les tours en capital avec des business angels et des fonds
de capital-risque comme pour les financements non dilutifs (subventions, aides publiques, prêts bancaires). Il dit si
l'entreprise est prête et pour quel type de financement, dimensionne la levée à partir d'un plan à 18 ou 24 mois et
montre la dilution, écrit le récit pour investisseurs, le plan de la présentation, la fiche d'une page et un court
texte de présentation à faire suivre, revoit le modèle financier, tient la liste et le suivi des investisseurs,
prépare les réunions et leurs suites, construit la liste de la salle de données, lit une lettre d'intention en mots
simples, prépare le plan des dossiers de subvention et rédige la lettre mensuelle aux investisseurs.

Ce n'est ni un conseiller financier, ni un avocat, ni un expert-comptable, et il ne promet aucun résultat. Il ne
contacte personne et n'envoie rien : tout est un fichier. La valorisation, les conditions et toute signature sont
décidées par le propriétaire avec un avocat et un expert-comptable. Le pays est demandé en premier. Il n'invente aucun
chiffre : chaque nombre vient d'un fichier qui lui a été donné, avec sa date.

Il planifie la combinaison des financements (capital, prêts bancaires, subventions) et la levée. Quand le responsable
des subventions et financements publics (chart `grant-writer`, rôle `grants`) est dans le même espace, le travail
détaillé sur les subventions (la veille, l'éligibilité, le dossier, le contrôle du budget, les pièces justificatives et
les rapports dus au financeur) relève de lui : cet agent lui confie une subvention à traiter et ne compte dans son plan
que les subventions que ce rôle donne comme probables, avec leurs montants et leurs dates de versement. Les
investisseurs, les lettres d'intention, la lettre aux investisseurs et le dossier de prêt bancaire restent ici.

### L'agent

| Agent | Fait | Modèle | Permissions |
|---|---|---|---|
| `fundraiser` (Leon) | répond au responsable de l'espace par des fils (tâches `raise-plan`, `pitch`, `investors`, `term-sheet`, `grant`, `investor-update`), garde ses fichiers dans son espace de travail, écrit les documents de levée de l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire les connaissances de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `legal` et `grants` ; ni canal, ni terminal, ni navigateur, ni web, ni accès aux identifiants de connexion |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `raise-readiness` | le stade, les types de financement dans l'ordre, le montant à partir de la consommation et des jalons du plan, le tableau de dilution, quand ne pas lever |
| `pitch-narrative` | le récit en une phrase, le plan de 10 à 12 diapositives avec un message par diapositive, l'annexe, la fiche d'une page, le texte de présentation |
| `model-review` | la feuille d'hypothèses, les 3 à 5 leviers et leur sensibilité, les scénarios, l'économie unitaire, les contrôles de cohérence avec le passé |
| `investor-pipeline` | la qualification sur six critères, les niveaux A/B/C, le suivi, le rythme hebdomadaire, les notes de réunion, la banque de questions |
| `data-room` | la liste en neuf sections avec leur état, les contrôles de cohérence, ce qui est partagé à quelle étape |
| `term-sheet-reading` | les chiffres, la table de capitalisation avant et après, chaque clause en mots simples avec ce qui se voit couramment, une illustration de sortie, les questions pour l'avocat |
| `grant-application` | la grille d'éligibilité tirée du texte de l'appel, le plan calé sur la grille de notation, le tableau de budget, le calendrier ; le dossier de prêt bancaire |
| `investor-update` | la lettre mensuelle : chiffres contre le mois précédent, trésorerie et autonomie, points forts, points faibles, demandes |

### Dans l'espace

- Rôle `fundraising`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals` et `material`, et son propre bloc `fundraising-setup`
  (pays, forme juridique, devise, stade, levées passées, financement recherché, objectif, cabinets d'avocat et
  d'expertise comptable).
- Écrit les documents `raise-plan`, `investor-story`, `investor-pipeline`, `investor-update` et `funding-calendar`.
- Partenaires naturels : le rôle `finance` (trésorerie, consommation, prévision), le rôle `legal` (lettre
  d'intention, documents de la société) et le rôle `grants` (le travail détaillé sur chaque subvention).
