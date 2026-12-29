# Fiche projet : site web MDC

> Fiche à jour au 01/12/2026. Elle résume tout ce qui a été fait sur le site vitrine de Madagascar Data Camp, pour reprendre le travail plus tard.
> [V] = vérifié · [S] = supposé / à confirmer

## 1. En bref

| Élément | Valeur |
|---|---|
| Objet | Site vitrine de Madagascar Data Camp (formations Excel, Power BI et IA) |
| Dépôt GitHub | `tiavinanu9ance/mdc`, branche **`claude/wonderful-albattani-k15jt0`**, dossier **`site/`** |
| Technique | HTML, CSS et JavaScript, sans outil de build ; `contact.php` pour l'envoi du formulaire |
| Domaine | `datacamp.business` (Namecheap) [V] |
| Hébergement en production | Hébergement web Namecheap (cPanel), dossier `public_html` [V] |
| Hébergement de test | Netlify, relié à la branche GitHub (déploiement automatique à chaque push) |
| Guide technique détaillé | `docs/03-site-web.md` |

## 2. Historique des demandes et décisions

| Étape | Demande de Tiavina | Ce qui a été fait |
|---|---|---|
| 1 | Analyser le site concurrent datapiloteconsult.com et coder un site moderne au style MDC | Analyse (forme, couleurs, polices, interactions), site complet avec catalogue, démarche en 6 étapes, FMFP, FAQ, formulaire |
| 2 | Ne pas reproduire le concurrent | Identité propre : charte MDC navy et or, mise en page différente |
| 3 | Infos sur la société | Récupérées auprès de la session « Assistant MDC » : charte, slogan, catalogue, références, horaires, WhatsApp |
| 4 | Mise en ligne | Installé dans `public_html` chez Namecheap (cPanel). Netlify n'est pas nécessaire pour la production |
| 5 | Style plus premium, fond nuancé et flou partout, conteneurs moins simples | Fond dégradé animé, cartes en verre dépoli, lumière qui suit la souris, bordures lumineuses, titres animés |
| 6 | Voir le contenu de chaque niveau sans demander de devis | Fiche détaillée en fenêtre au clic sur chaque formation (niveau, public, prérequis, programme) |
| 7 | Logos des sociétés clientes | Bandeaux défilants prêts ; les fichiers des logos restent à fournir (voir § 8) |
| 8 | Thème clair par défaut | Fait : le sombre seulement si le visiteur clique sur le bouton |
| 9 | Fond 3D et personnages 3D | Faits, puis **retirés à la demande** (« pas joli ») |
| 10 | Vrais logos des logiciels | Excel, Power BI, ChatGPT, Claude, Gemini, Notion (onglets, cartes, fiches, accueil) |
| 11 | Le formulaire arrive-t-il vraiment sur contact@ ? | Avant : non (ouvrait la messagerie du visiteur). Maintenant : `contact.php` sur Namecheap, Netlify Forms sur Netlify |
| 12 | Section actualités | Section « Actualités » avec deux onglets : Offres de formation et Événements |
| 13 | Fond qui bouge en continu façon Apple, autre police | Dégradés fluides animés en CSS + halo tournant ; police système Apple (SF Pro) avec Inter en secours |
| 14 | Héberger sur Netlify pour l'instant | Formulaire compatible Netlify Forms, procédure de liaison GitHub → Netlify |
| 15 | HTTPS sur datacamp.business | Certificat PositiveSSL activé par « Server-side automation » (SSL manager cPanel, déc. 2026). `site/.htaccess` prêt avec la redirection http → https://www, **à activer seulement une fois le cadenas visible** |
| 16 | Critique et audit (déc. 2026), corrections 1 à 7 | NIF/STAT/RCS retirés du pied de page ; contrastes AA (teintes `--*-ink`, `--text-3` #5F6B7D) ; cartes du catalogue allégées (icône et « Tarif sur demande » retirés, une note sous les onglets) ; vrai bouton « Voir le programme » ; actualités : carte seule en pleine largeur, badge « Bientôt » retiré, onglets masqués sans événement ; titres du pied de page en `<p>` ; bouton haut de page dans le footer |
| 17 | Plus de formation Notion | Onglet, 4 cartes, fiches, puce de l'accueil, option du formulaire, mot animé et mentions retirés ; chiffres passés à 3 domaines et 11 modules |
| 18 | Ne pas afficher NIF/STAT/RCS | Retirés du pied de page et des mentions légales |

**À ne pas refaire** : fond 3D, personnages 3D (rejetés). Ne rien copier du concurrent.

## 3. Identité visuelle

| Élément | Valeur |
|---|---|
| Couleurs | Navy charte **#1B2B5E** [V] · bleu nuit du logo **#0E2537** [V] · or **#C89B2A** [V] · bleu secondaire #34508F · fond crème #F8F7F3 |
| Couleurs des domaines | Excel #1E9E5A · Power BI #E0A100 · IA #7C5CFF (texte : `--excel-ink` #167A43 · `--pbi-ink` #8A6500 · `--ia-ink` #6741D9) |
| Police | `-apple-system` / SF Pro (appareils Apple), **Inter** sinon (Google Fonts) |
| Slogan | « Former aujourd'hui pour performer demain » [V] |
| Engagements | Excellence pédagogique · Pertinence business · Impact durable [V] |
| Logo MDC | Trois cubes en fil de fer + texte. Fichiers sur le PC : `D:\MDC\Logo\Logo MDC\Logo_court_sansfond.png`, `Logo_long_sansfond.png` [V]. Sur le site : `assets/img/logo-mdc.png` attendu, sinon `logo.svg` provisoire |
| À trancher | Navy du logo (#0E2537) ou du catalogue (#1B2B5E) : les deux sont utilisés |

Toutes les couleurs se modifient en haut de `site/assets/css/style.css` (variables `:root`).

## 4. Contenu du site (ordre des sections)

1. **Accueil** : accroche, texte qui s'écrit (Excel, Power BI…), tableau de bord animé avec logos des logiciels
2. **Chiffres** : 2022 (création) · 3 domaines · 11 modules (niveaux, hors packs) · 6 étapes
3. **Ils nous ont fait confiance** : 2 bandeaux défilants (logos + noms)
4. **Catalogue 2026** : onglets par domaine, 24 cartes, fiche détaillée au clic, bouton devis pré-rempli
5. **Démarche en 6 étapes** (fond sombre)
6. **Actualités** : Offres de formation / Événements
7. **Nos engagements**
8. **Entreprises & FMFP** : accompagnement FMFP, clé en main, présentiel ou en ligne, projets data/BI, attestation, particuliers
9. **FAQ** (6 questions)
10. **Contact** : formulaire, WhatsApp, e-mail, téléphone, horaires, adresse
11. **Pied de page** : © MDC SARLU, mentions légales (pas de NIF/STAT/RCS affichés, décision de Tiavina)

Coordonnées affichées [V] : contact@datacamp.business · +261 38 59 637 90 (téléphone et WhatsApp) · lundi–vendredi 8h00–16h30 · Lot II L 4 DE Ankadivato, Antananarivo 101.

## 5. Fichiers du site

| Fichier | Rôle | Qui le modifie |
|---|---|---|
| `site/index.html` | Page principale | Claude |
| `site/assets/css/style.css` | Styles (couleurs en haut) | Claude |
| `site/assets/js/main.js` | Interactions + **réglages en haut** | Claude |
| `site/assets/js/catalogue.js` | Contenu détaillé des 24 formations (repris du catalogue 2026) | Tiavina ou Claude |
| `site/assets/js/actualites.js` | **Actualités** (mode d'emploi en tête du fichier) | **Tiavina** |
| `site/contact.php` | Envoi du formulaire par e-mail (Namecheap) | — |
| `site/mentions-legales.html` | Mentions légales (2 champs à compléter) | Tiavina |
| `site/assets/img/tools/` | Logos des logiciels | — |
| `site/assets/img/clients/` | Logos des clients (**à fournir**) | — |
| `netlify.toml` (racine) | Indique à Netlify de publier `site/` | — |

### Réglages (`site/assets/js/main.js`, en haut)
| Réglage | Effet |
|---|---|
| `SHOW_PRICES` | `false` = « Tarif sur demande » ; `true` = prix du catalogue affichés |
| `FORM_ENDPOINT` | `contact.php` (envoi par Namecheap) |
| `HUBSPOT_PORTAL_ID` / `HUBSPOT_FORM_GUID` | Option : envoyer les demandes directement dans HubSpot |
| `TYPED_WORDS` | Mots qui s'écrivent dans l'accroche |

## 6. Formulaire de contact

| Où est le site | Comment la demande arrive |
|---|---|
| `datacamp.business` (Namecheap) | `contact.php` → e-mail à contact@datacamp.business, le visiteur en « Répondre à ». Anti-robots, 5 envois / heure / visiteur |
| `xxx.netlify.app` | Netlify Forms (détection automatique). Activer *Forms > Enable form detection* puis *Form notifications > Email* vers contact@datacamp.business. 100 envois / mois en gratuit |

**Non testé en réel** : faire un envoi test et vérifier la réception (et les spams).

## 7. Mise en ligne et mise à jour

### Netlify (test, automatique)
Lier une fois : *Add new project > Import an existing project > GitHub > mdc*, branche `claude/wonderful-albattani-k15jt0`, build vide, publish `site`. Ensuite chaque push de Claude se met en ligne seul.

### Namecheap (production, manuel)
1. cPanel > File Manager > `public_html`
2. Upload du zip du dossier `site` → clic droit > Extract (remplacer) → supprimer le zip
3. Ne pas toucher à `cgi-bin`, `nc_assets`, `error_log`, `llms.txt`. `parking-page.shtml` renommé en `.old`
4. Supprimer `assets/js/scene3d.js` s'il reste (ancien fond 3D)

- DNS gérés par l'hébergement Namecheap (pas d'enregistrement à changer). **Ne jamais cliquer sur « Change DNS Type »** et ne pas toucher aux enregistrements MX/TXT (messagerie).
- **HTTPS** : le module SSL Namecheap était en maintenance. À faire : cPanel > rechercher « SSL » > outil Namecheap SSL, ou demander au chat Namecheap un certificat gratuit pour `datacamp.business` et `www.datacamp.business`.

## 8. Reste à faire

- [ ] **Logos clients** : déposer `D:\MDC\site-assets.zip` (préparé par l'Assistant MDC) sur la branche GitHub, via *Add file > Upload files*. Claude les placera dans `site/assets/img/clients/` et le logo MDC dans `site/assets/img/logo-mdc.png`
- [ ] Identifier les logos **« JB »** et **« MDN »** (et CCIA [S])
- [ ] **Accord des clients** cités : Novotel, GIZ, Socotec, Aigle d'Or, PROMODIM, Lecofruit, Habibo Group, Axelle, ADES, NXT Accelerator, Union européenne, Imperial Brands, Pilatex, Anjajavy Lodge, SIPEM, Visionix, Swiofish, BAT PRO, MECA.BE, Arbiochem
- [ ] **Pack Excel All-in** : 30 h dans le catalogue, comme le Premium qui a un niveau de moins. Erreur ?
- [ ] URL **LinkedIn** et **Facebook**
- [ ] Mentions légales : directeur de la publication, hébergeur
- [ ] Choix du navy (logo ou catalogue)
- [ ] Tester le formulaire (Namecheap et Netlify)
- [ ] Activer le HTTPS sur Namecheap
- [ ] Remplacer les actualités d'exemple par de vraies offres et de vrais événements (`actualites.js`)
- [ ] Afficher ou non les prix (`SHOW_PRICES`)

## 9. Sources d'information

| Source | Contenu |
|---|---|
| Session « Assistant MDC » (sur le PC de Tiavina) | Charte, slogan, catalogue, références, horaires, plan marketing |
| `D:\MDC\Catalogue_Formation_MDC_2026.html` | Contenu des formations |
| `D:\MDC\Gestion MDC\00 Pilotage\Objectifs et plans\2026-11 Diagnostic et plan strategique marketing.docx` | Cible (grandes entreprises, 40 comptes), offre « Plan de formation data 2027 financé FMFP », objectif 30 leads au 31/05/2027 |
| `docs/00-contexte-existant.md` | Coordonnées légales (NIF, STAT, RCS), catalogue et prix 2026 |
| datapiloteconsult.com | Concurrent analysé (vert/orange, Poppins, application React) |
