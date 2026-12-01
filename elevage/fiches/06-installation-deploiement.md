# Installation, mise à jour, dépannage

## Installation (nouvel environnement)
1. Importer `MATURA_AGRI_Base.xlsx` dans Drive → enregistrer au format Google Sheets ; fuseau (GMT+03:00) Antananarivo.
2. Extensions > Apps Script : coller `Code.gs` ; créer HTML `Index` ; `appsscript.json` facultatif (minimal : timeZone, V8 ; en cas d'erreur garder celui de Google). Fuseau du projet : Antananarivo.
3. Exécuter `initialiserBase` puis `testerEnvoiCode` ; accepter les autorisations.
4. Déployer > Nouveau déploiement > Application Web : exécuter en tant que Moi, accès Tout le monde.
5. Ouvrir `/exec`, se connecter, ajouter les comptes (page Utilisateurs).

## Mise à jour du code
Recoller, enregistrer, puis Déployer > Gérer les déploiements > crayon > Nouvelle version (même URL). Vérifier « Version 2026-11-19.3 » sous la carte de connexion.

## Mise à jour des données
Régénérer la base depuis le nouvel Excel ; dans le Sheet existant, remplacer seulement Journal et Ventes (à partir de la ligne 2) ; ne pas toucher Utilisateurs / JournalActions.

## Dépannage
| Problème | Solution |
|---|---|
| Code non reçu | lire le message de la page ; spams ; adresse dans Utilisateurs + Actif = Oui ; `testerEnvoiCode` ; nouvelle version du déploiement |
| Message rouge version | redéployer une nouvelle version, recoller les 2 fichiers |
| Onglet introuvable | `initialiserBase` |
| Erreur appsscript.json | garder le manifeste d'origine |

## Préférences de Tiavina (livraison)
Fichiers complets envoyés en pièces jointes (pas dans le corps de la réponse), réponses concises en français.
