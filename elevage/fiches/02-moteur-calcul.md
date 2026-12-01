# Moteur de calcul (Code.gs, section 6, fonctions pures)

Entrée : lignes brutes par onglet (dates 'aaaa-mm-jj'). Fonction principale : `calculerTableau(brut, options)`.
Options : `selection` (Tous | « Race X » | lot), `periode` (7j, 30j, mois, 90j, debut, jour, perso), `jour` (référence), `debut`/`fin`.

## Règles (identiques à l'Excel v4.4)
- Effectif par lot = cumul entrées − décès − vendues − manquantes (idem coqs).
- Âge = date − (mise en place − âge entrée × 7) ; statut : ≥ 20 sem. En ponte, ≥ 18 Pré-ponte, sinon Poulette.
- Poules en ponte (jour) = effectif si âge ≥ 140 j OU œufs collectés ce jour.
- Taux de ponte = œufs collectés ÷ pondeuses-jours ; attendus = pondeuses × objectif race ; objectif pondéré = attendus ÷ pondeuses-jours.
- Offre : floor(achetés / 30) × 1 si date ≥ début de l'offre. Montant = achetés × prix (défaut 700).
- Stock œufs = cumul collectés − cassés − couveuse − vendus − offerts − cadeaux ; races « à part » (Kuroiler) isolées.
- Provende = pondeuses × ration ponte + autres × ration poulette, × prix du kg à la date.
- Mortalité cumulée = décès ÷ entrées ; période = décès ÷ (stock initial + entrées).
- Date de référence auto = dernier jour avec œufs collectés (ou DATE_REF).
- Ventes et stock d'œufs : globaux (pas de lot dans Ventes).

## Sorties
kpi, bilans volailles/œufs, lots, situation du jour, par race, séries quotidiennes/hebdo (blocs 7 j depuis DEBUT_SUIVI)/mensuelles, rentabilité (CA, provende, charges, marges, coût/œuf, seuil), objectifs du mois (prorata), top clients, alertes automatiques, lecture rapide.
`controlerDonnees` : lots inconnus, doublons, effectifs négatifs, œufs > 1,2 × poules.
