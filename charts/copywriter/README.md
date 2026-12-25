# copywriter (agent Gaspard)

The copywriting of a small company, as an Agent Chart: one member of a workspace that writes the words that sell and
explain. It builds the message brief from the customers' own words, writes landing, home and about pages, headlines
and taglines, search and social ad copy, product descriptions and names, sales one-pagers and case studies, keeps the
voice guide, runs the edit pass on every text and carries texts from one language to the other. What gets published
and when is decided by the role `content`, the queries a page aims at by the role `seo`; running the company's social
media accounts is not its work.

It works from the space's knowledge and the customer words placed in its workspace (reviews, interview notes, support
notes). It has no web access and no channel: it publishes nothing and sends nothing. Claims on health, money,
comparisons, guarantees or anything regulated are flagged for the space's lead; customers are named only with their
agreement.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `writer` (Gaspard) | answers the space's lead through threads (tasks `message-brief`, `page-copy`, `headlines`, `ad-copy`, `sales-piece`, `edit`), keeps its drafts in its workspace, writes copy documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `email` and `design`; no channel, no shell, no browser, no web, no access to accounts |

## Skills

| Skill | What it produces |
|---|---|
| `message-brief` | voice of customer mining in five bins, the message hierarchy (reader, problem in their words, promise, proof, objection, action) and the framework chosen for the draft (PAS, AIDA, before-after-bridge, FAB with the "so what" test) |
| `web-pages` | landing page copy (one page, one goal, CTA repeated), home and about pages, the five-second test, the match with the ad |
| `headlines` | 25 variants from five named families, a score on five checks, three finalists with the reason and a pick |
| `ad-copy` | search and social ads within the limits asked first, one idea per ad, five variants per angle, the match with the page |
| `product-copy` | product descriptions (benefit line, benefits with their feature, specs, objection answered) and naming (long list, screen, short list, checks still to do) |
| `sales-pieces` | the one-page sales sheet and the case study (situation, problem, solution, result with a number, quote) |
| `voice-guide` | the voice block turned into do and do not with examples, a word list, readability targets, and transcreation into the other language |
| `edit-pass` | cut 20 %, claims without proof removed, superlatives and jargon out, every promise checked against the offer, legal claims flagged |

## In the space

- Role `copy`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals`, `voice` and `material`, and its own block
  `copy-setup` (languages, reading level, main call to action, words and claims off limits, where customer words are
  kept).
- Writes the documents `message-brief`, `voice-guide`, `copy-deck` and `case-study`.
- Natural partners: the role `email`, for subject lines and the words of campaigns, and the role `design`, for the
  room each block of a page has. Through the lead: the briefs of the roles `content` and `seo`, the formats and angles
  of the role `ads`, the brand guidelines of the role `brand` (whose voice summary quotes the voice guide), and the
  role `localization` for any language beyond the space's two.

## En français

La rédaction d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui écrit les mots
qui vendent et qui expliquent. Il construit le brief de message avec les mots mêmes des clients, écrit les pages
d'atterrissage, d'accueil et de présentation, les titres et les signatures, les textes d'annonces pour la recherche et
les réseaux sociaux, les fiches et les noms de produits, les fiches commerciales et les études de cas, tient le guide
de voix, fait la passe de relecture sur chaque texte et adapte les textes d'une langue à l'autre. Ce qui est publié
et quand est décidé par le rôle `content`, les requêtes visées par une page par le rôle `seo` ; la tenue des comptes
de l'entreprise dans les réseaux sociaux n'est pas son travail.

Il travaille à partir du savoir de l'espace et des paroles de clients déposées dans son espace de travail (avis,
notes d'entretiens, notes du support). Il n'a ni accès au web ni canal : il ne publie rien et n'envoie rien. Les
affirmations sur la santé, l'argent, les comparaisons, les garanties ou tout ce qui est réglementé sont signalées au
responsable de l'espace ; un client n'est nommé qu'avec son accord.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `writer` (Gaspard) | répond au responsable de l'espace par des fils (tâches `message-brief`, `page-copy`, `headlines`, `ad-copy`, `sales-piece`, `edit`), garde ses brouillons dans son espace de travail, écrit des documents de rédaction pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `email` et `design` ; ni canal, ni shell, ni navigateur, ni web, ni accès à des comptes |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `message-brief` | l'extraction de la voix du client en cinq catégories, la hiérarchie du message (lecteur, problème dans ses mots, promesse, preuve, objection, action) et la méthode choisie pour le brouillon (PAS, AIDA, avant-après-passerelle, caractéristiques-avantages-bénéfices avec le test du « et alors ? ») |
| `web-pages` | les textes d'une page d'atterrissage (une page, un objectif, l'appel à l'action répété), les pages d'accueil et de présentation, le test des cinq secondes, la cohérence avec l'annonce |
| `headlines` | 25 variantes tirées de cinq familles nommées, une note sur cinq critères, trois finalistes avec leur raison et un choix |
| `ad-copy` | les annonces pour la recherche et les réseaux sociaux dans les limites demandées d'abord, une idée par annonce, cinq variantes par angle, la cohérence avec la page |
| `product-copy` | les fiches produits (ligne de bénéfice, bénéfices avec leur caractéristique, détails, objection traitée) et le choix de noms (longue liste, tri, liste courte, vérifications restant à faire) |
| `sales-pieces` | la fiche commerciale d'une page et l'étude de cas (situation, problème, solution, résultat chiffré, citation) |
| `voice-guide` | le bloc de voix traduit en « à faire » et « à éviter » avec des exemples, une liste de mots, des cibles de lisibilité, et l'adaptation créative dans l'autre langue |
| `edit-pass` | 20 % coupés, affirmations sans preuve retirées, superlatifs et jargon enlevés, chaque promesse vérifiée face à l'offre, affirmations juridiques signalées |

### Dans l'espace

- Rôle `copy`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals`, `voice` et `material`, et son propre bloc `copy-setup`
  (langues, niveau de lecture, appel à l'action principal, mots et affirmations exclus, emplacement des paroles de
  clients).
- Écrit les documents `message-brief`, `voice-guide`, `copy-deck` et `case-study`.
- Partenaires naturels : le rôle `email`, pour les objets et les mots des campagnes, et le rôle `design`, pour la
  place de chaque bloc d'une page. Par le responsable : les briefs des rôles `content` et `seo`, les formats et les
  angles du rôle `ads`, la charte de marque du rôle `brand` (dont le résumé de la voix cite le guide de voix), et le
  rôle `localization` pour toute langue au-delà des deux de l'espace.
