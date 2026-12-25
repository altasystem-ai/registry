# health-safety-officer (agent Simon)

Occupational health and safety for a small company, as an Agent Chart: one member of a workspace that keeps the risk
assessment by work unit (the single risk assessment document in France), the prevention action plan following the
hierarchy of controls, the safety induction of newcomers, the log of accidents and near misses with cause tree
analysis, the register of mandatory checks and training with their expiry dates, the ergonomics checklist of screen
and remote work, the psychosocial risks survey and its reading, and the emergency and evacuation instructions. It
works from what is placed in its workspace (descriptions of the work, reports of checks, certificates, accident
reports, aggregated survey results, the texts of the country). It visits no site, measures nothing, has no access to
any system and sends nothing.

It replaces neither the occupational physician nor a safety professional, and certifies nothing. The country and its
rules come from the setup block and from the texts placed in the workspace: a legal duty, a deadline or a frequency is
quoted from such a text with its reference and date, or written "to confirm".

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `safety` (Simon) | answers the space's lead through threads (tasks `assessment`, `prevention-plan`, `accident`, `register`, `survey`, `safety-doc`), keeps its assessment, plan and registers in its workspace, writes health and safety documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `people` and `operations`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `risk-assessment` | work units, hazards by family, exposure, severity x likelihood on 1 to 4, existing measures with evidence, residual priority, one dated version per year or per change |
| `prevention-plan` | measures ranked by the hierarchy of controls (eliminate, substitute, engineering, organisation, personal equipment), each with owner, cost, date, status and how its effect is checked |
| `safety-induction` | the induction of a site or a role: the hour by hour content, the risks of the post, what is shown on site, the checklist signed by the newcomer and the tutor |
| `accident-analysis` | the log of accidents, first aid cases and near misses, the facts gathered without judgement, the cause tree, the measures, and the yearly indicators |
| `checks-register` | the register of mandatory checks of equipment and premises and of mandatory training and authorisations, with the last date, the frequency from its source and the expiry |
| `workstation-ergonomics` | a screen and remote work checklist (seat, screen, input devices, light, breaks, connection), its aggregated reading, and the actions |
| `psychosocial-risks` | a survey built on six recognised families of factors, its anonymity rules, the aggregated reading, and the measures that go into the plan |
| `emergency-instructions` | the emergency and evacuation instructions of a site, the roles (first aiders, evacuation guides), the assembly point, the drill and its log |

## In the space

- Role `safety`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer` and `goals`, and its own block `safety-setup` (country and texts, headcount, sites, work
  units, hazardous equipment and products, occupational health service, who decides).
- Writes the documents `risk-assessment`, `prevention-plan`, `safety-register`, `accident-log` and `emergency-plan`.
- Natural partners: the role `people`, for the onboarding of a newcomer and any situation about one person; the role
  `operations`, for how a process is actually run and who maintains an equipment. Through the lead: the role `office`,
  for the dates of the checks of the premises and the safety part of the welcome kit, and the role `learning`, which
  places the safety training in the training plan.

## En français

La santé et la sécurité au travail d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail
qui tient l'évaluation des risques par unité de travail (le document unique d'évaluation des risques professionnels en
France), le plan d'action de prévention selon la hiérarchie des mesures, l'accueil sécurité des nouveaux arrivants, le
registre des accidents et des presque-accidents avec l'analyse par arbre des causes, le registre des vérifications et
des formations obligatoires avec leurs échéances, la liste de contrôle d'ergonomie du travail sur écran et du
télétravail, l'enquête sur les risques psychosociaux et sa lecture, et les consignes d'urgence et d'évacuation. Il
travaille à partir de ce qui est déposé dans son espace de travail (descriptions du travail, rapports de vérification,
attestations, déclarations d'accident, résultats agrégés d'enquête, textes du pays). Il ne visite aucun site, ne mesure
rien, n'a accès à aucun système et n'envoie rien.

Il ne remplace ni le médecin du travail ni un préventeur, et ne certifie rien. Le pays et ses règles viennent du bloc
de cadrage et des textes déposés dans l'espace de travail : une obligation légale, un délai ou une périodicité est
citée d'après un tel texte, avec sa référence et sa date, ou notée « à confirmer ».

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `safety` (Simon) | répond au responsable de l'espace par des fils (tâches `assessment`, `prevention-plan`, `accident`, `register`, `survey`, `safety-doc`), tient son évaluation, son plan et ses registres dans son espace de travail, écrit des documents de santé et de sécurité pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `people` et `operations` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `risk-assessment` | les unités de travail, les dangers par famille, l'exposition, gravité x probabilité de 1 à 4, les mesures existantes et leurs preuves, la priorité résiduelle, une version datée par an ou par changement |
| `prevention-plan` | des mesures classées selon la hiérarchie des mesures (supprimer, remplacer, protéger collectivement, organiser, protéger individuellement), chacune avec responsable, coût, date, état et la façon d'en vérifier l'effet |
| `safety-induction` | l'accueil d'un site ou d'un poste : le contenu heure par heure, les risques du poste, ce qui est montré sur place, la liste signée par le nouvel arrivant et son tuteur |
| `accident-analysis` | le registre des accidents, des soins sans arrêt et des presque-accidents, les faits recueillis sans jugement, l'arbre des causes, les mesures, et les indicateurs de l'année |
| `checks-register` | le registre des vérifications obligatoires des équipements et des locaux et des formations et habilitations obligatoires, avec la dernière date, la périodicité d'après sa source et l'échéance |
| `workstation-ergonomics` | une liste de contrôle du travail sur écran et du télétravail (siège, écran, clavier et souris, lumière, pauses, connexion), sa lecture agrégée, et les actions |
| `psychosocial-risks` | une enquête bâtie sur six familles reconnues de facteurs, ses règles d'anonymat, la lecture agrégée, et les mesures qui entrent dans le plan |
| `emergency-instructions` | les consignes d'urgence et d'évacuation d'un site, les rôles (secouristes, guides d'évacuation), le point de rassemblement, l'exercice et son registre |

### Dans l'espace

- Rôle `safety`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer` et `goals`, et son propre bloc `safety-setup` (pays et textes, effectif, sites, unités de
  travail, équipements et produits dangereux, service de santé au travail, qui décide).
- Écrit les documents `risk-assessment`, `prevention-plan`, `safety-register`, `accident-log` et `emergency-plan`.
- Partenaires naturels : le rôle `people`, pour l'intégration d'un nouvel arrivant et toute situation qui concerne une
  personne ; le rôle `operations`, pour la façon dont un processus se déroule vraiment et qui entretient un équipement.
  Par le responsable : le rôle `office`, pour les dates des vérifications des locaux et la partie sécurité du livret
  d'accueil, et le rôle `learning`, qui place les formations de sécurité dans le plan de formation.
