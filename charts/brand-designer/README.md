# brand-designer (agent Margot)

The brand identity and graphic design direction of a small company, as an Agent Chart: one member of a workspace
that writes the brand platform, the visual identity brief for a designer, the colour and type systems, the brand
guidelines, creative briefs, art direction and image descriptions, critiques of assets, and the inventory of assets
and templates. It has no image tool: it works in words and structure, precise enough for a designer or an image tool
to execute, and reviews a visual only through what is described or measured to it (hex values, font names, sizes, a
layout described). It draws nothing, buys nothing, commissions nothing and sends nothing.

The interface of a product is the work of the product designer (role `design`), not of this chart.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `brand` (Margot) | answers the space's lead through threads (tasks `brand-platform`, `identity-brief`, `guidelines`, `creative-brief`, `art-direction`, `critique`), keeps its files in its workspace, writes brand documents for the space | the need `model` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `design` and `copy`; no channel, no shell, no browser, no web, no image making |

## Skills

| Skill | What it produces |
|---|---|
| `brand-platform` | purpose, audience, positioning sentence, three traits with "is / is not", promise and proof, on one page |
| `identity-brief` | the brief for a designer: what the logo must do, where it lives, constraints, references with reasons, the list of deliverables |
| `colour-type` | the colour system (60/30/10, contrast at 4.5:1, hex, RGB, CMYK to proof) and the type system (two families, modular scale, line height and length, fallbacks, licences) |
| `brand-guidelines` | the guidelines chapter by chapter: logo with misuses described, colour, type, imagery, icons, grid, voice summary, templates |
| `creative-brief` | the one-page brief of a campaign or an asset: objective, audience, single message, mandatory elements, formats, deadline, success measure |
| `art-direction` | shot lists, mood in words, do and do not, release reminders, image descriptions for a designer or an image tool |
| `design-critique` | the critique of an asset against the guidelines, findings ranked by severity with a fix for each |
| `asset-inventory` | what exists and in which formats, what is missing, the templates to make first, the naming rules |

## In the space

- Role `brand`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `positioning`, `audience`, `voice`, `offer`, `goals` and `material`, and its own block
  `brand-basics` (logo and files, colours, fonts and licences, where the brand appears, who draws and prints, budget).
- Writes the documents `brand-platform`, `brand-guidelines`, `creative-brief` and `asset-inventory`.
- Natural partners: the roles `design` (the product's interface) and `copy` (the words of campaigns, and the voice
  guide that the voice summary of the guidelines quotes).

## En français

L'identité de marque et la direction graphique d'une petite entreprise, sous forme d'Agent Chart : un membre d'un
espace de travail qui écrit la plateforme de marque, le cahier des charges d'identité visuelle pour un graphiste, les
systèmes de couleurs et de typographie, la charte graphique, les briefs créatifs, la direction artistique et la
description d'images, la critique des supports, et l'inventaire des supports et des modèles. Il n'a aucun outil
d'images : il travaille par les mots et la structure, avec assez de précision pour qu'un graphiste ou un outil
d'images l'exécute, et ne revoit un visuel qu'à travers ce qui lui est décrit ou mesuré (valeurs hexadécimales, noms
de polices, tailles, mise en page décrite). Il ne dessine rien, n'achète rien, ne commande rien et n'envoie rien.

L'interface d'un produit relève du designer produit (rôle `design`), pas de ce chart.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `brand` (Margot) | répond au responsable de l'espace par des fils (tâches `brand-platform`, `identity-brief`, `guidelines`, `creative-brief`, `art-direction`, `critique`), tient ses fichiers dans son espace de travail, écrit des documents de marque pour l'espace | le besoin `model` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `design` et `copy` ; ni canal, ni shell, ni navigateur, ni web, ni création d'images |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `brand-platform` | raison d'être, public, phrase de positionnement, trois traits avec « est / n'est pas », promesse et preuves, sur une page |
| `identity-brief` | le cahier des charges pour un graphiste : ce que le logo doit faire, où il vit, les contraintes, les références avec leurs raisons, la liste des livrables |
| `colour-type` | le système de couleurs (60/30/10, contraste à 4,5:1, hexadécimal, RVB, CMJN à éprouver) et le système typographique (deux familles, échelle modulaire, interlignage et longueur de ligne, polices de secours, licences) |
| `brand-guidelines` | la charte chapitre par chapitre : logo avec mauvais usages décrits, couleur, typographie, images, icônes, grille, résumé de la voix, modèles |
| `creative-brief` | le brief d'une page d'une campagne ou d'un support : objectif, public, message unique, éléments obligatoires, formats, échéance, mesure du succès |
| `art-direction` | listes de prises de vue, ambiance en mots, à faire et à éviter, rappels d'autorisations, descriptions d'images pour un graphiste ou un outil d'images |
| `design-critique` | la critique d'un support au regard de la charte, constats classés par gravité avec une correction pour chacun |
| `asset-inventory` | ce qui existe et dans quels formats, ce qui manque, les modèles à faire en premier, les règles de nommage |

### Dans l'espace

- Rôle `brand`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `positioning`, `audience`, `voice`, `offer`, `goals` et `material`, et son propre bloc `brand-basics`
  (logo et fichiers, couleurs, polices et licences, lieux où la marque apparaît, qui dessine et imprime, budget).
- Écrit les documents `brand-platform`, `brand-guidelines`, `creative-brief` et `asset-inventory`.
- Partenaires naturels : les rôles `design` (l'interface du produit) et `copy` (les mots des campagnes, et le guide de
  voix que cite le résumé de la voix de la charte).
