# Interface web (Index.html)

## Design (v2, 19/11, inspiré d'Apple)
- Barre latérale en verre (ordinateur), barre d'onglets en bas + feuille « Plus » (téléphone ≤ 980 px).
- Couleurs : vert profond #1f6f50 + touche dorée #c8a96a, fond #f5f5f7 ; mode sombre (système ou bouton « Apparence »).
- Police système SF / Inter ; Chart.js 4.4.1 (cdnjs).
- Interactions : chiffres animés, mini-courbes dans les cartes, anneaux d'objectifs (style Activité), contrôle segmenté animé pour la période, squelettes de chargement, toasts, feuilles modales, transitions de page.
- Écran de connexion : aurore animée, saisie du code en 6 cases (collage, auto-validation), version affichée.

## Pages
Synthèse · Production · Lots & effectifs · Ventes & stock · Rentabilité · Objectifs (lecture : tous)
Saisie (Admin, Superadmin) · Utilisateurs · Journal des actions · Paramètres (Superadmin)
Filtres : lot/race, période (7 J, 30 J, Mois, 90 J, Tout, Jour, Dates), jour de référence.

## Technique
- Appels serveur via `google.script.run` (fonction `appel`), jeton en localStorage `matura.jeton`.
- `SIMULATION` : mode local sans Google pour les aperçus (scratchpad `build_preview.py`).
- v1 (16/11) : 7 onglets simples, sans rôles (remplacée).
