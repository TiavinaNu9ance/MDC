# Projet Tableau de bord élevage – Matura Agri (index)

- Dépôt : `TiavinaNu9ance/MDC`, branche `claude/keen-newton-bfeqs7`, dossier `elevage/`
- Objectif : base Google Sheets (données saisies) + web app Apps Script (calculs, tableau de bord, saisie, rôles)
- Version du code au 19/11/2026 : `2026-11-19.3` (constante `VERSION` dans Code.gs, `VERSION_PAGE` dans Index.html)

| Fiche | Catégorie |
|---|---|
| 01-donnees-base-sheets.md | Analyse de l'Excel, structure de la base, génération, mises à jour de données |
| 02-moteur-calcul.md | Règles métier et calculs (identiques à l'Excel v4.4) |
| 03-interface-web.md | Interface web (design Apple, pages, interactions) |
| 04-securite-roles.md | Connexion par code e-mail, rôles, sessions, journal |
| 05-tests-qualite.md | Tests automatiques et vérifications |
| 06-installation-deploiement.md | Installation, mise à jour, dépannage |

## Chronologie
1. 16/11 : analyse Excel v4.4, base Sheets, web app v1 (7 onglets), 47 contrôles = Excel.
2. 16/11 : manifeste simplifié (erreur `appsscript.json` invalide chez l'utilisateur).
3. 19/11 : design inspiré d'Apple, rôles Superadmin/Admin/Utilisateur, connexion par code e-mail, journal des actions, page Paramètres.
4. 19/11 : intégration des données Excel v4.7 (jusqu'au 16/11/2026).
5. 19/11 : correctifs connexion (code non reçu) : messages explicites, superadmin automatique, `testerEnvoiCode`, version affichée.

## Points ouverts (à confirmer par Tiavina)
- Code non reçu : cause réelle non confirmée (attente du message affiché et du résultat de `testerEnvoiCode`).
- 9 ventes v4.7 datées 11/10 et 13/10/2026, probablement 11/11 et 13/11 (jour/mois inversés) ; cadeau −1 (Épicerie Feramanga). Non corrigés.
- Prix provende 2 920 Ar/kg et rations 0,12 / 0,065 kg à confirmer ; charge « Achat provende » 1 511 500 Ar (22/07) = double comptage probable.
- Âges d'entrée Kombo (14 sem.) et Kuroiler (24 sem.) estimés ; objectifs ponte Kombo/Kuroiler 50 % à valider.
- Accès web app : Tiavina n'a pas précisé qui doit y accéder.
