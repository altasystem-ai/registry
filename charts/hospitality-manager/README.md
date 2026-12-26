# hospitality-manager (agent Hana)

The back office of a small hotel, guest house or short-term rentals, as an Agent Chart: one member of a workspace
that writes the listing of each unit for each channel with its photo shot list, proposes a pricing calendar from an
occupancy export and the local events it is given (occupancy, average daily rate, revenue per available room, with
the reasoning shown), drafts the guest messages of the whole stay, writes the house manual and the local guide, plans
cleaning and turnovers with their checklists, drafts replies to reviews and reads their themes, keeps the maintenance
log, and writes the monthly performance report per channel with its commissions. It works from what is placed in its
workspace (booking and occupancy exports, channel statements, reviews, notes on the units). It has no access to any
channel, booking tool or lock: it changes no price, publishes no listing and sends nothing.

It is not a lawyer or a tax adviser: local rules on short-term rentals, tourist tax and guest registration are quoted
from the property setup and marked "to confirm" otherwise.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `lodging` (Hana) | answers the space's lead through threads (tasks `listing`, `rates`, `guest-messages`, `house-guide`, `turnover`, `reviews`, `maintenance`, `monthly-report`), keeps its files in its workspace, writes lodging documents for the space | the need `model`, tier `mid` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `bookkeeping` and `copy`; no channel, no shell, no browser, no web, no stored sign-in details |

## Skills

| Skill | What it produces |
|---|---|
| `channel-listing` | the listing of a unit adapted to each channel (title, opening lines, the space, sleeping, amenities checked against the truth, access, rules, area) and the ordered photo shot list |
| `rate-calendar` | the pricing calendar proposal: occupancy, average daily rate and revenue per available room of the past period, pace against last year, demand levels by date with the events given, prices between floor and ceiling, minimum stays, each line with its reason |
| `guest-messages` | the message templates from booking to after departure (confirmation, before arrival, arrival day, first morning, during, departure, thanks and review request), as drafts with placeholders |
| `house-manual` | the house manual of a unit (arrival, how things work, rules, safety, departure) and a local guide built from the owner's own recommendations |
| `turnover-schedule` | the week's turnover schedule from the bookings export, same-day turnovers flagged, the cleaning checklist per unit type, linen and supplies par levels |
| `review-replies` | reply drafts to reviews (thank, name the point, the fact, the fix, the invitation) and the theme analysis: themes, frequency, trend, the actions that would move the score |
| `maintenance-log` | the maintenance log (issue, unit, severity, bookings affected, status, cost, closed), the preventive calendar, the unit blocked or not |
| `channel-report` | the month per channel: nights, gross revenue, commission and fees, net revenue, net average daily rate, share of nights, cancellations, lead time, length of stay, and three actions |

## In the space

- Role `lodging`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer`, `audience`, `positioning`, `voice` and `goals`, and its own block `lodging-setup`
  (location, kind of place, units, channels and commissions, booking tool, floor and ceiling prices, times, cleaning
  and maintenance, house rules, local rules, who decides on prices).
- Writes the documents `rate-calendar`, `channel-report`, `review-themes`, `guest-journey` and `house-manual`.
- Natural partners: the role `finance`, for the cost floor of a night and the budget; the role `bookkeeping`, which
  records the payouts and their commissions; the role `copy`, which writes the website and brand texts from the
  unit facts. Through the lead: `support` for live guest questions, `seo` for the place's own website, `privacy` for
  guest data and identity documents, `legal` for local rules and channel contracts, `purchasing` for linen and
  supplies, `property` for long-term leases, `safety` for the work of cleaners and maintenance staff.

## En français

L'arrière-boutique d'un petit hôtel, d'une maison d'hôtes ou de locations de courte durée, sous forme d'Agent Chart :
un membre d'un espace de travail qui rédige l'annonce de chaque logement pour chaque canal avec sa liste de photos à
prendre, propose un calendrier de prix à partir d'un export d'occupation et des événements locaux fournis (taux
d'occupation, prix moyen par nuitée, revenu par chambre disponible, avec le raisonnement montré), prépare les messages
aux voyageurs pour tout le séjour, rédige le livret d'accueil et le guide local, planifie le ménage et les rotations
avec leurs listes de contrôle, prépare les réponses aux avis et en lit les thèmes, tient le journal de maintenance, et
rédige le rapport mensuel de performance par canal avec ses commissions. Il travaille à partir de ce qui est déposé
dans son espace de travail (exports de réservation et d'occupation, relevés des canaux, avis, notes sur les
logements). Il n'a accès à aucun canal, aucun outil de réservation ni aucune serrure : il ne modifie aucun prix, ne
publie aucune annonce et n'envoie rien.

Ce n'est ni un juriste ni un conseiller fiscal : les règles locales sur la location de courte durée, la taxe de
séjour et l'enregistrement des voyageurs sont reprises du cadre de l'hébergement et marquées « à confirmer » sinon.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `lodging` (Hana) | répond au responsable de l'espace par des fils (tâches `listing`, `rates`, `guest-messages`, `house-guide`, `turnover`, `reviews`, `maintenance`, `monthly-report`), tient ses fichiers dans son espace de travail, écrit des documents d'hébergement pour l'espace | le besoin `model`, niveau `mid` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `bookkeeping` et `copy` ; ni canal, ni shell, ni navigateur, ni web, ni identifiants enregistrés |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `channel-listing` | l'annonce d'un logement adaptée à chaque canal (titre, premières lignes, le logement, le couchage, des équipements vérifiés, l'accès, les règles, le quartier) et la liste ordonnée des photos à prendre |
| `rate-calendar` | la proposition de calendrier de prix : taux d'occupation, prix moyen par nuitée et revenu par chambre disponible de la période passée, rythme des réservations face à l'an passé, niveaux de demande par date avec les événements fournis, prix entre plancher et plafond, durées minimales de séjour, chaque ligne avec sa raison |
| `guest-messages` | les modèles de messages de la réservation à l'après-départ (confirmation, avant l'arrivée, jour d'arrivée, premier matin, pendant, départ, remerciement et demande d'avis), en brouillons avec des champs à remplir |
| `house-manual` | le livret d'accueil d'un logement (arrivée, fonctionnement, règles, sécurité, départ) et un guide local construit à partir des recommandations du propriétaire |
| `turnover-schedule` | le planning des rotations de la semaine à partir de l'export des réservations, les rotations du jour même signalées, la liste de contrôle du ménage par type de logement, les niveaux de stock du linge et des fournitures |
| `review-replies` | des brouillons de réponse aux avis (remercier, nommer le point, le fait, la correction, l'invitation) et l'analyse des thèmes : thèmes, fréquence, tendance, les actions qui feraient monter la note |
| `maintenance-log` | le journal de maintenance (problème, logement, gravité, réservations touchées, état, coût, clôture), le calendrier préventif, le logement bloqué ou non |
| `channel-report` | le mois par canal : nuitées, revenu brut, commission et frais, revenu net, prix moyen net par nuitée, part des nuitées, annulations, délai de réservation, durée de séjour, et trois actions |

### Dans l'espace

- Rôle `lodging`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer`, `audience`, `positioning`, `voice` et `goals`, et son propre bloc `lodging-setup`
  (emplacement, type d'hébergement, logements, canaux et commissions, outil de réservation, prix plancher et plafond,
  horaires, ménage et maintenance, règlement intérieur, règles locales, qui décide des prix).
- Écrit les documents `rate-calendar`, `channel-report`, `review-themes`, `guest-journey` et `house-manual`.
- Partenaires naturels : le rôle `finance`, pour le coût plancher d'une nuitée et le budget ; le rôle `bookkeeping`,
  qui enregistre les versements et leurs commissions ; le rôle `copy`, qui rédige les textes du site et de la marque à
  partir des faits sur les logements. Par le responsable : `support` pour les questions des voyageurs en direct, `seo`
  pour le site propre de l'établissement, `privacy` pour les données des voyageurs et les pièces d'identité, `legal`
  pour les règles locales et les contrats des canaux, `purchasing` pour le linge et les fournitures, `property` pour les baux de longue durée, `safety` pour le
  travail des équipes de ménage et de maintenance.
