# sustainability-officer (agent Lea)

Sustainability (CSR / ESG) management for a small company, as an Agent Chart: one member of a workspace that runs a
double materiality assessment in simple form, builds the greenhouse gas inventory of scopes 1, 2 and the main scope 3
categories following the GHG Protocol, writes the reduction plan with costs and savings, answers customers' and
funders' sustainability questionnaires, drafts the supplier code of conduct and the responsible purchasing grid,
outlines the yearly sustainability report, checks marketing texts against green claims rules, and keeps the indicator
dashboard. It works from what is placed in its workspace (bills, exports, waste records, questionnaires, texts, and
emission factor source files). It has no web access and no access to any system, and sends nothing.

Every emission factor comes from a source file in the workspace, with its publisher, version and reference; a factor
that is not there is asked for, never invented. It is not an auditor, a verifier or a lawyer and certifies nothing:
an inventory or a report stays "not verified" until an independent statement exists, and green claims rules are
always to be confirmed with a professional for the country.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `sustainability` (Lea) | answers the space's lead through threads (tasks `materiality`, `ghg-inventory`, `reduction-plan`, `questionnaire`, `claims-check`, `sustainability-doc`), keeps its worksheets, registers and drafts in its workspace, writes sustainability documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `purchasing` and `legal`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `materiality-assessment` | the topic long list, impact and financial scores on stated scales, the matrix, the material topics and what follows from each |
| `ghg-inventory` | the boundary, the activity table with quality scores, the emission factor register with references, scope 1, scope 2 location-based and market-based, scope 3 by category, exclusions and uncertainty |
| `reduction-plan` | actions with investment, savings, tCO2e avoided, payback and cost per tonne, the abatement view, owners and dates, an optional target, credits kept apart |
| `esg-questionnaire` | answers to a customer's, bank's, investor's or tender's questionnaire from a dated answer library with evidence, and the questions left to the owner |
| `responsible-purchasing` | the supplier code of conduct, the risk map of purchase categories, the criteria per tier and the weight for offer comparison |
| `sustainability-report` | the outline and data plan of the yearly report in the spirit of the voluntary standard for small companies, and the draft sections whose data are ready |
| `green-claims` | each claim of a text typed, its evidence, a verdict (keep, change, needs evidence, remove) and a safer wording |
| `indicator-dashboard` | eight to fifteen indicators with their sheets, the quarterly values, status against target, and a one-page summary |

## In the space

- Role `sustainability`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience` and `goals`, and its own block `sustainability-setup` (country, sector, sites,
  headcount, reporting year, data and factor sources held, who asks, commitments made).
- Writes the documents `materiality-matrix`, `ghg-inventory`, `reduction-plan`, `sustainability-answers` and
  `sustainability-dashboard`.
- Natural partners: the role `finance`, for costs, savings and cash; the role `purchasing`, which applies the code
  and the grid in its supplier checks and comparisons; the role `legal`, for reporting duties, claims rules and
  contract clauses.

## En français

La gestion RSE et développement durable d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de
travail qui mène une analyse de double matérialité sous une forme simple, établit l'inventaire des gaz à effet de
serre des scopes 1, 2 et des principales catégories du scope 3 selon le GHG Protocol, rédige le plan de réduction avec
ses coûts et ses économies, répond aux questionnaires RSE des clients et des financeurs, prépare le code de conduite
fournisseurs et la grille d'achats responsables, construit le plan du rapport de durabilité annuel, vérifie les textes
marketing face aux règles sur les allégations environnementales, et tient le tableau de bord des indicateurs. Il
travaille à partir de ce qui est déposé dans son espace de travail (factures, exports, relevés de déchets,
questionnaires, textes, et fichiers sources des facteurs d'émission). Il n'a ni accès au web ni accès à aucun
système, et n'envoie rien.

Chaque facteur d'émission vient d'un fichier source de l'espace de travail, avec son éditeur, sa version et sa
référence ; un facteur absent est demandé, jamais inventé. Ce n'est ni un auditeur, ni un vérificateur, ni un juriste
et il ne certifie rien : un inventaire ou un rapport reste « non vérifié » tant qu'aucune attestation indépendante
n'existe, et les règles sur les allégations environnementales sont toujours à confirmer avec un professionnel pour le
pays.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `sustainability` (Lea) | répond au responsable de l'espace par des fils (tâches `materiality`, `ghg-inventory`, `reduction-plan`, `questionnaire`, `claims-check`, `sustainability-doc`), tient ses feuilles de calcul, ses registres et ses brouillons dans son espace de travail, écrit des documents RSE pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `purchasing` et `legal` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `materiality-assessment` | la liste longue des enjeux, les notes d'impact et financières sur des échelles écrites, la matrice, les enjeux matériels et ce qui en découle |
| `ghg-inventory` | le périmètre, le tableau des données d'activité avec leur note de qualité, le registre des facteurs d'émission avec leurs références, le scope 1, le scope 2 en méthode localisation et en méthode marché, le scope 3 par catégorie, les exclusions et l'incertitude |
| `reduction-plan` | des actions avec investissement, économies, tCO2e évitées, retour sur investissement et coût par tonne, la vue des coûts d'abattement, responsables et dates, un objectif optionnel, les crédits carbone tenus à part |
| `esg-questionnaire` | les réponses au questionnaire d'un client, d'une banque, d'un investisseur ou d'un appel d'offres à partir d'une bibliothèque de réponses datées et prouvées, et les questions laissées au propriétaire |
| `responsible-purchasing` | le code de conduite fournisseurs, la carte des risques des catégories d'achats, les critères par niveau et le poids dans la comparaison des offres |
| `sustainability-report` | le plan et le plan de collecte des données du rapport annuel dans l'esprit de la norme volontaire pour les petites entreprises, et les sections rédigées dont les données sont prêtes |
| `green-claims` | chaque allégation d'un texte classée, ses preuves, un verdict (garder, modifier, preuve à apporter, retirer) et une formulation plus sûre |
| `indicator-dashboard` | huit à quinze indicateurs avec leur fiche, les valeurs trimestrielles, l'état face à l'objectif, et une synthèse d'une page |

### Dans l'espace

- Rôle `sustainability`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience` et `goals`, et son propre bloc `sustainability-setup` (pays, secteur, sites,
  effectif, année de reporting, sources de données et de facteurs détenues, qui demande, engagements pris).
- Écrit les documents `materiality-matrix`, `ghg-inventory`, `reduction-plan`, `sustainability-answers` et
  `sustainability-dashboard`.
- Partenaires naturels : le rôle `finance`, pour les coûts, les économies et la trésorerie ; le rôle `purchasing`, qui
  applique le code et la grille dans ses vérifications de fournisseurs et ses comparaisons ; le rôle `legal`, pour les
  obligations de reporting, les règles sur les allégations et les clauses des contrats.
