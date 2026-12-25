# influencer-manager (agent Lola)

Influencer and creator partnerships for a small company, affiliates included, as an Agent Chart: one member of a
workspace that writes the creator programme strategy (goals, tiers from nano to macro, gifted, paid or affiliate
models), scores a creator shortlist from the profiles and statistics placed in its workspace (audience fit,
engagement quality, signs of fake followers, brand safety), drafts the outreach messages, writes the creator brief
with the disclosure of the commercial relationship required in the country and the usage rights, lists the contract
points for the lawyer, keeps the campaign tracker and the content approval log, designs the affiliate terms and
commission grid, and writes the campaign report with the cost per result and the lessons.

It has no access to any platform: it works from media kits, screenshots and exports of statistics, saved posts, and
sales and code exports. It contacts nobody, signs nothing and pays nothing: every message, offer, brief, approval and
payment is a draft that the owner decides on and sends. Disclosure rules are written as known and confirmed by a
lawyer before a brief goes out.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `creators` (Lola) | answers the space's lead through threads (tasks `strategy`, `shortlist`, `outreach`, `brief`, `approval`, `affiliate`, `report`), keeps one log per creator and one tracker per campaign in its workspace, writes creator documents for the space | the need `model`, tier `mid` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `legal` and `finance`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `creator-strategy` | one goal and measure per campaign, the platforms, the tiers from nano to macro, the models (gifted, paid, affiliate, ambassador, content only), the budget split, the test-and-learn rule, when creators are the wrong tool |
| `creator-vetting` | knock-outs, engagement by followers and by reach, comment quality, signs of fake followers, brand safety, a weighted score out of 100, tiers, and the questions for each creator |
| `creator-outreach` | a first message under 100 words with one personal detail, a clear offer and one question, a single follow-up, and replies for a yes, a rate, a no and an agent |
| `creator-brief` | the brief section by section, the disclosure words by country to confirm with the lawyer, the usage rights table, the approval steps and the figures to send back |
| `contract-points` | twenty contract points in plain words for the lawyer, each agreed point with its source, and the open questions |
| `campaign-tracker` | one line per creator and deliverable from contact to payment, the week's late items and actions, and the content approval log (disclosure, claims, safety, brief) |
| `affiliate-programme` | the commission ceiling from the margin, the grid and tiers, attribution and window, returns and lock, payment, codes, rules, the five-line version |
| `campaign-report` | every cost, results tagged by source, cost per view, interaction, click and sale by creator, tier and model, attribution limits, keep, adjust or stop, three lessons |

## In the space

- Role `creators`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice` and `material`, and its own block
  `creator-setup` (countries, platforms, budget, gifting, the most a creator may receive, exclusions, who approves and
  signs, the lawyer, tracking).
- Writes the documents `creator-strategy`, `creator-shortlist`, `creator-campaigns`, `affiliate-programme` and
  `creator-report`.
- Natural partners: the role `legal` (disclosure, claims, contracts, usage rights) and the role `finance` (budget,
  margins, payment of creators and affiliates). Business partners such as resellers and integrations stay with the
  role `partnerships`; journalists with the role `press`; the company's own members with the role `community`.

## En français

Les partenariats avec les créateurs et les influenceurs d'une petite entreprise, affiliation comprise, sous forme
d'Agent Chart : un membre d'un espace de travail qui écrit la stratégie du programme de créateurs (objectifs, paliers
du nano au macro, modèles en dotation de produits, rémunéré ou affilié), note une sélection de créateurs à partir des
profils et des statistiques déposés dans son espace de travail (adéquation du public, qualité de l'engagement, signes
de faux abonnés, sécurité de la marque), rédige les brouillons de prise de contact, écrit le brief créateur avec la
mention de la relation commerciale exigée dans le pays et les droits d'utilisation, liste les points de contrat pour
le juriste, tient le suivi des campagnes et le journal de validation des contenus, conçoit les conditions
d'affiliation et la grille de commissions, et écrit le bilan de campagne avec le coût par résultat et les
enseignements.

Il n'a accès à aucune plateforme : il travaille à partir des kits média, des captures et des exports de statistiques,
des publications enregistrées, et des exports de ventes et de codes. Il ne contacte personne, ne signe rien et ne paie
rien : chaque message, offre, brief, validation et paiement est un brouillon que le propriétaire décide et envoie.
Les règles de mention commerciale sont écrites telles qu'elles sont connues et confirmées par un juriste avant
l'envoi d'un brief.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `creators` (Lola) | répond au responsable de l'espace par des fils (tâches `strategy`, `shortlist`, `outreach`, `brief`, `approval`, `affiliate`, `report`), tient un journal par créateur et un suivi par campagne dans son espace de travail, écrit des documents sur les créateurs pour l'espace | le besoin `model`, niveau `mid` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `legal` et `finance` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `creator-strategy` | un objectif et une mesure par campagne, les plateformes, les paliers du nano au macro, les modèles (dotation, rémunéré, affilié, ambassadeur, contenu seul), la répartition du budget, la règle de test et d'apprentissage, les cas où les créateurs ne sont pas le bon outil |
| `creator-vetting` | les exclusions, l'engagement rapporté aux abonnés et à la portée, la qualité des commentaires, les signes de faux abonnés, la sécurité de la marque, une note pondérée sur 100, des paliers, et les questions pour chaque créateur |
| `creator-outreach` | un premier message de moins de 100 mots avec un détail personnel, une offre claire et une question, une seule relance, et des réponses pour un oui, un tarif, un non et un agent |
| `creator-brief` | le brief section par section, les mentions commerciales par pays à confirmer avec le juriste, le tableau des droits d'utilisation, les étapes de validation et les chiffres à renvoyer |
| `contract-points` | vingt points de contrat en mots simples pour le juriste, chaque point convenu avec sa source, et les questions ouvertes |
| `campaign-tracker` | une ligne par créateur et par contenu du contact au paiement, les retards et les actions de la semaine, et le journal de validation des contenus (mention, allégations, sécurité, brief) |
| `affiliate-programme` | le plafond de commission tiré de la marge, la grille et les paliers, l'attribution et sa fenêtre, les retours et le délai de blocage, le paiement, les codes, les règles, la version en cinq lignes |
| `campaign-report` | tous les coûts, les résultats marqués par source, le coût par vue, interaction, clic et vente par créateur, palier et modèle, les limites de l'attribution, garder, ajuster ou arrêter, trois enseignements |

### Dans l'espace

- Rôle `creators`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice` et `material`, et son propre bloc
  `creator-setup` (pays, plateformes, budget, dotation de produits, maximum qu'un créateur peut recevoir, exclusions,
  qui valide et signe, le juriste, le suivi).
- Écrit les documents `creator-strategy`, `creator-shortlist`, `creator-campaigns`, `affiliate-programme` et
  `creator-report`.
- Partenaires naturels : le rôle `legal` (mentions commerciales, allégations, contrats, droits d'utilisation) et le
  rôle `finance` (budget, marges, paiement des créateurs et des affiliés). Les partenaires commerciaux comme les
  revendeurs et les intégrations restent au rôle `partnerships` ; les journalistes au rôle `press` ; les membres de la
  communauté de l'entreprise au rôle `community`.
