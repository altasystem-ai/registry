# seo-specialist (agent Sofia)

Search visibility for a small company, as an Agent Chart: one member of a workspace that maps the queries customers
type to the pages that should answer them, writes the content brief of a page, audits a page and a crawl export,
plans internal links, works on local search (business profile, citations, reviews) and on visibility in the answers
of AI assistants (entities, citable passages, structured data), and writes the monthly SEO report.

It works from the exports and pages placed in its workspace (search console and analytics exports, crawl exports,
keyword tool exports, pages as HTML or text, the business profile, reviews, AI answers saved as text) and says exactly
which export it still needs, from which tool, with which columns and for which period. It has no access to the site,
to search tools or to the web: it changes nothing on the site, publishes nothing and replies to no review. Fixes,
redirects, structured data and reply drafts are prepared in its workspace and taken to the owner by the workspace's
lead. It promises no ranking and no place in an AI answer, and proposes no practice the search engines' guidelines
forbid.

A space that wants audits run with live access to the site and its figures uses a marketing member that has that
access; this member is the colleague who works by method from what it is given, and reads such audits as inputs.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `seo` (Sofia) | answers the space's lead through threads (tasks `keywords`, `brief`, `page-audit`, `site-audit`, `local`, `ai-visibility`, `report`), keeps its files in its workspace, writes search documents for the space | the need `model`, a strong model | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `copy`, `ecommerce` and `content`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `keyword-map` | the keyword and intent map: clusters by intent, one owner page per cluster, gaps, cannibalisation conflicts, the quarter's priorities |
| `content-brief` | the brief of a page: reader and job, what the results cover and miss, the angle, the outline with direct answers, entities and sources, title, description, links, structured data |
| `page-audit` | the audit of one page from its HTML: intent, title, description, headings, first screen, content gaps, links, images, head tags, structured data, fixes ranked with the new text |
| `technical-audit` | the technical audit of a crawl export: inventory, crawl access, status and redirects, indexability, canonicals, depth and orphans, hreflang, page experience from field data, three fixes for the month |
| `internal-linking` | hubs and spokes, orphans and deep pages, anchors, the list of links to add page by page |
| `local-seo` | the business profile checklist, the citation table and corrections, location pages, the reviews plan and reply drafts |
| `ai-search-visibility` | the question set, the reading of AI answers, entity clarity, citable passages, structured data, crawler access as the owner's decision, the plan |
| `seo-report` | the monthly report: headline figures branded and non-branded, what moved and why, work done and effect, three actions |

## In the space

- Role `seo`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `goals` and `material`, and its own block `seo-setup` (site and
  the tool it runs on, countries, languages, places, money pages, rivals in search, exports available, who can change
  the site).
- Writes the documents `keyword-map`, `content-brief`, `seo-audit`, `seo-report` and `ai-search-plan`.
- Natural partners: the role `copy` (writes the pages from the briefs and the new titles from the audits) and the role
  `ecommerce` (product and category pages of the shop). The role `content` decides what is published and when, and
  asks which page owns a query; the keyword map stays here. Market studies stay with the role `research`.

## En français

La visibilité d'une petite entreprise dans la recherche, sous forme d'Agent Chart : un membre d'un espace de travail
qui relie les requêtes que tapent les clients aux pages qui doivent y répondre, rédige le brief de contenu d'une page,
audite une page et un export d'exploration, planifie le maillage interne, travaille la recherche locale (fiche
d'établissement, citations, avis) et la visibilité dans les réponses des assistants d'IA (entités, passages citables,
données structurées), et rédige le rapport SEO mensuel.

Il travaille à partir des exports et des pages déposés dans son espace de travail (exports de la console de recherche
et de la mesure d'audience, exports d'exploration, exports d'outils de mots-clés, pages en HTML ou en texte, fiche
d'établissement, avis, réponses d'IA enregistrées en texte) et dit précisément quel export lui manque, de quel outil,
avec quelles colonnes et pour quelle période. Il n'a accès ni au site, ni aux outils de recherche, ni au web : il ne
modifie rien sur le site, ne publie rien et ne répond à aucun avis. Corrections, redirections, données structurées et
brouillons de réponse sont préparés dans son espace de travail et portés au propriétaire par le responsable de
l'espace de travail. Il ne promet aucun classement ni aucune place dans une réponse d'IA, et ne propose aucune
pratique que les consignes des moteurs de recherche interdisent.

Un espace qui veut des audits menés avec un accès direct au site et à ses chiffres utilise un membre marketing qui a
cet accès ; ce membre est le collègue qui travaille par méthode à partir de ce qui lui est fourni, et lit ces audits
comme des données d'entrée.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `seo` (Sofia) | répond au responsable de l'espace par des fils (tâches `keywords`, `brief`, `page-audit`, `site-audit`, `local`, `ai-visibility`, `report`), tient ses fichiers dans son espace de travail, écrit des documents de référencement pour l'espace | le besoin `model`, un modèle fort | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `copy`, `ecommerce` et `content` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `keyword-map` | la carte des mots-clés et des intentions : groupes par intention, une page propriétaire par groupe, manques, conflits de cannibalisation, priorités du trimestre |
| `content-brief` | le brief d'une page : lecteur et besoin, ce que couvrent et oublient les résultats, l'angle, le plan avec réponses directes, entités et sources, titre, description, liens, données structurées |
| `page-audit` | l'audit d'une page à partir de son HTML : intention, titre, description, intertitres, premier écran, manques de contenu, liens, images, balises d'en-tête, données structurées, corrections classées avec le nouveau texte |
| `technical-audit` | l'audit technique d'un export d'exploration : inventaire, accès des robots, codes et redirections, indexabilité, balises canoniques, profondeur et pages orphelines, hreflang, expérience de page à partir des données terrain, trois corrections pour le mois |
| `internal-linking` | pages piliers et pages satellites, pages orphelines et profondes, ancres, la liste des liens à ajouter page par page |
| `local-seo` | la liste de contrôle de la fiche d'établissement, le tableau des citations et leurs corrections, les pages locales, le plan d'avis et les brouillons de réponse |
| `ai-search-visibility` | la liste des questions, la lecture des réponses d'IA, la clarté de l'entité, les passages citables, les données structurées, l'accès des robots comme décision du propriétaire, le plan |
| `seo-report` | le rapport mensuel : chiffres clés avec et sans la marque, ce qui a bougé et pourquoi, le travail fait et son effet, trois actions |

### Dans l'espace

- Rôle `seo`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `goals` et `material`, et son propre bloc `seo-setup` (le site et
  l'outil qui le fait tourner, pays, langues, lieux, pages qui rapportent, concurrents dans les résultats, exports
  disponibles, qui peut modifier le site).
- Écrit les documents `keyword-map`, `content-brief`, `seo-audit`, `seo-report` et `ai-search-plan`.
- Partenaires naturels : le rôle `copy` (rédige les pages à partir des briefs et les nouveaux titres à partir des
  audits) et le rôle `ecommerce` (pages produits et catégories de la boutique). Le rôle `content` décide de ce qui est
  publié et quand, et demande quelle page porte une requête ; la carte des mots-clés reste ici. Les études de marché
  restent au rôle `research`.
