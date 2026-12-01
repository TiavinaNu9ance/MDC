# Fiche projet — ERP MDC (Madagascar Data Camp)

Dernière mise à jour : 01/12/2026 · Session d'origine : « Assistant ERP »
Dépôt : `tiavinanu9ance/mdc`, branche `claude/peaceful-meitner-stnfq9` (fiche ajoutée au commit `81fdb0a`)

## 1. Objectif
ERP interne pour MDC : facturation automatique (proformas → factures), gestion des formations (planning, dossiers par société, 6 phases MDC), suivi des dossiers FMFP, rôles et accès.
- **Prospection / clients / e-mails de suivi** : HubSpot (source de référence).
- **Base de données** : Google Sheet personnelle de Tiavina.
- **Interface** : application web Google Apps Script (la Sheet n'est que la base).
- **Classement local des PDF** : session « Assistant MDC » (ex « Gestion et mise en place de société »), dossier `D:\MDC\Gestion MDC`.

## 2. Décisions validées par Tiavina
| Sujet | Décision |
|---|---|
| Compte Google | Compte personnel (Gmail) |
| HubSpot | Clé API (application privée) si possible, sinon import |
| TVA | MDC assujettie selon Tiavina ; activable globalement et **par document** |
| Proforma | Toujours avant une facture |
| Numérotation | `AAMM-F-PF|DE-NNNNN`, compteur continu annuel, séparé PF/DE, jamais réutilisé, un numéro par facture (100 % FMFP, 70 %, 30 %) — voir `docs/01-numerotation.md` |
| Compteurs 2026 | Factures : départ 70 → prochaine 00071 · Proformas : départ 72 → prochaine 00073 |
| Groupes | Gestion de groupes avec plusieurs entités facturées (ex. RAJABALI → NOVOTEL Alarobia, Sté Immobilière EDEN) |
| FMFP | Envoi facture 100 % + CV formateurs → facture 70 % → formation → rapports + fiches de présence + facture 30 %. Relances par e-mail via HubSpot |
| PDF | À stocker sur l'ordinateur ; classement par « Assistant MDC » |
| Rôles | Formateur / Administrateur (peut aussi être formateur) / Superadmin ; connexion réservée aux e-mails enregistrés, connexion/déconnexion |
| Design | Moderne, sobre, inspiré d'Apple, mode clair/sombre |

## 3. État actuel (v2)
### Fonctions
- **Connexion** par code à 6 chiffres envoyé par e-mail (10 min, 5 essais, 1 envoi / 45 s), session 7 jours, déconnexion.
- **Rôles** contrôlés côté serveur :
  - Formateur : « Mes formations » (phases P2–P6, participants, présences, évaluations, attestations), aucune donnée financière.
  - Administrateur : clients, proformas, factures, paiements, formations, FMFP, catalogue, formateurs ; bascule vers l'espace formateur si « Est aussi formateur ».
  - Superadmin : tout + utilisateurs/rôles + paramètres. Toujours au moins un superadmin actif. Le propriétaire du script devient superadmin à l'initialisation.
- **Proformas** : éditeur avec **aperçu en direct** (même gabarit que le PDF), brouillons modifiables jusqu'à l'émission, TVA par document, parcours en 7 étapes, bouton « étape suivante ».
- **Factures** : 100 % FMFP (non encaissée), acompte (% paramétrable), solde, totale ; paiements, reste à payer, annulation (numéro conservé).
- **Formations** : 6 phases MDC, alertes (phase sautée, test de niveau manquant, formateur non affecté…), participants, attestation si présence ≥ seuil (80 % par défaut).
- **Dossiers FMFP** : tableau par étape, pièces envoyées, factures liées, relances automatiques, création de tâches HubSpot.
- **Paramètres** (superadmin) : Société, Facturation (TVA, taux, acompte, RIB…), Numérotation (compteurs ne pouvant que monter), Formation, Apparence (logo/signature téléversés, couleurs des documents), Sécurité, paramètres personnalisés, clé HubSpot.
- **Accueil** : indicateurs (facturé, encaissé, reste à encaisser, proformas en attente, formations) + liste « À traiter ».
- **Exports** : onglet indiquant pour chaque PDF le dossier cible sur le PC (`02 Finance\Proformas et devis\AAAA`, `02 Finance\Factures emises\AAAA`, copie dans `04 Formations\Sessions\AAAA-MM Entité - Formation\Facturation`).

### Fichiers
| Fichier | Rôle |
|---|---|
| `apps-script/a-coller/Code.gs` | Tout le code serveur en un fichier (à coller) |
| `apps-script/a-coller/Index.html` | Interface web |
| `apps-script/a-coller/appsscript.json` | Manifeste (scopes, web app) |
| `apps-script/*.gs` | Sources : Config, Utils, Setup, Numerotation, Facturation, Gabarit, Pdf, Formations, HubSpot, Auth, WebApp, Menu |
| `apps-script/README.md` | Procédure d'installation |
| `base/MDC_ERP_Base.xlsx` + `base/generer_base.py` | Base pré-remplie (68 entreprises HubSpot + EDEN, PROMODIM, 1 particulier ; catalogue 2026 ; formateurs ; historique 15 factures 2026) |
| `docs/00-contexte-existant.md` | Données D:\MDC relevées par Assistant MDC |
| `docs/01-numerotation.md` | Règles de numérotation |
| `docs/02-architecture.md` | Architecture (v1, partiellement dépassée par la v2) |

### Installation (résumé)
1. Sheet au format Google Sheets, fuseau (GMT+03:00) Antananarivo.
2. Apps Script : coller `Code.gs`, créer HTML `Index`, coller `appsscript.json` ; supprimer tout autre fichier.
3. Exécuter `initialiserStructure` et autoriser.
4. Déployer > Application Web : exécuter en tant que **Moi**, accès **Tout le monde** ; mises à jour = Gérer les déploiements > Nouvelle version.
5. Se connecter avec l'e-mail propriétaire, puis créer les utilisateurs.

### Tests
Simulation Node de Sheets/Apps Script : 29 tests serveur OK (auth, rôles, TVA, brouillons, numérotation, FMFP) + test navigateur (Playwright) de l'interface sans erreur JS. **Pas encore exécuté dans le vrai Google Apps Script** au moment de la rédaction.

## 4. Points ouverts / à vérifier
- **TVA** : contradiction — aucune pièce d'assujettissement trouvée dans D:\MDC (récépissé DGI 2025 = impôt synthétique ; factures 2026 sans TVA). À faire valider par le comptable avant émission.
- **Clé HubSpot** : à créer par Tiavina (chemin exact dans HubSpot et nom de la portée « tâches » non vérifiés).
- **Rapatriement des PDF** : Google Drive pour ordinateur non installé sur le PC (au 02/11/2026). Option recommandée : l'installer ; sinon téléchargement zip mensuel.
- **Rattachement RAJABALI ↔ NOVOTEL / EDEN** et Groupe Basan : à confirmer.
- Retour de Tiavina sur l'installation réelle (erreurs éventuelles) et la v2 de l'interface.
- Limite Gmail grand public : 100 e-mails/jour via Apps Script (codes de connexion).

## 5. Historique
| Date | Étape |
|---|---|
| 02/11/2026 | Collecte contexte (Assistant MDC), décisions, ERP v1 Sheets + menu, numérotation, base pré-remplie |
| 02/11/2026 | Interface web v1 (tableau de bord, clients, proformas, factures, formations, FMFP) |
| 02/11/2026 | Retours Tiavina (7 points) → v2 : design Apple clair/sombre, connexion par code, rôles, paramètres éditables, TVA par document, aperçu en direct, brouillons modifiables |
