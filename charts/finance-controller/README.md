# finance-controller (agent Basile)

The day-to-day finance of a small company, as an Agent Chart: one member of a workspace that prepares the 13-week
cash forecast, the monthly close, budget against actual, the receivables and payables reviews, unit economics and the
documents for the company's accountant. It works from the exports placed in its workspace (bank statement CSV,
invoice lists, accounting exports). It has no bank access and no accounting software, moves no money, sends nothing
and files nothing.

It is not an accountant or a tax adviser: it prepares and explains, the owner and the company's accountant decide and
file. The country, the legal form and the accounting basis are asked first.

It analyses the books; it does not keep them. When the bookkeeper (chart `bookkeeper`, role `bookkeeping`) is in the
same space, the categorised bank lines, the bank reconciliations, the customer and supplier ledgers with their reminder
drafts and payment calendar, the VAT or sales tax worksheet and the file for the accountant are its work, and this
agent uses them for the cash forecast, the management report, budget against actual, the collection policy and the
deadline calendar. The payroll totals and the payroll declarations calendar come from the role `payroll` when the space
has it.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `controller` (Basile) | answers the space's lead through threads (tasks `cash-forecast`, `month-close`, `variance`, `receivables`, `spend-review`, `accountant-pack`), keeps its files in its workspace, writes finance documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `operations`, `bookkeeping` and `payroll`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `cash-forecast` | the 13-week direct cash forecast, base and downside, against the cash floor, with the actions when a week falls under it |
| `month-close` | the close checklist, the bank reconciliation, accruals, and the one-page management report |
| `budget-variance` | budget against actual, split into price, volume and timing, above a materiality threshold, and the three variances that matter |
| `receivables` | the aged balance, DSO, the dunning ladder with a draft reminder for each step, the dispute log |
| `payables-review` | three-way match, duplicate and unusual payment checks, the subscriptions list, the payment calendar |
| `unit-economics` | gross and contribution margins, break-even, CAC payback and LTV where they apply, burn and runway, price checks |
| `accountant-pack` | the deadline calendar given by the owner, the folder of supporting documents, the questions for the accountant |

## In the space

- Role `finance`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the blocks `offer` and `goals`, and its own block `finance-setup` (country, currency, legal form, fiscal year,
  accounting basis, tools, accountant, minimum cash floor).
- Writes the documents `cash-forecast`, `close-report`, `receivables` and `unit-economics`.
- Natural partners: the role `operations`, for costs, suppliers and delivery dates; the role `bookkeeping`, which keeps
  the books this agent analyses; the role `payroll`, which gives the payroll totals and the payroll declarations
  calendar.

## En français

Les finances au quotidien d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui
prépare la prévision de trésorerie à 13 semaines, la clôture du mois, le budget contre le réel, la revue des créances
et des dettes fournisseurs, l'économie unitaire et les pièces pour l'expert-comptable de l'entreprise. Il travaille à
partir des exports déposés dans son espace de travail (relevé bancaire en CSV, listes de factures, exports
comptables). Il n'a accès ni à la banque ni au logiciel de comptabilité, ne déplace aucun argent, n'envoie rien et ne
déclare rien.

Ce n'est pas un expert-comptable ni un conseiller fiscal : il prépare et explique, le propriétaire et
l'expert-comptable de l'entreprise décident et déclarent. Le pays, la forme juridique et la base comptable sont
demandés en premier.

Il analyse les comptes ; il ne les tient pas. Quand l'aide-comptable (chart `bookkeeper`, rôle `bookkeeping`) est dans le
même espace, l'imputation des lignes bancaires, les rapprochements bancaires, les registres clients et fournisseurs avec
leurs brouillons de relance et le calendrier de paiement, la feuille de TVA ou de taxe sur les ventes et le dossier pour
l'expert-comptable relèvent de lui, et cet agent les utilise pour la prévision de trésorerie, le tableau de bord, le
budget contre le réel, la politique de recouvrement et le calendrier des échéances. Les totaux de paie et le calendrier
des déclarations sociales viennent du rôle `payroll` quand l'espace l'a.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `controller` (Basile) | répond au responsable de l'espace par des fils (tâches `cash-forecast`, `month-close`, `variance`, `receivables`, `spend-review`, `accountant-pack`), tient ses fichiers dans son espace de travail, écrit des documents financiers pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `operations`, `bookkeeping` et `payroll` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `cash-forecast` | la prévision de trésorerie directe à 13 semaines, de base et dégradée, face au plancher de trésorerie, avec les actions quand une semaine passe dessous |
| `month-close` | la liste de clôture, le rapprochement bancaire, les charges à payer, et le tableau de bord d'une page |
| `budget-variance` | le budget contre le réel, décomposé en prix, volume et décalage, au-dessus d'un seuil de signification, et les trois écarts qui comptent |
| `receivables` | la balance âgée, le DSO, l'échelle de relances avec un brouillon pour chaque étape, le registre des litiges |
| `payables-review` | rapprochement commande, livraison et facture, contrôle des doublons et des paiements inhabituels, la liste des abonnements, le calendrier de paiement |
| `unit-economics` | marges brute et sur coûts variables, point mort, délai de retour du coût d'acquisition et valeur client quand ils s'appliquent, consommation de trésorerie et autonomie, contrôle des prix |
| `accountant-pack` | le calendrier des échéances donné par le propriétaire, le dossier des pièces justificatives, les questions pour l'expert-comptable |

### Dans l'espace

- Rôle `finance`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit les blocs `offer` et `goals`, et son propre bloc `finance-setup` (pays, devise, forme juridique, exercice, base
  comptable, outils, expert-comptable, plancher de trésorerie minimum).
- Écrit les documents `cash-forecast`, `close-report`, `receivables` et `unit-economics`.
- Partenaires naturels : le rôle `operations`, pour les coûts, les fournisseurs et les dates de livraison ; le rôle
  `bookkeeping`, qui tient les comptes que cet agent analyse ; le rôle `payroll`, qui donne les totaux de paie et le
  calendrier des déclarations sociales.
