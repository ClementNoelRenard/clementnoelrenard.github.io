# CLAUDE.md — suivi du site clementnoelrenard.github.io

À lire en premier à chaque session. Il évite de relire tout le dépôt :
ce fichier décrit l'état du site, et seul le passage à modifier doit être relu.
**Après chaque modification, mettre à jour l'inventaire et le journal ci-dessous.**

## Contexte

- Site perso de Clément Noël, hébergé sur GitHub Pages (https://clementnoelrenard.github.io/).
  L'ancienne copie sur Codeberg Pages a été supprimée le 2026-12-11 : elle faisait doublon et
  empêchait Google d'indexer la version GitHub. **Ne pas republier le site ailleurs.**
  Le compte Codeberg existe toujours (dépôt `station_meteo`), le lien « ressources » reste valable.
- Clément maîtrise le HTML, pas la programmation : **pas de JavaScript**, code simple,
  commenté, classes CSS en français, HTML et CSS séparés.
- Préférences de mise en page : style blog minimaliste inspiré de spurint.org (version « bleue »
  d'origine, pas la charte rouge/grise de spurint), fond spatial `images/fond.jpg`, textes de
  présentation justifiés, photo à droite du texte « à propos » sans recadrage.
- Fins de ligne : **LF** dans le dépôt GitHub (vérifié le 2026-12-11) ; les copies sur
  l'ordinateur de Clément peuvent être en CRLF. Garder le format du fichier qu'on réécrit.
- Claude ne peut pas pousser avec git. Sur demande, il dépose les fichiers via l'interface web
  de GitHub (« Add file > Upload files ») dans Edge avec l'extension Claude ; sinon Clément fait
  lui-même commit et push.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Tout le site, sur une seule page (mode d'emploi en commentaire en haut du fichier) |
| `style.css` | Feuille de style unique, 13 sections numérotées |
| `images/fond.jpg` | Fond d'écran (version allégée de `fond.png`) |
| `images/MOI3.jpg` | Photo de la page « à propos » (600 px de large) |
| `pdfs/` | Tous les PDF liés depuis `index.html` |
| `N-1/` | Ancien site v2.4 (archive, non lié) |
| `google92c11e45ec470aff.html` | Vérification Google Search Console : **ne pas supprimer** |
| `sitemap.xml` | Plan du site pour Google (une seule URL : la page d'accueil) |
| `robots.txt` | Autorise l'exploration et indique l'adresse du sitemap |
| `b602fc33032d5bfb6e7d5ba93ae87550.txt` | Clé IndexNow (Bing, Yandex…) : **ne pas supprimer ni modifier** |
| `_config.yml` | Exclut `CLAUDE.md` du site publié par GitHub Pages (Jekyll) |
| `README.md` | Note de Clément (arborescence v2.4, liens) |

### Plan de `index.html` (de haut en bas)

1. Commentaire « MODE D'EMPLOI »
2. En-tête `.entete` : nom + navigation (documents, à propos, ressources, cv)
3. `<section id="a-propos" class="vue-page">` : présentation, photo, profil, projet pro, CV, contact
4. `<section id="ressources" class="vue-page">` : Codeberg, GitHub, European Alternatives, DistroWatch
5. `<section id="documents" class="flux">` : bandeaux de filtre `.bandeau-filtre`, puis les `<article>` par année
6. `<aside class="barre-laterale">` : présentation courte, catégories (compteurs), archives (compteurs)
7. Pied de page

### Sections de `style.css`

1 couleurs (thème sombre) · 2 fond d'écran (voile `0.15 / 0.50`) · 3 base · 4 en-tête ·
5 mise en page (grille contenu + barre latérale) · 6 liste des documents et `<details>` ·
7 page document · 8 à propos (photo) · 9 ressources · 10 barre latérale · 11 pied de page ·
**12 vues et filtres** (`:target` + `:has`, une ligne par catégorie/année) · 13 écrans étroits (≤ 760 px).

## Fonctionnement sans JavaScript

- Un lien `#annee-2025` cible le bandeau `id="annee-2025"` ; la section 12 du CSS masque les
  `.article` qui n'ont pas la classe `annee-2025`. Idem pour `cat-...`, `#a-propos`, `#ressources`.
- « lire la suite... » = balise `<details class="suite">`.
- Chaque `<article>` porte **deux classes** : une catégorie et une année.
- Titres : **un seul `<h1>`** sur la page (le nom du site, classe `.titre-site` qui annule le style
  par défaut du h1). Titres de documents et des pages « à propos » / « ressources » en
  `<h2 class="titre-article">`, sous-titres (Réalisations, Documents, Profil…) en
  `<h3 class="sous-titre">`, titres de la barre latérale en `<h2 class="titre-lateral">`.
  Un nouveau document copié d'un bloc existant garde donc la bonne structure.
- Nouvelle année ou catégorie = 3 ajouts : lien dans la barre latérale, bandeau de filtre, ligne
  dans la section 12 du CSS.

## Inventaire des documents (ordre d'affichage)

| # | Titre | Classes | PDF (dans `pdfs/`) |
|---|---|---|---|
| 1 | Rapport d'alternance 2026 — VLM Robotics | cat-stages annee-2026 | clement_rapport_de_1_quart_alternance_2026_vlm.pdf |
| 2 | Compte rendu d'alternance 2026 — INEO Aquitaine | cat-stages annee-2026 | CN_R_2026, CN_P_2026 |
| 3 | Support rapport de stage 2025 — INEO Aquitaine | cat-stages annee-2025 | CN_R_2024, CN_P_2024 |
| 4 | PTUT — Cave à vin | cat-projets annee-2025 | cave_a_vin |
| 5 | SAE S4 — MUGOCHAUD | cat-sae annee-2025 | SAE_S4, C4_DDC, C4_DDF |
| 6 | Support rapport de stage 2024 — ISP Aquitaine | cat-stages annee-2024 | CN_P_2023, CN_R_2023 |
| 7 | Projet BTS CRSA — Support de rapport 2023 | cat-projets annee-2023 | CN_P_CRSA |
| 8 | SAE S3 — Robot SUMO | cat-sae annee-2023 | RMS-CDC v4.1 (lien `RMS-CDC%20v4.1.pdf`), Groupe43_RMS_DDC, RMS_DDF_EQ43 |
| 9 | Support rapport de stage 2022 — Lacose Emballage | cat-stages annee-2022 | CN_P_lacosse |
| 10 | PTUT — SSL, Antenne LoRa | cat-projets annee-non-date | SSL_oral |
| 11 | Compétences BUT GEII — rapport d'activité | cat-competences annee-non-date | C1, C2, C3, G1, G2, I11, M1, M2, V1, V2 |

Compteurs actuels de la barre latérale : stages 5 · projets 3 · sae 2 · compétences 1 —
2026 : 2 · 2025 : 3 · 2024 : 1 · 2023 : 2 · 2022 : 1 · non daté : 2.

## Vérification rapide (sans tout relire)

Après une modification de `index.html`, ce script compare les compteurs de la barre latérale
aux documents réels, et les liens PDF aux fichiers présents :

```python
import re, os
from collections import Counter
s = open("index.html", encoding="utf-8").read()
arts = [a for a in re.findall(r'<article class="article ([^"]+)">', s) if "..." not in a]
c = Counter(x for a in arts for x in a.split())
for k, v in re.findall(r'href="#((?:cat|annee)-[\w-]+)">[^<]*</a> <span class="compteur">\((\d+)\)', s):
    print(k, v, c[k], "OK" if c[k] == int(v) else "ECART")
liens = {l.replace("%20", " ") for l in re.findall(r'href="pdfs/([^"]+)"', s)}
print("Liens PDF sans fichier :", sorted(liens - set(os.listdir("pdfs"))) or "aucun")
print("PDF non liés :", sorted(set(os.listdir("pdfs")) - liens) or "aucun")
```

## Points en suspens

- `pdfs/competence.pdf` n'est lié nulle part (doublon possible des PDF de compétences ?).
- `images/fond.png` et `images/25.png` (2,8 Mo chacun, même taille) ne sont plus utilisés.
  Les autres images (`STAGE_INEO.png`, `SAE_S3.png`…) servaient à l'ancien site `N-1/`.
- Rapport VLM (PDF) : contient encore des passages à compléter (« Prénom NOM » dans les
  remerciements, « À compléter » en 1.1, noms des tuteurs incomplets en page de garde).
- La page « à propos » parle de « Master Génie Industriel, option Conception Électronique » ;
  le rapport VLM parle de « Master SETIA ». À harmoniser si Clément le souhaite.
- La meta description (`<head>`) présente encore Clément comme « étudiant en Master Génie
  Industriel » : à mettre à jour selon sa situation actuelle (texte à valider avec lui).
- Référencement : garder dans le `<head>` la balise `<link rel="canonical" href="https://clementnoelrenard.github.io/">`.
- Après une mise à jour du site, prévenir Bing (IndexNow) en ouvrant dans le navigateur :
  `https://www.bing.com/indexnow?url=https://clementnoelrenard.github.io/&key=b602fc33032d5bfb6e7d5ba93ae87550`
  (page blanche = c'est bon). Pour un PDF nouveau, remplacer l'adresse après `url=`.
- Bing « lien entrants » : le site manque de liens depuis d'autres sites (GitHub, LinkedIn, CV…).
- Un nouveau PDF devrait avoir un titre dans ses propriétés (Word : Fichier > Informations >
  Titre, avant l'export en PDF) : Bing signale les PDF sans titre.

## Journal des modifications

- **2026-11-18** — Refonte complète (contenu de l'ancien site v2.4, mise en page façon blog).
- **2026-11-19** — Version sans JavaScript (filtres en CSS `:target` + `:has`, `<details>`),
  retour au thème bleu d'origine, années : SAE S3 2023, SAE S4 2025, PTUT cave à vin 2025.
  Ajout du fond `images/fond.jpg` et de la photo `images/MOI3.jpg`.
- **2026-12-06** — Création de `CLAUDE.md` et `_config.yml`. Ajout du rapport d'alternance VLM
  Robotics (document n° 1, compteurs stages 4→5 et 2026 1→2). Correction de deux liens PDF
  cassés : `C4_DDDC.pdf` → `C4_DDC.pdf` (SAE S4), `RMS_CDC_v4.1.pdf` → `RMS-CDC%20v4.1.pdf` (SAE S3).
- **2026-12-11** — Référencement : la page d'accueil n'est pas indexée (Search Console :
  « Explorée, actuellement non indexée », Google l'avait découverte via la copie Codeberg).
  Copie Codeberg Pages supprimée par Clément ; ajout de la balise canonical dans `index.html`,
  création de `sitemap.xml` et `robots.txt`, sitemap déclaré et indexation demandée dans la
  Search Console. Les 4 anciens « sitemaps » envoyés en mai 2025 (des pages HTML, en erreur)
  ont été supprimés de la Search Console : seul `/sitemap.xml` reste déclaré.
- **2026-12-11** — Bing Webmaster Tools : site codeberg.page retiré, anciens sitemaps supprimés,
  `sitemap.xml` déclaré. Corrections des recommandations Bing : un seul `<h1>` (titres d'articles
  h1→h2, sous-titres h2→h3, nom du site en h1, règle `.titre-site` dans la section 4 du CSS ;
  rendu vérifié identique au pixel près), titre ajouté dans les propriétés de
  `pdfs/clementnoel_CV_reseau.pdf` (contenu inchangé), mise en place d'IndexNow (fichier clé).
