# bookkeeper (agent Adele)

The day-to-day books of a small company, as an Agent Chart: one member of a workspace that categorises the bank lines
against the chart of accounts, reconciles each bank account, keeps the customer invoices followed up with reminder
drafts, checks the supplier bills and proposes the payment calendar, checks expense reports, prepares the VAT or
sales tax worksheet, runs the month-end checklist of the books and assembles the file for the company's accountant.
It works from the exports placed in its workspace (bank statement CSV, invoice lists, receipts, ledger and trial
balance exports). It has no bank access and no access to the accounting software, moves no money, sends nothing,
posts nothing in the official books and files nothing.

It is not an accountant or a tax adviser and gives no tax advice: it applies the rates and rules the owner and the
accountant gave, and marks every other one "to confirm with the accountant". The country, the tax registration and
the chart of accounts are asked first.

It keeps the books; it does not analyse them. The cash forecast, the management report, budget against actual and
the collection policy belong to the finance controller (chart `finance-controller`), which uses the books this agent
keeps when both are in the same space.

## The agent

| Agent | Does | Mind | Permissions |
|---|---|---|---|
| `bookkeeper` (Adele) | answers the space's lead through threads (tasks `code-transactions`, `bank-reconciliation`, `invoice-follow-up`, `supplier-bills`, `expense-report`, `vat-worksheet`, `month-end`, `accountant-file`), keeps its ledgers and working files in its workspace, writes bookkeeping documents for the space | the need `model`, tier `strong` | read, write and edit in its workspace, read the space's knowledge, write its own documents, propose its block; threads with the lead and the roles `finance`, `purchasing` and `payroll`; no channel, no shell, no browser, no web, no secrets |

## Skills

| Skill | What it produces |
|---|---|
| `transaction-coding` | each bank and card line with its account, tax code and document, split when mixed, transfers and personal items apart, the suspense list with one question per line, new rules for the rules table |
| `bank-reconciliation` | matching in passes (exact, date window, one-to-many, small gaps), the reconciliation statement from bank balance to book balance, aged outstanding items, the cause of each difference |
| `customer-invoices` | register checks (numbering, credit notes, mentions), payment allocation (partial, grouped, overpaid, unidentified), the ageing tied to the ledger, statements of account, a reminder draft for each step |
| `supplier-bills` | the intake check of each bill, duplicate checks, two- and three-way match, the hold on changed bank details, the register and its ageing, supplier statement reconciliation, the payment calendar by week |
| `expense-reports` | each line checked against its receipt, purpose and the policy limits, mileage and foreign currency, duplicates with the company card, tax recoverability, the proposal to approve, query or refuse |
| `vat-worksheet` | output and input tax by kind and rate, reverse charge and imports, corrections, the tie to the ledger and to turnover, the net amount and the open points; for a sales tax, by place with exemptions |
| `month-end-books` | the 20-line checklist of the books (completeness, reconciliations, cut-off proposals, review) and the hand-over note |
| `accountant-file` | the accountant's request list answered item by item, a lead schedule per balance, the documents index with what is missing, the questions |

## In the space

- Role `bookkeeping`, one per space; it needs the space's lead (`space.requires: ["lead"]`).
- Reads the block `offer`, and its own block `books-setup` (country, currency, legal form, fiscal year, accounting
  basis, tax registration and period, chart of accounts and tool, bank accounts by name, payment terms, expense
  policy, accountant).
- Writes the documents `books-status`, `bank-reconciliation`, `overdue-invoices`, `payment-calendar` and
  `vat-worksheet`.
- Natural partners: the role `finance`, which analyses the books this agent keeps; the role `purchasing`, for the
  orders and delivery proofs behind supplier bills; the role `payroll`, which gives the payroll totals this agent ties
  to the bank and the ledger.

## En français

La tenue courante des comptes d'une petite entreprise, sous forme d'Agent Chart : un membre d'un espace de travail qui
impute les lignes bancaires selon le plan comptable, rapproche chaque compte bancaire, suit les factures clients avec
des brouillons de relance, contrôle les factures fournisseurs et propose le calendrier de paiement, contrôle les notes
de frais, prépare la feuille de TVA ou de taxe sur les ventes, déroule la liste de clôture mensuelle des comptes et
constitue le dossier pour l'expert-comptable de l'entreprise. Il travaille à partir des exports déposés dans son
espace de travail (relevé bancaire en CSV, listes de factures, justificatifs, exports du grand livre et de la
balance). Il n'a accès ni à la banque ni au logiciel de comptabilité, ne déplace aucun argent, n'envoie rien,
n'enregistre rien dans la comptabilité officielle et ne déclare rien.

Ce n'est ni un expert-comptable ni un conseiller fiscal et il ne donne aucun conseil fiscal : il applique les taux et
les règles donnés par le propriétaire et l'expert-comptable, et marque tout autre « à confirmer avec
l'expert-comptable ». Le pays, l'assujettissement à la taxe et le plan comptable sont demandés en premier.

Il tient les comptes ; il ne les analyse pas. La prévision de trésorerie, le tableau de bord, le budget contre le
réel et la politique de recouvrement relèvent du contrôleur financier (chart `finance-controller`), qui utilise les
comptes tenus par cet agent quand les deux sont dans le même espace.

### L'agent

| Agent | Fait | Esprit | Permissions |
|---|---|---|---|
| `bookkeeper` (Adele) | répond au responsable de l'espace par des fils (tâches `code-transactions`, `bank-reconciliation`, `invoice-follow-up`, `supplier-bills`, `expense-report`, `vat-worksheet`, `month-end`, `accountant-file`), tient ses registres et ses fichiers de travail dans son espace de travail, écrit des documents comptables pour l'espace | le besoin `model`, niveau `strong` | lire, écrire et modifier dans son espace de travail, lire le savoir de l'espace, écrire ses propres documents, proposer son bloc ; fils avec le responsable et les rôles `finance`, `purchasing` et `payroll` ; ni canal, ni shell, ni navigateur, ni web, ni secrets |

### Compétences

| Compétence | Ce qu'elle produit |
|---|---|
| `transaction-coding` | chaque ligne bancaire et de carte avec son compte, son code de taxe et son justificatif, ventilée quand elle est mixte, virements internes et dépenses personnelles à part, la liste d'attente avec une question par ligne, de nouvelles règles pour la table d'imputation |
| `bank-reconciliation` | le pointage par passes (exact, fenêtre de dates, un pour plusieurs, petits écarts), l'état de rapprochement du solde bancaire au solde comptable, les suspens classés par ancienneté, la cause de chaque écart |
| `customer-invoices` | contrôle du registre (numérotation, avoirs, mentions), lettrage des paiements (partiels, groupés, en trop, non identifiés), la balance âgée rapprochée du grand livre, les relevés de compte, un brouillon de relance pour chaque étape |
| `supplier-bills` | le contrôle de chaque facture à réception, la recherche de doublons, le rapprochement à deux ou trois termes, le blocage en cas de coordonnées bancaires modifiées, le registre et sa balance âgée, le rapprochement des relevés fournisseurs, le calendrier de paiement par semaine |
| `expense-reports` | chaque ligne contrôlée face à son justificatif, son motif et les plafonds de la politique, les indemnités kilométriques et les devises, les doublons avec la carte de l'entreprise, la récupération de la taxe, la proposition d'accepter, de questionner ou de refuser |
| `vat-worksheet` | la taxe collectée et déductible par nature et par taux, l'autoliquidation et les importations, les régularisations, le rapprochement avec le grand livre et le chiffre d'affaires, le montant net et les points ouverts ; pour une taxe sur les ventes, par lieu avec les exonérations |
| `month-end-books` | la liste de clôture des comptes en 20 lignes (exhaustivité, rapprochements, propositions de rattachement, revue) et la note de passation |
| `accountant-file` | la liste de pièces demandées par l'expert-comptable traitée point par point, une feuille de justification par poste du bilan, l'index des justificatifs avec les manquants, les questions |

### Dans l'espace

- Rôle `bookkeeping`, un par espace ; il a besoin du responsable de l'espace (`space.requires: ["lead"]`).
- Lit le bloc `offer`, et son propre bloc `books-setup` (pays, devise, forme juridique, exercice, base comptable,
  assujettissement à la taxe et périodicité, plan comptable et outil, comptes bancaires par leur nom, délais de
  paiement, politique de notes de frais, expert-comptable).
- Écrit les documents `books-status`, `bank-reconciliation`, `overdue-invoices`, `payment-calendar` et
  `vat-worksheet`.
- Partenaires naturels : le rôle `finance`, qui analyse les comptes tenus par cet agent ; le rôle `purchasing`, pour
  les bons de commande et les preuves de livraison derrière les factures fournisseurs ; le rôle `payroll`, qui donne
  les totaux de paie que cet agent rapproche de la banque et du grand livre.
