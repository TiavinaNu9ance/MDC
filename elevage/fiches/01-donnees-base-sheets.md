# Données : Excel → base Google Sheets

## Source
Classeur `SUIVI_ELEVAGE_TABLEAU_DE_BORD_MATURA_AGRI_v4_4.xlsx` puis `v4_7` (16 onglets, dont 9 de calcul/affichage).
Onglets de saisie repris : PARAMETRES, LOTS, JOURNAL_POULES, JOURNAL_OEUFS, VENTES, CHARGES, OBJECTIFS (cibles).

## Base Sheets (aucune formule, ligne 1 = en-têtes, ne pas renommer)
| Onglet | Contenu |
|---|---|
| Parametres | Clé, Libellé, Valeur, Unité (17 clés : PRIX_OEUF 700, SEUIL_PONTE_SEM 20, PREPONTE_SEM 18, OFFRE 1/30 dès 12/10/2026, DEBUT_SUIVI 17/03/2026, DATE_REF, cibles 800/600/5 %/2 %/8 000/90 %, NOM_ELEVAGE, SESSION_DUREE_JOURS 7, EXPEDITEUR_NOM) |
| Races | Isa Brown 85 %, Kombo 50 %, Kuroiler 50 % ; rations 0,12 / 0,065 kg ; Kuroiler = stock à part |
| PrixProvende | 17/03/2026 : 2 920 Ar/kg |
| Lots | 7 lots : Isa Brown 1–5, Kombo, Kuroiler |
| Journal | 1 ligne = 1 jour × 1 lot (fusion des 2 journaux Excel) : entrées/décès/vendues/manquantes poules, coqs, œufs collectés/cassés/couveuse, observation |
| Ventes | Date, Client, Œufs achetés, Prix (vide = défaut), Cadeaux, Observation (offerts recalculés) |
| Charges | Date, Type Fixe/Variable, Catégorie, Libellé, Lot, Montant |
| Utilisateurs, JournalActions | créés par `initialiserBase` (sécurité) |

## Génération
`python3 elevage/base/generer_base.py <excel.xlsx> MATURA_AGRI_Base.xlsx [--json donnees.json]`
- lit les valeurs calculées (data_only), ignore les lignes futures vides, classe « Achat poule » en « Achat de volailles ».
- `MATURA_AGRI_Base.xlsx` est ignoré par git (noms de clients) : à régénérer.

## Mise à jour v4.7 (19/11)
Journal +44 lignes (11–16/11) et 2 corrections (1 décès IB1 et IB4 le 10/11) ; Ventes +11 ; reste inchangé.
Contrôle : 38 indicateurs = Excel v4.7 au 16/11 (536 poules, 413 en ponte, taux 47,3 %, 39 156 collectés, 37 235 vendus, stock 606, CA 25,79 M Ar).
Anomalies laissées telles quelles : 9 ventes 11/10 et 13/10 (probablement novembre), cadeau −1.

## Constats métier (au 10/11, v4.4)
Marge nette −11,8 M Ar ; coût de revient ≈ 969 Ar/œuf vs prix moyen 692 Ar ; provende = 122 % du CA ; mortalité cumulée 14,7 % (IB4 46 %, Kombo 20 %).
