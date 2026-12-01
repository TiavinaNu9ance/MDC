# Sécurité et rôles (Code.gs, sections 3–4)

## Rôles
| Rôle | Droits |
|---|---|
| Superadmin | tout : consultation, saisie, comptes, paramètres, journal |
| Admin | consultation + saisie (journal, ventes, charges) |
| Utilisateur | consultation |
Contrôle serveur à chaque appel (`auth_(jeton, 'lecture'|'saisie'|'superadmin')`), compte relu à chaque fois.

## Connexion (sans mot de passe)
- Code 6 chiffres par e-mail (MailApp, expéditeur = propriétaire du script), valable 10 min, 5 essais, 1 envoi / 45 s, blocage 15 min après 10 échecs.
- Session : jeton aléatoire, stocké haché (SHA-256 + sel) dans les propriétés du script, durée SESSION_DUREE_JOURS (7).
- Désactivation / changement de rôle : sessions fermées immédiatement. Toujours ≥ 1 superadmin actif.
- Adresse inconnue / compte inactif : message explicite (choix du 19/11, au lieu d'une réponse neutre).
- Sans superadmin actif : le propriétaire du script devient Superadmin automatiquement (`assurerSuperadmin_`).
- Échec d'envoi : message français (autorisation / quota), réessai immédiat, cause dans JournalActions.
- `testerEnvoiCode()` : autorise MailApp, e-mail test au propriétaire, quota, comptes actifs.

## Comptes et journal
- Onglet Utilisateurs : Email, Nom, Rôle, Actif, Créé le, Dernière connexion (protection en avertissement). Rôles saisis à la main tolérés (minuscules, « administrateur »).
- Invitation par e-mail à la création (lien /exec).
- JournalActions : connexions, refus, accès interdits, saisies, comptes, paramètres, tests.
- Saisies validées serveur ; textes échappés ; page non intégrable (XFrameOptions DEFAULT).
- Limite Gmail gratuit : 100 e-mails/jour.
