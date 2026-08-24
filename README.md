# BadBowl Strasbourg — site

Site statique, huit pages, prêt pour GitHub Pages. Aucune dépendance à installer.

---

## 1 · Mettre en ligne sur GitHub Pages

**GitHub Pages ne lit pas les .zip.** Il faut décompresser l'archive et envoyer
les fichiers tels quels, en conservant les dossiers.

1. Décompressez l'archive.
2. Créez un dépôt sur GitHub (public).
3. Envoyez **le contenu** du dossier — pas le dossier lui-même.
   `index.html` doit se retrouver **à la racine du dépôt**.
   - Sur ordinateur : *Add file → Upload files*, puis glissez tout d'un coup,
     les sous-dossiers sont conservés.
   - Sur téléphone : plus simple avec l'application GitHub ou en clonant le dépôt.
4. Dépôt → **Settings → Pages**
   - *Source* : **Deploy from a branch**
   - *Branch* : `main`, dossier `/ (root)`
5. Une minute plus tard : `https://<utilisateur>.github.io/<depot>/`

### Ce qui doit se retrouver à la racine du dépôt

```
index.html  bowling.html  billard.html  arcade.html
restaurant.html  groupes.html  infos.html  a-propos.html
404.html  .nojekyll
assets/css/site.css
assets/js/site.js
assets/js/scene.js
assets/img/lanes.webp  throw.webp  resto.webp  arcade.webp
```

Le dossier `apercu/` peut être envoyé ou non, il ne sert qu'à vous.

---

## 2 · Vérifier sans rien mettre en ligne

Le dossier **`apercu/`** contient les huit mêmes pages, **entièrement autonomes** :
CSS, scripts et images embarqués dans chaque fichier. Ouvrez-en un directement,
même depuis un téléphone — tout fonctionne, animations comprises.

Ne mettez pas ce dossier en production : il pèse trois fois plus lourd et ne
partage rien entre les pages.

### Pourquoi la version de production ne s'ouvre pas en double-clic
1. `index.html` seul ne trouve pas `assets/css/site.css` : il faut tout le dossier.
2. Les **modules ES** sont interdits par le navigateur sur `file://`. Il faut un
   serveur — GitHub Pages, ou en local :
   `python3 -m http.server` dans le dossier, puis `http://localhost:8000`.

---

## 3 · Structure

| fichier | contenu | animation 3D |
|---|---|---|
| `index.html` | accueil, les quatre univers, chiffres, infos | mot ORANGERIE en perles |
| `bowling.html` | présentation, tarifs, horaires, réservation | le strike |
| `billard.html` | présentation, tarifs billard | le casse |
| `arcade.html` | fléchettes connectées et arcade | la cible et trois fléchettes |
| `restaurant.html` | Le Jardin de l'Orangerie, réservation Zenchef | la cloche et le plat |
| `groupes.html` | anniversaires, groupes, séminaires, devis | — |
| `infos.html` | horaires, accès, contacts, plan | — |
| `a-propos.html` | histoire du bâtiment | — |
| `404.html` | page d'erreur | — |

`assets/js/scene.js` — moteur 3D, cinq chapitres, chargé uniquement si la page
contient un plateau (`data-stage`).
`assets/js/site.js` — révélations au défilement, ambiance des univers, menu,
banderoles, compteurs.

---

## 4 · Réservations

| service | outil | intégration |
|---|---|---|
| Pistes de bowling | **Smart Bowl Cloud** | lien sortant — paiement et check-in gérés chez eux, on n'encadre jamais ça |
| Table du restaurant | **Zenchef** `rid=380033` | iframe sur `restaurant.html` + lien plein écran |

Pour changer une adresse de réservation, cherchez `RESA` dans les pages ou
remplacez l'URL directement — elle apparaît dans la nav, le pied de page et les
boutons de la page concernée.

---

## 5 · Avant la mise en ligne publique

Le nom BadBowl, le nom Le Jardin de l'Orangerie, leurs marques et leurs
photographies appartiennent à l'établissement. Obtenez leur accord écrit avant
de publier sous leur domaine.

@ By Brice Jct · Alpha OS · Groupe Alpha Nex Strasbourg
