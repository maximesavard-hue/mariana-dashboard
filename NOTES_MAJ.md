# Notes de mise à jour (2026-11-23)

Informations recueillies pour mettre à jour l'Excel master (`Balcon Mariana Vmax.xlsx`, Drive). Les CSV (`budget.csv`, `taches.csv`) n'ont **pas** été modifiés: l'utilisateur régénère les CSV depuis l'Excel.

Le dashboard publié reflète l'état du 2026-08-27.

## Heures

- **Max** (CRM, module `RealisationMandat`, deal « Mariana Balcon »): 3 487,50 $ au total (45 $/h), dernière entrée le 2026-09-09. Nouvelles entrées après le 17 août: 3 sept. (3 h, 135 $) et 9 sept. (« Installation garde 1er étage », 5 h 20, 240 $). Solde net après 2 000 $ comptant et 74,69 $ de crédit: **1 412,81 $** (publié: 1 037,81 $).
- **Max, analyse MileIQ (2026-11-23):** 5 jours sur le chantier en sept. 2026, aucun en août. Déjà au CRM: 3 sept. (3 h) et 9 sept. (5 h 20). **À ajouter: 2 sept. 5 h 08 (231 $), 12 sept. 4 h 32 (1 h 00 + 3 h 32, 204 $), 22 sept. 4 h 18 (193,50 $)** = 13 h 58, **628,50 $**. Total Max: 91 h 28, 4 116,00 $. Solde d'heures à recevoir (si ER-00236 réglé dans le cash): 103,54 + 628,50 = **732,04 $**. Le 2 sept. correspond au début de l'entrée « Vide »; le 12 et le 22 sept. coïncident avec des achats d'ER-00236. Adresses du chantier volontairement omises (dépôt public).
- **Entrée CRM « Vide »** (2-9 sept., 173 h 30, 7 807,50 $): chronomètre resté ouvert, **à ignorer** et à corriger dans le CRM.
- **Yves**: total de **135 h** (confirmé par Yves). À 45 $/h: 6 075 $, moins 2 000 $ comptant = **4 075,00 $** (publié: 767,50 $, basé sur 61,5 h au 1er août). Suppose que 2 000 $ est le seul paiement.
- **JD** (état de compte de JD daté 2026-09-19, PDF local non versionné): 228,58 h, **12 431,10 $** de travaux (+ 900 $ vs la feuille du 16 août: 1er sept. 371,25 $, 5 sept. 225 $, 6 sept. 303,75 $). Dépenses associées: 1 939,84 $. Acomptes appliqués: 10 665,57 $ (2 000 $ le 31 juil. + 1 285,57 $ « remboursement outils » le 13 juil. + **7 380 $ « compensation » le 5 sept.**). **Solde net à payer à JD: 3 705,37 $** (12 431,10 + 1 939,84 - 10 665,57). Publié: 9 050,36 $ = 11 531,10 + 804,83 (dépenses jusqu'au 14 août) - 3 285,57 (acomptes d'alors), donc l'écart est expliqué. Aucune heure de JD après le 6 sept. dans cet état.
- Le béton de 1 508,47 $ (ligne « Qui = JD » dans `budget.csv`) n'apparaît pas dans les dépenses de JD: il est dans ER-00234 (Max).

## Paiement du 5 sept. 2026 (note de JD)

11 650 $ disponibles, séparés ainsi (soldes de l'époque, arrêtés au 16-27 août):

| | Solde avant | Payé | Reste |
|---|---|---|---|
| Yves | 2 667,47 $ (= 767,50 hrs + 1 899,97 Lab St-Antoine) | 2 650 $ | 17,47 $ |
| Max | 1 627,95 $ (= 1 037,81 hrs + 590,14 ER-00230) | 1 620 $ | 7,95 $ |
| JD | 9 050,36 $ | 7 380 $ | 1 670,36 $ |

- Les lignes « Non Payé » publiées d'Yves, Max et JD (hrs, Lab St-Antoine, ER-00230) étaient donc **réglées le 5 sept.**, sauf les petits restes ci-dessus. Le « Non Payé » du dashboard est périmé pour ces lignes.
- JD: 1 670,36 $ + 900 $ d'heures de sept. + 1 135,01 $ de dépenses après le 14 août = 3 705,37 $ (état du 19 sept.). Concordant.
- **Conflit Yves:** le règlement du 5 sept. utilise 61,5 h (au 1er août). Si Yves a 135 h au total, 73,5 h (3 307,50 $) n'étaient pas dans ce règlement: solde Yves = 6 075 + 1 899,97 - 2 000 - 2 650 = **3 324,97 $**.
- **Max après le 5 sept.** (estimé): 7,95 + 135 (3 sept.) + 240 (9 sept.) + 127,47 (ER-00234 sans béton) + 310,73 (ER-00236) = **821,15 $**. Les heures du 3 sept. n'étaient pas dans son solde du 5 sept.
- Question ouverte: le béton de 1 508,47 $ (ER-00234, ligne « JD, Payé ») n'est dans aucun de ces soldes. Qui l'a avancé et a-t-il été remboursé?

## Reconstitution des paiements de Mariana

| Date | Montant | Pour | Source / fiabilité |
|---|---|---|---|
| ≈ 13-17 juil. 2026 (« avant les vacances »; inscrit au 31 juil. chez JD) | 6 000 $ cash, divisé 3 x 2 000 $ (Max, Yves, JD) | acompte main-d'œuvre | MS_EtatCompte20260827, YVES_EtatCompte20260801, états de JD (compensation datée 2026-07-31). Date réelle approximative. |
| 2026-07-13 | 1 285,57 $ | « remboursement outils » à JD | États de JD. Payeur à confirmer. |
| 2026-09-05 | 11 650 $ (JD 7 380 / Yves 2 650 / Max 1 620) | règlement des soldes | Note de JD + état de JD (compensation 2026-09-05). Date précise. |
| sans date | 4 366,63 $ | Métaux (Acier Picard + galvanisation Corbec), payé directement par Mariana | budget.csv. Commande acier le 2026-07-09: paiement ≈ juillet. |
| sans date | 546,25 $ | Express bac (facture 154896), sur le crédit de Mariana | budget.csv. Conteneur réservé le 2026-07-20. |
| sans date | 3 779,42 $ | Canac 2012900466 (livraison du bois ≈ 27-29 juil.), compte d'Yves | budget.csv. Payeur et date du remboursement à confirmer. |
| sans date | 1 863,75 $ | Hrs Marc (fibre de verre, cash) | budget.csv. Payeur et date à confirmer (travaux 1-12 août). |
| crédit | 74,69 $ | membrane Canac reprise par Max, déduite de son solde | MS_EtatCompte. |

- Simplex: truelle 53,07 $ (facture 184622, payée par la carte de MFI le 2026-06-25) et tapeuse 48,32 $ sont refacturées à Mariana par **MFI-000003** (101,40 $, émise le 2026-08-06, échéance le 2026-08-21, solde dû 101,40 $ à l'émission). **Payée par Mariana** (confirmé par Max le 2026-11-23); date du paiement inconnue (probablement entre le 6 et le 21 août, ou après l'échéance). À lire dans Zoho Books (organisation Maillon Fort, introuvable via le connecteur).
- Tarière portative 98,56 $ (Simplex 210028, 2026-07-27): impayée au relevé Simplex du 2026-08-03. Deux autres factures (149,10 $ et 115,07 $) du même relevé sont d'un autre projet.
- Béton sur mesure 1 508,47 $ (ER-00234): avancé par JD à environ 90 % (dire de Max), à confirmer.

## Dépenses (export Zoho Expense `ZohoExpenseRapport.csv`)

- ER-00229 (808,19 $) et ER-00230 (590,14 $): déjà dans le budget publié.
- ER-00234 « Mariana AutreGars » (1 653,19 $): contient le béton de 1 508,47 $ **déjà publié** (ligne JD), confirmé même dépense. Reste 144,72 $, dont 17,25 $ de gravier déjà dans ER-00229, soit **127,47 $ nouveaux**.
- ER-00236 « mariana 03 » (310,73 $, septembre): **nouveau**.
- Doublon dans ER-00229: deux lignes de 5,05 $ (2025-06-21 et 2026-06-21), probablement une seule dépense.
- Dates douteuses (2021, 2022, 2025): Home Depot 66,27 $ et Canac 2,20 $ dans ER-00234 pourraient ne pas être de ce chantier.
- Tous les rapports sont au statut `draft` dans Zoho.
- **ER-00236 v2** (export du 2026-11-23, Drive): 399,81 $ = remorque 143,72 + Canac 5,51 / 19,52 / 77,20 / 64,78 + Home Depot 89,08. Le Home Depot est daté 2026-11-23 dans Zoho: **à corriger au 2026-09-12**. **Manque: Canac 9013171749 (2026-09-03, 12 x 1x6x12' bois traité, 114,10 $, facturée à Maxime Savard)** → ER-00236 passerait à 513,91 $. Factures Canac 9012803554 (81,75 $, = ER-00229) et 9012834901 (108,03 $, = ER-00230) concordent; elles sont au nom du compte Canac de la cliente. Facture Canac du 8 sept. (9013208430): pas du projet.
- **Dépense manquante trouvée (2026-11-23):** Home Depot Lebourgneuf, transaction 7162-00002-42131-20260912, 2026-09-12, projet « MARIANA », **89,08 $** (77,48 + taxes), carte se terminant par 9069. Absente d'ER-00236 (qui a un achat Canac de 77,20 $ le même jour). PDF « Historique des achats Home Depot » dans le dossier Drive du projet. À ajouter si payée par Max: solde à recevoir +89,08 $.
- Factures Canac par courriel (montants non lus, PDF): 9012803554 (28 juil.), 9012834901 (31 juil.), 9013041676, 9013041703 et 90489699 (21 août: **autre dossier, à ignorer**, confirmé par Max), 9013171749 (4 sept.), 9013208430 (8 sept.).

## Total

Avec ces ajustements (Max, Yves, JD à 3 705,37 $, nouvelles dépenses), le total « reste à payer + payé » serait de **25 194,15 $** (49,2 % de 51 237,09 $). Publié: 26 418,44 $. Attention: la ligne de JD est maintenant un solde après un acompte de 7 380 $, donc ce total n'est plus comparable au coût total des travaux (qui inclut les acomptes).

## Budget

- `Vmax`: 51 299,30 $. Constante `BUDGET` de `index.html`: 51 237,09 $ (écart de 62,21 $).

## Tâches

Terminées par confirmation de l'utilisateur: installation des clôtures métalliques, installation des marches, mur d'intimité (encore « À faire » dans `taches.csv`).

## Décisions confirmées (2026-12-03)

- **Yves**: solde d'heures encore dû. 135 h × 45 $ = 6 075 $, moins 2 000 $ (avant les vacances), moins 750,03 $ (2 650 $ du 5 sept. moins 1 899,97 $ de dépenses Lab St-Antoine) = **3 324,97 $**. (La note d'Yves disait 750,30 $ / 3 324,70 $, probablement une inversion de chiffres.)
- **JD**: tout ce qui touche JD est **payé** (confirmé par JD), y compris le béton de 1 508,47 $ et le solde de 3 705,37 $. Solde JD = 0 $.
- **Simplex (2026-12-03):** les factures 212653 (149,10 $) et 212655 (115,07 $) du 2026-07-31, inscrites « Marie-Anna » par erreur, sont **du même dossier** (correction: elles avaient été écartées plus haut). Avec la tarière 210028 (98,56 $), **362,73 $ impayés chez Simplex pour Mariana**. Ajoutées à l'onglet `Depense` (Qui = Mariana, Non Payé).
- **ER-00234 = dossier de conservation (2026-12-03):** ce rapport ne contient que des factures et documents d'**autres personnes** que Max, gardés pour préserver les photos de reçus. **Ne pas le compter comme dépenses de Max** (annule les « 127,47 $ nouveaux » et l'estimation de 821,15 $ plus haut). Le béton de 1 508,47 $ y figure et est déjà compté (ligne JD, payée). Restent à attribuer, sans ajout à l'Excel tant que le payeur n'est pas connu: rampe d'escalier QUÉBFC 59,00 $ (17 août), Home Depot 66,27 $ et Canac 2,20 $ (dates Zoho 2022/2021, réelles: 22 sept. 2026 selon Max).
- **ER-00236** mis à 513,91 $ dans `Depense` (v2 399,81 + Canac 114,10). Inclut une 2e location de remorque Ami-Loue, 143,72 $ (1er sept.), confirmée plausible par Max.
- **ER-00230** passé à Payé; paiement du 5 sept. ramené à 1 029,86 $ dans `Hrs MS` (590,14 $ allaient à ER-00230). **ER-00229** ramené à 803,14 $ (doublon de 5,05 $ retiré). Solde d'heures de Max: 1 011,45 $.
- **Décisions de Max (2026-12-03):** Marc payé (Hrs Marc 1 863,75 $ = Payé). Remboursement d'outils 1 285,57 $: fait partie du compte de JD, crédité sur ses heures, donc réglé. Yves: Max suppose ses dépenses (Canac 3 779,42 $, Lab St-Antoine 1 899,97 $) payées, car il les voulait vite; seules les heures restent dues (3 324,97 $). ER-00234 (59 $ rampe, 66,27 $ Home Depot, 2,20 $ Canac): laissé de côté, non compté.
- **Correction (2026-12-03):** ER-00230 (590,14 $) a été remboursé par **Interac de Mariana le 2 sept.**, séparément des 1 620 $ du 5 sept. (qui vont en entier sur les heures). Le paiement dans `Hrs MS` est donc remis à 1 620 $ (l'ajustement à 1 029,86 $ plus haut est annulé). Solde d'heures de Max: **421,31 $**.
- **Paiements cash de Mariana (relevé reçu 2026-12-03), total 26 244,44 $:** JD 2 794,44 $ (10 juil.), 6 000 $ (31 juil., séparés 3 x 2 000 $) et 3 950 $ (20 sept.); Max 11 650 $ (4 sept., répartis JD 7 380 / Yves 2 650 / Max 1 620); Marc 1 850 $ (7 août).
- **Interac reçus de Mariana:** 590,14 $ le 2 sept. (ER-00230) et 101,40 $ le 9 août (facture MFI-000003, Simplex). Les autres dépôts de la période (25 $, 30 $ et 330 $, d'autres expéditeurs) ne sont pas du chantier.
- **Heures de Max, trajets de galvanisation (MileIQ, 2026-12-03):** le 17 août (porter le métal à la galvanisation) était déjà dans `Hrs MS`. Ajoutés: **1er sept.** « Livraison métal » (aller chercher le métal galvanisé et le livrer au chantier, 7 h 23 à 17 h 56 = 10 h 33, 474,75 $; 22 min de retour à la maison absorbées par Max) et **2 sept.** « Retour remorque » (8 h 29 à 11 h 17 = 2 h 48, 126,00 $). Heures de début/fin MileIQ ajoutées pour les 2, 12 et 22 sept. Total Max: **104 h 49, 4 716,75 $**; paiements/crédits 3 694,69 $; **solde d'heures 1 022,06 $**. Adresses omises (dépôt public).
- **Paiements consignés dans le dashboard (2026-12-03):** notes de paiement ajoutées aux lignes Yves, Max, Marc et JD de `Depense`/`budget.csv` (répartition des 11 650 $: JD 7 380 / Yves 2 650 / Max 1 620; 6 000 $ du 31 juil. répartis 2 000 $ chacun), et résumé des paiements cash (26 244,44 $) sous la barre de budget dans `index.html`. Libellé « Dépenses au » corrigé au 3 décembre 2026. Libellé de la ligne de Max: « Hrs Maxime (jusqu'au 22 sept. 2026) ».
- **Section « Paiements reçus de Mariana » (2026-12-03):** nouvel onglet `Paiements` dans l'Excel master (tableau `Tbl_Paiements`) exporté en `paiements.csv`, affiché dans une nouvelle section du dashboard (totaux cash 26 244,44 $, Interac 691,54 $, total 26 935,98 $). Les notes des lignes Yves/Max/Marc/JD de `budget.csv` renvoient maintenant à cette section. Lignes « Non Payé » triées en haut de `Depense`. Correction d'un défaut d'affichage: `fmtDate` lisait mal le format `j-m-aaaa` et décalait d'un jour (ex. « 1-6-2026 » affiché « 6 jan », zone Garage « 31 mai → 21 jun »).
