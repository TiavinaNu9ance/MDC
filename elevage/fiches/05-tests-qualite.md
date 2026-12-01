# Tests et vérifications

| Test | Commande | Résultat au 19/11 |
|---|---|---|
| Calculs vs Excel v4.4 | `node elevage/tests/verifier.js donnees.json` | 47/47 |
| Calculs vs Excel v4.7 | script ponctuel (scratchpad `cmp47.js`) | 38/38 |
| Simulation Apps Script complète | `TZ=Indian/Antananarivo node elevage/tests/simulation_gas.js donnees.json` | 59/59 |

`donnees.json` : `generer_base.py <excel> base.xlsx --json donnees.json`.

## simulation_gas.js
Simule SpreadsheetApp, CacheService, PropertiesService, MailApp, Utilities, LockService, ScriptApp, Session.
Couvre : installation, envoi/vérification du code, anti-force brute, sessions, rôles, saisie, comptes, paramètres, journal, échec d'envoi, superadmin auto, comptes saisis à la main.
Piège corrigé : les dates doivent être créées avec le `Date` du contexte vm (`instanceof Date`).

## Vérifications navigateur (Playwright, scratchpad)
Captures de toutes les pages (clair, sombre, mobile 390 px), aucune erreur JS, pas de défilement horizontal, parcours de connexion (erreurs, double validation).
Limite : rien n'a été testé dans le vrai compte Google de Tiavina.
