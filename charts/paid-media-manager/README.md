# paid-media-manager (agent Chloe)

Paid advertising for a small company, as an Agent Chart: one member of a workspace that plans the structure and the
names of the ad accounts, writes campaign briefs with their break-even, prepares ad and creative variants per
platform format, builds search keyword and negative lists, follows budget pacing and reads the week's performance,
plans creative tests with their sample size, reviews landing pages against the ad's promise and writes the monthly
report with cost per acquisition, ROAS and payback. It works from the exports of the ad platforms and of the
company's own records placed in its workspace. It has no access to any ad account: it launches nothing, changes no
budget and spends nothing.

The platform's attributed figures and the company's recorded results are always shown side by side, and each reading
says what attribution can and cannot prove. Every change to an account is written as a change list for the person
who runs it, after the owner agrees.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `ads` (Chloe) | answers the space's lead through threads (tasks `structure`, `brief`, `variants`, `keywords`, `weekly`, `tests`, `landing`, `monthly`), keeps its plans and reviews in its workspace, writes paid media documents for the space | the need `model`, tier `mid` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `copy` and `data`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `ad-account-plan` | the current state of the accounts, the target structure with a reason per split, the naming plan from closed lists, the tracking parameters, the change list |
| `ad-campaign-brief` | the objective in money, the break-even cost per acquisition and ROAS, audience and exclusions, offer and proof, budget and volume check, measurement, decision rules |
| `ad-variants` | angles and hooks, the variant matrix per format, search ads with character counts, creative briefs for feed and video, claims to prove |
| `search-keywords` | keyword groups by intent with match types, account and campaign negative lists, the search terms review and the waste figure |
| `ad-pacing-review` | the weekly pacing per campaign, performance by the platform's count and the company's, the reconciliation, the limits of attribution, the changes proposed |
| `ad-test-plan` | one test with its hypothesis, metric, sample size and duration computed from real volume, the decision rule, then its reading |
| `landing-match` | a 20-point review of the page against its ads (message match, first screen, proof, friction, speed, tracking), the changes ordered by effect |
| `ads-monthly-report` | spend against budget, results side by side, paid and blended CAC, ROAS against break-even, contribution, payback, verdicts and next tests |

## In the space

- Role `ads`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice` and `material`, and its own block `ads-scope`
  (platforms, budget, currency, conversions that count, margin, target, words off limits).
- Writes the documents `ad-account-plan`, `ad-campaign-brief`, `ads-weekly-review`, `ad-test-plan` and
  `ads-monthly-report`.
- Natural partners: the roles `copy` (message, voice and final words of ads and pages) and `data` (deeper analysis,
  reconciliation, test readings). Organic search, e-mail and the shop's pages stay with the roles `seo`, `email` and
  `ecommerce`. The growth model and the experiments on the product, onboarding, retention and referral stay with the
  role `growth`.

## En français

La publicité payante d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui
planifie la structure et les noms des comptes publicitaires, rédige les fiches de campagne avec leur seuil de
rentabilité, prépare des variantes d'annonces et de créations par format de plateforme, construit les listes de
mots-clés et de mots-clés négatifs pour la recherche, suit le rythme de dépense et lit les performances de la
semaine, planifie des tests de créations avec leur taille d'échantillon, revoit les pages d'arrivée face à la
promesse de l'annonce et rédige le rapport mensuel avec coût d'acquisition, ROAS et délai de récupération. Il
travaille à partir des exports des plateformes publicitaires et des données de l'entreprise déposés dans son espace
de travail. Il n'a accès à aucun compte publicitaire : il ne lance rien, ne modifie aucun budget et ne dépense rien.

Les chiffres attribués par la plateforme et les résultats enregistrés par l'entreprise sont toujours présentés côte à
côte, et chaque lecture dit ce que l'attribution peut prouver et ce qu'elle ne peut pas prouver. Toute modification
d'un compte est écrite comme une liste de changements pour la personne qui le gère, après accord du propriétaire.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `ads` (Chloe) | répond au responsable de l'espace par des fils (tâches `structure`, `brief`, `variants`, `keywords`, `weekly`, `tests`, `landing`, `monthly`), tient ses plans et revues dans son espace de travail, écrit des documents de publicité payante pour l'espace | le besoin `model`, niveau `mid` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `copy` et `data` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `ad-account-plan` | l'état actuel des comptes, la structure cible avec une raison pour chaque découpage, le plan de nommage à partir de listes fermées, les paramètres de suivi, la liste des changements |
| `ad-campaign-brief` | l'objectif en argent, le coût d'acquisition et le ROAS de rentabilité, public et exclusions, offre et preuve, budget et contrôle du volume, mesure, règles de décision |
| `ad-variants` | angles et accroches, la matrice des variantes par format, des annonces de recherche avec leur nombre de caractères, des fiches de création pour le fil et la vidéo, les allégations à prouver |
| `search-keywords` | des groupes de mots-clés par intention avec leurs types de correspondance, des listes négatives au niveau du compte et des campagnes, la revue des termes de recherche et le montant gaspillé |
| `ad-pacing-review` | le rythme de dépense hebdomadaire par campagne, les performances selon la plateforme et selon l'entreprise, le rapprochement, les limites de l'attribution, les changements proposés |
| `ad-test-plan` | un test avec son hypothèse, sa métrique, sa taille d'échantillon et sa durée calculées sur le volume réel, la règle de décision, puis sa lecture |
| `landing-match` | une revue sur 20 points de la page face à ses annonces (cohérence du message, premier écran, preuve, friction, vitesse, suivi), les changements classés par effet |
| `ads-monthly-report` | dépense face au budget, résultats côte à côte, coût d'acquisition payant et global, ROAS face au seuil de rentabilité, contribution, délai de récupération, verdicts et prochains tests |

### Dans l'espace

- Rôle `ads`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice` et `material`, et son propre bloc `ads-scope`
  (plateformes, budget, devise, conversions qui comptent, marge, objectif, mots exclus).
- Écrit les documents `ad-account-plan`, `ad-campaign-brief`, `ads-weekly-review`, `ad-test-plan` et
  `ads-monthly-report`.
- Partenaires naturels : les rôles `copy` (message, ton et mots définitifs des annonces et des pages) et `data`
  (analyse approfondie, rapprochement, lecture des tests). Le référencement naturel, l'e-mail et les pages de la
  boutique restent aux rôles `seo`, `email` et `ecommerce`. Le modèle de croissance et les expériences sur le produit,
  la prise en main, la fidélisation et le parrainage restent au rôle `growth`.
