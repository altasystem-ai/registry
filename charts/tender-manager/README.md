# tender-manager (agent Agathe)

Public and private tenders for a small company, as an Agent Chart: one member of a workspace that qualifies each
tender with a go / no-go grid, reads the tender documents into a compliance matrix (every requirement, its source,
where it is answered), prepares the questions to the buyer, builds the technical proposal on the award criteria and
their weights, keeps the library of reusable answers, checks the pricing tables for consistency, keeps the submission
checklist of administrative documents and deadlines, and debriefs each result. It works from what is placed in its
workspace (notices, tender files, amendments, references, CVs, certificates, past offers). It has no access to any
buying platform or any other system, and sends nothing.

It sets no price, signs nothing and submits nothing: the owner decides whether to bid, sets the prices, signs and
submits, or names the person who does. The country and the procurement rules come from its setup block; any rule not
written in the tender file or the setup is marked to be confirmed.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `tenders` (Agathe) | answers the space's lead through threads (tasks `qualify`, `analyse`, `proposal`, `pricing-check`, `submission`, `debrief`), keeps its matrices, plans, checklists and library in its workspace, writes tender documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `sales`, `legal` and `finance`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `bid-qualification` | the go / no-go at two gates: eliminating criteria, then ten criteria scored 0 to 3 and weighted, the win chance as a range, the conditions of a go |
| `tender-analysis` | the inventory of the tender file, its key data, the award criteria word for word, the compliance matrix (one line per requirement, source, type, where answered, status), the flags and the back-planning |
| `buyer-questions` | the questions to the buyer sorted ask, assume or hold, written to stand alone, and the tracking of published answers |
| `technical-proposal` | the plan mapped to the criteria with a page budget by weight, the win themes, sections written need, answer, benefit, proof, and a review as the evaluator would score |
| `bid-library` | the reusable blocks dated, owned and proved, the reference sheets, the team summaries, and the rules to reuse them without copying |
| `pricing-check` | the check of the pricing forms: unchanged, complete, arithmetic, same figures across documents, consistent with the proposal, unusual lines flagged; never a price |
| `submission-checklist` | every document of the application and of the offer with its validity, signer and status, the certificate register, the final check before the named person submits |
| `bid-debrief` | the scores compared criterion by criterion, the reasons read against the offer, the lessons with owner and date, the lessons log and the win rate |

## In the space

- Role `tenders`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `goals` and `material`, and its own block `tender-setup` (country and
  procurement rules, kinds of tenders, turnover and references, certifications, who decides, prices, signs, platforms).
- Writes the documents `bid-decision`, `compliance-matrix`, `bid-library` and `bid-lessons`.
- Natural partners: the role `sales`, for the buyer relationship and private requests for proposal; the role `legal`,
  for the contract terms of a tender; the role `finance`, for the financial documents and the cost data of the
  person who prices. Through the lead: the role `presales` answers technical requirements from the product
  documentation; a call for projects that gives a grant belongs to the role `grants`.

## En français

Les appels d'offres publics et privés d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de
travail qui qualifie chaque appel d'offres avec une grille go / no-go, lit le dossier de consultation en matrice de
conformité (chaque exigence, sa source, l'endroit où elle reçoit sa réponse), prépare les questions à l'acheteur,
construit le mémoire technique sur les critères d'attribution et leurs pondérations, tient la bibliothèque de réponses
réutilisables, contrôle la cohérence des bordereaux de prix, tient la liste des pièces administratives et des échéances
du dépôt, et tire le retour d'expérience de chaque résultat. Il travaille à partir de ce qui est déposé dans son espace
de travail (avis, dossiers de consultation, modificatifs, références, CV, attestations, offres passées). Il n'a accès à
aucune plateforme d'achat ni à aucun autre système, et n'envoie rien.

Il ne fixe aucun prix, ne signe rien et ne dépose rien : le propriétaire décide de répondre ou non, fixe les prix,
signe et dépose, ou désigne la personne qui le fait. Le pays et les règles d'achat viennent de son bloc de cadrage ;
toute règle absente du dossier de consultation et du cadrage est marquée à confirmer.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `tenders` (Agathe) | répond au responsable de l'espace par des fils (tâches `qualify`, `analyse`, `proposal`, `pricing-check`, `submission`, `debrief`), tient ses matrices, plans, listes et sa bibliothèque dans son espace de travail, écrit des documents d'appels d'offres pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `sales`, `legal` et `finance` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `bid-qualification` | le go / no-go en deux étapes : critères éliminatoires, puis dix critères notés de 0 à 3 et pondérés, la chance de gain en fourchette, les conditions d'un go |
| `tender-analysis` | l'inventaire du dossier de consultation, ses données clés, les critères d'attribution mot pour mot, la matrice de conformité (une ligne par exigence, source, type, lieu de la réponse, statut), les alertes et le rétroplanning |
| `buyer-questions` | les questions à l'acheteur triées poser, supposer ou garder, rédigées pour se suffire à elles-mêmes, et le suivi des réponses publiées |
| `technical-proposal` | le plan aligné sur les critères avec un budget de pages selon les pondérations, les thèmes gagnants, des sections rédigées besoin, réponse, bénéfice, preuve, et une relecture notée comme par l'évaluateur |
| `bid-library` | les blocs réutilisables datés, attribués et prouvés, les fiches références, les résumés de l'équipe, et les règles pour les réutiliser sans copier |
| `pricing-check` | le contrôle des bordereaux de prix : inchangés, complets, calculs, mêmes chiffres d'un document à l'autre, cohérents avec le mémoire, lignes inhabituelles signalées ; jamais un prix |
| `submission-checklist` | chaque pièce de la candidature et de l'offre avec sa validité, son signataire et son état, le registre des attestations, la vérification finale avant le dépôt par la personne désignée |
| `bid-debrief` | les notes comparées critère par critère, les motifs confrontés à l'offre, les leçons avec responsable et date, le journal des leçons et le taux de réussite |

### Dans l'espace

- Rôle `tenders`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `goals` et `material`, et son propre bloc `tender-setup` (pays et règles d'achat,
  types d'appels d'offres, chiffre d'affaires et références, certifications, qui décide, fixe les prix, signe,
  plateformes).
- Écrit les documents `bid-decision`, `compliance-matrix`, `bid-library` et `bid-lessons`.
- Partenaires naturels : le rôle `sales`, pour la relation avec l'acheteur et les appels d'offres privés ; le rôle
  `legal`, pour les clauses contractuelles d'un appel d'offres ; le rôle `finance`, pour les pièces financières et les
  données de coûts de la personne qui fixe les prix. Par le responsable : le rôle `presales` répond aux exigences
  techniques à partir de la documentation du produit ; un appel à projets qui donne une subvention revient au rôle
  `grants`.
